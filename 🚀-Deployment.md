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
SSH lets you remotely control your EC2 instance from your terminal. Before you start, grab two things:
- **Your .pem key file** — downloaded when you created the instance
- **Your public IP** — found in AWS Console → EC2 → Instances → click your instance → Public IPv4 address

Then connect:

```ssh -i your-key.pem ec2-user@your-ec2-public-ip```

Toubleshooting:
Open your terminal, navigate to your .pem file and change its permissions:

```cd ~/Downloads```

```chmod 400 your-key.pem```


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

---
# Parallel Screen use
We recommend using _screen_ to keep the chatbot and Cloudflare tunnel running in separate terminal sessions.

### Step-by-Step Setup
### 1. Start the Flask App in One Screen
Start the Cloudflare Tunnel in Another Screen
```screen -s chatbot (screen name)```
```python 3 chatbot.py```

Then, press Ctrl+A, then D to detach from the screen and return to the home terminal

### 2. Start the Cloudflare Tunnel in Another Screen
```screen -S tunnel```
```cloudflared tunnel --url http://localhost:5000 #Command to create tunnel```
  
This will generate a temporary URL like this:
"moral-walrus-sunset.trycloudflare.com"

**These are some useful commands to navigate in and out of your screens**
- screen -ls            # list screens
- screen -r chatbot     # reattach chatbot
- screen -r tunnel      # reattach tunnel

Using screens allows for the tunnel and the Flask app to run continuously within one instance window. 

---

# Cloudflare Tunnel Creation
Using a temporary Cloudflare tunnel allows the Flask app to be accessed publicly via a generated URL. A **new tunnel is created each time the command is run**, and a **new URL is assigned**.
- A new tunnel must be created each time the EC2 instance is restarted.
- However, if the instance remains running and the tunnel is started inside a persistent _screen_ session, the same tunnel will stay active.

**To start a temporary tunnel:**
```cloudflared tunnel --url http://localhost:5000```