cd ~/aws-eks-s3-student-registration-app

cat << 'README_EOF' > README.md
# 3-Tier Student Registration App on AWS (Hybrid EKS + S3 + Prometheus & Grafana)

A production-style 3-tier cloud-native Student Registration web application (**React + Vite**, **Java Spring Boot**, **MariaDB 10.11**) deployed on **AWS (`ap-south-1` / Mumbai)** using a cost-optimized **Hybrid Cloud Architecture** with full **Prometheus & Grafana** observability.

- **Frontend Tier:** React + Vite SPA hosted on **Amazon S3 Static Website Hosting**
- **Backend Tier:** Containerized Java Spring Boot REST API (`:8080`) stored in **Amazon ECR** and orchestrated on **Amazon EKS (v1.37)** behind an **AWS Elastic Load Balancer (ELB)**
- **Database Tier:** **MariaDB 10.11** (`:3306`) on EKS backed by a persistent **5 GiB Amazon EBS (`gp3`)** volume provisioned dynamically via the **Amazon EBS CSI Driver**
- **Monitoring Tier:** **Prometheus** (with a **10 GiB Amazon EBS `gp3`** PVC) and **Grafana** deployed via the `kube-prometheus-stack` Helm chart

![Architecture Diagram](docs/architecture.png)

---

## Tech Stack

- **Cloud Platform:** AWS (`ap-south-1` Mumbai) — Amazon EKS (v1.37), EC2 (`m7i-flex.large`), Amazon S3, Amazon ECR, Amazon EBS (`gp3`), Elastic Load Balancer (ELB), IAM OIDC (IRSA)
- **Containers & Orchestration:** Docker (`linux/amd64`), Kubernetes (`kubectl`), Helm v3, AWS EBS CSI Driver (`ebs.csi.aws.com`)
- **Application Tier:**
  - **Frontend:** React + Vite + Axios (served via S3 Static Website Endpoint)
  - **Backend:** Java Spring Boot (`:8080` REST API with CORS enabled)
  - **Database:** MariaDB 10.11 (`:3306` backed by a 5 GiB `gp3` PersistentVolumeClaim)
- **Observability Stack:** Prometheus, Grafana, Alertmanager, Node Exporter, Kube State Metrics (`kube-prometheus-stack`)

---

## Repository Structure

