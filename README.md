# Microservices CI/CD on AWS EKS

An end-to-end DevOps project: four containerized microservices, built, tested, scanned and deployed to Kubernetes on AWS by a Jenkins pipeline, with monitoring and centralized logging.

> **Status:** The AWS environment was fully torn down after the project to avoid charges. Everything here can be recreated from this repository and the steps below.

## Architecture

```
Developer ──push──▶ GitHub ──poll──▶ Jenkins (Docker on laptop)
                                        │
                  Test ▶ Docker build ▶ Trivy scan ▶ Push to ECR ▶ Deploy
                                                         │              │
                                                    Amazon ECR     Amazon EKS (eu-north-1)
                                                                        │
                       Internet ──▶ AWS Load Balancer ──▶ NGINX Ingress ──▶ 4 services (2 pods each)
                                                                        │
                                                                  Amazon RDS (MySQL, private)

Observability: Prometheus + Grafana (in cluster), CloudWatch Container Insights (logs + metrics)
```

## Tech stack

| Area | Tools |
|---|---|
| Services | Python 3.12, Flask, Gunicorn, pytest |
| Containers | Docker (multi-service, `linux/amd64` builds) |
| CI/CD | Jenkins (Declarative Pipeline, Multibranch), Trivy |
| Registry | Amazon ECR |
| Orchestration | Amazon EKS (managed node group), Kubernetes Deployments/Services/Ingress |
| Ingress | NGINX Ingress Controller (Helm) |
| Database | Amazon RDS for MySQL in private subnets |
| Secrets | AWS Secrets Manager, Kubernetes Secrets |
| Monitoring | Prometheus, Grafana (kube-prometheus-stack), CloudWatch Container Insights |
| Tooling | AWS CLI, eksctl, kubectl, Helm, Git/GitHub |

## Repository layout

```
.
├── user-service/            # Flask app, tests, Dockerfile, requirements
├── order-service/
├── payment-service/
├── notification-service/
├── infra/k8s/               # Deployment + Service manifests, Ingress
├── Jenkinsfile              # CI/CD pipeline
└── README.md
```

Each service exposes `/health` (used for readiness and liveness probes) and one business route (`/users`, `/orders`, `/payments`, `/notifications`). The services are intentionally simple placeholders so the focus is on the delivery pipeline and infrastructure.

## What I built

1. **Microservices and containers.** Four Flask services, each with unit tests and its own Dockerfile.
2. **Kubernetes cluster.** An EKS cluster created with `eksctl` (2 managed worker nodes, OIDC provider enabled), running in `eu-north-1`.
3. **Database.** RDS MySQL in private subnets, reachable only from the cluster through a security group rule. Credentials are stored in AWS Secrets Manager and injected into pods as a Kubernetes Secret.
4. **Container registry.** One ECR repository per service. Images are tagged with the Git commit SHA and `latest`.
5. **CI/CD with Jenkins.** Jenkins runs in Docker on a laptop with a custom image (Docker CLI, AWS CLI, kubectl, Python). The pipeline stages are:
   - Checkout
   - Build and unit test (pytest, every service)
   - Docker build (`linux/amd64`, so images run on x86 EKS nodes)
   - Security scan with Trivy (fails on CRITICAL vulnerabilities)
   - Push to ECR (`main` branch only)
   - Deploy to EKS with `kubectl set image` and `rollout status` (`main` branch only)
6. **Safe releases.** Deployments use rolling updates (`maxUnavailable: 0`) with readiness and liveness probes. If a deploy fails its rollout check, the pipeline runs `kubectl rollout undo` automatically. Failures on feature branches never touch the running deployment.
7. **Traffic routing.** NGINX Ingress (installed with Helm) behind an AWS load balancer routes `/users`, `/orders`, `/payments` and `/notifications` to the matching services.
8. **Observability.**
   - Prometheus and Grafana for cluster, node and pod metrics.
   - CloudWatch Container Insights for centralized logs and infrastructure metrics.
9. **Notifications.** The Jenkinsfile can send Slack and email alerts and skips them gracefully if they are not configured.

## Challenges and how I solved them

| Problem | Cause | Fix |
|---|---|---|
| `eksctl` and AWS calls returned 403 with an explicit deny | An AWS Organizations Service Control Policy restricted regions | Tested each region, found `eu-north-1` was allowed, and ran everything there |
| Node group stuck in `CREATING` for 30+ minutes | The account was on the Free Tier plan, which blocks `t3.medium`. The Auto Scaling activity log showed it | Listed Free Tier eligible types with `describe-instance-types` and used `m7i-flex.large` |
| `kubectl` returned "must be logged in" | The shell used a different IAM user (`AWS_PROFILE`) than the one with a cluster access entry | Checked `aws sts get-caller-identity`, then added an EKS access entry with the admin policy |
| Pods in `ImagePullBackOff` with an image named `...-serviceatest` | In zsh, `$svc:latest` is parsed as the `:l` lowercase modifier, which swallowed the tag | Wrote `${svc}` with braces and regenerated the manifests |
| `eksctl create nodegroup` failed on the console-created cluster | `eksctl` only auto-discovers networking for clusters it created | Passed the VPC, subnets and security group in a config file |
| Image pull failures on x86 nodes (risk) | Apple Silicon builds `arm64` images by default | Built with `--platform linux/amd64` in the pipeline |
| Jenkins "Restart" left the container stopped | Nothing restarts the process inside a container | `docker start jenkins`, then `docker update --restart unless-stopped` |
| Guide rollback would undo healthy deploys on any failed build | `post { failure }` ran `rollout undo` for every failure | Moved the rollback into the Deploy stage only |

