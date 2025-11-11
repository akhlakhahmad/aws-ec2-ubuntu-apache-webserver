# 🌐 EC2-Based Web Server on AWS (Ubuntu + Apache)

This project demonstrates how to **launch and configure an EC2 instance** on **Amazon Web Services (AWS)** using **Ubuntu**, install and start the **Apache web server**, and host both the default Apache page and a **custom HTML webpage** titled:

> **“Welcome to My EC2 Web Server – Hosted on AWS Ubuntu using Apache”**

---

## 🧩 Project Overview

This hands-on project covers the complete setup of a simple web server hosted on AWS cloud infrastructure using EC2.

### Key Tasks
- Launch an EC2 instance with Ubuntu
- Configure a security group to allow **HTTP (port 80)** and **SSH (port 22)**
- Install and configure **Apache web server**
- Host both the **default Apache page** and a **custom webpage**

---

## ⚙️ Step-by-Step Instructions

### **1. Launch an EC2 Instance**

1. Log in to your **AWS Management Console**
2. Go to **EC2 → Instances → Launch Instance**
3. Configure:
   - **Name:** `MyUbuntuWebServer`
   - **AMI:** Ubuntu Server 24.04 LTS (Free tier eligible)
   - **Instance Type:** `t2.micro`
   - **Key Pair:** Create or use an existing key (`.pem` file)
   - **Security Group:**
     - SSH (Port 22) → Source: My IP  
     - HTTP (Port 80) → Source: Anywhere (0.0.0.0/0, ::/0)
4. Launch the instance

📸 **Screenshot:** EC2 launch summary showing instance name, AMI, and security group.

---

### **2. Connect to the EC2 Instance**

```bash
chmod 400 my-key.pem
ssh -i "my-key.pem" ubuntu@<ec2-public-ip>
