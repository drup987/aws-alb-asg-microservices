# AWS Application Load Balancer & Auto Scaling Group Microservices Deployment

Welcome to the complete, step-by-step documentation for deploying a multi-service web application on AWS using **Application Load Balancer (ALB)**, **Auto Scaling Groups (ASG)**, **Launch Templates**, **Target Groups**, and **Path-Based Routing**.

---

## 🏛️ System Architecture

![AWS Architecture Diagram](/images/aws_architecture_diagram.jpg)

### 📊 Architecture Overview
- **VPC & High Availability**: Deployed across **4 Availability Zones** (`us-east-1a`, `us-east-1b`, `us-east-1c`, `us-east-1d`).
- **Application Load Balancer**: Single public-facing entry point on HTTP Port 80.
- **Path-Based Routing**:
  - `http://<ALB-DNS>/` ➡️ Routes to **`Home-TG`** ➡️ **`Home-ASG`** (Home Microservice)
  - `http://<ALB-DNS>/mobile/` ➡️ Routes to **`Mobile-TG`** ➡️ **`Mobile-ASG`** (Mobile Microservice)
  - `http://<ALB-DNS>/laptop/` ➡️ Routes to **`Laptop-TG`** ➡️ **`Laptop-ASG`** (Laptop Microservice)
- **Auto Scaling & Elasticity**:
  - **Laptop-ASG**: Target Tracking CPU Scaling Policy (Triggers scale-out at 50% CPU utilization).
  - **Mobile-ASG**: Scheduled Scaling Policy for peak hours.
  - **Home-ASG**: Static Auto Scaling Group.

---

## 🚀 Master Step-by-Step Implementation Guide

---

### Step 1: Security Group Setup (`server-SG`)

We create a single security group (`server-SG`) to be used by the Application Load Balancer and EC2 instances.

#### 1.1 Create Security Group & Define Inbound Rules
Navigate to **EC2 ➡️ Network & Security ➡️ Security Groups ➡️ Create security group**.
* **Security Group Name**: `server-SG`
* **Inbound Rules**:
  * **Rule 1**: Type: `HTTP`, Port: `80`, Source: `Anywhere-IPv4` (`0.0.0.0/0`)
  * **Rule 2**: Type: `SSH`, Port: `22`, Source: `Anywhere-IPv4` (`0.0.0.0/0`)
  * **Rule 3**: Custom TCP, Port: `8`, Source: `Anywhere-IPv4` (`0.0.0.0/0`)

![Create Security Group](/images/created%20SG%20for%20home-%20allow%2080,22,8.png)

#### 1.2 Confirm Security Group Assignment
Ensure `server-SG` is attached to all upcoming EC2 Launch Templates and Load Balancer.

![Security Group Review](/images/same%20SG.png)

---

### Step 2: AMIs & Launch Templates Creation

Launch Templates allow us to configure AMI, instance type (`t3.micro`), security group, and User Data bash scripts.

#### 2.1 Launch Templates Dashboard
Navigate to **EC2 ➡️ Instances ➡️ Launch Templates**.

![Launch Templates Dashboard](/images/create%20launch%20template.png)

#### 2.2 Create AMI for Home Server
Create an Amazon Machine Image (AMI) for the Home baseline configuration.

![Home AMI](/images/AMI%20created-home.png)

#### 2.3 Create Home Launch Template (`Home-LT`)
Configure `Home-LT` with Amazon Linux 2023 AMI and `server-SG`.

![Home Launch Template](/images/create%20home%20LT.png)

#### 2.4 Add User Data Script for Home
In **Advanced Details ➡️ User Data**, paste the Home bootstrap script:

```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>This is Home page $(hostname -f)</h1>" > /var/www/html/index.html
```

![Home User Data Script](/images/adding%20user%20data%20script%20for%20home.png)

#### 2.5 Create Mobile AMI & Launch Template (`Mobile-LT`)
Select Amazon Linux AMI for the Mobile service.

