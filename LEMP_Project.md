# 🚀 Deploying a Registration Form Using LEMP Stack on Amazon Linux (Port 81)

This project demonstrates how to deploy a PHP-based web application on an **AWS EC2 Amazon Linux instance** using the **LEMP stack** (Linux, Nginx, MariaDB, PHP), configured to run on **port 81**.

---

## 🧰 Stack Used

- **L**inux: Amazon Linux 2 (on AWS EC2)
- **E**ngine-X (Nginx)
- **M**ariaDB (MySQL-compatible DB server)
- **P**HP

---

## 🛠️ Step-by-Step Deployment

### 1. Launch EC2 Instance

- **OS:** Amazon Linux 2 
- Open inbound rules in **Security Group**:
  - Port 81 (Custom HTTP)

---

### 2. Install Required Packages

```bash
sudo yum update -y
sudo yum install nginx -y
sudo yum install php8.3 -y
sudo yum install mariadb105-server -y
sudo yum install php-mysqlnd -y
```

---

### 3. Start and Enable Services

```bash
sudo systemctl start nginx
sudo systemctl enable nginx

sudo systemctl start mariadb
sudo systemctl enable mariadb

sudo systemctl start php
sudo systemctl enable php
```

---

### 4. Configure Nginx to Use Port 81

Edit the default config file:

```bash
sudo nano /etc/nginx/nginx.conf
```

Find and change this line:

```nginx
listen       80 default_server;
```

to:

```nginx
listen       81 default_server;
```

Also verify `root` and `index` are set correctly in the `server` block:

```nginx
root   /usr/share/nginx/html;
index  index.php index.html;
```
nginx.conf file changes:

![Web App](screenshots/nginx_conf.png)

Save and exit and restart:

```bash
sudo systemctl restart nginx
```

---

### 5. Create a Database in MariaDB

```bash
sudo mysql
```

```sql
CREATE DATABASE myapp;
ALTER USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';
EXIT;
```

---

### 6. Transfer Web App Files and Connect PHP to Database

On your local system:

```bash
scp -i your-key.pem *.php ec2-user@<your-ec2-ip>:/home/ec2-user/
```

Then on EC2:

```bash
sudo mv /home/ec2-user/*.php /usr/share/nginx/html/
```

In your PHP files (`login.php`, `register.php`, etc.), make sure you use:

```php
<?php
$mysqli = new mysqli("localhost", "myuser", "mypassword", "myapp");
if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}
?>
```

---

### 🔗 About PHP-MySQL Connector

The package `php-mysqlnd` is the **MySQL Native Driver** for PHP. It enables PHP scripts to connect and interact with **MariaDB/MySQL** databases using functions like `mysqli_connect()` or `new mysqli()`.


Install it before running any PHP-MySQL apps:

```bash
sudo yum install php-mysqlnd
```

---

### 7. Access Your Web App

Go to:

```
http://<your-ec2-public-ip>:81
```

If configured correctly, your PHP web app will load and interact with the MariaDB database.

---
## 🖼️ Screenshots

### Terminal Commands (Installing Packages)
![Terminal](screenshots/terminal.png)

### Nginx Running on Amazon Linux
![Nginx Running](screenshots/Nginx.png)

### Web Application Live on Port 81
![Web App](screenshots/webApp.png)

### Data Saved In MySQL
![Web App](screenshots/data.png)


![MySQL Database](screenshots/mariadb.png)



---

## 🤝 Connect With Me

📬 [LinkedIn](www.linkedin.com/in/pratik-das-a47493231)  
💬 Open to discussions on AWS, Linux, Web App Hosting, and DevOps!