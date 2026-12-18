# K8s AIOps & Automated RCA (Amazon EKS + K8sGPT)

This project deploys an intelligent observability stack on Amazon EKS. Rather than relying solely on Prometheus to fire raw alerts during cluster degradation, it integrates the K8sGPT Operator to continuously diagnose Kubernetes misconfigurations in real time, query an LLM backend for root cause analysis (RCA), and route remediation steps to Slack to reduce Mean Time To Recovery (MTTR).


## Repository structure

    terraform/
    ├── main.tf
    ├── observability.tf
    └── providers.tf
    kubernetes/
    ├── broken-workload.yaml
    ├── k8sgpt-config.yaml
    └── k8sgpt-secret.yaml

## 1. Provision the cluster and operators

Initialize Terraform and provision the EKS cluster, VPC, and Helm releases for Prometheus and K8sGPT.

    cd terraform
    terraform init
    terraform plan
    terraform apply

Append `-auto-approve` to `terraform apply` only after reviewing the plan.

## 2. Authenticate and configure AI

Update your local `kubeconfig` to connect to the new control plane:

    aws eks --region ap-south-1 update-kubeconfig --name sre-aiops-cluster

Inject your AI provider credentials and configure the K8sGPT analyzer:

    cd ../kubernetes
    # Replace placeholders in k8sgpt-secret.yaml locally (do NOT commit real keys or webhooks)
    kubectl apply -f k8sgpt-secret.yaml
    kubectl apply -f k8sgpt-config.yaml

## 3. Trigger automated RCA

Deploy a deliberately misconfigured application to simulate a cluster failure:

    kubectl apply -f broken-workload.yaml

Instead of manually digging through `kubectl describe pod` and logs, query the generated K8sGPT diagnostics:

    kubectl get results -A -o yaml

K8sGPT detects the failing pod, identifies the missing secret, and outputs concrete remediation steps.

## 4. Cleanup

Destroy the infrastructure to stop AWS billing:

    cd ../terraform
    terraform destroy
