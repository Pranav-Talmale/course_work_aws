# Building a Custom VPC and Launching an Application Server

This lab walks through the manual creation of a custom **Amazon Virtual Private Cloud (VPC)**, including subnets, route tables, an internet gateway, and a security group. You will then launch an **EC2 instance** into the public subnet to validate connectivity.

---

## Task 1: Creating a VPC

1. Open the **Amazon VPC** console from the AWS Management Console.
2. In the left navigation pane, choose **Your VPCs**.
3. Choose **Create VPC**.
4. Configure the following settings:
   - **Name tag:** `Lab VPC`
   - **IPv4 CIDR block:** `10.0.0.0/16`
5. Choose **Create VPC**.  
   A success message appears confirming creation.

6. Choose the **Tags** tab to review the tag settings.
7. Choose **Actions > Edit VPC settings**.
8. Enable DNS hostnames:
   - **DNS hostnames:** `Enabled`
9. Choose **Save**.

This enables automatic DNS hostnames for EC2 instances launched in the VPC, such as:
```

ec2-52-42-133-255.us-west-2.compute.amazonaws.com

```

---

## Task 2: Creating Subnets

You will create one public and one private subnet.

### Task 2.1: Creating a Public Subnet

1. In the VPC console, choose **Subnets**.
2. Choose **Create subnet**.
3. Configure the following:
   - **VPC ID:** `Lab VPC`
   - **Subnet name:** `Public Subnet`
   - **Availability Zone:** Choose the first in the list (for example, `us-east-1a`)
   - **IPv4 CIDR block:** `10.0.0.0/24`
4. Choose **Create subnet**.

Next, enable automatic public IP assignment:
1. Select **Public Subnet**.
2. Choose **Actions > Edit subnet settings**.
3. Enable:
   - **Auto-assign public IPv4 address**
4. Choose **Save**.

This ensures any EC2 instance launched in the subnet automatically receives a public IP address.

---

### Task 2.2: Creating a Private Subnet

1. Choose **Create subnet** again.
2. Configure the following:
   - **VPC ID:** `Lab VPC`
   - **Subnet name:** `Private Subnet`
   - **Availability Zone:** Same as the public subnet (`us-east-1a`)
   - **IPv4 CIDR block:** `10.0.2.0/23`
3. Choose **Create subnet**.

The private subnet will hold internal resources not exposed to the internet.  
Your VPC now has:
- **Public Subnet:** `10.0.0.0/24`
- **Private Subnet:** `10.0.2.0/23`

---

## Task 3: Creating an Internet Gateway

An **Internet Gateway (IGW)** allows communication between your VPC and the internet.

1. In the VPC console, choose **Internet gateways**.
2. Choose **Create internet gateway**.
3. Configure:
   - **Name tag:** `Lab IGW`
4. Choose **Create internet gateway**.
5. Choose **Actions > Attach to VPC**.
6. Select **Lab VPC**, then choose **Attach internet gateway**.

The internet gateway is now attached to your VPC.

---

## Task 4: Configuring Route Tables

You will configure route tables so the **public subnet** routes internet-bound traffic through the internet gateway.

1. In the left navigation pane, choose **Route tables**.
2. Identify the existing route table associated with `Lab VPC`.
3. Rename it:
   - **Name:** `Private Route Table`
4. Choose **Save**.

In the **Routes** tab, verify that there is a single route:
```

Destination: 10.0.0.0/16
Target: local

````
This allows local communication within the VPC.

### Creating the Public Route Table

1. Choose **Create route table**.
2. Configure:
   - **Name:** `Public Route Table`
   - **VPC:** `Lab VPC`
3. Choose **Create route table**.

4. In the **Routes** tab, choose **Edit routes**, and add a route:
   - **Destination:** `0.0.0.0/0`
   - **Target:** Select **Internet Gateway**, then choose **Lab IGW**.
5. Choose **Save changes**.

### Associating the Public Route Table with the Public Subnet

1. Choose the **Subnet associations** tab.
2. Choose **Edit subnet associations**.
3. Select **Public Subnet**.
4. Choose **Save associations**.

The **Public Subnet** is now public because its route table directs traffic to the internet through the IGW.

---

## Task 5: Creating a Security Group for the Application Server

Security groups act as firewalls for EC2 instances.

1. In the left navigation pane, choose **Security groups**.
2. Choose **Create security group**.
3. Configure:
   - **Security group name:** `App-SG`
   - **Description:** `Allow HTTP traffic`
   - **VPC:** `Lab VPC`
4. Under **Inbound rules**, choose **Add rule**:
   - **Type:** HTTP
   - **Source:** Anywhere-IPv4 (`0.0.0.0/0`)
   - **Description:** `Allow web access`
5. Choose **Create security group**.

This security group allows inbound HTTP (port 80) traffic from the internet.

---

## Task 6: Launching an Application Server in the Public Subnet

To test the VPC setup, launch an EC2 instance in the **Public Subnet**.

1. Open the **Amazon EC2 console**.
2. Choose **Launch instance**.
3. Configure the instance as follows:

### General Configuration
- **Name:** `App Server`

### Application and OS Images
- **Quick Start:** Amazon Linux  
- **AMI:** Amazon Linux 2023

### Instance Type
- **Instance type:** `t2.micro`

### Key Pair
- **Key pair name:** `vockey`

### Network Settings
Choose **Edit** and configure:
- **VPC:** `Lab VPC`
- **Subnet:** `Public Subnet`
- **Firewall (security groups):** Select existing security group → `App-SG`

### Storage
Keep the default storage settings.

### Advanced Details
- **IAM instance profile:** `Inventory-App-Role`
- **User data:**
   ```bash
   #!/bin/bash
   # Install Apache Web Server and PHP
   dnf install -y httpd wget php-fpm php-mysqli php-json php php-devel
   dnf install -y mariadb105-server
   # Download Lab files
   wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/06-lab-mod7-guided-VPC/s3/scripts/al2023-inventory-app.zip -O inventory-app.zip
   unzip inventory-app.zip -d /var/www/html/
   # Download and install the AWS SDK for PHP
   wget https://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip
   unzip aws.zip -d /var/www/html
   # Turn on web server
   systemctl enable httpd
   systemctl start httpd
    ````

4. Choose **Launch instance**.

5. After a success message appears, open the instance details.

6. Wait until **Status check** shows **2/2 checks passed**.

7. Copy the **Public IPv4 DNS** of the instance.

8. Open a web browser and navigate to:

   ```
   http://<Public-IPv4-DNS>
   ```

If the configuration is correct, the **Inventory application** will load and display the message:

```
Please configure Settings to connect to database.
```

This confirms the EC2 instance is publicly accessible and that the VPC was correctly configured.

---

## Summary

You have successfully completed the following tasks:

* Created a **custom VPC** with CIDR block `10.0.0.0/16`
* Created **public** and **private subnets**
* Configured an **internet gateway** and **route tables**
* Established **security group** rules for HTTP traffic
* Launched a **web server (EC2 instance)** in the public subnet and verified connectivity

Your **custom VPC** is now fully operational and supports internet-accessible applications.
