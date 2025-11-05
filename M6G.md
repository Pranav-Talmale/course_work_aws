# Amazon RDS and Web Application Integration Lab

## Challenge: Creating and Connecting a MySQL RDS Database to a Web Application

In this lab, you will create a **MySQL database** using **Amazon RDS** and connect it to an existing web application hosted on an **EC2 instance**. The application will store and manage inventory data using the database you create.

---

## Task 1: Creating an Amazon RDS Database

### Step 1: Launch the RDS Console
1. At the top of the **AWS Management Console**, in the search box, enter and select **RDS**.  
2. Choose **Create database**.

---

### Step 2: Configure Database Engine and Deployment Options
1. Under **Engine options**, select **MySQL**.  
   - You may also notice **Amazon Aurora**, a MySQL-compatible cloud-optimized option, but this lab uses standard MySQL.  
2. Under **Templates**, select **Dev/Test**.  
3. Under **Availability and durability**, select **Single DB instance**.  
   - Multi-AZ deployments are not required for this lab.

---

### Step 3: Configure Database Settings
1. Under **Settings**, configure:
   - **DB instance identifier:** `inventory-db`
   - **Master username:** `admin`
2. Under **Credentials management**, select **Self managed** and enter:
   - **Master password:** `lab-password`
   - **Confirm master password:** `lab-password`

---

### Step 4: Configure Instance Details
1. Under **Instance configuration**, select:
   - **Burstable classes (includes t classes)**
   - **DB instance class:** `db.t3.micro`

---

### Step 5: Configure Storage
1. Under **Storage type**, choose **General Purpose SSD (gp2)**.  
2. For **Allocated storage**, enter **20**.  
3. Expand **Storage autoscaling**, then clear or deselect **Enable storage autoscaling**.

---

### Step 6: Configure Connectivity
1. Under **Connectivity**, configure:
   - **Virtual Private Cloud (VPC):** `Lab VPC`
   - **DB subnet group:** Keep the default (includes two private subnets for future Multi-AZ support)
2. Under **Existing VPC security groups**, choose **DB-SG** and remove the default security group.

---

### Step 7: Configure Additional Settings
1. Under **Monitoring**, clear **Enable Enhanced monitoring**.  
2. Expand **Additional configuration** and set:
   - **Initial database name:** `inventory`
3. Leave all other settings at their default values (for backups, maintenance, logs, and version upgrades).

---

### Step 8: Create the Database
1. Scroll to the bottom and choose **Create database**.  
2. Wait until the database **status** changes to **Available**.  
   - This process may take several minutes.  
3. If prompted for **Suggested add-ons for inventory-db**, choose **Close**.

---

## Task 2: Configuring Web Application Communication with the Database Instance

This environment includes a pre-deployed **EC2 instance** running a web application. You will now connect this application to the RDS MySQL database you just created.

---

### Step 1: Access the Application
1. At the top of the instructions, open **AWS Details**.  
2. Copy the value for **AppServerPublicIP**.  
3. Open a **new browser tab**, paste the IP address, and press **Enter**.  
4. The **Inventory Web Application** should appear.  
   - It will not display data yet because the database connection has not been configured.

---

### Step 2: Retrieve the RDS Database Endpoint
1. Return to the AWS Management Console.  
2. From the **Services** menu, choose **RDS**.  
3. In the left navigation pane, choose **Databases**.  
4. Choose **inventory-db**.  
5. Under **Connectivity & Security**, copy the **Endpoint** (for example:  
   `inventory-db.crwxbgqad61a.rds.amazonaws.com`).

---

### Step 3: Configure the Application to Use the RDS Database
1. Return to the web application browser tab.  
2. Choose **Settings**.  
3. Enter the following connection details:
   - **Endpoint:** (paste the endpoint copied earlier)
   - **Database:** `inventory`
   - **Username:** `admin`
   - **Password:** `lab-password`
4. Choose **Save**.

---

### Step 4: Validate Connection and Application Functionality
When you save the configuration:
- The application securely stores the credentials in **AWS Secrets Manager**.
- The app dynamically retrieves credentials at runtime instead of using hardcoded values.
- The app connects to the RDS database, loads initial data, and displays instance information.

---

### Step 5: Manage Inventory Data in the Web Application
1. Add new inventory items using the **Add Inventory** option.  
2. Edit and delete records as needed.  
3. Verify that data persists in the database by refreshing the page or restarting the web application.  
4. Ensure there are at least **5 or more records** in the inventory table before completion.

---

### Step 6: Confirm Database-Backed Persistence
- All inventory data is stored in the **Amazon RDS MySQL database** (`inventory-db`).
- Because the database is decoupled from the application server:
  - Data persists even if the EC2 instance fails or is replaced.
  - Multiple application servers can share the same database.

---

### Optional Verification: View Secrets in AWS Secrets Manager
1. In the AWS Console, search for **Secrets Manager**.  
2. Choose **Secrets** from the left panel.  
3. Locate the stored secret (automatically created by the application).  
4. Choose **Retrieve secret value** to view the stored credentials.

---

## Summary

You have successfully:
- Created a **MySQL RDS database** named `inventory-db`.
- Configured connectivity and credentials securely using **AWS Secrets Manager**.
- Connected a **web application** running on an EC2 instance to the RDS database.
- Verified full **CRUD operations** (Create, Read, Update, Delete) on inventory data.

This architecture ensures persistent, centralized, and scalable data storage for the café’s inventory application while maintaining security and separation of concerns.

**End of Lab**
