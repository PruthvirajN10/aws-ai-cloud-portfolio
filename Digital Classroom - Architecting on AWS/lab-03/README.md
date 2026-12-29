# Architecting on AWS — Lab 3: Create a Database Layer & Application Load Balancer

## 📌 Overview
This lab builds a three-tier web application architecture inside an **Amazon VPC** (`us-west-2`). It places a managed **Amazon Aurora (MySQL-Compatible)** database inside private subnets, deploys an **Application Load Balancer (ALB)** across two Availability Zones to distribute traffic between two EC2 web servers, verifies end-to-end app-to-database connectivity, and configures a **cross-Region read replica** in `us-east-1` for disaster recovery and read scaling.

---

## 🏗️ Architecture Summary
* **VPC & Subnets:** `LabVPC` (`10.0.0.0/20`) spanning 2 Availability Zones (`us-west-2a` and `us-west-2b`) with 2 public subnets and 2 private subnets.
* **Database Layer (Amazon Aurora MySQL):**
  * **Cluster / Writer Instance:** `aurora` / `aurora-instance-1` (`db.t3.medium` in `us-west-2a`)
  * **Initial Database:** `Inventory`
  * **Network & Security:** Placed in `labdbsubnetgroup` with **Public Access disabled** and protected by `LabDBSecurityGroup`.
  * **Protection & Monitoring:** 7-day automated backups, AWS KMS encryption (`aws/rds`), and CloudWatch Database Insights enabled.
* **Load Balancing & Compute:**
  * **Target Group (`ALBTargetGroup`):** HTTP Port 80 health checks targeting `AppServer1` (`us-west-2a`) and `AppServer2` (`us-west-2b`).
  * **Application Load Balancer (`LabAppALB`):** Internet-facing ALB across `Public Subnet 1` and `Public Subnet 2` with an `HTTP:80` listener forwarding 100% of traffic to `ALBTargetGroup`.
* **Cross-Region Replication (Optional Task):**
  * Provisioned cross-Region read replica `LabDBreplica` (`labdbreplica-cluster`) in **US East (N. Virginia)** using `remotedbsubnetgroup` with Public Access disabled.

---

## 🛠️ Lab Implementation & Verification

### 1. Target Architecture
Multi-AZ VPC setup separating the internet-facing ALB and application servers from the private Amazon Aurora database, plus cross-Region replication.
![Lab 3 Architecture](./images/01-architecture-diagram.png)

### 2. Amazon Aurora Database Creation
Deployed an Aurora MySQL-Compatible cluster (`aurora`) with a `db.t3.medium` writer instance inside private subnets with no public IP.
![Aurora DB Created](./images/02-aurora-db-created.png)

### 3. Target Group & Registered EC2 Instances
Created `ALBTargetGroup` on HTTP Port 80 and registered both `AppServer1` (`us-west-2a`) and `AppServer2` (`us-west-2b`).
![Target Group Targets](./images/03-target-group-targets.png)

### 4. Application Load Balancer Provisioning
Created the internet-facing `LabAppALB` mapped to both public subnets with an `HTTP:80` listener forwarding traffic to `ALBTargetGroup`.
![ALB Created](./images/04-alb-created.png)

### 5. Database Health & CloudWatch Monitoring
Verified that both the `aurora` cluster and `aurora-instance-1` reached `Available` status and confirmed live `ActiveTransactions` in CloudWatch metrics.
![Aurora Monitoring](./images/05-aurora-monitoring.png)

### 6. End-to-End Web Application & Database Test
Opened the ALB DNS URL in the browser, connected the Inventory app to the Aurora endpoint, and confirmed live database records (`Amazon Echo`, `Amazon Dot`, `Amazon Tap`) served through `AppServer2` (`us-west-2b`).
![Inventory App Connected](./images/06-inventory-app-connected.png)

### 7. Cross-Region Read Replica (US East — N. Virginia)
Initiated cross-Region replication by creating `labdbreplica` in `us-east-1` for regional disaster recovery and low-latency reads.
![Cross-Region Read Replica](./images/07-cross-region-read-replica.png)

---

## 💡 Key Concepts Learned
* **Managed Databases (Amazon RDS / Aurora):** AWS handles hardware provisioning, patching, encryption, and automated backups while keeping the database safely isolated in private subnets.
* **Application Load Balancer & Target Groups:** Instead of sending users directly to one EC2 server, an ALB gives users a single DNS address, automatically checks server health, and splits traffic across multiple Availability Zones.
* **Cross-Region Read Replicas:** Asynchronously copies database data to a completely different AWS Region so read traffic can be offloaded and data stays protected even if an entire Region fails.
