# AWS Academy Cloud Architecting 3 – Capstone (Detailed Steps)

## 1) Start Lab
1. Click `Start Lab`.
2. Wait until AWS indicator is green.
3. Open AWS Console.
4. Set Region: `us-east-1` (or your lab Region).

## 2) Create VPC
1. Go to `VPC` → `Your VPCs` → `Create VPC`.
2. Choose:
   - Resources: `VPC only`
   - Name: `countries-vpc`
   - IPv4 CIDR: `10.0.0.0/16`
   - IPv6 CIDR: `No IPv6 CIDR block`
   - Tenancy: `Default`
3. Click `Create VPC`.
4. Open VPC settings and enable:
   - `DNS resolution`
   - `DNS hostnames`

## 3) Create Subnets (6 total)
1. Go to `VPC` → `Subnets` → `Create subnet`.
2. Select VPC: `countries-vpc`.
3. Create:
   - `public-subnet-a` (AZ1, `10.0.1.0/24`)
   - `public-subnet-b` (AZ2, `10.0.2.0/24`)
   - `private-app-subnet-a` (AZ1, `10.0.11.0/24`)
   - `private-app-subnet-b` (AZ2, `10.0.12.0/24`)
   - `private-db-subnet-a` (AZ1, `10.0.21.0/24`)
   - `private-db-subnet-b` (AZ2, `10.0.22.0/24`)
4. Edit subnet settings for public subnets and enable:
   - `Auto-assign public IPv4`

## 4) Create and Attach IGW
1. Go to `VPC` → `Internet gateways` → `Create internet gateway`.
2. Choose:
   - Name: `countries-igw`
3. Create IGW.
4. Attach to VPC:
   - VPC: `countries-vpc`

## 5) Create Route Tables
1. Go to `VPC` → `Route tables` → `Create route table`.
2. Create:
   - `public-rt` (VPC: `countries-vpc`)
   - `private-app-rt` (VPC: `countries-vpc`)
   - `private-db-rt` (VPC: `countries-vpc`)

## 6) Configure Public Routing
1. Open `public-rt` → `Routes` → `Edit routes`.
2. Add:
   - Destination: `0.0.0.0/0`
   - Target: `Internet Gateway` → `countries-igw`
3. Save.
4. `Subnet associations` → associate:
   - `public-subnet-a`
   - `public-subnet-b`

## 7) Create NAT Gateway
1. Go to `VPC` → `NAT gateways` → `Create NAT gateway`.
2. Choose:
   - Name: `countries-nat-a`
   - Subnet: `public-subnet-a`
   - Connectivity: `Public`
   - Elastic IP: `Allocate Elastic IP`
3. Create NAT gateway.
4. Wait for status: `Available`.

## 8) Configure Private Routing
1. Open `private-app-rt` → `Routes` → `Edit routes`.
2. Add:
   - Destination: `0.0.0.0/0`
   - Target: `NAT Gateway` → `countries-nat-a`
3. Save.
4. Associate subnets to `private-app-rt`:
   - `private-app-subnet-a`
   - `private-app-subnet-b`
5. Associate subnets to `private-db-rt`:
   - `private-db-subnet-a`
   - `private-db-subnet-b`

## 9) Create Security Group: ALB-SG
1. Go to `EC2` → `Security Groups` → `Create security group`.
2. Choose:
   - Name: `ALB-SG`
   - Description: `Allow HTTP from internet to ALB`
   - VPC: `countries-vpc`
3. Inbound rules:
   - Type: `HTTP`
   - Port: `80`
   - Source: `Anywhere-IPv4 (0.0.0.0/0)`
4. Outbound: default `All traffic`.
5. Create security group.

## 10) Create Security Group: APP-SG
1. Create new security group.
2. Choose:
   - Name: `APP-SG`
   - Description: `Allow web from ALB and SSH admin`
   - VPC: `countries-vpc`
3. Inbound rules:
   - `HTTP 80` from `ALB-SG`
   - `SSH 22` from `My IP`
4. Outbound: default `All traffic`.
5. Create security group.

