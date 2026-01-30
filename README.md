# AWS-ECommerce-Application



AWS three-tier architecture for a scalable e-commerce application





##### **Project Overview**



This project showcases the design of a scalable and secure \*\*AWS-based E-Commerce Application\*\*

using a \*\*Three-Tier Architecture\*\*. The goal is to demonstrate cloud architecture design,

AWS service integration, and best practices used in real-world applications.



##### **Architecture Diagram** 

###### !\[AWS E-Commerce Architecture](architecture.png)





##### **Architecture Breakdown**

**1. Presentation Layer** 

\- Amazon CloudFront 

\- Application Load Balancer (ALB) 

\- Public Subnets 

\- Handles user traffic and distributes requests securely 



**2. Application Layer** 

\- Amazon EC2 instances 

\- Auto Scaling Group 

\- Private Subnets 

\- Hosts backend application logic 



**3. Database Layer** 

\- Amazon RDS (Multi-AZ) 

\- Private Subnets 

\- Ensures high availability and data durability



##### **Application Workflow (Process Overview)**



1\. Users access the application through a web browser.

2\. Amazon CloudFront delivers cached content and forwards requests to the Application Load Balancer.

3\. The Application Load Balancer distributes incoming traffic across EC2 instances in the Auto Scaling Group.

4\. EC2 instances process application logic within private subnets.

5\. Application servers securely communicate with the Amazon RDS database hosted in private subnets.

6\. Amazon RDS Multi-AZ ensures high availability by automatically failing over to a standby instance.

7\. Amazon CloudWatch monitors system performance, health checks, and scaling activities.

--This workflow ensures secure, scalable, and highly available application delivery.



##### **AWS Services Used** 

\- Amazon VPC 

\- EC2 - Application Load Balancer 

\- Auto Scaling 

\- Amazon RDS 

\- IAM 

\- CloudWatch



##### **Security Implementation** 

\- IAM roles with least privilege 

\- Security Groups for controlled access 

\- Private subnets for application and database layers



##### **Outcome This architecture provides:**

\- High availability 

\- Scalability 

\- Fault tolerance 

\- Secure communication between tiers







