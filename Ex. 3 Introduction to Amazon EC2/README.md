# Lab 3 – Introduction to Amazon Elastic Compute Cloud (EC2)

## Author

* **Name**: Avanthykkha A G
* **Register Number**: 212224110010
* **Date of Submission**: 02-11-2026

---

## Objective

The objective of this experiment is to understand the fundamentals of Amazon Elastic Compute Cloud (EC2). This lab focuses on launching and managing a virtual server, understanding instance types and AMIs, connecting to an EC2 instance, monitoring its status, and performing basic instance operations such as start, stop, and terminate.

---

## Prerequisites

* Basic understanding of cloud computing concepts
* AWS account or AWS Academy Lab access
* Web browser with internet connectivity
* Basic knowledge of Linux commands (optional)

---

## Tools Used

* AWS Management Console
* Amazon EC2
* Key Pair
* Security Group
* SSH Client (PuTTY / Terminal)

---

## Tasks Performed

### Task 1: Explore Amazon EC2 Dashboard

Explore the EC2 service dashboard in the AWS Management Console. Observe the different sections such as Instances, AMIs, Instance Types, Key Pairs, Security Groups, and Elastic IPs.

---

### Task 2: Launch an EC2 Instance

Launch a new EC2 instance using Amazon Linux 2 AMI. Select an appropriate instance type (t2.micro) under the free tier. Configure basic settings such as instance name, key pair, and security group.

---

### Task 3: Configure Security Group

Configure a security group to allow inbound access:

* SSH (Port 22) from your IP address
* HTTP (Port 80) from anywhere (0.0.0.0/0)

This security group acts as a firewall for the instance.

---

### Task 4: Connect to EC2 Instance

Connect to the running EC2 instance using SSH. Use the downloaded key pair and connect via terminal or PuTTY.

For Amazon Linux:

```
ssh -i "keyname.pem" ec2-user@<Public-IP>
```

---

### Task 5: Perform Basic Instance Operations

Perform the following operations from the EC2 console:

* Stop the instance
* Start the instance
* Reboot the instance

Observe the state changes of the instance.

---

### Task 6: Monitor EC2 Instance

Monitor the EC2 instance using the Monitoring tab. Observe metrics such as CPU utilization, network in/out, and instance status checks.

---

### Task 7: Terminate EC2 Instance

Terminate the EC2 instance after completing the experiment to avoid unnecessary AWS charges.

---

## Workflow (Student Explanation)

(Write the steps you followed in your own words)
1. I logged in to the AWS Management Console and opened the Amazon EC2 Dashboard to explore its features.

2. I launched a new EC2 instance by selecting the Amazon Linux 2 AMI and the t2.micro instance type.

3. I created a key pair and configured a security group to allow SSH access on port 22 and HTTP access on port 80.

4. After launching the instance, I connected to it using SSH and the downloaded key pair.

5. I performed basic instance operations such as stopping, starting, and rebooting the EC2 instance and observed the changes in its status.

6. Finally, I monitored the instance performance using the Monitoring tab and terminated the instance after completing the experiment.
---

## Output Screenshots (Attach 3)

### Screenshot 1: EC2 Dashboard / Instance List

<img width="1257" height="605" alt="image" src="https://github.com/user-attachments/assets/8e6fd299-7437-4439-9e1f-439021ba345f" />

---

### Screenshot 2: SSH Connection to Instance

<img width="1266" height="590" alt="image" src="https://github.com/user-attachments/assets/0eea22aa-93f2-4ed0-92f2-c4e4c9ad1851" />

---

### Screenshot 3: Instance Monitoring / Status

<img width="1262" height="568" alt="image" src="https://github.com/user-attachments/assets/7575412d-44c8-4156-849e-45e76593f277" />


---

## Result 

This experiment provided hands-on experience with Amazon EC2 by demonstrating how to launch, connect, manage, and monitor a virtual server in AWS. It helped in understanding the concept of Infrastructure as a Service (IaaS) and how compute resources can be provisioned and controlled on demand in the cloud.
