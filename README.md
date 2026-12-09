# aws-ec2-hello-world
Deploying my first website using AWS EC2 and Apache
# Deploying a Hello World Website on AWS EC2

## Project Overview

In this project, I deployed my first static website on an AWS EC2 instance using the Apache web server.

The goal was to understand how cloud servers work, configure network access, install a web server, and make a website accessible through a public IP address.

## Technologies Used

- AWS EC2 – Cloud virtual machine
- Ubuntu Linux – Operating system
- Apache2 – Web server
- HTML – Website development
- AWS Security Groups – Network access control
- GitHub – Project documentation

## Architecture

```text
          User
           |
           v
      Web Browser
           |
           v
   Public EC2 IP Address
           |
           v
    AWS Security Group
       |         |
     SSH 22   HTTP 80
       |         |
       v         v
     Ubuntu EC2 Instance
           |
           v
       Apache2
           |
           v
       index.html
           |
           v
       Hello World!
```

## Step 1: Launch AWS EC2 Instance

1. Logged in to the AWS Management Console.
2. Opened EC2.
3. Launched a new EC2 instance.
4. Selected Ubuntu as the operating system.
5. Configured the instance and launched it.
6. Copied the Public IPv4 address.

![EC2 Instance](screenshots/CreatingInstance.png)

## Step 2: Configure Security Group

Configured inbound rules to allow the required network traffic.

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | EC2 Instance Connect service IP range |
| HTTP | TCP | 80 | 0.0.0.0/0 |

SSH access was restricted to the required source addresses, while HTTP was enabled to allow users to access the website.

![Security Group](screenshots/security-InboundRuleChange.png)

## Step 3: Connect to EC2

Used EC2 Instance Connect through the AWS Management Console.

## Step 4: Install Apache Web Server

Updated Ubuntu packages:

```bash
sudo apt update
```

Installed Apache:

```bash
sudo apt install apache2 -y
```

Started Apache:

```bash
sudo systemctl start apache2
```

Enabled Apache at system startup:

```bash
sudo systemctl enable apache2
```

Checked Apache status:

```bash
sudo systemctl status apache2
```

![Apache Status](screenshots/ApacheStatus.png)

## Step 5: Create Hello World Website

Created an HTML file:

```bash
sudo nano /var/www/html/index.html
```

Added the following HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First AWS Website</title>
</head>
<body style="text-align:center; font-family:Arial;">

    <h1>Hello World!</h1>
    <h2>Welcome to AWS EC2!</h2>

    <p>My first website is successfully deployed!</p>
    <p>Deployed by Anup Dangol</p>

</body>
</html>
```

Saved the file.

## Step 6: Verify Website

Tested the website locally from the EC2 instance:

```bash
curl http://localhost
```

Opened the website using the EC2 Public IPv4 address:

```text
http://13.217.163.127 (This is copied from AWS Instance Console)
```

## Final Deployment Screenshot

![Hello World Website](screenshots/Result.png)

## Project Outcome

Successfully deployed a static Hello World website on an AWS EC2 instance using Apache.

## What I Learned

- Launching and managing AWS EC2 instances.
- Connecting to Linux servers using EC2 Instance Connect.
- Configuring AWS Security Groups.
- Installing and managing Apache web server.
- Creating and hosting an HTML webpage.
- Accessing a cloud-hosted website through a public IP address.

## Future Improvements

- Configure a custom domain.
- Enable HTTPS using SSL/TLS.
- Automate deployment using Jenkins.
- Implement CI/CD using GitHub.
- Explore deployment using Docker.

## Author

**Anup Dangol**

Aspiring DevOps Engineer

GitHub: https://github.com/anupdangol111

---

*This is my first hands-on AWS deployment project as part of my DevOps learning journey.*
