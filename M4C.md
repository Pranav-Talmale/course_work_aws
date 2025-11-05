# Café Static Website Project – AWS S3 Implementation

## Business Request: Launching a Static Website (Challenge 1)

Sofía mentions to Nikhil that she would like the café to have a website that visually showcases the café's offerings. The website would also provide customers with business details, such as the location of the store, business hours, and telephone number.

Nikhil is happy that he has been asked to create the first website for the café.

For this first challenge, you take on the role of Nikhil and use **Amazon S3** to create a basic website for the café.

---

## Task 1: Extracting the Files Needed for This Lab

In this task, you extract the files that you need to create the static website.

1. **Download** the [`.zip`](https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/01-lab-mod4-challenge-S3/s3/scripts/static-website.zip) file that you need for this lab.  
2. **Extract** the files to your computer.  
3. Notice that you have:
   - An `index.html` file  
   - An `images` folder that contains image files  

---

## Task 2: Creating an S3 Bucket to Host Your Static Website

In this task, you create an S3 bucket and configure it to host your static website.

1. Open the **Amazon S3 console**.  
2. Create a **bucket** in the **US East (N. Virginia)** `us-east-1` AWS Region to host your static website.  

   **Tip:** You must:
   - Clear **Block all public access**
   - Enable **ACLs (Access Control Lists)**  

3. **Enable static website hosting** on your bucket.  

   **Tip:** Use the `index.html` file for your **index document**.

---

## Task 3: Uploading Content to Your S3 Bucket

In this task, you upload the static files to your S3 bucket.

1. Upload the following to your S3 bucket:
   - `index.html` file  
   - `CSS` folder  
   - `images` folder  

2. In a separate web browser tab, open the **endpoint link** for your static website.

---

## Task 4: Creating a Bucket Policy to Grant Public Read Access

Frank shares his plan to create many new types of pastries for the café. You realize that you need to upload an image for each new dessert that he creates and enable public access on each object. You don't want to do this process manually. Instead, you decide to create a bucket policy that automatically makes each object public when it's uploaded to the folder.

1. Create a **bucket policy** that grants **read-only permission** to **public anonymous users** by using the **bucket policy editor**.  

   **Example Bucket Policy:**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }
    ````

Replace `your-bucket-name` with the actual bucket name.

2. Confirm that the website for the café is now publicly accessible.

---

**Congratulations! You now have a static website for the café.**

---

## New Business Requirement: Protecting Website Data (Challenge 2)

You show Sofía the new website, and she's very impressed.
You and Sofía discuss that you will likely need to make many updates to the website as the number of café offerings expands.

Olivia, an AWS solutions architect and regular café customer, advises you to implement a strategy to prevent the **accidental overwrite and deletion** of website objects.

You already need to make some changes to the website, so you decide that this would be a good time to explore **object versioning**.

---

## Task 5: Enabling Versioning on the S3 Bucket

In this task, you enable versioning on your S3 bucket and confirm that it works.

1. In the **Amazon S3 console**, enable **versioning** on your S3 bucket.

   **Note:** After you enable versioning, you **cannot disable it**.

2. Open the `index.html` file in a text editor (for example, Notepad++ or your preferred text editor).

3. Modify the file as follows:

   * Locate the first line with embedded CSS code `bgcolor="aquamarine"` and change it to `bgcolor="gainsboro"`.
   * Locate the line with embedded CSS code `bgcolor="orange"` and change it to `bgcolor="cornsilk"`.
   * Locate the **second line** with embedded CSS code `bgcolor="aquamarine"` and change it to `bgcolor="gainsboro"`.

4. Save the changes.

5. Upload the **updated file** to your S3 bucket.

6. Reload the web browser tab with your website and notice the changes.

7. To view the latest version of the file:

   * Go to your bucket.
   * Choose **Show versions**.
   * You should see both versions of the `index.html` file listed.

---

## New Business Requirement: Optimizing Costs of Amazon S3 Object Storage (Challenge 3)

Now that you have enabled versioning, you realize that the size of the S3 bucket will continue to grow as you upload new objects and versions. To save costs, you decide to implement a strategy to retire some of those older versions.

---

