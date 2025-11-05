# Birds Application with Amazon Cognito Authentication and Authorization

This lab demonstrates how to deploy a serverless web application that uses **Amazon Cognito** for authentication and authorization. You set up the **Birds application**, host it on **Amazon S3** behind **Amazon CloudFront**, and integrate **Amazon Cognito user pools and identity pools** for secure user management and access to AWS resources such as DynamoDB.

---

## Task 1: Preparing the Lab Environment

1. Open the **AWS Cloud9 IDE** using the `Cloud9url` provided in the environment details.
2. In a local text editor, prepare the following information placeholders:

```

S3 bucket:
CloudFront distribution domain:
User pool ID:
App client ID:
Amazon Cognito domain prefix:
Identity pool ID:

````

3. In the AWS Cloud9 terminal, run the setup commands:
```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/10-lab-mod9-guided-Cognito/code.zip
unzip code.zip
cd resources
. ./setup.sh
````

4. After completion, note the **S3 bucket name** and **CloudFront distribution domain** displayed at the end of the output. Record them in your text editor.

5. Update the Birds web application configuration:

   * Open `website/scripts/config.js` in Cloud9.
   * Replace `<cloudfront-domain>` with the CloudFront domain value:

     ```javascript
     CONFIG.BASE_NODE_SERVER_STR = "https://d123456acbdef.cloudfront.net";
     ```
   * Save and close the file.

6. Upload the website to the S3 bucket:

   ```bash
   cd /home/ec2-user/environment
   aws s3 cp website s3://<s3-bucket>/ --recursive --cache-control "max-age=0"
   ```

7. Start the Node.js server:

   ```bash
   cd /home/ec2-user/environment/node_server
   npm start
   ```

   The output should indicate:

   ```
   Live on port: 8080
   ```

8. In the AWS Management Console, open **Amazon CloudFront** and verify that the distribution status is **Enabled**.

---

## Task 2: Reviewing the Birds Website

1. Open the **CloudFront distribution domain** in a browser:

   ```
   https://<cloudfront-domain>
   ```

   The Birds website home page appears.

2. Navigate to **BIRDS** to view bird images and descriptions.

3. Choose **SIGHTINGS**. The application prompts for login, indicating that authentication is not yet configured.

4. Close the browser tab and keep Cloud9 running.

---

## Task 3: Configuring the Amazon Cognito User Pool

### Task 3.1: Creating a User Pool

1. In the **Amazon Cognito** console, choose **User pools > Create user pool**.
2. Configure:

   * **Application type:** Traditional web application
   * **Application name:** `bird_app_client`
   * **Username:** Enabled
   * **Required attribute:** `email`
   * **Return URL:** `https://<cloudfront-domain>/callback.html`
3. Choose **Create**.
4. Open the new user pool and rename it to `bird_app`.
5. Record the **User pool ID**.
6. Under **Login pages**, ensure:

   * **Grant types:** Authorization code grant, Implicit grant
   * **Scopes:** Email, OpenID
7. Copy the **App client ID** and record it.
8. Under **Domain**, copy the domain prefix (e.g., `us-east-1ozkgdmcoh`) and record it.

### Task 3.2: Adding Users and Groups

1. Create two users:

   * **testuser** with password `Lab-password1$`
   * **admin** with password `Admin123$`
2. Create a group named `Administrators`.
3. Add `admin` to the `Administrators` group.

---

## Task 4: Updating the Application to Use the User Pool

1. In the Cloud9 terminal, stop the Node.js server with `Ctrl+C`.

2. Open `website/scripts/config.js`.

3. Uncomment and update the following lines:

   ```javascript
   CONFIG.COGNITO_DOMAIN_STR = "us-east-1ozkgdmcoh";
   CONFIG.COGNITO_USER_POOL_ID_STR = "us-east-1_AAAA1111";
   CONFIG.COGNITO_USER_POOL_CLIENT_ID_STR = "1a1a1a12b2b2b2b3c3c3c3c";
   CONFIG.CLOUDFRONT_DISTRO_STR = "d123456acbdef";
   ```

4. Save the file.

5. Re-upload the website:

   ```bash
   cd /home/ec2-user/environment
   aws s3 cp website s3://<s3-bucket>/ --recursive --cache-control "max-age=0"
   ```

6. Update the Node.js server configuration:

   ```bash
   cd /home/ec2-user/environment/node_server
   cp package2.json package.json
   cp libs/mw2.js libs/mw.js
   ```

7. Edit `package.json` and update the start command:

   ```json
   "start": "REGION_STR=us-east-1 USER_POOL_ID_STR=us-east-1_AAAA1111 node index.js"
   ```

---

## Task 5: Testing User Pool Integration

1. Start the Node.js server:

   ```bash
   npm start
   ```
2. Open the **CloudFront domain** in a browser.
3. Choose **SIGHTINGS**, then **LOGIN**.
4. Log in using:

   ```
   Username: testuser
   Password: Lab-password1$
   ```

   After login, bird sightings are displayed.
5. Choose **SITEADMIN**, then **ADMIN LOGIN**.
6. Log in with:

   ```
   Username: admin
   Password: Admin123$
   ```

   The **Admin page under construction** message appears.

This confirms the user pool integration and role-based access control are functioning.

---

## Task 6: Configuring the Identity Pool

1. In **Amazon Cognito**, open **Identity pools**.
2. Choose the identity pool named `bird_app_id_pool`.
3. Record the **Identity pool ID**.
4. Under **User access**, add an identity provider:

   * **Provider:** Amazon Cognito user pool
   * **User pool ID:** `bird_app`
   * **App client ID:** `bird_app_client`
5. Save changes.

The default authenticated IAM role is applied to users after successful login.

---

## Task 7: Updating the Application to Use the Identity Pool

1. Stop the Node.js server (`Ctrl+C`).
2. Open `website/scripts/config.js`.
3. Uncomment and update the last line with the identity pool ID:

   ```javascript
   CONFIG.COGNITO_IDENTITY_POOL_ID_STR = "us-east-1:12345678-abcd-90ef-ghij-1234567890ab";
   ```
4. Open `website/scripts/auth.js`.
5. Locate and update the user pool ID reference:

   ```javascript
   AWS.config.credentials = new AWS.CognitoIdentityCredentials({
     IdentityPoolId : CONFIG.COGNITO_IDENTITY_POOL_ID_STR,
     Logins : {
       "cognito-idp.us-east-1.amazonaws.com/us-east-1_AAAA1111": token_str_or_null
     }
   });
   ```
6. Save both files.
7. Re-upload the website:

   ```bash
   cd /home/ec2-user/environment
   aws s3 cp website s3://<s3-bucket>/ --recursive --cache-control "max-age=0"
   ```
8. Restart the Node.js server:

   ```bash
   cd /home/ec2-user/environment/node_server
   npm start
   ```

---

## Task 8: Testing the Identity Pool Integration

1. Open the **Birds application** via the CloudFront domain.
2. Choose **HOME**, then **REPORT**.
3. Log in using the **admin** credentials.
4. Choose **VALIDATE MY TEMPORARY AWS CREDENTIALS**.

The message confirms successful authorization:

```
Your temporary AWS credentials have been configured.
Connecting to DynamoDB Table..BirdSightings
Your DynamoDB Table has 0 rows.
```

This demonstrates that authenticated users receive temporary AWS credentials from the **Amazon Cognito identity pool**, enabling secure, role-based access to AWS resources such as **Amazon DynamoDB**.

---

**End of Lab: Cognito-Integrated Birds Application**
