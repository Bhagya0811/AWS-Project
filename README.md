# 🚀 AWS Streamlit Deployment Guide

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python) ![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20ALB%20%7C%20ASG-orange?style=for-the-badge&logo=amazon-aws) ![Streamlit](https://img.shields.io/badge/Streamlit-1.0%2B-red?style=for-the-badge&logo=streamlit) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-blue?style=for-the-badge&logo=pandas) ![Code%20style](https://img.shields.io/badge/Code%20style-Black-black?style=for-the-badge) ![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📌 Overview

This project demonstrates how to deploy a scalable **Streamlit application** on **AWS EC2** with advanced cloud infrastructure. Deploy a Streamlit app on AWS EC2 with Auto Scaling, Load Balancer (ALB), and Custom VPC for a production-grade, highly available web application.

## 🎯 Key Features

- 📊 **Interactive Dashboard** - Student Performance EDA Dashboard with real-time data analysis
- ☁️ **AWS Integration** - Full deployment on AWS EC2 with managed infrastructure
- 🔄 **Auto Scaling** - Automatically handles traffic spikes with AWS Auto Scaling Groups
- 🎯 **Load Balancing** - Application Load Balancer for distributed traffic management
- 🔐 **Custom VPC** - Isolated network environment with security groups for enhanced security
- 📈 **Scalability** - Production-ready deployment with high availability
- 🔒 **HTTPS Support** - Optional SSL/TLS certificate integration for secure access
- 📊 **EDA Analysis** - Comprehensive exploratory data analysis on student performance factors

## 📦 Technologies Used

### Languages & Frameworks
- **Python** - Primary programming language
- **Streamlit** - Web application framework
- **Jupyter Notebook** - Data exploration and analysis

### Data Processing & Analysis
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Plotly** - Interactive visualizations

### Cloud Infrastructure
- **AWS EC2** - Elastic compute cloud instances
- **AWS Auto Scaling Groups** - Automatic instance scaling
- **AWS Application Load Balancer (ALB)** - Traffic distribution
- **AWS VPC** - Virtual Private Cloud networking
- **AWS Security Groups** - Firewall rules

### Additional Tools
- **Git/GitHub** - Version control
- **AWS CLI** - Command-line interface for AWS
- **PowerShell/Bash** - Shell scripting

## 📂 Project Structure

```
AWS-project1/
├── app.py                          # Main Streamlit application
├── data_inspection.py              # Data exploration utilities
├── requirements.txt                # Python dependencies
├── StudentPerformanceFactors.csv   # Dataset
├── Project Architecture.png        # Architecture diagram
├── Data-inspection.ipynb          # Jupyter notebook for EDA
└── .ipynb_checkpoints/            # Jupyter checkpoints
```

## 🚀 Installation & Setup

### Prerequisites

- ✅ AWS Account (Sign up [here](https://aws.amazon.com/free/))
- ✅ Python 3.8+ installed locally
- ✅ Git and basic CLI knowledge (PowerShell/Bash)
- ✅ Streamlit Application Files (app.py, requirements.txt, dataset)
- ✅ AWS CLI configured with credentials

### Step 1: Prepare Your Streamlit App Locally

```bash
# Clone or navigate to your project directory
git clone <your-repo-url>
cd AWS-project1

# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Test app locally
streamlit run app.py
```

### requirements.txt Example

```
streamlit>=1.0
pandas>=1.3
numpy>=1.21
matplotlib>=3.4
seaborn>=0.11
plotly>=5.0
```

### Step 2: Set Up AWS Infrastructure

#### 🔹 A. Create a Custom VPC

Go to **VPC Console** → **Your VPCs** → **Create VPC**

**Configure:**
- Name: `streamlit-vpc`
- IPv4 CIDR: `10.0.0.0/16`
- Tenancy: Default

#### 🔹 B. Configure Subnets

Create 2 public subnets (different AZs for high availability):

**Subnet 1:**
- Name: `streamlit-subnet-1`
- CIDR: `10.0.1.0/24`
- Availability Zone: `us-east-1a`
- Enable auto-assign public IPv4

**Subnet 2:**
- Name: `streamlit-subnet-2`
- CIDR: `10.0.2.0/24`
- Availability Zone: `us-east-1b`
- Enable auto-assign public IPv4

#### 🔹 C. Set Up Security Groups

**For EC2 Instances:**
- Allow SSH (port 22) from your IP
- Allow HTTP (port 8501) from the ALB security group

**For Application Load Balancer (ALB):**
- Allow HTTP (port 80) from `0.0.0.0/0`
- Allow HTTPS (port 443) from `0.0.0.0/0` (if using SSL)

### Step 3: Deploy Streamlit on EC2

#### 🔹 A. Launch Template

Go to **EC2** → **Launch Templates** → **Create launch template**

**Configure:**
- Name: `streamlit-template`
- AMI: Amazon Linux 2
- Instance Type: `t2.micro` (free tier)
- Key Pair: Create/download `.pem` file
- Security Group: EC2 security group created above

**User Data Script:**

```bash
#!/bin/bash
yum update -y
yum install -y python3 pip
pip3 install streamlit pandas numpy matplotlib seaborn plotly

mkdir -p /home/ec2-user/streamlit-app
cd /home/ec2-user/streamlit-app

# Clone your GitHub repo (replace with your repo)
git clone <your-repo-url> .

# Run Streamlit app in background
nohup streamlit run app.py --server.port=8501 --server.address=0.0.0.0 > streamlit.log 2>&1 &
```

#### 🔹 B. Auto Scaling Group (ASG)

Go to **EC2** → **Auto Scaling Groups** → **Create Auto Scaling group**

**Configure:**
- Name: `streamlit-asg`
- Launch Template: `streamlit-template`
- VPC: `streamlit-vpc`
- Subnets: Select both `streamlit-subnet-1` and `streamlit-subnet-2`
- Desired Capacity: `1`
- Min Size: `1`
- Max Size: `2`
- Health Check Type: ELB
- Health Check Grace Period: `300` seconds

**Scaling Policy:**
- Create target tracking scaling policy
- Metric: CPU Utilization
- Target Value: 50%

#### 🔹 C. Application Load Balancer (ALB)

Go to **EC2** → **Load Balancers** → **Create load balancer** → **Application Load Balancer**

**Configure:**
- Name: `streamlit-alb`
- Scheme: Internet-facing
- VPC: `streamlit-vpc`
- Subnets: Select both public subnets
- Security Group: ALB security group

**Listener:**
- Protocol: HTTP
- Port: 80
- Target Group: Create new (name: `streamlit-targets`)
  - Protocol: HTTP
  - Port: 8501
  - Health Check Path: `/`
  - Health Check Interval: 30 seconds
  - Healthy Threshold: 2
  - Unhealthy Threshold: 2

**Attach ASG to Target Group:**
- Go to Target Group → Register targets
- Select ASG instances automatically

### Step 4: Access Your Application

**Via ALB DNS:** `http://streamlit-alb-[id].us-east-1.elb.amazonaws.com`

**Via EC2 Public IP:** `http://[ec2-ip]:8501/`

## 🐞 Troubleshooting

| Issue | Solution |
|-------|----------|
| ALB shows "unhealthy" | SSH into EC2 and verify: `curl http://localhost:8501/` |
| Port 8501 already in use | Run: `pkill -f "streamlit run"` |
| SSH permission denied (Windows) | Run: `icacls key.pem /reset` |
| App not starting | Check logs: `tail -f streamlit.log` |
| High latency | Increase ASG max size or upgrade instance type |

## 🚀 Optional Enhancements

- 🔐 **HTTPS/SSL** - Add AWS Certificate Manager (ACM) SSL certificates
- 🌐 **Custom Domain** - Point a custom domain (e.g., `app.example.com`) to ALB
- 📊 **CloudWatch** - Monitor application with AWS CloudWatch
- 📝 **CI/CD** - Auto-deploy with GitHub Actions or AWS CodePipeline
- 💾 **S3 Integration** - Store datasets and backups in S3
- 📧 **Notifications** - Set up SNS alerts for scaling events

## 📊 Architecture Overview

The deployment follows a 3-tier architecture:

1. **Load Balancer Tier** - AWS Application Load Balancer (ALB)
2. **Compute Tier** - EC2 instances in Auto Scaling Group
3. **Network Tier** - Custom VPC with security groups and subnets

**Key Benefits:**
- ✅ High Availability - Multi-AZ deployment
- ✅ Scalability - Auto-scaling based on demand
- ✅ Security - Isolated VPC with firewall rules
- ✅ Fault Tolerance - Load balancer health checks
- ✅ Cost Efficiency - Pay only for resources used

## 📝 Dataset Information

**StudentPerformanceFactors.csv**
- Contains student performance metrics and demographic data
- Used for exploratory data analysis in the dashboard
- Includes visualizations for exam scores, categorical analysis, and correlations

## 📊 Dashboard Sections

1. **Distribution Analysis** - Exam scores distribution histogram
2. **Box Plot Analysis** - Performance by categorical variables
3. **Correlation Matrix** - Heatmap of numerical correlations
4. **Scatter Plots** - Multi-dimensional data exploration
5. **Filter Options** - Interactive filters for data analysis

## 📜 Final Notes

- 💰 **Cost** - Monitor AWS bill with AWS Cost Explorer
- 💾 **Backups** - Regularly backup data to S3
- 🔄 **Updates** - Keep Python packages updated
- 📈 **Monitoring** - Set up CloudWatch alarms for critical metrics
- 🔐 **Security** - Rotate API keys and credentials regularly

✨ **Congratulations!** Your Streamlit app is now live, scalable, and production-ready! 🎉

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Submit issues for bugs or suggestions
- Fork and submit pull requests
- Improve documentation and examples
- Add new features and enhancements

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Navaraja Mannepalli**
- 🔗 GitHub: [@navaraja20](https://github.com/navaraja20)
- 💼 LinkedIn: [Navaraja Mannepalli](https://linkedin.com/in/navaraja-mannepalli)
- 📧 Email: navaraja13@gmail.com

---

📌 **Last Updated:** November 2024

⭐ If you found this helpful, please consider giving it a star!
