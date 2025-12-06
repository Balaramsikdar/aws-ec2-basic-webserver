# AWS EC2 Basic Linux Server + Apache Web Server

This project demonstrates how to launch an EC2 instance, connect to it using EC2 Instance Connect, install a Linux web server (Apache), and host a simple webpage.  
This is a perfect beginner-level AWS Cloud Engineer project.

---

## 🚀 Project Steps

### 🔹 1. Launch an EC2 Instance
- Go to AWS Console → EC2 → Launch Instance
- AMI: **Amazon Linux 2**
- Instance Type: **t2.micro (Free Tier)**
- Storage: Default 8GB
- Network:
  - Auto-assign Public IP: **Enabled**
  - Security Group:
    - Allow SSH (22) → My IP
    - Allow HTTP (80) → Anywhere
- Launch instance

---

## 🔹 2. Connect using EC2 Instance Connect

EC2 → Instances → Select your instance → **Connect** → EC2 Instance Connect  
- Username: `ec2-user`

You now have Linux shell access.

---

## 🔹 3. Update system packages

```bash
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "Hello from my first EC2 Linux server!" | sudo tee /var/www/html/index.html

## 🔹 4. Test in Browser
http://13.233.131.213

You should see:

Hello from my first EC2 Linux server!

This confirms:

EC2 is running

Apache is installed

Your website is live.




