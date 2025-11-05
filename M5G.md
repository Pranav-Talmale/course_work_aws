# Amazon Elastic File System (EFS) Lab Guide

## Task 1: Creating a Security Group to Access Your EFS File System

The security group that you associate with a mount target must allow inbound access for **TCP on port 2049** for **Network File System (NFS)**. This is the security group that you will now create, configure, and attach to your EFS mount targets.

1. At the top of the **AWS Management Console**, in the search box, search for and choose **EC2**.  
2. In the navigation pane on the left, choose **Security Groups**.  
3. Copy the **Security group ID** of the **EFSClient** security group to your text editor.  
   - The Group ID should look similar to:  
     ```
     sg-03727965651b6659b
     ```
4. Choose **Create security group**, then configure the following:
   - **Security group name:** `EFS Mount Target`
   - **Description:** `Inbound NFS access from EFS clients`
   - **VPC:** `Lab VPC`
5. Under the **Inbound rules** section, choose **Add rule**, then configure:
   - **Type:** NFS
   - **Source:** Custom
   - In the **Custom** box, paste the security group’s Security group ID that you copied earlier.
6. Choose **Create security group**.

---

## Task 2: Creating an EFS File System

EFS file systems can be mounted to multiple EC2 instances that run in different Availability Zones (AZs) in the same Region. These instances use mount targets that are created in each Availability Zone to mount the file system using **standard NFSv4.1 semantics**.  
You can mount the file system on instances in only one virtual private cloud (VPC) at a time. Both the file system and the VPC must be in the same Region.

1. At the top of the **AWS Management Console**, in the search box, search for and choose **EFS**.  
2. Choose **Create file system**.  
3. In the **Create file system** window, choose **Customize**.  

### Step 1:
- Uncheck **Enable Automatic backups**.
- Under **Lifecycle management**, for **Transition into IA**, select **None**.
- In the **Tags (optional)** section, configure:
  - **Key:** `Name`
  - **Value:** `My First EFS File System`
- Choose **Next**.

### Step 2:
- For **VPC**, select `Lab VPC`.
- Detach the **default security group** from each Availability Zone mount target by selecting the check box next to each default security group.
- Attach the **EFS Mount Target** security group to each Availability Zone mount target by choosing `EFS Mount Target` for each Availability Zone.
- Choose **Next**.

### Step 3:
- Choose **Next**.

### Step 4:
- Review your configuration.
- Choose **Create**.

**Congratulations!** You have created a new EFS file system in your Lab VPC and mount targets in each Lab VPC subnet.  
In a few seconds, the **File system state** of the file system will change to **Available**, followed by the **mount targets** 2–3 minutes later.

Proceed to the next step after the **Mount target state** for each mount target changes to **Available**.  
Choose the **screen refresh button** after 2–3 minutes to check progress.

---

## Task 3: Connecting to Your EC2 Instance

In this task, you will connect to your EC2 instance by using **AWS Systems Manager Session Manager** sign-in URL.

1. To connect to the EC2 instance, from the top of this page, choose **AWS Details**, and copy the value for **InstanceSessionURL**.  
2. Paste it into a **new browser tab or window** to connect to the EC2 instance using **AWS Systems Manager Session Manager**.  
3. You should now be connected to the instance.

---

## Task 4: Creating a New Directory and Mounting the EFS File System

Amazon EFS supports the **NFSv4.1** and **NFSv4.0** protocols when it mounts your file systems on EC2 instances.  
Though NFSv4.0 is supported, it is recommended to use **NFSv4.1**.  
When you mount the EFS file system, use an NFS client that supports the chosen NFSv4 protocol.  
The EC2 instance that was launched as a part of this lab already includes an **NFSv4.1 client**.

### Step 1: Install Required Utilities

