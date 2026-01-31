# AWS-ECommerce-Application



AWS three-tier architecture for a scalable e-commerce application





##### **Project Overview**



This project showcases the design of a scalable and secure \*\*AWS-based E-Commerce Application\*\*

using a \*\*Three-Tier Architecture\*\*. The goal is to demonstrate cloud architecture design,

AWS service integration, and best practices used in real-world applications.



##### **Architecture Diagram**

###### !\[AWS E-Commerce Architecture](architecture.png)





##### **AWS Services Used:**

**-**Amazon ECS

-Application Load Balancer

-Amazon EC2 Auto Scaling / AWS Fargate

-Amazon RDS (Multi-AZ)

-Amazon CloudFront

-AWS Lambda

-Amazon SES

-IAM

-Amazon CloudWatch

-Amazon VPC





##### **Step 1: Application Architecture Setup**



The application follows a Three-Tier Architecture:

1)Presentation Layer: CloudFront + Application Load Balancer

2)Application Layer: Amazon ECS (Dockerized backend)

3)Database Layer: Amazon RDS (Multi-AZ)

All resources are deployed inside a custom VPC with public and private subnets.



##### **Step 2: Containerized Backend Using ECS**

##### 

-The backend application is containerized using Docker

-Docker images are stored in Amazon ECR

-ECS Services are created to manage container execution

-ECS ensures containers are restarted automatically if a task fails



##### **Step 3: Load Balancing with ALB**



-An Application Load Balancer receives incoming user traffic

-ALB routes requests to ECS tasks via target groups

-Health checks ensure traffic is sent only to healthy containers



##### **Step 4: Auto Scaling in Action (Core Demo)**



ECS Service Auto Scaling is configured using CloudWatch metrics

-When traffic increases:

ECS automatically increases the number of running tasks

-When traffic decreases:

ECS scales down tasks to optimize cost

This demonstrates dynamic scaling without manual intervention

This step proves the system can handle real-world traffic spikes efficiently.



##### **Step 5: Database Layer – Amazon RDS**



\-The application connects securely to Amazon RDS (Multi-AZ)

\-Database is deployed in private subnets

\-Multi-AZ ensures automatic failover and high availability



##### **Step 6: Monitoring and Observability**



\-Amazon CloudWatch is used to:

Monitor ECS task performance

Track CPU and memory utilization

Trigger auto scaling policies

Logs and metrics help in identifying performance bottlenecks