## 11) Create Security Group: RDS-SG
1. Create new security group.
2. Choose:
   - Name: `RDS-SG`
   - Description: `Allow MySQL from app servers only`
   - VPC: `countries-vpc`
3. Inbound rules:
   - `MySQL/Aurora 3306` from `APP-SG`
4. Outbound: default.
5. Create security group.

## 12) Create DB Subnet Group
1. Go to `RDS` → `Subnet groups` → `Create DB subnet group`.
2. Choose:
   - Name: `countries-db-subnet-group`
   - Description: `DB subnets for countries RDS`
   - VPC: `countries-vpc`
   - AZs: both used AZs
   - Subnets: `private-db-subnet-a`, `private-db-subnet-b`
3. Create subnet group.

## 13) Create Secret in Secrets Manager
1. Go to `Secrets Manager`.
2. If secret `countries/db/credentials` does **not** exist:
   - Click `Store a new secret`.
   - Secret type: `Other type of secret`
   - Add key/value pairs:
     - `username` = `admin`
     - `password` = `<db-password>`
     - `database` = `countries`
     - `host` = `placeholder`
   - Encryption key: `aws/secretsmanager`
   - Secret name: `countries/db/credentials`
   - Rotation: `Disable`
   - Click `Store`
3. If secret `countries/db/credentials` already exists:
   - Open the secret → `Retrieve secret value` → `Edit`
   - Update keys to match:
     - `username` = `admin`
     - `password` = `<db-password>`
     - `database` = `countries`
     - `host` = `placeholder` (replace with RDS endpoint in Step 15)
   - Save as `new secret version`
4. Keep the same secret name `countries/db/credentials` (do not create a different name).

## 14) Create RDS MySQL
1. Go to `RDS` → `Databases` → `Create database`.
2. Choose:
   - Engine: `MySQL`
   - Template: `Free tier` or `Dev/Test`
   - DB identifier: `countries-db`
   - Master username: `admin`
   - Master password: same as secret
   - DB instance class: `db.t3.micro` (or lab-allowed micro)
   - Storage: `20 GiB`, `gp2/gp3`
   - VPC: `countries-vpc`
   - DB subnet group: `countries-db-subnet-group`
   - Public access: `No`
   - Security group: `RDS-SG`
   - Initial DB name: `countries`
   - Backup retention: `1 day`
   - Deletion protection: `Off`
3. Create database.
4. Wait for status: `Available`.
5. Copy RDS endpoint.

## 15) Update Secret Host
1. Open secret `countries/db/credentials`.
2. Retrieve secret value and edit.
3. Set `host` = RDS endpoint.
4. Save new version.

## 16) Configure IAM Role for EC2
1. Go to `IAM` → `Roles`.
2. Open role used by launch template (or create one).
3. Attach this inline policy (replace placeholders):

```json
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Sid": "ReadDbSecret",
         "Effect": "Allow",
         "Action": [
            "secretsmanager:GetSecretValue",
            "secretsmanager:DescribeSecret"
         ],
         "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:countries/db/credentials-*"
      }
   ]
}
```

4. Save role.

Optional trust policy if creating a new EC2 role:

```json
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Effect": "Allow",
         "Principal": {
            "Service": "ec2.amazonaws.com"
         },
         "Action": "sts:AssumeRole"
      }
   ]
}
```

## 17) Create Target Group
1. Go to `EC2` → `Target Groups` → `Create target group`.
2. Choose:
   - Target type: `Instances`
   - Name: `countries-app-tg`
   - Protocol: `HTTP`
   - Port: `80`
   - VPC: `countries-vpc`
   - Health check path: `/index.php`
3. Create target group.

## 18) Create ALB
1. Go to `EC2` → `Load Balancers` → `Create Load Balancer` → `Application Load Balancer`.
2. Choose:
   - Name: `countries-alb`
   - Scheme: `Internet-facing`
   - IP type: `IPv4`
   - VPC: `countries-vpc`
   - Subnets: `public-subnet-a`, `public-subnet-b`
   - Security group: `ALB-SG`
   - Listener: `HTTP:80`
   - Default action: forward to `countries-app-tg`
3. Create ALB.