## Task 6: Setting Lifecycle Policies

In this task, you set a lifecycle policy to automatically move older versions of the objects in your source bucket to **S3 Standard-Infrequent Access (S3 Standard-IA)**. The policy should also eventually expire the objects.

Configure **two rules** in the website bucket's lifecycle configuration.
To receive full credit, create **two separate rules**. Do not configure two transitions in a single rule.

1. **Rule 1:** Move previous versions of all source bucket objects to **S3 Standard-IA** after **30 days**.
2. **Rule 2:** Delete previous versions of the objects after **365 days**.

**Hint:** If you get stuck, see the **AWS Documentation** for guidance.

**Note:**
To limit the scope of the replication to a particular bucket object (for example, the `index.html` file), create a **tag** for the object before you create the lifecycle rule.

You should now have a lifecycle configuration that:

* Moves previous versions of your source bucket objects to **S3 Standard-IA after 30 days**.
* Permanently **deletes** the objects that are in S3 Standard-IA after **365 days**.

---

### Example Correct Lifecycle Configuration (JSON)

#### Lifecycle Rule 1: Transition Previous Versions to S3 Standard-IA After 30 Days

```json
{
  "Rules": [
    {
      "ID": "MovePreviousVersionsToStandardIA",
      "Status": "Enabled",
      "Filter": {},
      "NoncurrentVersionTransitions": [
        {
          "NoncurrentDays": 30,
          "StorageClass": "STANDARD_IA"
        }
      ]
    }
  ]
}
```

#### Lifecycle Rule 2: Expire Previous Versions After 365 Days

```json
{
  "Rules": [
    {
      "ID": "ExpirePreviousVersionsAfter365Days",
      "Status": "Enabled",
      "Filter": {},
      "NoncurrentVersionExpiration": {
        "NoncurrentDays": 365
      }
    }
  ]
}
```

These two rules should be created **separately** in the **Lifecycle configuration** tab of your S3 bucket.

---

## New Business Requirement: Enhancing Durability and Planning for DR (Challenge 4)

The next time Olivia comes to the café, you tell her about the updates to the website. You describe the measures that you took to protect the website's static files from being accidentally overwritten or deleted. Olivia tells you that **cross-Region replication** is another feature of Amazon S3 that you can also use to back up and archive critical data.

---

## Task 7: Enabling Cross-Region Replication

In this task, you enable **cross-Region replication** on your source S3 bucket.

1. In a **different Region** than your source bucket, create a **second bucket** and **enable versioning** on it.

   * This second bucket is your **destination bucket**.

2. On your **source S3 bucket**, enable **cross-Region replication**.

   When you create the replication rule, ensure that you:

   * Replicate the **entire source bucket**.
   * Use **CafeRole** for the **IAM role**.

   This IAM role gives Amazon S3 permissions to:

   * Read objects from the source bucket.
   * Replicate them to the destination bucket.

3. If you encounter the warning:
   *“The replication rule is saved, but it might not work,”*
   you can **ignore it** and proceed to the next step.

4. On the prompt **Replicate existing objects?**, choose **No**.

   **Hint:** If you get stuck, see the **AWS Documentation** for guidance.

---

### Note: CafeRole IAM Policy

```yaml
Version: 2012-10-17
Statement:
  - Action:
      - s3:ListBucket
      - s3:ReplicateObject
      - s3:ReplicateDelete
      - s3:ReplicateTags
      - s3:Get*
    Resource:
      - '*'
    Effect: Allow
```

This access policy allows the role to perform replication tasks on all S3 buckets.

**Important:**
In a real production environment, you should restrict this policy to apply **only** to your source and destination S3 buckets.

For more information about creating an IAM role, see **Setting Up Permissions for Replication** in the AWS Documentation.

---

### Verification Steps

1. Make a **minor change** to the `index.html` file, and upload the **new version** to your source bucket.

2. Verify that the source bucket now has **three versions** of the `index.html` file.

3. Confirm that the **new object was replicated** to your destination bucket.

   * You might need to **reload the browser tab**.

4. Go to your **source bucket**, and **delete** the latest version of the object.

---

**End of Lab: Café Static Website Project**

