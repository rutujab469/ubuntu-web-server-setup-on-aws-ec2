# ☁️ Ubuntu Web Server Setup on AWS EC2

## 📌 Project Overview

This project demonstrates how to deploy a web server on an AWS EC2 instance using Ubuntu Linux and Nginx. It covers AWS networking configuration, including VPC, public subnet, Internet Gateway, route tables, and Security Groups.

The goal is to host a custom HTML webpage and make it accessible over the internet using the EC2 public IPv4 address.

## 🛠️ Technologies Used

- ☁️ AWS EC2
- 🐧 Ubuntu Server 24.04 LTS
- 🌐 Nginx Web Server
- 🔗 AWS VPC
- 🌍 Public Subnet
- 🚪 Internet Gateway
- 🛣️ Route Tables
- 🔒 Security Groups
- 🔑 SSH
- 💻 HTML
- 🐙 Git & GitHub

## 🏗️ Architecture

```text
                  🌍 Internet
                      |
                 HTTP (Port 80)
                      |
              🚪 Internet Gateway
                      |
                  ☁️ Public VPC
                      |
                  🌐 Public Subnet
                      |
               🖥️ AWS EC2 Instance
                  (Ubuntu Linux)
                      |
                   🌐 Nginx
                      |
               /var/www/html/
                      |
                 📄 index.html
```

## ⚙️ Project Implementation

### 1️⃣ Create a VPC
- Created a custom VPC.
- Configured IPv4 CIDR block: `10.0.0.0/16`.

### 2️⃣ Create a Public Subnet
- Created a public subnet.
- Configured subnet CIDR: `10.0.1.0/24`.
- Enabled auto-assign public IPv4.

### 3️⃣ Configure Internet Gateway
- Created an Internet Gateway.
- Attached it to the custom VPC.

### 4️⃣ Configure Route Table
- Created a public route table.
- Added a default route:
  - Destination: `0.0.0.0/0`
  - Target: Internet Gateway.
- Associated the route table with the public subnet.

### 5️⃣ Configure Security Group 🔒

Configured the following inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH 🔑 | TCP | 22 | My IP |
| HTTP 🌐 | TCP | 80 | 0.0.0.0/0 |

### 6️⃣ Launch EC2 Instance 🖥️

- Launched an Ubuntu Server 24.04 LTS EC2 instance.
- Selected the custom VPC and public subnet.
- Configured the Security Group.
- Connected to the instance using SSH and a key pair.

### 7️⃣ Install Nginx 🌐

Updated Ubuntu packages:

```bash
sudo apt update
```

Installed Nginx:

```bash
sudo apt install nginx -y
```

Started and enabled Nginx:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Verified the service:

```bash
sudo systemctl status nginx
```

### 8️⃣ Deploy Custom HTML Webpage 📄

Created the webpage:

```bash
sudo nano /var/www/html/index.html
```

Added custom HTML content and saved the file.

### 9️⃣ Access the Website 🚀

Opened the following URL in a browser:

```text
http://YOUR_PUBLIC_IP
```

The custom webpage was accessible through the EC2 public IPv4 address.

## 💻 Useful Linux Commands

| Command | Description |
|---|---|
| `sudo apt update` | 📦 Update package lists |
| `sudo apt install nginx -y` | 🌐 Install Nginx |
| `sudo systemctl start nginx` | ▶️ Start Nginx |
| `sudo systemctl enable nginx` | 🔄 Enable automatic startup |
| `sudo systemctl status nginx` | 🔍 Check Nginx status |
| `sudo systemctl restart nginx` | ♻️ Restart Nginx |
| `sudo nginx -t` | ✅ Test Nginx configuration |
| `curl http://localhost` | 🌍 Test local web server |

## 🔧 Troubleshooting

If the website is not accessible, check:

- ✅ EC2 instance is running.
- 🌐 Public IPv4 address is assigned.
- 🚪 Internet Gateway is attached to the VPC.
- 🛣️ Route table has `0.0.0.0/0` pointing to the Internet Gateway.
- 🔗 Public subnet is associated with the correct route table.
- 🔒 Security Group allows inbound HTTP traffic on port 80.
- ⚙️ Nginx service is active and running.

## 📚 Key Learnings

- ☁️ Understanding AWS VPC and subnet configuration.
- 🌐 Creating and configuring public network infrastructure.
- 🚪 Understanding Internet Gateway and route tables.
- 🔒 Configuring AWS Security Groups.
- 🔑 Connecting to Linux servers using SSH.
- 🐧 Installing and managing Nginx.
- 🚀 Hosting a custom HTML webpage on AWS EC2.
- 🔧 Troubleshooting basic cloud networking issues.

## 🚀 Future Improvements

- 🌍 Configure a custom domain name.
- 🔐 Enable HTTPS using SSL/TLS certificates.
- ⚙️ Configure Nginx virtual hosts.
- 🤖 Automate server setup using Bash scripts.
- 📊 Implement monitoring using AWS CloudWatch.

## 👩‍💻 Author

**Rutuja**

🔗 GitHub: [Rutuja](https://github.com/rutujab469)

---

⭐ If you find this project useful, feel free to explore the repository!


