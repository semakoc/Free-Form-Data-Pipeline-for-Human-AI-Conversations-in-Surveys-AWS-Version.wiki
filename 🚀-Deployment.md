# 🚀 AWS Deployment Guide

This page walks through the complete deployment process for the Free-Form Chatbot Pipeline on AWS EC2, including environment configuration and secure public access.

---

### 1. Launch an EC2 Instance
Recommended Configuration
- **Instance Type:** t2.medium or higher  
- **Operating System:** Amazon Linux 2 or Ubuntu 20.04+  
- **Storage:** 20 GB minimum  
- **Security Group:**
  - Allow SSH (Port 22) from your IP
  - Do NOT open Port 5000 publicly if using Cloudflare Tunnel

### 2. Connect to Your Instance
```ssh -i your-key.pem ec2-user@your-ec2-public-ip```

### 3. Install Dependencies
```sudo yum update -y```
```sudo yum install python3 pip -y```

### 4. Install Python Packages
```pip install flask flask-cors boto3 openai```

### 5. Clone the Repository
```git clone https://github.com/lypsychlab/qualtrics-multiround-chatbot-integration.git```
```cd moral-dilemma-chat```

### 6. Configure API Key
In chatbot.py:
  Move to line 19 --> **client = OpenAI(api_key="...")**
  Replace "..." with your unique OpenAI API key

### 7. Start the Flask server locally (Run the app)
```python3 chatbot.py```
