# 🎮 Deployment of 2048 Game App on EKS using Kubernetes Load Balancer Controller

A hands-on cloud infrastructure project demonstrating production-grade Kubernetes deployment on AWS — using AWS Fargate for serverless compute and the AWS Load Balancer Controller for automated ALB provisioning.

---

## 📌 About This Project
This project deploys the classic 2048 browser game on Amazon EKS with AWS Fargate, exposed to the internet through an Application Load Balancer (ALB) provisioned automatically by the AWS Load Balancer Controller.

While the application itself is lightweight, the infrastructure architecture behind it mirrors real production deployments:
* **Serverless Kubernetes compute** via AWS Fargate.
* **IAM-scoped service accounts** minimizing the attack surface.
* **Automated ingress-based load balancing** natively tied to AWS.
* **Clean namespace isolation** for resource management.

---

## 🎯 Why I Built This
Most tutorials demonstrate Kubernetes application deployment using a basic `LoadBalancer` service type. While functional, that approach does not reflect how modern, production-grade, AWS-native deployments actually operate.

I built this project to dive deeper into enterprise patterns:
* **Native Ingress Integration:** To master how the AWS Load Balancer Controller integrates with Kubernetes Ingress to provision, configure, and manage ALBs declaratively.
* **Serverless Operations:** To gain hands-on experience with Fargate-based EKS, eliminating worker node group management, OS patching, and capacity planning entirely.
* **Granular Security Chains:** To practice implementing the full IAM trust chain: OIDC Provider ➔ IAM Role ➔ Kubernetes Service Account (IRSA).
* **Reusable Reference Architecture:** To build a robust reference deployment framework that can be easily customized and extended for complex, real-world workloads.

---

## 🏗️ Architecture & Component Breakdown

```text
  [ Internet ]
       │
       ▼
[ Application Load Balancer (ALB) ]  ◄── Automatically provisioned by AWS Load Balancer Controller
       │
       ▼
[ Kubernetes Ingress ]               ◄── Decoupled routing inside the 'game-2048' namespace
       │
       ▼
[ Cluster Service (NodePort) ]
       │
       ▼
[ Deployment — 2048 Game Pods ]
       │
       ▼
[ AWS Fargate Pod Compute ]          ◄── Serverless execution environment (No EC2 overhead)

Architectural Choices Explained
AWS Fargate: Eliminates the need to provision, patch, and scale EC2 worker nodes. Each pod runs in its own isolated compute environment, drastically reducing operational overhead and improving security posture.

AWS Load Balancer Controller: Grants fine-grained control over ALB behavior directly from Kubernetes Ingress annotations. Supports path-based routing, native SSL/TLS termination via ACM, target group configurations, and direct AWS WAF integration. This is the AWS-recommended approach for EKS.

🛠️ Challenges & Engineering Solutions
1. IAM OIDC Trust Setup
The Challenge: Establishing the IRSA chain correctly is notoriously tricky. The Load Balancer Controller requires specific AWS IAM permissions, but that role must explicitly trust the cluster's OpenID Connect (OIDC) provider—which must first be generated and associated with the cluster. Missing any micro-step causes silent controller permission failures.

The Solution: I isolated and mapped out each step sequentially in an explicit configuration document (configure-oidc-connector.md), ensuring verification steps were run to validate the OIDC provider registration before deploying the Kubernetes service account.

2. Fargate Profile Scoping and Pod Scheduling
The Challenge: Fargate profiles must be active and mapped to specific namespaces before pods are deployed; otherwise, Kubernetes cannot find eligible compute nodes, and the pods remain stuck in a permanent Pending state.

The Solution: Implemented a strict infrastructure sequencing strategy: the Fargate profile for the game-2048 namespace was fully created and validated before applying the deployment manifests.

3. ALB Provisioning Latency
The Challenge: Once the Ingress resource is applied, the AWS Load Balancer Controller communicates with the AWS API to provision target groups, security groups, and the physical ALB. This process takes 2–3 minutes to become active, which can look like a silent failure to an uninitiated engineer.

The Solution: Added dedicated verification scripts using kubectl get ingress -w and health check log assertions to give visibility into the creation lifecycle.

4. Helm vpcId Constraint
The Challenge: The AWS Load Balancer Controller Helm chart requires a target vpcId to be passed explicitly during installation. Without it, the controller cannot accurately map or auto-discover subnets to bind the public-facing ALB.

The Solution: Used AWS CLI queries to retrieve the dynamic VPC ID from the cluster description programmatically and passed it directly as a Helm parameter flag (--set vpcId=$VPC_ID).

🧠 Key Learnings
IRSA Over Node Roles: IAM Roles for Service Accounts (IRSA) is the absolute standard for granting AWS permissions to Kubernetes workloads. Avoid using broad, node-level EC2 instance profiles or hardcoding static credentials.

Declarative Control: The AWS Load Balancer Controller is completely declarative. By letting Kubernetes Ingress annotations control real AWS infrastructure, your network definitions remain under Git version control.

Sequence Matters: Fargate profiles are strictly namespace-scoped. Your namespace separation and deployment strategy must be planned thoroughly before spinning up workloads.

Tools vs. Under the Hood: While abstraction tools like eksctl make cluster setup seamless, a deep understanding of what happens under the hood (CloudFormation stacks, OIDC thumbprints) is required to successfully debug production errors.