![Mobile AMI](/images/Amazon%20AMI-mobile.png)

Create `Mobile-LT`:

![Mobile Launch Template](/images/create%20mobile%20LT.png)

#### 2.6 Add User Data Script for Mobile
In **User Data**, paste the Mobile bootstrap script:

```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo mkdir -p /var/www/html/mobile
echo "<h1>This is mobile page $(hostname -f)</h1>" > /var/www/html/mobile/index.html
```

![Mobile User Data Script](/images/data%20Script%20for%20mobile.png)

#### 2.7 Create Laptop Launch Template (`Laptop-LT`)
Create `Laptop-LT` for the Laptop service.

![Laptop Launch Template](/images/3rd%20LT%20for%20Laptop%20server.png)

#### 2.8 Add User Data Script for Laptop
In **User Data**, paste the Laptop bootstrap script:

```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo mkdir -p /var/www/html/laptop
echo "<h1>This is laptop page $(hostname -f)</h1>" > /var/www/html/laptop/index.html
```

![Laptop User Data Script](/images/Data%20script%20for%20Laptop%20server.png)

#### 2.9 Review Laptop Launch Template Summary
Verify instance type (`t3.micro`), security group, and AMI.

![Laptop Template Summary](/images/laptop%20server%20summery.png)

#### 2.10 Launch Templates Created Overview
Verify all 3 Launch Templates (`Home-LT`, `Mobile-LT`, `Laptop-LT`) are successfully created.

![3 Launch Templates Created](/images/3%20LT%20created.png)

---

### Step 3: Target Groups & Custom Health Checks

Target Groups route traffic from Load Balancer to EC2 instances and perform periodic health checks.

#### 3.1 Create Target Group Wizard
Navigate to **EC2 ➡️ Load Balancing ➡️ Target Groups ➡️ Create target group**. Choose Target type: **Instances**.

![Creating Target Groups](/images/creating%20target%20groups%20for%20all.png)

#### 3.2 Create Home Target Group (`Home-TG`)
* Protocol: `HTTP`, Port: `80`
* Health Check Path: `/`

![Creating Home Target Group](/images/creating%20TG%20for%20home.png)
![Created Home Target Group](/images/created%20target%20for%20home.png)

#### 3.3 Configure Laptop Target Group Health Check Path (`Laptop-TG`)
Set custom Health Check Path to `/laptop/` (since `index.html` exists under `/var/www/html/laptop/`).

![Laptop Health Check Path](/images/healt%20check%20for%20laptop%20.png)

#### 3.4 Target Groups Summary Dashboard
Verify all 3 Target Groups (`Home-TG`, `Mobile-TG`, `Laptop-TG`) are created on Port 80 HTTP.

![Target Groups Console Overview](/images/TG%20created.png)

---

### Step 4: Application Load Balancer Creation (`Application-LB`)

#### 4.1 Select Application Load Balancer
Navigate to **EC2 ➡️ Load Balancing ➡️ Load Balancers ➡️ Create load balancer** and choose **Application Load Balancer**.

![Select Application Load Balancer](/images/selectingApplication%20Load%20Balnvcer.png)

#### 4.2 Configure Basic Settings & Availability Zones
* **Load Balancer Name**: `Application-LB`
* **Scheme**: Internet-facing
* **IP Address Type**: IPv4
* **Network Mapping**: Select VPC and **4 Availability Zones** (`us-east-1a`, `us-east-1b`, `us-east-1c`, `us-east-1d`).
* **Security Group**: `server-SG`

![Configuring Application Load Balancer](/images/creating%20Load%20balancer.png)

#### 4.3 Load Balancers Dashboard
View Load Balancers list in AWS Console.

![Load Balancers Dashboard](/images/LB.png)

#### 4.4 Load Balancer Provisioning & Details View
Verify ALB Status transitions from `Provisioning` to `Active`.

