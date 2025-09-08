# IAM (Identity Access Management)

---

- Users are for long-term credentials

- Roles are short terms credentials via STS

  - EC2 Instance Roles

  - Service Roles

  - Cross Account Roles

- IAM Policies are for granting/denying access to resources
  - Policies are JSON documents that define permissions
  - Can be attached to users, groups, or roles
  - IAM policies are of 3 types
    - AWS Managed Policies
    - Customer Managed Policies
    - Inline Policies
  - IAM policies can be assigned to resources called resource based policies
  - IAM policies include Effect, Action, Resource, Condition and policies variables.
  - Explicit deny have precedence over Allow
  - Use NotAction can be used to deny all actions except the ones specified
  
  ```json
    {
        "version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "NotAction": [
                    "iam:*",
                    "organization:*",
                    "account:*"
                ],
                "Resource": "*"
            },
            {
                "Effect": "Allow",
                "Action": [
                    "iam:CreateServiceLinkedRoles",
                    "iam:DeleteServiceLinkedRoles",
                    "iam:ListRoles",
                    "organization:DescribeOrganization",
                    "account:ListRegions"
                ],
                "Resource": "*"
            }
        ]
    }
    ```

   **Note: How NotAction is used to deny action on IAM, Organization and account resources.**

- IAM Policies Conditions
  
  ```json
    "Condition": { "{Condition-Operator}": {"{Condition-Key}": "{Condition-Value}" } }
  ```
  
  - Operators:
    - String Based - StringEquals, StringNotEquals, StringLike
    - Numeric Based - NumericEquals, NumericNotEquals, NumericLessThan, NumericGreaterThan
    - Date Based - DateEquals, DateNotEquals, DateLessThan, DateGreaterThan
    - Boolean Based - Bool
    - IPAddress - IpAddress, NotIpAddress
    - Null
- IAM Variables:
  - ${aws:username}
  - ${aws:userid}
  - ${aws:CurrentTime}
  - ${ec2:sourceInstanceArn}
  - ${aws:SourceIp} and many more
  - ${s3:prefix}
  - ${s3:bucketName}
  - ${s3:objectKey}

- IAM Roles vs Resource Based Policies
  - When you assume IAM role, you give up your original permissions and adopt the permissions of the role.
  - With Resource Based Policies principal doesn't have to give up permissions.
  - Example: User from AccA need to scan dynamodb in accA and dump to S3 in AccB.
    - AccA: User has permission to scan dynamodb
    - AccB: S3 bucket has resource based policy that allows user from AccA to write to it.

- Effective Permission with SCP:-
![alt text](images/iam-scp.png)