In your EC2 terminal session, run the following commands:
```bash
sudo su -l ec2-user
sudo yum install -y amazon-efs-utils
````

**Tip:** To paste into the terminal in the browser, place your cursor to the right of the command prompt and right-click to see the **Paste** option.

### Step 2: Create Directory for Mount

```bash
sudo mkdir efs
```

### Step 3: Obtain Mount Command

1. In the AWS Management Console, search for and choose **EFS**.
2. Choose **My First EFS File System**.
3. In the Amazon EFS Console, on the top right corner, choose **Attach** to open the Amazon EC2 mount instructions.
4. In your EC2 terminal session, **copy and run** the entire command under **Using the NFS client** section.

Example:

```bash
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport fs-bce57914.efs.us-west-2.amazonaws.com:/ efs
```

The provided `sudo mount...` command uses the default Linux mount options.

### Step 4: Verify Mount Success

Run the following command to get a full summary of available and used disk space:

```bash
sudo df -hT
```

Example output:

```
Filesystem                                      Type  Size  Used Avail Use% Mounted on
fs-0e2e45d50de5916b3.efs.us-east-1.amazonaws.com:/ nfs4  8.0E     0  8.0E   0% /home/ec2-user/efs
```

Notice the **Type** and **Size** of your mounted EFS file system.

---

## Task 5: Examining the Performance Behavior of Your New EFS File System

### Examining the Performance by Using Flexible IO (fio)

**Flexible IO (fio)** is a synthetic I/O benchmarking utility for Linux.
It is used to benchmark and test Linux I/O subsystems.
During boot, `fio` was automatically installed on your EC2 instance.

To examine write performance characteristics, run:

```bash
sudo fio --name=fio-efs --filesize=10G --filename=./efs/fio-efs-test.img --bs=1M --nrfiles=1 --direct=1 --sync=0 --rw=write --iodepth=200 --ioengine=libaio
```

The `fio` command will take a few minutes to complete.
When finished, examine the output, particularly the **summary status information** for this WRITE test.

---

### Monitoring Performance by Using Amazon CloudWatch

1. In the AWS Management Console, search for and choose **CloudWatch**.
2. In the navigation pane on the left, choose **All Metrics**.
3. In the **All metrics** tab, choose **EFS**.
4. Choose **File System Metrics**.
5. Select the row with the **PermittedThroughput** Metric Name.

   * You might need to wait 2–3 minutes and refresh the screen several times before all metrics, including **PermittedThroughput**, are visible.
6. On the graph, if you do not see the line graph, adjust the time range down to **1 hour** to display the period during which you ran the fio command.

**Note the Peak Throughput Value** on the Y-axis (Bytes/Second) line in the graph.
The value should be around **3 GB/s**.

---

### Understanding EFS Throughput Scaling

The throughput of Amazon EFS scales as the file system grows.
File-based workloads are typically spiky — high throughput for short periods, low throughput otherwise.
Amazon EFS is designed to **burst to high throughput levels** for these periods.

---

### Analyzing Data Write Throughput

1. In the **All metrics** tab, uncheck the box for **PermittedThroughput**.
2. Select the check box for **DataWriteIOBytes**.

   * If it’s not visible, use the **File System Metrics search** to find it.
3. Choose the **Graphed metrics** tab.
4. Under **Statistics**, select **Sum**.
5. Under **Period**, select **1 Minute**.

Note the **peak value**, which is approximately **7.6 GB**.
Divide this number (in bytes) by the duration in seconds (**60 seconds**) to obtain the **write throughput (B/s)** of your file system during the test.

---

### EFS Performance Characteristics Summary

* Throughput available to a file system scales as it grows.
* All file systems deliver:

  * A **baseline performance** of 50 MiB/s per TiB of storage.
  * A **burst capacity** up to 100 MiB/s.
* File systems larger than 1 TiB can burst to **100 MiB/s per TiB** of storage.
* As data is added, maximum throughput **scales linearly** with storage.
* Throughput is **shared across all EC2 instances** connected to the same file system.

For more detailed information about EFS performance, refer to **AWS Documentation**.

---

### Access Points

With EFS, you can create **access points** for application-specific entry points into an EFS file system.
These provide **secured access** to shared datasets and can enforce **user identity and POSIX group ownership** for all requests made through the access point.

Refer to the AWS EFS documentation for details.

---

**End of Lab**
