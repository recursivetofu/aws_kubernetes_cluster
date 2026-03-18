<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="150" />

# Launch a Kubernetes Cluster

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks1)

**Author:** shinee  

---

## Launch a Kubernetes Cluster

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks1_e5f6g7h8)

---

## Introducing Today's Project!

In this project, I will deploy my very first Kubernetes cluster, using Amazon EKS. This is because EKS is the AWS service for deploying Kubernetes clusters in the cloud. I will also get to learn and utilise other tools like eksctl and CloudFormation all together.

### What is Amazon EKS?
Amazon EKS is AWS' cloud Kubernetes serices, which means it simplifies managing Kubernetes clusters. We used Amazon EKS in today's project to create my very first Kubernetes cluster.

### One thing I didn't expect
One thing not expected was seeing how `eksctl` works with CloudFormation stacks to provision the resources necessary for creating a Kubernetes cluster. `eksctl` simplified resource creation as compared to the use of AWS CLI

### This project took me...
This project took me around 1hr30min to complete. The part that took the longest would be the set up (eg: downloading `eksctl` and granting appropriate IAM roles for permissions to use `eksctl`)

---

## What is Kubernetes?

Kubernetes is a tool for automating the management of running containers / containerised applications; aka container ochestration.
Companies and developers use Kubernetes to deploy and manage large scale containerised applications.

I used eksctl to create a Kubernetes cluster using the command line. The 'eksctl' create cluster command I ran defined the name of the cluster, its node group's name and node size settings. The region is also defined along with the instance type of the EC2.

I initially ran into two errors while using eksctl. The first one was because eksctl was not yet installed on the EC2.

The second one was because our EC2 instance didn't have permissions to our AWS account and services yet.

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks1_ff9bfc221)

---

## eksctl and CloudFormation

CloudFormation helped create my EKS cluster because eksctl uses CloudFormation under the hood to create our cluster when we run an eksctl create command.
It created VPC resources because creating an EKS cluster in my default VPC would cause compatibility and permission issues.

There was also a second CloudFormation stack for the node group.

The difference between a cluster and node group is:
- Cluster: entire Kubernetes set up, including the control plane
- Node group: group of EC2 instances inside a Cluster

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks1_w3e4r5t6)

---

## The EKS console

I had to create an IAM access entry in order to see the nodes in our new node group.

An access entry is a mapping of AWS IAM policies to Kubernetes RBAC system.
I set it up by using the "Access Entries Page" within the EKS management console.

It took around 30-40 minutes to create my cluster. 

Since I'll create this cluster again in the next project of this series, maybe this process could be sped up if I used templates eg: Terraform/ Cloudformation & install dependencies (such as eksctl) ahead of time.

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks1_e5f6g7h8)

---

## EXTRA: Deleting nodes

Did you know you can find your EKS cluster's nodes in Amazon EC2? 
Yes This is because an EC2 is the Node in Kubernetes clusters/ setups using AWS.

Desired size in a Kubernetes Node Group is the number of nodes we would like to maintain.

Mininum and maximum sizes are helpful for maintaining high availability even in low traffic periods and also preparation for traffic in general.

When I deleted my EC2 instances, they get recreated within a few minutes.
This is because our Kubernetes cluster will maintain its desired number of Nodes (3).

![Image](http://learn.nextwork.org/encouraged_purple_mysterious_cardamom/uploads/aws-compute-eks1_q7r8s9t0)

---

---