![Load Balancer Active Overview](/images/created%20LB.png)

#### 4.5 Copy Load Balancer DNS Name
Copy the ALB DNS Name: `Application-LB-335815576.us-east-1.elb.amazonaws.com`.

![Copy ALB DNS Name](/images/copy%20DNS%20name.png)

---

### Step 5: Listener Rules & Path-Based Routing

Configure path-based routing rules on HTTP:80 Listener.

#### 5.1 Open HTTP:80 Listener Rules
Select `Application-LB` ➡️ **Listeners and rules** ➡️ **Manage rules** ➡️ **Add rule**.

![Add Listener Rule Menu](/images/adding%20Listner%20Rules.png)

#### 5.2 Set Default Action to `Home-TG`
Configure Default Action: Forward requests to `Home-TG` (100%).

![Select Home for Default Routing](/images/for%20raouting%20select%20Home.png)

#### 5.3 Add New Path Rule
Click **Add rule** to configure path conditions.

![Add Rule Button](/images/Add%20rule.png)

#### 5.4 Configure Mobile Path Rule (`/mobile/*`)
Set Path condition = `/mobile/*`.

![Add Mobile Path Rule](/images/adding%20rulesfor%20Mobile.png)

Set Action: Forward to `Mobile-TG`.

![Select Mobile Target Group Action](/images/select%20action%20to%20mobile-tg.png)

Set Priority = `1`.

![Set Mobile Rule Priority 1](/images/select%20priority%20to%201.png)

#### 5.5 Configure Laptop Path Rule (`/laptop/*`)
Set Path condition = `/laptop/*`.

![Add Laptop Path Rule](/images/adding%20rule%20for%20laptop.png)

Set Action: Forward to `Laptop-TG`.

![Select Laptop Target Group Action](/images/action%20for%20laptop.png)

Set Priority = `2`.

![Set Laptop Rule Priority 2](/images/priority%20to%202.png)

#### 5.6 Final Listener Rules Summary
Verify listener rules summary: Priority 1 (`/mobile/*` ➡️ `Mobile-TG`), Priority 2 (`/laptop/*` ➡️ `Laptop-TG`), Default (`*` ➡️ `Home-TG`).

![All Rules Attached to Load Balancer](/images/all%203%20attach%20to%20there%20Load%20banlancer.png)

---

### Step 6: Auto Scaling Groups (ASG) Setup

Create 3 Auto Scaling Groups spanning 4 Availability Zones.

#### 6.1 Create Auto Scaling Group Wizard
Navigate to **EC2 ➡️ Auto Scaling ➡️ Auto Scaling Groups ➡️ Create Auto Scaling group**.

![Create ASG Wizard](/images/create%20ASG.png)

#### 6.2 Create Home Auto Scaling Group (`Home-ASG`)
Select Launch Template `Home-LT`.

![Create Home ASG](/images/create%20ASG%20for%20home.png)

Select 4 Availability Zones (`us-east-1a`, `us-east-1b`, `us-east-1c`, `us-east-1d`).

![Home ASG in 4 AZs](/images/home%20srever%20in%20%204%20diffrent%20Azs.png)

Set Capacity: Desired = `1`, Minimum = `1`, Maximum = `2`.

![Home ASG Capacity Counts](/images/giving%20desired,%20minm,%20maxm%20count%20for%20homr.png)

Configure SNS Topic Notification for Home ASG.

![Home ASG SNS Notification](/images/created%20notification%20SNS%20for%20home.png)

#### 6.3 Create Mobile Auto Scaling Group (`Mobile-ASG`)
Select Launch Template `Mobile-LT`.

![Create Mobile ASG](/images/create%20ASG%20for%20mobile.png)

Select 4 Availability Zones for Mobile ASG.

![Mobile ASG Subnets Selection](/images/Azs%20for%20mobile.png)

Configure Scheduled Scaling for Mobile ASG.