## 19) Create Launch Template
1. Go to `EC2` → `Launch Templates`.
2. Click `Create launch template`.
3. Set:
   - Launch template name: `countries-lt`
   - Version description: `v1`
   - Auto Scaling guidance: enabled
4. In `Launch template content`, set:
    - AMI: `Amazon Linux 2023`
    - Instance type: `t2.micro`
    - Key pair: `Don't include in launch template` (or your key pair only if your lab requires SSH key)
    - Network settings:
       - Subnet: `Don't include in launch template`
       - Security groups: `Inventory-App` (or your app SG if named differently)
    - Advanced details:
       - IAM instance profile: `Inventory-App-Role`
5. In `Advanced details` → `User data`, use this script:

```bash
#!/bin/bash -ex
dnf -y update
dnf -y install httpd unzip php8.2 mariadb105-server php-mysqli

cd /var/www/html/
wget https://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip
unzip -o aws.zip -d /var/www/html
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/22-lab-Capstone-project/s3/Example.zip
unzip -o Example.zip

systemctl enable httpd
systemctl start httpd

chown -R ec2-user:ec2-user /var/www/html
```

6. Click `Create launch template`.
7. In Step 20 ASG, select launch template `countries-lt` and version `1` (or latest).
8. If instance bootstrapping fails, check logs on instance:
    - `/var/log/cloud-init-output.log`
    - `/var/log/cloud-init.log`

## 20) Create ASG
1. Go to `EC2` → `Auto Scaling Groups` → `Create Auto Scaling group`.
2. Choose:
   - Name: `countries-app-asg`
   - Launch template: `countries-lt` (version `1` or latest)
   - VPC: `countries-vpc`
   - Subnets: `private-app-subnet-a`, `private-app-subnet-b`
   - Attach existing load balancer target group: `countries-app-tg`
   - Health checks: `EC2` + `ELB`
   - Desired: `2`
   - Min: `2`
   - Max: `4`
   - Scaling policy: `Target tracking`
   - Metric: `Average CPU utilization`
   - Target value: `50`
3. Create ASG.

## 21) Verify Targets
1. Open `Target Groups` → `countries-app-tg` → `Targets`.
2. Wait until at least 2 instances show `healthy`.

## 22) Import SQL Dump
1. Open `CloudShell` in Region `us-east-1`.
2. Click `Create a VPC environment` and choose:
   - Name: `countries-vpc-env`
   - VPC: your project VPC (for example `countries-vpc`)
   - Subnet: private app subnet (or any subnet that can reach RDS)
   - Security group: app security group (for example `Inventory-App` or `APP-SG`)
3. In the new VPC CloudShell tab, install mysql client:
   - `sudo dnf -y install mariadb105`
4. Upload `Countrydatadump.sql` into CloudShell (`Actions` → `Upload file`).
5. Pull DB connection values from Secrets Manager:
   - `SECRET_JSON=$(aws secretsmanager get-secret-value --secret-id countries/db/credentials --query SecretString --output text)`
   - `DB_HOST=$(echo "$SECRET_JSON" | jq -r .host)`
   - `DB_USER=$(echo "$SECRET_JSON" | jq -r .username)`
   - `DB_PASS=$(echo "$SECRET_JSON" | jq -r .password)`
   - `DB_NAME=$(echo "$SECRET_JSON" | jq -r .database)`
6. Import the dump:
   - `mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" < Countrydatadump.sql`
7. Verify import:
   - `mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" -e "use $DB_NAME; show tables;"`

## 23) Test Application
1. Copy ALB DNS from `EC2` → `Load Balancers`.
2. Open DNS in browser.
3. Confirm homepage loads.
4. Open query page.
5. Run all queries and confirm data returns.

## 24) Validate Security + HA
1. Confirm app instances are in private subnets and no public IP.
2. Confirm RDS public access is `No`.
3. Confirm `RDS-SG` allows `3306` only from `APP-SG`.
4. Confirm ALB uses 2 public subnets.
5. Confirm ASG uses 2 private app subnets.
6. Confirm secret `countries/db/credentials` is used.

## 25) Submit
1. Click `Submit` in lab page.
2. Confirm submission.
3. Check Grades panel.
