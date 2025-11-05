# AWS IAM Users, Groups, and Policies Lab

## Task 1: Explore the Users and Groups, and Inspect Policies

### Step 1: Identify the AWS Region
- Note the Region displayed in the upper-right corner of the AWS Management Console (for example, **N. Virginia**).  
- This information may be needed later.

### Step 2: Access IAM Service
- Choose **Services**.
- Locate **Security, Identity, & Compliance**.
- Select **IAM**.

### Step 3: Explore IAM Users
- In the left navigation pane, choose **Users**.  
- The following users were created:
  - `user-1`
  - `user-2`
  - `user-3`

#### Inspect `user-1`
1. Choose the name **user-1**.  
2. The **Permissions** tab opens by default.  
   - Observe that **user-1** has no permissions.
3. Choose the **Groups** tab.  
   - Observe that **user-1** is not a member of any groups.
4. Choose the **Security credentials** tab.  
   - Observe that **user-1** has a **Console password**, allowing console access.

### Step 4: Explore IAM Groups
- In the left navigation pane, choose **User groups**.  
- The following groups were created:
  - `EC2-Admin`
  - `EC2-Support`
  - `S3-Support`

#### Inspect `EC2-Support`
1. Choose the group name **EC2-Support**.  
2. Choose the **Permissions** tab.  
   - This group has the managed policy **AmazonEC2ReadOnlyAccess** attached.  
   - Managed policies are prebuilt (by AWS or administrators) and can be attached to multiple users and groups.  
   - When a managed policy is updated, changes apply to all entities using it.
3. Under **Policy Name**, select the **AmazonEC2ReadOnlyAccess** link.
4. Choose the **JSON** tab.  
   - This policy grants permissions to **List** and **Describe** information for:
     - Amazon EC2
     - Elastic Load Balancing
     - Amazon CloudWatch
     - Amazon EC2 Auto Scaling  
   - These permissions allow **viewing resources but not modifying them**, which suits support roles.

**IAM Policy Structure:**
- **Effect**: Specifies whether to `Allow` or `Deny`.
- **Action**: Defines the allowed API calls (e.g., `cloudwatch:ListMetrics`).
- **Resource**: Defines the resources the rule applies to (e.g., `*` for all).

#### Inspect `S3-Support`
1. In the navigation pane, choose **User groups**.
2. Choose **S3-Support**.
3. Choose the **Permissions** tab.  
   - The group has the **AmazonS3ReadOnlyAccess** managed policy attached.
4. Select the **AmazonS3ReadOnlyAccess** policy.
5. Choose the **JSON** tab.  
   - This policy allows **Get** and **List** actions for all Amazon S3 resources.

#### Inspect `EC2-Admin`
1. In the navigation pane, choose **User groups**.
2. Choose **EC2-Admin**.
3. Choose the **Permissions** tab.  
   - This group uses an **inline policy** called **EC2-Admin-Policy**, not a managed policy.  
   - Inline policies are specific to one user or group and typically used for targeted permissions.
4. Select the **EC2-Admin-Policy** link.
5. Choose the **JSON** tab.  
   - The policy grants permissions to:
     - **Describe** EC2 instances.
     - **Start** and **Stop** EC2 instances.
6. Choose **Cancel** at the bottom, then choose **Continue**.

---

## Business Scenario
Your company is expanding its AWS usage. You will assign permissions based on job roles:

| User   | Group        | Permissions                                     |
|--------|---------------|-------------------------------------------------|
| user-1 | S3-Support    | Read-only access to Amazon S3                  |
| user-2 | EC2-Support   | Read-only access to Amazon EC2                 |
| user-3 | EC2-Admin     | View, Start, and Stop Amazon EC2 instances     |

---

## Task 2: Add Users to Groups

### Task 2.1: Add user-1 to the S3-Support Group
1. In the left navigation pane, choose **User groups**.
2. Choose **S3-Support**.
3. On the **Users** tab, select **Add users**.
4. Select **user-1**.
5. Choose **Add users**.
6. Verify that **user-1** is now listed under the **Users** tab.