![Mobile ASG Scheduling Menu](/images/for%20making%20Mobile%20ASG%20schedule.png)
![Mobile ASG Cron Scheduling Details](/images/scheduling%20detail.png)

#### 6.4 Create Laptop Auto Scaling Group (`Laptop-ASG`)
Select Launch Template `Laptop-LT`.

![Creating Laptop ASG](/images/creating%20ASG%20for%20Laptop.png)

Select 4 Availability Zones for Laptop ASG.

![Selecting 4 AZs for Laptop ASG](/images/Selecting%204%20azs%20for%20Laptop-ASG.png)
![Selecting Laptop ASG Target Group](/images/selecting%20Laptop%20ASG%20.png)

Set Capacity: Desired = `2`, Minimum = `2`, Maximum = `4`.

![Laptop ASG Capacity Settings](/images/since%20it%20is%20static%20ASG%20select%20same%20which%20is%202%20for%20laptop.png)

Configure Target Tracking CPU Utilization Scaling Policy:
* **Metric type**: Average CPU utilization
* **Target value**: `50%`
* **Instance warmup**: `300 seconds`

![Laptop Target Tracking Policy](/images/adding%20details%20for%20scheduling.png)

Configure SNS Notifications for Laptop ASG.

![Laptop ASG SNS Notification](/images/SNS%20for%20Laptop%20ASG.png)

#### 6.5 Review Subnets & Attach ASG to Load Balancer
Review subnet selections across all Availability Zones.

![Selecting All AZs](/images/selecting%20all%20AZs%20which%20selcted%20eariler.png)

Edit ASGs to attach to ALB Target Groups (`Home-TG`, `Mobile-TG`, `Laptop-TG`).

![Attaching ASG to Load Balancer Target Groups](/images/editing%20for%20attaching%20ASG%20to%20LB.png)
![Update Auto Scaling Group](/images/then%20update.png)

#### 6.6 All Auto Scaling Groups Created Summary
Verify all 3 Auto Scaling Groups (`Laptop-ASG`, `Mobile-ASG`, `Home-ASG`) are active and reporting **Healthy** instance status.

![All 3 ASG Created Summary](/images/create%20all%203%20ASG.png)

---

### Step 7: Testing & Verification

1. Copy Load Balancer DNS Name:  
   `http://application-lb-335815576.us-east-1.elb.amazonaws.com`

2. Open browser and test endpoints:

* **Home Endpoint**: `http://application-lb-335815576.us-east-1.elb.amazonaws.com/`  
  👉 **Expected Output**: `This is Home page ip-172-31-xx-xx`

* **Mobile Endpoint**: `http://application-lb-335815576.us-east-1.elb.amazonaws.com/mobile/`  
  👉 **Expected Output**: `This is mobile page ip-172-31-xx-xx`

* **Laptop Endpoint**: `http://application-lb-335815576.us-east-1.elb.amazonaws.com/laptop/`  
  👉 **Expected Output**: `This is laptop page ip-172-31-xx-xx`

---

## 🔧 Troubleshooting Guide

### 1. `ERR_CONNECTION_TIMED_OUT` (Fixing Security Group)
* **Problem**: ALB DNS times out in browser.
* **Root Cause**: Inbound HTTP (Port 80) in `server-SG` was set to `Custom` pointing to its own SG ID instead of public internet `0.0.0.0/0`.
* **Fix**: Edit Inbound Rules of `server-SG`, delete restricted rule, add HTTP (Port 80) with Source set to `Anywhere-IPv4` (`0.0.0.0/0`).

### 2. User Data Script `<h1` Tag Typo
* **Problem**: Browser displays directory index `Index of /laptop` or blank page.
* **Root Cause**: Script contained `<h1 This is...` missing closing `>` bracket.
* **Fix**: Update Launch Template user data string to `<h1>This is laptop page $(hostname -f)</h1>`.

---

