# Café Application Database Modernization with Amazon RDS

This lab demonstrates how Sofía, the café’s developer, migrates the café website’s local MariaDB database to **Amazon RDS** for improved durability, scalability, and easier management.  
You will create an **RDS instance**, export data from the local EC2-hosted database, import it into the RDS instance, and connect the café application to the new database.

---

## Challenge 1: Creating an RDS Instance for the Café Application

### Task 1: Creating an RDS Instance

1. In the AWS Management Console, open **Amazon RDS**.  
2. Choose **Create database**.  
3. Configure the following settings:

#### Engine Options
- **Engine type:** `MariaDB`  
- **Template:** `Dev/Test`

#### Settings
- **DB instance identifier:** `CafeDatabase`  
- **Master username:** `admin`  
- **Master password:** `Caf3DbPassw0rd!`  
- **Confirm master password:** `Caf3DbPassw0rd!`

#### Instance Configuration
- **DB instance class:** `db.t3.micro`  
- **Instance type family:** `Burstable classes (includes t classes)`

#### Storage
- **Storage type:** `General Purpose SSD (gp2)`  
- **Allocated storage:** `20 GiB`  
- **Storage autoscaling:** Disabled

#### Availability & Durability
- **Option:** `Do not create a standby instance`

#### Connectivity
- **Virtual Private Cloud (VPC):** `Lab VPC`  
- **DB subnet group:** `lab-db-subnet-group`  
- **Public access:** `No`  
- **Existing VPC security group:** `dbSG`  
  - Remove the default security group.  
- **Availability Zone:** The first AZ ending with `a` (for example, `us-east-1a`)  
- **Database port:** `3306`

#### Monitoring
- **Enhanced Monitoring:** Disabled

4. Choose **Create database**.

Once creation begins, proceed to the next task without waiting for completion.

---

## Challenge 2: Exporting Data from the Old Database and Connecting to the New RDS Database

### Task 2: Analyzing the Existing Café Application Deployment

1. In the **Amazon EC2 Console**, open **Instances**.  
2. Find the running instance named **CafeServer**.  
3. Obtain its **IPv4 public IP address**.  
4. Open a browser and navigate to:  
```

http://<public-ip-address>/cafe

````
5. Go to the **Menu** page and place an order to confirm the application is working.  
6. On the **Order History** page, confirm existing orders are displayed.

The existing application stores its data in a **local MariaDB database** on the EC2 instance. This data will be migrated to RDS.

7. In the **EC2 Console**, select the **CafeServer** instance.  
8. Choose **Connect > Session Manager > Connect**.  
A browser-based terminal opens.

9. In the terminal, run:
```bash
bash
sudo su
su ec2-user
whoami
cd /home/ec2-user/
````

---

### Task 3: Working with the Database on the EC2 Instance

1. Check the local MariaDB service and version:

   ```bash
   service mariadb status
   mysql --version
   ```

2. In the AWS Console, open **Secrets Manager** and retrieve the value of `/cafe/dbPassword`.
   Copy the **secret value**.

3. Connect to the local MariaDB database:

   ```bash
   mysql -u root -p
   ```

   When prompted, paste the secret value retrieved earlier.

4. Run the following SQL commands:

   ```sql
   show databases;
   use cafe_db;
   show tables;
   select * from `order`;
   select * from `order_item`;
   exit;
   ```

   These queries display order and order item data from the local database.

5. Export the existing data to a dump file:

   ```bash
   mysqldump --databases cafe_db -u root -p > CafeDbDump.sql
   ```

   When prompted, paste the database password again.

6. Confirm the export succeeded:

   ```bash
   ls
   cat CafeDbDump.sql
   ```

   The file `CafeDbDump.sql` contains all café database data to be migrated.

---

### Task 4: Working with the RDS Database

1. In the **RDS Console**, confirm that the `CafeDatabase` instance is in **Available** state.

2. Copy the **endpoint** of the RDS instance from the **Connectivity & Security** section.
   It will look like:

   ```
   cafedatabase.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
   ```

3. Allow secure network access between the EC2 instance and RDS:

   * Edit the **dbSG** security group.
   * Add an **Inbound rule**:

     * **Type:** MySQL/Aurora
     * **Port:** 3306
     * **Source:** Security group of the EC2 instance (CafeServer)

4. Return to the EC2 terminal and test connectivity:

   ```bash
   nmap -Pn <rds-endpoint>
   ```

   Port 3306 should appear as **open**.

5. Connect to the RDS instance:

   ```bash
   mysql -u admin -p --host <rds-endpoint>
   ```

   Enter the RDS password: `Caf3DbPassw0rd!`

6. List the available databases:

   ```sql
   show databases;
   ```

   The `cafe_db` database is not yet present, which is expected.

7. Exit the SQL client:

   ```sql
   exit;
   ```

---

## Challenge 3: Importing Data and Connecting the Application to the New Database

### Task 5: Importing the Data into the RDS Database

1. From the EC2 terminal, import the previously exported data:

   ```bash
   mysql -u admin -p --host <rds-endpoint> < CafeDbDump.sql
   ```

   Enter the RDS password when prompted.

   If no errors appear, the import completed successfully.

2. Confirm the data import:

   ```bash
   mysql -u admin -p --host <rds-endpoint>
   ```

   Enter the password again.

3. Run the following commands:

   ```sql
   show databases;
   use cafe_db;
   show tables;
   select * from `order`;
   ```

   The query output should show approximately 24 records, confirming successful migration.

4. Exit the SQL client:

   ```sql
   exit;
   ```

---

### Task 6: Connecting the Café Application to the New Database

1. In the AWS Console, open **Secrets Manager**.

2. Locate and open the **/cafe** secret group.

3. Update the **dbUrl** field with the new RDS endpoint value:

   ```
   cafedatabase.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
   ```

   Do **not** modify other values such as `currency`, `dbName`, `timeZone`, or `showServerInfo`.

4. Save the updated secret.

5. In the EC2 terminal, stop the local database:

   ```bash
   sudo service mariadb stop
   ```

6. Test the café web application using the new database:

   * Open:

     ```
     http://<public-ip>/cafe/menu.php
     ```
   * Place an order and verify it succeeds.
   * Open **Order History** and confirm that the new order appears alongside previous migrated orders.

The café application is now connected to the **Amazon RDS MariaDB database**.
All order data resides in the RDS-managed service rather than the EC2 instance.

---

**End of Lab: Café Database Migration to Amazon RDS**
