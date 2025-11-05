# Café Application Secure VPC Network and Access Architecture

This document describes the process of creating a secure **VPC network** architecture for the café’s infrastructure. The solution enables administrators to connect from a **bastion host in a public subnet** to a **private EC2 instance** securely, while maintaining internet access for private resources through a **NAT gateway**. The architecture is later enhanced with **custom network ACLs** for layered defense.

---

## Challenge 1: Creating a VPC Network for Secure Administration

### Task 1: Creating a Public Subnet

1. Open the **Amazon VPC console**.
2. A VPC named **Lab VPC** is pre-created.
3. Create a new subnet:
   - **VPC ID:** `Lab VPC`
   - **Subnet name:** `Public Subnet`
   - **Availability Zone:** `us-east-1a` (or first AZ in your region)
   - **IPv4 CIDR block:** `10.0.0.0/24`
4. Choose **Create subnet**.

Next, create an internet gateway and configure the route:

1. Create a new **Internet Gateway** named `Lab IGW`.
2. Attach it to **Lab VPC**.
3. In **Route Tables**, edit the route table associated with `Lab VPC`:
   - **Destination:** `0.0.0.0/0`
   - **Target:** `Lab IGW`
4. Save the configuration.

The public subnet now has internet access through the attached internet gateway.

---

### Task 2: Creating a Bastion Host

1. Open the **EC2 console** and launch an instance with:
   - **Name:** `Bastion Host`
   - **AMI:** Amazon Linux 2023 AMI
   - **Instance type:** `t2.micro`
   - **Key pair:** `vockey`
2. Under **Network settings**, select:
   - **VPC:** `Lab VPC`
   - **Subnet:** `Public Subnet`
   - **Auto-assign public IP:** Enabled
3. Create a new **Security Group**:
   - **Name:** `Bastion Host SG`
   - **Description:** `Allow SSH access from administrator IP`
   - **Inbound rule:**
     - **Type:** SSH
     - **Port:** `22`
     - **Source:** `My IP`
4. Launch the instance.

The bastion host provides controlled SSH access to the private network.

---

### Task 3: Testing the Bastion Host Connection

1. Download the SSH key (`labuser.pem` or `labuser.ppk`) from **AWS Details**.
2. Using your SSH client, connect to the bastion host:
   ```bash
   ssh -i labuser.pem ec2-user@<bastion-public-ip>
    ````

3. Verify successful login, then close the connection.

---

### Task 4: Creating a Private Subnet

1. In the **VPC console**, create a subnet:

   * **VPC ID:** `Lab VPC`
   * **Subnet name:** `Private Subnet`
   * **Availability Zone:** same as the Public Subnet
   * **IPv4 CIDR block:** `10.0.1.0/24`
2. Choose **Create subnet**.

This subnet will host internal application or database servers.

---

### Task 5: Creating a NAT Gateway

1. Create a **NAT Gateway**:

   * **Name:** `Lab NAT Gateway`
   * **Subnet:** `Public Subnet`
   * **Elastic IP allocation:** Allocate new Elastic IP
2. Choose **Create NAT Gateway**.

Next, configure routing for the private subnet:

1. Create a new **Route Table**:

   * **Name:** `Private Route Table`
   * **VPC:** `Lab VPC`
2. Add a route:

   * **Destination:** `0.0.0.0/0`
   * **Target:** `Lab NAT Gateway`
3. Associate this route table with the **Private Subnet**.

Instances in the private subnet can now reach the internet through the NAT Gateway without being exposed.

---

### Task 6: Creating an EC2 Instance in the Private Subnet

1. Create a new **key pair** named `vockey2` and download it (`.pem` or `.ppk`).
2. Launch a new EC2 instance:

   * **Name:** `Private Instance`
   * **AMI:** Amazon Linux 2023 AMI
   * **Instance type:** `t2.micro`
   * **Key pair:** `vockey2`
3. Under **Network settings**, configure:

   * **VPC:** `Lab VPC`
   * **Subnet:** `Private Subnet`
4. Create a **Security Group**:

   * **Name:** `Private Instance SG`
   * **Inbound rule:**

     * **Type:** SSH
     * **Port:** `22`
     * **Source:** `Bastion Host SG`
5. Launch the instance.

This setup allows SSH connections to the private instance only through the bastion host.

---

### Task 7: Configuring SSH Passthrough

#### For macOS or Linux

1. Add both SSH keys to the SSH agent:

   ```bash
   ssh-add -K vockey.pem
   ssh-add -K vockey2.pem
   ```
2. Verify the keys:

   ```bash
   ssh-add -L
   ```
3. Connect to the bastion host with agent forwarding enabled:

   ```bash
   ssh -A ec2-user@<bastion-public-ip>
   ```
4. From within the bastion host, connect to the private instance:

   ```bash
   ssh ec2-user@<private-instance-ip>
   ```

This configuration uses SSH agent forwarding, keeping private keys secure on your local machine.

---

### Task 8: Testing the SSH Connection from the Bastion Host

1. SSH into the bastion host.
2. From the bastion host terminal, SSH into the private instance:

   ```bash
   ssh ec2-user@<private-ip-address-of-instance-in-private-subnet>
   ```
3. Verify outbound internet connectivity:

   ```bash
   ping 8.8.8.8
   ```

   Use `Ctrl+C` to stop.

The bastion host can now securely access the private instance, and the private instance can reach the internet through the NAT gateway.

This setup implements layered defense and controlled administrative access consistent with AWS best practices.

---

## Challenge 2: Enhancing Network Security with Custom Network ACLs

### Task 9: Creating a Network ACL

1. In the **VPC console**, locate the **default network ACL**.
   All subnets are initially associated with this ACL, which allows all traffic.

2. Create a new **custom network ACL**:

   * **Name:** `Lab Network ACL`
   * **VPC:** `Lab VPC`

3. Configure rules:

   * **Inbound Rules:** Allow all inbound traffic.
   * **Outbound Rules:** Allow all outbound traffic.

4. Associate the new **Lab Network ACL** with the **Private Subnet**.

This ACL adds an extra security layer around private resources.

---

### Task 10: Testing the Custom Network ACL

1. Create a new EC2 instance:

   * **Name:** `Test Instance`
   * **AMI:** Amazon Linux 2023 AMI
   * **Instance type:** `t2.micro`
   * **Key pair:** `vockey`

2. Under **Network settings**, configure:

   * **VPC:** `Lab VPC`
   * **Subnet:** `Public Subnet`
   * **Auto-assign public IP:** Enabled

3. Create a **Security Group**:

   * **Name:** `Test SG`
   * **Inbound rule:**

     * **Type:** All ICMP – IPv4
     * **Source:** Anywhere

4. Note the **private IP address** of the `Test Instance`.

5. From the **Private Instance terminal**, test reachability:

   ```bash
   ping <private-ip-of-test-instance>
   ```

6. Modify the **Lab Network ACL** to deny ICMP traffic:

   * **Rule number:** 100
   * **Type:** All ICMP – IPv4
   * **Source:** `<private-ip-of-test-instance>/32`
   * **Action:** Deny
   * Ensure this rule is evaluated **first**.

7. Return to the **Private Instance terminal**; the ping command stops responding, confirming that ICMP traffic is blocked.

This demonstrates successful implementation of a custom ACL that restricts specific traffic between subnets.

---

**End of Lab: Secure VPC Network with Bastion Host, NAT Gateway, and Network ACLs**