## Security practices

- No secrets in the repository (`.gitignore` covers `.env`, keys and secret files).
- Database is private (no public access); only the cluster security group can reach port 3306.
- AWS keys and the GitHub token live in Jenkins credentials, not in code.
- Trivy image scanning gates the pipeline on CRITICAL findings.
- Credentials that were exposed during development were rotated or deleted.

## Running it yourself

Prerequisites: AWS account with permissions for EKS, EC2, RDS, ECR and IAM; AWS CLI, eksctl, kubectl, Helm and Docker.

```bash
# 1. Cluster
eksctl create cluster --name microservices-cluster --region eu-north-1 \
  --nodegroup-name standard-workers --node-type t3.medium \
  --nodes 2 --nodes-min 2 --nodes-max 3 --managed --with-oidc
# (use a node type your account allows)

# 2. ECR repositories, one per service
for s in user-service order-service payment-service notification-service; do
  aws ecr create-repository --repository-name $s --region eu-north-1
done

# 3. Database, then a Kubernetes secret named db-credentials
#    (keys: username, password, host)

# 4. Ingress controller
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace

# 5. Deploy
kubectl apply -f infra/k8s/
```

Replace the account ID and region in `Jenkinsfile` and `infra/k8s/*.yaml` with your own, then create a Jenkins pipeline job pointing at this repository.

**Clean up when finished:** delete the Helm releases, run `eksctl delete cluster`, then remove the RDS instance, ECR repositories and secrets.

## What I learned

**CI/CD and release engineering**
- Designing a pipeline from commit to production, with deploys gated on unit tests and a Trivy security scan.
- Writing a declarative Jenkinsfile: environment variables, credential binding, `when { branch 'main' }` conditions, `try/catch` around the deploy, and `post` actions.
- Running Jenkins in Docker with a custom image and the Docker socket, and why that setup is fine for learning but not for production.
- Using SCM polling when a webhook is not possible (Jenkins on a laptop is not reachable from GitHub), and the difference between a single pipeline job and a Multibranch job.
- Rolling updates with `maxUnavailable: 0`, readiness and liveness probes, and automatic rollback with `kubectl rollout undo`, scoped so that only a failed deploy triggers it.
- Tagging images with the commit SHA for traceability, plus `latest` for convenience.

**Kubernetes and AWS**
- Running workloads on EKS: Deployments, Services, Ingress, Secrets, probes, and debugging with `describe`, `logs`, `events` and `endpoints`.
- Installing and operating software with Helm (NGINX Ingress, kube-prometheus-stack).
- Private networking: RDS in private subnets, subnet groups, and security-group-to-security-group rules.
- IAM and access: EKS access entries, OIDC, node roles, and why `kubectl` needs the same identity that has cluster access.
- Working within real-world AWS constraints: Service Control Policy region restrictions, Free Tier instance limits and quotas.
- Building images for the right CPU architecture (`arm64` on Apple Silicon versus `amd64` on EKS nodes).

**Monitoring and logging**
- **Prometheus and Grafana:** deploying the kube-prometheus-stack, reaching Grafana with `kubectl port-forward`, retrieving the generated admin password from a Kubernetes Secret, and reading CPU and memory dashboards per namespace and pod.
- **CloudWatch Container Insights:** installing the `amazon-cloudwatch-observability` EKS add-on, granting the node role the CloudWatch agent policy, and using CloudWatch log groups and Container Insights for centralized pod logs and infrastructure metrics.
- Choosing tools to match the available capacity: I used CloudWatch for logs instead of a self-hosted Elasticsearch/Kibana stack because two small nodes could not run both alongside Prometheus.

**Notifications**
- **Slack:** creating a Slack app with a bot token and the `chat:write` scope, inviting the bot to a channel, storing the token as a Jenkins secret-text credential, and sending build results with `slackSend`.
- **Email:** configuring Jenkins Extended E-mail Notification with Gmail SMTP, using 2-step verification and an app password instead of the real password, and sending failure alerts with `emailext`.
- Making notifications non-blocking, so a Slack or mail outage never fails a build.

**Security**
- Keeping secrets out of Git and chat (Jenkins credentials, Secrets Manager, Kubernetes Secrets), and rotating anything that was exposed.
- Scanning images for vulnerabilities and failing the build on CRITICAL findings.
- Least privilege thinking: private database, narrow security-group rules, and not mounting all local AWS profiles into CI.

**Troubleshooting and cost control**
- Reading evidence to find root causes instead of guessing: pod events, Auto Scaling activity logs, CloudFormation stack events, and the IAM `sts get-caller-identity` check.
- Spotting shell-specific gotchas, such as zsh treating `$var:latest` as a modifier.
- Tearing down every billable resource (cluster, load balancer, NAT gateway, database, ECR, logs) in the right order, and verifying nothing was left running.

## Possible next steps

- Replace placeholder logic with real business code and database access.
- Add GitHub webhooks (or a public Jenkins URL) instead of SCM polling.
- Add a service mesh (Istio), HTTPS with a domain and Route 53, and autoscaling (HPA).
- Define the infrastructure as code with Terraform.
- Add GitOps deployment with Argo CD.
