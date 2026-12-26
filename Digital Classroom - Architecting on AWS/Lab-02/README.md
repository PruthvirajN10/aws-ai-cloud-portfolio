# Architecting on AWS — Lab 2: Build Your Amazon VPC Infrastructure

## 📌 Overview
This lab demonstrates how to design and deploy a secure, two-tier network architecture in **Amazon VPC** (`us-west-2`). It isolates internal workloads inside a **Private Subnet** while enabling controlled two-way internet access for public resources via an **Internet Gateway (IGW)** and outbound-only internet access for private resources via a **NAT Gateway**.

---

## 🏗️ Architecture Summary
* **Region & AZ:** `us-west-2` (Oregon) — `us-west-2a`
* **VPC:** `lab VPC` (`10.0.0.0/16`)
* **Subnets:**
  * **Public Subnet:** `10.0.0.0/24` (Auto-assign public IPv4 enabled)
  * **Private Subnet:** `10.0.2.0/23` (No public IPv4)
* **Gateways:**
  * **Internet Gateway (`Lab IGW`):** Attached to `lab VPC` for public subnet traffic.
  * **NAT Gateway (`Lab NGW`):** Deployed in the `public subnet` for private subnet outbound access.
* **Route Tables:**
  * **Public Route Table:** `0.0.0.0/0` → `Lab IGW`
  * **Private Route Table:** `0.0.0.0/0` → `Lab NGW`
* **Security Groups:**
  * **Public SG:** Allows inbound HTTP (`TCP 80`) from the internet.
  * **Private SG:** Allows inbound HTTP (`TCP 80`) and ICMP only from `Public SG` (security group chaining).
* **Compute:**
  * `Public Instance` (`t3.micro`) in the public subnet.
  * `Private Instance` (`t3.micro`, `10.0.2.169`) in the private subnet.

---

## 🛠️ Lab Implementation & Verification

### 1. Custom VPC Creation
Created `lab VPC` with CIDR block `10.0.0.0/16`.
![VPC Details](./images/01-vpc-details.png)

### 2. Public Route Table & Internet Gateway
Attached `Lab IGW` to the VPC and configured `Public Route Table` to route internet-bound traffic (`0.0.0.0/0`) to the Internet Gateway.
![Public Route Table](./images/02-public-route-table.png)

### 3. NAT Gateway Deployment
Provisioned `Lab NGW` inside the `public subnet` to provide outbound-only internet connectivity for private instances.
![NAT Gateway](./images/03-nat-gateway.png)

### 4. Private Route Table Configuration
Configured `Private route table` to send outbound internet traffic (`0.0.0.0/0`) to `Lab NGW`.
![Private Route Table](./images/04-private-route-table.png)

### 5. Security Group Chaining (Private SG)
Configured `Private SG` to accept inbound traffic strictly from `Public SG` rather than open IP ranges.
![Private SG Rules](./images/05-private-sg-rules.png)

### 6. EC2 Instances Deployed
Launched both `Public Instance` and `Private Instance` in `us-west-2a`. Verified that `Private Instance` (`10.0.2.169`) has no public IPv4 address assigned.
![EC2 Instances](./images/06-ec2-instances.png)

### 7. Verifying Private Outbound Access (NAT Gateway)
Connected to `Private Instance` using **AWS Systems Manager Session Manager** (no SSH bastion or public IP required) and ran `curl -I https://aws.amazon.com/training/`, receiving `HTTP/2 200`.
![Private NAT Test](./images/07-private-nat-test.png)

### 8. Verifying Public-to-Private Connectivity
From `Public Instance`, tested internal VPC communication by pinging `Private Instance` (`10.0.2.169`) — 15/15 packets received with `0% packet loss`. Also verified EC2 Instance Metadata retrieval using **IMDSv2** (`169.254.169.254`).
![Public to Private Ping](./images/08-public-to-private-ping.png)

---

## 💡 Key Concepts Learned
* **IGW vs. NAT Gateway:** An Internet Gateway enables two-way internet access for public subnets; a NAT Gateway sits in a public subnet to give private subnets one-way outbound internet access without exposing them to inbound traffic.
* **Security Group Chaining:** Referencing `Public SG` as the inbound source for `Private SG` ensures only authorized public-tier instances can reach private-tier workloads.
* **Session Manager:** Provides secure browser-based shell access to both public and private EC2 instances without opening SSH Port 22.
