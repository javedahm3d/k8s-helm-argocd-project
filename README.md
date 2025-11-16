🚀 Kubernetes Microservices Deployment with Helm, Minikube & ArgoCD

This project contains three microservices, each packaged and deployed using Helm charts:

codemonkey → React/Node.js portfolio application

notes → Django Notes application

gateway → NGINX reverse proxy + Ingress routing

Below is the complete end-to-end workflow covering:
✔ Building Docker images
✔ Publishing to Docker Hub
✔ Deploying on Minikube with Helm
✔ Configuring Ingress
✔ Integrating ArgoCD for GitOps

📦 1. Build & Publish Docker Images
Build codemonkey image
cd codemonkey-portfolio
docker build . -t <your-dockerhub-username>/codemonkey:latest

Build notes image
cd django-notes-app
docker build . -t <your-dockerhub-username>/notes:latest

Push both images to Docker Hub
docker push <your-dockerhub-username>/codemonkey:latest
docker push <your-dockerhub-username>/notes:latest


Now your images are ready to be pulled by Kubernetes.

🧰 2. Update Helm Chart Values

Inside the helm/ directory, update these files:

codemonkey/values.yaml
image:
  repository: <your-dockerhub-username>/codemonkey
  tag: "latest"

notes/values.yaml
image:
  repository: <your-dockerhub-username>/notes
  tag: "latest"


This tells Helm to deploy your Docker Hub images.

☸️ 3. Create Minikube Cluster

Create a 2-node minikube cluster using Docker driver:

minikube start --driver=docker --nodes=2


Verify nodes:

kubectl get nodes -o wide

🌐 4. Enable Ingress in Minikube
minikube addons enable ingress
minikube addons enable ingress-dns

🏷️ 5. Create Namespace

Inside the helm/ directory:

kubectl apply -f namespace.yml


This creates your working namespace:

my-project

🛠️ 6. Install Helm Charts

From inside the helm/ directory:

helm install codemonkey .\codemonkey\ -n my-project
helm install notes .\notes\ -n my-project
helm install gateway .\gateway\ -n my-project


Helm will create Deployments, Services & Ingress rules.

🏠 7. Update Hosts File for Local Access

Open:

C:\Windows\System32\drivers\etc\hosts


Add:

<MINIKUBE_IP>   localhost


Find the Minikube IP using:

minikube ip

🌍 8. Access the Application

Now visit:

👉 http://localhost/

This should open the codemonkey frontend as routed via NGINX Ingress.

<img width="1903" height="959" alt="image" src="https://github.com/user-attachments/assets/8dbc18c2-a354-40c9-b054-03e2b84e13f6" />


🎯 9. Install ArgoCD for GitOps Deployment
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

🔌 10. Port Forward ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443


Now open:

👉 http://localhost:8080

Login Credentials

Username: admin

Password:

$pw = kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}"
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($pw))

🔗 11. Configure ArgoCD Application

In ArgoCD UI:

Click + NEW APP

Enter your app name (codemonkey, notes, gateway)

Provide your Git repository URL

Set the path to each Helm chart:

helm/codemonkey/

helm/notes/

helm/gateway/

Set destination:

Cluster: https://kubernetes.default.svc

Namespace: my-project

Click Create

ArgoCD will automatically deploy your apps and keep them in sync with Git.

<img width="1911" height="976" alt="image" src="https://github.com/user-attachments/assets/c56020d9-49cc-4e12-8562-0e565002cc32" />


🎉 Done!

You now have:

✔ A 3-service microservices setup
✔ Dockerized applications
✔ Helm-based Kubernetes deployment
✔ Minikube with Ingress
✔ ArgoCD GitOps pipeline
