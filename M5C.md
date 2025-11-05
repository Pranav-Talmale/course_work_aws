# Café EC2 Website Hosting Project – Complete Lab Guide

## Challenge #1: Preparing an EC2 Instance to Host a Website

The café plans to introduce online ordering for customers and give staff the ability to view submitted orders. Because the current website is hosted on Amazon S3, it cannot support these dynamic capabilities.  
In this lab, you configure an **EC2 instance** to host the new dynamic café website.

---

## Task 1: Analyzing the Existing EC2 Instance

1. In the AWS Management Console, search for and open **EC2**.  
2. Choose **Instances** and notice the running instance named **Lab IDE**.  
3. This EC2 instance will serve as the base environment for your new café web server.

---

## Task 2: Connecting to the IDE on the EC2 Instance

1. At the top of the lab instructions, open **AWS Details** and copy:
   - `LabIDEURL`
   - `LabIDEPassword`
2. Open a **new browser tab**, paste the `LabIDEURL`, and log in with the password.
3. You should now see the **VS Code IDE interface** containing:
   - A **bash terminal** in the bottom-right panel.
   - A **file browser** in the left panel showing `/home/ec2-user/environment`.
   - A **file editor** in the main window.

---

## Task 3: Configuring the LAMP Stack Environment

### Step 1: Confirm Operating System and Web Server
In the VS Code IDE terminal, run:
```bash
cat /proc/version
````

This confirms that the instance runs **Amazon Linux (Red Hat–based)**.

### Step 2: Configure Apache Web Server and PHP

```bash
sudo sed -i 's/Listen 80/Listen 8000/g' /etc/httpd/conf/httpd.conf
sudo systemctl start httpd
sudo systemctl enable httpd
sudo service httpd status
php --version
```

These commands start Apache on port **8000** (since the IDE occupies port 80) and confirm that PHP is installed.

### Step 3: Install and Configure the Database

```bash
sudo dnf install -y mariadb105-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo mariadb --version
sudo service mariadb status
```

If no prompt appears, press **Q** to return.

### Step 4: Configure the File Editing Environment

```bash
ln -s /var/www/ /home/ec2-user/environment
sudo chown ec2-user:ec2-user /var/www/html
```

The symbolic link lets the IDE view and edit files in `/var/www/`.
The ownership change allows `ec2-user` to modify web files.

### Step 5: Create a Test Web Page

1. In the VS Code file browser, open `/var/www/html`.
2. Create a new file named `index.html`.
3. Add:

   ```html
   <html>Hello from the café web server!</html>
   ```
4. Save the file.

### Step 6: Make the Web Server Accessible

1. In the EC2 Console, copy the **public IPv4 address** of your instance.
2. Ensure the instance’s **security group** allows inbound **TCP port 8000** from `0.0.0.0/0`.
3. Test in a browser:

   ```
   http://<public-ip>:8000
   ```

   You should see:
   **“Hello from the café web server!”**

---

## Challenge #2: Installing the Dynamic Café Application

Now that the EC2 instance hosts a functioning LAMP stack, you install and configure the café web application.

---

## Task 4: Installing the Café Application

### Step 1: Download and Extract Application Files

Run:

```bash
cd ~/environment
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/03-lab-mod5-challenge-EC2/s3/setup.zip
unzip setup.zip
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/03-lab-mod5-challenge-EC2/s3/db.zip
unzip db.zip
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/03-lab-mod5-challenge-EC2/s3/cafe.zip
unzip cafe.zip -d /var/www/html/
cd /var/www/html/cafe/
wget https://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip
wget https://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.phar
unzip aws -d /var/www/html/cafe/
chmod -R +r /var/www/html/cafe/
```

The IDE file browser now shows the extracted **cafe**, **db**, and **setup** directories.

### Step 2: Configure Application Parameters in AWS Secrets Manager

```bash
cd ~/environment/setup/
./set-app-parameters.sh
```

This script stores seven secret parameters in **AWS Secrets Manager** that the PHP code uses to retrieve application settings and database credentials.

### Step 3: Configure the MySQL Database

1. In the terminal, run:

   ```bash
   cd ../db/
   ./set-root-password.sh
   ./create-db.sh
   ```

2. Connect to the MySQL database:

   ```bash
   mysql -u admin -p
   ```

   Paste the **dbPassword** secret value retrieved from Secrets Manager.

3. Inside the MySQL shell:

   ```sql
   show databases;
   use cafe_db;
   show tables;
   select * from product;
   exit;
   ```

### Step 4: Configure PHP Time Zone

```bash
sudo sed -i "2i date.timezone = \"America/New_York\" " /etc/php.ini
sudo service httpd restart
```

### Step 5: Fix Website Access Issue

To make the café web application fully functional, the EC2 instance must access **AWS Secrets Manager**.
Attach the **CafeRole** IAM role to the EC2 instance in the **Amazon EC2 console**:

* Select the EC2 instance.
* Choose **Actions > Security > Modify IAM role**.
* Assign **CafeRole** to the instance.

Reload the café website:

```
http://<public-ip>:8000/cafe
```

The full site and café menu should now load successfully.

---

## Task 5: Testing the Web Application

1. In a browser, open:

   ```
   http://<public-ip>:8000/cafe
   ```
2. Choose **Menu** and submit an order for one or more items.
3. Place another order.
4. Open the **Order History** page to confirm both orders are displayed.

The café application now supports dynamic online ordering and data persistence.

---

## Challenge #3: Creating Development and Production Websites in Different Regions

To improve reliability and create a staging environment, the café will maintain two identical websites in separate AWS Regions — one for development and one for production.

---

## Task 6: Creating an AMI and Launching Another EC2 Instance

### Step 1: Prepare the Current Instance

In the terminal:

```bash
sudo hostname cafeserver
ssh-keygen -t rsa -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

