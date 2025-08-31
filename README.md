![AWS EKS](https://img.shields.io/badge/AWS-EKS-orange?logo=amazon-aws&logoColor=white)
![Amazon ECR](https://img.shields.io/badge/Amazon-ECR-blue?logo=amazon-aws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployed-326ce5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)
![kubectl](https://img.shields.io/badge/CLI-kubectl-326ce5?logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Version%20Control-Git-F05032?logo=git&logoColor=white)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy Backend with Kubernetes

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks4)

**Author:** Bradley Davel  
**Email:** bradley.davel@outlook.com

---

## Deploy Backend with Kubernetes

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/aws-compute-eks4_6cfb382f2)

---

## Introducing Today's Project!

In this project, I'm going to...

-Set up the backend of an app for deployment.
-Install kubectl to interact with my cluster.
-Deploy the backend on a Kubernetes cluster.
-Track my Kubernetes deployment using Amazon EKS.

because this workflow mirrors real-world DevOps practices: preparing application code, installing the right tools, deploying workloads with Kubernetes, and monitoring them in EKS to ensure reliability and scalability.

### Tools and concepts

I used Kubernetes to orchestrate my backend application, Amazon ECR to store my Docker image, and kubectl to apply my Deployment and Service manifests.

Key concepts include using Kubernetes manifests to define the desired state of applications, Deployments to manage Pods and replicas for scalability and resilience, and Services to expose the backend reliably to users. I also learned how EKS integrates with ECR and IAM, making it possible to securely deploy containerized applications in the cloud.

### Project reflection

This project took me approximately 1 hour to complete.

The most challenging part was debugging my Deployment and Service manifests, especially making sure labels and selectors matched correctly so traffic could reach the right Pods.

My favourite part was seeing my backend running in EKS and validating it through the console, because it showed the full workflow coming together — from building the Docker image to deploying and exposing it on Kubernetes.

---

## Project Set Up

### Kubernetes cluster

### Backend code

## Backend Deployment!

To deploy my backend application, I used kubectl to apply my Kubernetes manifests. Specifically, I ran:

kubectl apply -f flask-deployment.yaml
kubectl apply -f flask-service.yaml

This created a Deployment that manages my backend Pods and a Service that exposes them. With these manifests applied, Kubernetes automatically launched the containers from my ECR image and made the backend reachable through the Service.

### kubectl

kubectl is the official Kubernetes command-line tool that lets me interact with my cluster — I can deploy apps, inspect resources, and manage workloads with it.

I need this tool to apply my Deployment and Service manifests, check pod status, and expose my backend so it’s accessible.

I can’t use eksctl for the job because eksctl is mainly for creating and managing the EKS cluster itself, not for deploying apps inside it. Since I haven’t installed kubectl yet, I need to set it up before I can deploy and manage my backend on Kubernetes.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/aws-compute-eks4_6cfb382f2)

---

## Verifying Deployment

My extension for this project is to use the EKS console to visually confirm that my Deployment and Service are running correctly and to monitor the health of my backend.

I had to set up IAM access policies because by default my EC2 instance or IAM user doesn’t automatically have permission to interact with the cluster.

I set up access by creating an EKS access entry with my EC2 instance role ARN and associating it with the AmazonEKSClusterAdminPolicy. This gave me the right level of permissions so I could manage and view the cluster both from the console and through kubectl.

In Kubernetes, pods bundle containers together so they can work as a unit. Pods are the smallest things you can deploy - you can't deploy containers on their own; they must be inside a Pod. In more technical terms, we'd call pods the smallest deployable units in Kubernetes.

Containers in a pod share the same network space and storage so they can communicate and share data more efficiently.

The EKS console shows you the events for each pod, where I could see the Pods being created, pulled from my ECR image, and started successfully. It also displayed status updates like scheduling onto nodes and readiness checks.

This validated that my Deployment manifest was applied correctly, the containers were running without errors, and Kubernetes was maintaining the desired state of three replicas for my backend.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/aws-compute-eks4_3b391f873)

---

---
