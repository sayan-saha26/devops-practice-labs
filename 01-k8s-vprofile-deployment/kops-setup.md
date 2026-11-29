# AWS Kubernetes Cluster Setup with kOps

Provisioning a multi-node Kubernetes cluster on AWS (1 control-plane node + 2 worker nodes) using `kops`, S3 state storage, and Route 53 DNS.

## 1. Control Machine & CLI Setup
1. Launch an Ubuntu EC2 instance (`us-east-1`) with SSH access restricted to your IP.
2. Create an IAM user (`kops-admin`) with programmatic CLI credentials and configure the AWS CLI:
```bash
sudo apt update && sudo snap install aws-cli --classic
aws configure
```
### 1. Generate an SSH key pair for cluster node access:
```bash
ssh-keygen -t ed25519
```
### 2. Install kops and kubectl binaries into /usr/local/bin/ and verify:
```bash
kops version
kubectl version --client
```
## 2. S3 State Store & Route 53 DNS
- Create a general-purpose S3 bucket to store cluster state (e.g., s3://<kops-state-bucket>).   
- Create a public hosted zone in AWS Route 53 for your subdomain (e.g., kubevpro.example.com).
- Copy the 4 Route 53 Name Server (NS) records and add them as NS records for the kubevpro subdomain in your domain registrar (e.g., GoDaddy).

## 3. Create & Validate the Cluster
### 1. Generate the cluster configuration in S3:
```bash
kops create cluster \
  --name=kubevpro.example.com \
  --state=s3://<kops-state-bucket> \
  --zones=us-east-1a,us-east-1b \
  --node-count=2 \
  --node-size=t3.small \
  --control-plane-size=t3.medium \
  --dns-zone=kubevpro.example.com \
  --node-volume-size=12 \
  --control-plane-volume-size=12 \
  --ssh-public-key ~/.ssh/id_ed25519.pub
  ```
### 2. Apply the configuration to provision the VPC, Auto Scaling Groups, and EC2 nodes:
```bash
kops update cluster --name=kubevpro.example.com --state=s3://<kops-state-bucket> --yes --admin
```
### 3. Validate cluster readiness and verify nodes:
```bash
kops validate cluster --name=kubevpro.example.com --state=s3://<kops-state-bucket>
kubectl get nodes
```
## 4. Cluster Teardown
```bash
kops delete cluster --name=kubevpro.example.com --state=s3://<kops-state-bucket> --yes
```