### Step 2: Create an AMI

1. In the **Amazon EC2 console**, select the existing instance.
2. Choose **Actions > Images and templates > Create image**.
3. Set:

   * **Image name:** `CafeServer`
4. Choose **Create Image**.
5. Wait until the image status becomes **Available** under **AMIs**.

### Step 3: Copy AMI to Another Region

1. Select the created AMI.
2. Choose **Actions > Copy AMI**.
3. For **Destination Region**, select **Oregon (us-west-2)**.
4. Confirm and start the copy process.
5. Wait for completion (about 5 minutes).

### Step 4: Launch a New EC2 Instance in Oregon (us-west-2)

1. Switch the console to **Oregon (us-west-2)** Region.
2. Under **AMIs**, find the copied AMI.
3. Choose **Launch instance** and configure:

   * **Name:** `ProdCafeServer`
   * **Instance type:** `t2.small`
   * **Key pair:** Proceed without a key pair
   * **Network settings:**

     * **VPC:** `Lab VPC Region 2`
     * **Subnet:** `Public Subnet`
     * **Security group name:** `cafeSG`

       * Allow **TCP port 22** and **TCP port 8000** from anywhere
   * **IAM instance profile:** `CafeRole`
4. Choose **Launch instance**.
5. Wait for the instance to obtain a **Public IPv4 DNS**.

---

## Task 7: Configuring and Verifying the Production Instance

### Step 1: Update the Application Setup Script in the Original Region

In the VS Code IDE (N. Virginia Region):

1. Open:

   ```
   CafeWebServer/setup/set-app-parameters.sh
   ```
2. Update:

   * **Region (around line 15):**

     ```bash
     region="us-west-2"
     ```
   * **Public DNS (around line 21):**

     ```bash
     publicDNS="<public-dns-of-ProdCafeServer-instance>"
     ```

     Replace `<public-dns-of-ProdCafeServer-instance>` with the actual public DNS value.
3. Save the file.

### Step 2: Recreate Secrets in the Oregon Region

Run:

```bash
cd ~/environment/setup/
./set-app-parameters.sh
```

If credentials are expired:

```bash
wget https://aws-tc-largeobjects.s3-us-west-2.amazonaws.com/ILT-TF-200-ACACAD-20-EN/mod4-challenge/cred-update.sh
chmod +x cred-update.sh
./cred-update.sh
./set-app-parameters.sh
```

This command recreates all café application parameters in **AWS Secrets Manager (us-west-2)**.

### Step 3: Verify the Production Website

1. In the **Oregon Region EC2 Console**, confirm the **ProdCafeServer** instance is running.
2. Copy its **Public IPv4 address**.
3. Test in a browser:

   ```
   http://<public-ip>:8000
   ```

   You should see:
   **“Hello from the café web server!”**
4. Open:

   ```
   http://<public-ip>:8000/cafe/
   ```

   The full café website should load.
5. Choose **Menu** and place an order to verify that all features are operational.

---

## Optional: Troubleshooting Access

If needed, connect to the production instance from the IDE in N. Virginia:

```bash
ssh -i ~/.ssh/id_rsa ec2-user@<public-ip-of-ProdCafeServer>
```

---

**End of Lab**