**Note:** Ignore any “not authorized” errors; they result from limited lab account permissions.

---

### Task 2.2: Add user-2 to the EC2-Support Group
1. In the left navigation pane, choose **User groups**.
2. Choose **EC2-Support**.
3. On the **Users** tab, select **Add users**.
4. Select **user-2**.
5. Choose **Add users**.
6. Verify that **user-2** is listed under the **Users** tab.

---

### Task 2.3: Add user-3 to the EC2-Admin Group
1. In the left navigation pane, choose **User groups**.
2. Choose **EC2-Admin**.
3. On the **Users** tab, select **Add users**.
4. Select **user-3**.
5. Choose **Add users**.
6. Verify that **user-3** is listed under the **Users** tab.

---

### Task 2.4: Verify Group Memberships
1. In the navigation pane, choose **User groups**.
2. Verify that each group has **1** in the **Users** column:
   - EC2-Admin → 1 user
   - EC2-Support → 1 user
   - S3-Support → 1 user  
   If not, repeat the previous steps to correct assignments.

---

## Task 3: Sign In and Test User Permissions

### Task 3.1: Get the Console Sign-In URL
1. In the navigation pane, choose **Dashboard**.
2. Locate the section **Sign-in URL for IAM users in this account**.  
   Example:  
```

[https://123456789012.signin.aws.amazon.com/console](https://123456789012.signin.aws.amazon.com/console)

```
3. Copy this URL to a text editor.

---

### Task 3.2: Test user-1 Permissions
1. Open a **private/incognito** browser window.
2. Paste and open the IAM sign-in URL.
3. Sign in with:
- **IAM user name:** `user-1`
- **Password:** `Lab-Password1`

#### Test Amazon S3 Access
1. Choose **Services** → **S3** (or search for S3).
2. Choose a bucket and browse contents.  
- **Expected:** User can view buckets and contents (read-only access).

#### Test Amazon EC2 Access
1. Choose **Services** → **EC2**.
2. In the left pane, choose **Instances**.  
- **Expected:** An error message appears — *not authorized to perform this operation*.
- **Reason:** user-1 has no EC2 permissions.

#### Sign Out
1. In the upper-right corner, choose **user-1** → **Sign Out**.

---

### Task 3.3: Test user-2 Permissions
1. Reopen the IAM sign-in URL in a private window.
2. Sign in with:
- **IAM user name:** `user-2`
- **Password:** `Lab-Password2`

#### Test Amazon EC2 Access
1. Choose **Services** → **EC2**.
2. In the left pane, choose **Instances**.  
- **Expected:** user-2 can view instances.
3. If no instances are visible:
- Change Region to the one noted earlier (e.g., N. Virginia).
4. Select an instance → **Instance state** → **Stop instance** → **Stop**.  
- **Expected:** Error — *not authorized to perform this operation* (read-only policy).

#### Test Amazon S3 Access
1. Choose **Services** → **S3**.
2. **Expected:** Error — *You don’t have permissions to list buckets.*

#### Sign Out
1. In the upper-right corner, choose **user-2** → **Sign Out**.

---

### Task 3.4: Test user-3 Permissions
1. Reopen the IAM sign-in URL in a private window.
2. Sign in with:
- **IAM user name:** `user-3`
- **Password:** `Lab-Password3`

#### Test Amazon EC2 Access
1. Choose **Services** → **EC2**.
2. In the left pane, choose **Instances**.  
- **Expected:** EC2 instances are visible.
3. If not visible, confirm correct Region.
4. Select an instance → **Instance state** → **Stop instance** → **Stop**.  
- **Expected:** Action succeeds; instance state changes to **Stopping**.

#### Close the private browser window.

---

## End the Lab
1. At the top of the page, choose **End Lab**.
2. Choose **Yes**.
3. A message appears:  
**“Ended AWS Lab Successfully.”**

---

**Lab Complete**
