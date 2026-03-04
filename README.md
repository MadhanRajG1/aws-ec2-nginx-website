# AWS EC2 Website Deployment using Nginx

## Project Overview
This project demonstrates how to deploy a static website using AWS EC2 and the Nginx web server. The server was configured using Ubuntu Linux and accessed remotely using SSH.



## Services Used
- Amazon EC2
- Ubuntu Linux
- Nginx Web Server
- Security Groups



## Architecture

User Browser → Internet → AWS EC2 Instance → Nginx Web Server → Website


## Step-by-Step Implementation

### 1. Launch EC2 Instance
- Created an EC2 instance using **Ubuntu Server 22.04**
- Selected **t2.micro (AWS Free Tier)**
- Configured security group to allow:
  - SSH (Port 22)
  - HTTP (Port 80)


### 2. Connect to EC2 using SSH

```bash
ssh -i ec2-key.pem ubuntu@YOUR_PUBLIC_IP
```

This command securely connects to the EC2 Linux server.



### 3. Update the Linux Server

```bash
sudo apt update
sudo apt upgrade -y
```

This updates all system packages.



### 4. Install Nginx Web Server

```bash
sudo apt install nginx -y
```

Nginx is used to serve web pages.



### 5. Start Nginx

```bash
sudo systemctl start nginx
```

Enable Nginx to start automatically:

```bash
sudo systemctl enable nginx
```



### 6. Verify Nginx Installation

Open browser:

```
http://EC2-PUBLIC-IP
```

You should see the **Welcome to Nginx** page.



### 7. Deploy Website

Move to the web root directory:

```bash
cd /var/www/html
```

Remove the default Nginx page:

```bash
sudo rm index.nginx-debian.html
```

Create a new website file:

```bash
sudo nano index.html
```

Example website code:

```html
<!DOCTYPE html>
<html>
<head>
<title>Madhan Raj EC2 Project</title>
</head>
<body>
<h1>Hello from AWS EC2</h1>
<p>This website is hosted using Nginx on an EC2 server.</p>
</body>
</html>
```

Save the file and refresh the browser.

---

## Outcome

The website was successfully deployed and became publicly accessible through the EC2 public IP address.

Example access:

```
http://EC2-PUBLIC-IP
```