```text
aws-eks-s3-student-registration-app/
├── backend/                           # Spring Boot REST API source code & Dockerfile
├── frontend/                          # React + Vite frontend source code (src/api/userService.js)
├── k8s/
│   ├── mariadb.yaml                   # MariaDB 10.11 Deployment, ClusterIP Service & 5Gi gp3 PVC
│   ├── backend.yaml                   # Spring Boot Deployment & LoadBalancer Service (:8080)
│   └── frontend.yaml                  # Optional Kubernetes frontend manifest
├── monitoring/
│   ├── prometheus-grafana-values.yaml # Helm values for kube-prometheus-stack (10Gi gp3 PVC)
│   └── backend-servicemonitor.yaml    # Prometheus ServiceMonitor for Spring Boot Actuator
├── docs/
│   └── architecture.png               # Detailed AWS hybrid architecture diagram
├── screenshots/                       # Execution screenshots (S3 UI, EKS pods, Grafana, Prometheus)
├── cluster.yaml                       # EKS cluster reference specification
├── .gitignore                         # Excludes node_modules, dist, target, and .env files
└── README.md                          # Complete step-by-step deployment & monitoring guide



================================================================================
3-TIER STUDENT REGISTRATION APP ON AWS (HYBRID EKS + S3 + PROMETHEUS & GRAFANA)
COMPLETE STEP-BY-STEP PLAIN TEXT RUNBOOK (ALL COMMANDS & PROCESS COMMENTS)
================================================================================

--------------------------------------------------------------------------------
STEP 0: INSTALL REQUIRED UBUNTU / WSL2 CLI TOOLS & PACKAGES
--------------------------------------------------------------------------------
# Update Ubuntu package lists and install Git, curl, unzip, tar, Docker, Node.js, and npm
sudo apt-get update
sudo apt-get install -y git curl unzip tar ca-certificates docker.io nodejs npm

# Enable and start the Docker daemon so container images can be built locally
sudo systemctl enable --now docker

# Download, unzip, and install AWS CLI v2 for managing IAM, ECR, EKS, and S3
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip

# Download and install kubectl to interact with the Kubernetes API server
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl

# Download and install Helm v3 to deploy Prometheus and Grafana
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify all installed tool versions
git --version && aws --version && kubectl version --client && docker --version && node -v && npm -v && helm version


--------------------------------------------------------------------------------
STEP 1: CONFIGURE AWS CLI CREDENTIALS & MUMBAI REGION (ap-south-1)
--------------------------------------------------------------------------------
# Clear any stale shell environment variables that could override ~/.aws/credentials
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE

# Configure AWS CLI with your IAM user Access Key ID, Secret Access Key, and region ap-south-1
aws configure
# Enter when prompted:
#   AWS Access Key ID: <YOUR_AWS_ACCESS_KEY_ID>
#   AWS Secret Access Key: <YOUR_AWS_SECRET_ACCESS_KEY>
#   Default region name: ap-south-1
#   Default output format: json

# Verify AWS authentication and confirm your Account ID and region
aws sts get-caller-identity
aws configure get region


--------------------------------------------------------------------------------
STEP 2: CLONE REPOSITORY & INSPECT PROJECT STRUCTURE
--------------------------------------------------------------------------------
# Navigate to your home directory and clone the project repository
cd ~
git clone https://github.com/shivraj-kadam/aws-eks-s3-student-registration-app.git
cd aws-eks-s3-student-registration-app

# Inspect the project directories (backend, frontend, k8s, docs, screenshots)
ls -la
ls -la backend/ frontend/ k8s/

# Check where the frontend reads the backend API URL (VITE_API_URL in userService.js)
cat frontend/src/api/userService.js

# Check backend CORS configuration (WebConfig.java allows all origins via allowedOriginPatterns("*"))
cat backend/src/main/java/com/student/registration/student_registration_backend/config/WebConfig.java


--------------------------------------------------------------------------------
STEP 3: CREATE AMAZON EKS CLUSTER (AWS CONSOLE) & GP3 STORAGECLASS
--------------------------------------------------------------------------------
# --- PART A: AWS MANAGEMENT CONSOLE STEPS (REGION: ap-south-1 / MUMBAI) ---
# 1. Create EKS Control Plane:
#    - Open AWS Console -> Amazon EKS -> Clusters -> Create cluster.
#    - Select "Custom configuration" and toggle "Use EKS Auto Mode" to OFF.
#      (CRITICAL: Leaving Auto Mode ON prevents standard Managed Node Groups, Classic ELB
#       LoadBalancers, and EBS CSI node topology labels from working properly.)
#    - Cluster name: studentapp-cluster
#    - Kubernetes version: 1.37
#    - Cluster IAM role: Select or create recommended role with AmazonEKSClusterPolicy.
#    - Networking: Default VPC, select at least 2 public subnets across different AZs,
#      keep Cluster endpoint access set to Public, and click Create (~8-10 mins).
#
# 2. Select EKS Add-ons (or add via Add-ons tab):
#    - Ensure these 4 add-ons are installed:
#      1) Amazon VPC CNI (vpc-cni)
#      2) CoreDNS (coredns)
#      3) kube-proxy (kube-proxy)
#      4) Amazon EBS CSI Driver (aws-ebs-csi-driver)
#
# 3. Create Managed Worker Node Group:
#    - Open studentapp-cluster -> Compute -> Add node group.
#    - Name: ng-workers-2
#    - Node IAM role: EC2 role with AmazonEKSWorkerNodePolicy, AmazonEKS_CNI_Policy,
#      AmazonEC2ContainerRegistryReadOnly, and AmazonEBSCSIDriverPolicy attached.
#    - Instance type: m7i-flex.large | Disk size: 20 GiB
#    - Scaling configuration: Desired size = 2, Minimum size = 1, Maximum size = 3.
#    - Click Create (~3-5 mins) and wait until 2 nodes (ip-172-31-xx-xx...) show Ready
#      and all 4 add-ons show Active.

# --- PART B: CONNECT KUBECTL & CREATE GP3 STORAGECLASS IN TERMINAL ---
# Update local kubeconfig so kubectl communicates with the new EKS cluster
aws eks update-kubeconfig --region ap-south-1 --name studentapp-cluster

# Create the gp3 StorageClass required by mariadb-pvc (5Gi) and Prometheus (10Gi)
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: gp3
EOF

# Verify worker nodes are Ready, EBS CSI controller/node pods are Running, and gp3 exists
kubectl get nodes
kubectl get pods -n kube-system | grep ebs
kubectl get storageclass


--------------------------------------------------------------------------------
STEP 4: BUILD & PUSH SPRING BOOT BACKEND DOCKER IMAGE TO AMAZON ECR
--------------------------------------------------------------------------------
# Store your AWS Account ID and Region in shell variables
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export AWS_REGION="ap-south-1"

# Create the private ECR repository for the Spring Boot backend (ignore error if it already exists)
aws ecr create-repository --repository-name studentapp-backend --region ${AWS_REGION} || true

# Authenticate local Docker CLI with Amazon ECR
aws ecr get-login-password --region ${AWS_REGION} \
  | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

# Build the Docker image for linux/amd64 (matching m7i-flex.large x86_64 EC2 nodes)
cd ~/aws-eks-s3-student-registration-app/backend
docker build --platform linux/amd64 -t studentapp-backend:latest .

# Tag the image with the ECR repository URI and push the latest tag
docker tag studentapp-backend:latest ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/studentapp-backend:latest
docker push ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/studentapp-backend:latest
cd ~/aws-eks-s3-student-registration-app

# Confirm the latest image tag is present in ECR
aws ecr list-images --repository-name studentapp-backend --region ${AWS_REGION}


--------------------------------------------------------------------------------
STEP 5: UPDATE CREDENTIALS IN K8S MANIFESTS & DEPLOY MARIADB + BACKEND
--------------------------------------------------------------------------------
# Set a matching database password and inject your Account ID and DB password into k8s manifests
DB_PASS="StudentApp@123"
sed -i "s|<DB_PASSWORD>|${DB_PASS}|g" k8s/mariadb.yaml k8s/backend.yaml
sed -i "s|<AWS_ACCOUNT_ID>|${AWS_ACCOUNT_ID}|g" k8s/backend.yaml

# Verify image URI and database passwords match in both manifests
grep -E "image:|PASSWORD" k8s/mariadb.yaml k8s/backend.yaml

# Deploy MariaDB 10.11 first so its 5Gi gp3 PersistentVolumeClaim binds and database initializes
kubectl apply -f k8s/mariadb.yaml
kubectl rollout status deployment/mariadb --timeout=180s

# Deploy Spring Boot backend Deployment and LoadBalancer Service on port 8080
# (Skip k8s/frontend.yaml because the frontend is hosted on Amazon S3 in this hybrid setup)
kubectl apply -f k8s/backend.yaml
kubectl rollout status deployment/studentapp-backend --timeout=180s

# Wait ~60 seconds for AWS to provision the Elastic Load Balancer and register healthy pod targets
sleep 60

# Inspect PVC, Pods, and Services
kubectl get pvc,pods,svc

# Capture the dynamically generated Backend ELB DNS hostname and test the /api/users endpoint
ELB_DNS=$(kubectl get svc studentapp-backend -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "New Backend API URL: http://${ELB_DNS}:8080/api"
curl -i "http://${ELB_DNS}:8080/api/users"


--------------------------------------------------------------------------------
STEP 6: CONFIGURE FRONTEND WITH NEW ELB DNS & BUILD PRODUCTION BUNDLE
--------------------------------------------------------------------------------
# Move to the frontend directory
cd ~/aws-eks-s3-student-registration-app/frontend

# Write the new ELB API endpoint into .env.production
# (Must end with /api because userService.js appends /users and /register directly)
cat <<EOF > .env.production
VITE_API_URL=http://${ELB_DNS}:8080/api
EOF

# Install npm dependencies and compile the static production bundle into dist/
npm install
npm run build

# Verify that the ELB DNS was baked into the compiled JavaScript assets
grep -rn "${ELB_DNS}" dist/


--------------------------------------------------------------------------------
STEP 7: CREATE NEW S3 BUCKET, ENABLE STATIC HOSTING & UPLOAD FRONTEND
--------------------------------------------------------------------------------
# Define a globally unique S3 bucket name using your AWS Account ID
BUCKET_NAME="studentapp-frontend-${AWS_ACCOUNT_ID}"

# Create the S3 bucket in Mumbai (ap-south-1)
aws s3api create-bucket \
  --bucket "${BUCKET_NAME}" \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

# Remove S3 Block Public Access so static website files can be read publicly
aws s3api delete-public-access-block --bucket "${BUCKET_NAME}"

# Create a bucket policy granting public read-only (s3:GetObject) access to all objects
cat <<EOF > /tmp/bucket-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${BUCKET_NAME}/*"
    }
  ]
}
EOF

# Apply the public read policy to the S3 bucket
aws s3api put-bucket-policy --bucket "${BUCKET_NAME}" --policy file:///tmp/bucket-policy.json

# Enable S3 Static Website Hosting with index.html as both index and SPA error document
aws s3 website "s3://${BUCKET_NAME}/" --index-document index.html --error-document index.html

# Sync the compiled frontend dist/ folder to the S3 bucket
aws s3 sync dist/ "s3://${BUCKET_NAME}" --delete

# Verify uploaded files and display the live HTTP website URL
aws s3 ls "s3://${BUCKET_NAME}/"
echo "Live S3 Website URL (open via HTTP, not HTTPS): http://${BUCKET_NAME}.s3-website.ap-south-1.amazonaws.com"


--------------------------------------------------------------------------------
STEP 8: INSTALL & RUN PROMETHEUS AND GRAFANA SIMULTANEOUSLY
--------------------------------------------------------------------------------
cd ~/aws-eks-s3-student-registration-app

# Create monitoring directory and save reusable Helm values (10Gi gp3 PVC + ServiceMonitor discovery)
mkdir -p monitoring
cat << 'EOF' > monitoring/prometheus-grafana-values.yaml
grafana:
  adminPassword: "ChangeMe@123"
  service:
    type: ClusterIP

prometheus:
  prometheusSpec:
    serviceMonitorSelectorNilUsesHelmValues: false
    retention: 7d
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 10Gi
EOF

# Add the Prometheus Community Helm chart repository and update local chart cache
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack (Prometheus, Grafana, Alertmanager, Node Exporter, Kube State Metrics)
# Note: Do not interrupt with Ctrl+C while CRDs and charts install (~1-2 minutes)
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword="Admin@123" \
  -f monitoring/prometheus-grafana-values.yaml

# Verify all monitoring pods are Running and the 10Gi gp3 PVC is Bound
kubectl get pods,pvc -n monitoring

# Forward both Grafana (:3000) and Prometheus (:9090) in the background to use simultaneously
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &

# Access in browser:
#   - Grafana:    http://localhost:3000  (User: admin | Pass: Admin@123)
#                 -> Dashboards -> Kubernetes / Compute Resources / Namespace (Pods) -> namespace: default
#   - Prometheus: http://localhost:9090  (Status -> Targets, or query container_memory_working_set_bytes)
# To stop background port-forwards later: pkill -f "port-forward"


--------------------------------------------------------------------------------
STEP 9: SAVE ARCHITECTURE IMAGE, SANITIZE SECRETS & PUSH TO GITHUB
--------------------------------------------------------------------------------
cd ~/aws-eks-s3-student-registration-app

# Copy your architecture diagram into docs/architecture.png (adjust Windows username if using WSL2)
# cp /mnt/c/Users/<YOUR-WINDOWS-USERNAME>/Downloads/architecture.png docs/architecture.png

# Create .gitignore so heavy dependencies, build outputs, and .env files are not pushed to GitHub
cat << 'EOF' > .gitignore
node_modules/
frontend/node_modules/
frontend/dist/
frontend/.env*
backend/target/
*.log
.DS_Store
.vscode/
EOF

# Sanitize hardcoded passwords and AWS Account IDs in k8s manifests before pushing to a public repo
sed -i 's/StudentApp@123/<DB_PASSWORD>/g' k8s/mariadb.yaml k8s/backend.yaml
sed -i "s/${AWS_ACCOUNT_ID}/<AWS_ACCOUNT_ID>/g" k8s/backend.yaml

# Configure Git author identity and set remote to your GitHub repository
git config user.name "Shivraj Kadam"
git config user.email "shivrajkadam@users.noreply.github.com"
git remote set-url origin git@github.com:shivraj-kadam/aws-eks-s3-student-registration-app.git 2>/dev/null || \
  git remote add origin git@github.com:shivraj-kadam/aws-eks-s3-student-registration-app.git

# Stage, commit, and push all files to the main branch on GitHub
git status
git add .
git commit -m "Add complete 3-tier AWS EKS + S3 + Prometheus/Grafana deployment and documentation"
git branch -M main
git push -u origin main


--------------------------------------------------------------------------------
STEP 10: CLEANUP / FINOPS TEARDOWN (RUN WHEN FINISHED TO STOP AWS BILLING)
--------------------------------------------------------------------------------
# Stop local port-forwarding processes
pkill -f "port-forward" || true

# Uninstall Prometheus/Grafana Helm release and delete the monitoring namespace (frees 10Gi EBS PVC)
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring

# Delete Kubernetes backend LoadBalancer, deployments, and MariaDB 5Gi EBS PVC
kubectl delete -f k8s/backend.yaml -f k8s/mariadb.yaml

# Empty and delete the S3 static website bucket
aws s3 rb "s3://studentapp-frontend-${AWS_ACCOUNT_ID}" --force

# Delete the ECR repository and all stored container images
aws ecr delete-repository --repository-name studentapp-backend --region ap-south-1 --force

# Finally, delete the Managed Node Group (ng-workers-2) and EKS Cluster (studentapp-cluster)
# in AWS Console -> Amazon EKS -> Clusters to stop all EC2 and EKS control plane charges.
================================================================================
