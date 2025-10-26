# 2-Tier AWS Architecture Project

This repository contains a **2-tier architecture setup on AWS** using EC2 and RDS MariaDB. The project demonstrates a **web server (frontend)** connecting securely to a **database server (backend)** in a private subnet. It includes **end-to-end testing** and dynamic data fetch using PHP.

---

## Architecture Overview

**Web Tier (Public Subnet)**  
- EC2 instance running PHP  
- Apache Web Server configured  
- Public IP for browser access  

**Database Tier (Private Subnet)**  
- AWS RDS MariaDB instance  
- Private subnet with security group rules  
- Stores dynamic user data  

**VPC Configuration**  
- VPC with public and private subnets  
- Internet Gateway attached to public subnet  
- Security groups for Web and DB tier  

---

## Features

- Secure Web → DB communication  
- Dynamic data retrieval using PHP  
- End-to-End testing verified  
- Multiple columns supported: `id`, `name`, `email`, `age`, `city`, `phone`  

---

## Steps to Setup

1. **VPC & Subnets**: Create public and private subnets.  
2. **EC2 Instance**: Launch EC2 in public subnet and install Apache + PHP.  
3. **RDS Database**: Launch MariaDB instance in private subnet.  
4. **Security Groups**: Configure inbound/outbound rules for EC2 & RDS.  
5. **PHP Script**: Place `index.php` in `/var/www/html/` to fetch data from RDS.  
6. **Testing**: Verify browser output and database connection.  

---

## index.php Example

```php
<?php
$servername = "<RDS-Endpoint>";
$username = "<DB-Username>";
$password = "<DB-Password>";
$dbname = "testdb";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$sql = "SELECT * FROM users";
$result = $conn->query($sql);

if ($result && $result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo "ID: " . $row["id"] . " - Name: " . $row["name"] . " - Email: " . $row["email"] . " - Age: " . $row["age"] . " - City: " . $row["city"] . " - Phone: " . $row["phone"] . "<br>";
    }
} else {
    echo "0 results";
}
$conn->close();
?>

```

Linkedin Link: https://www.linkedin.com/posts/md-faizan-bb9998234_aws-cloudcomputing-devops-activity-7388241444567707648--t-c?utm_source=share&utm_medium=member_desktop&rcm=ACoAADqFwb0B3mY-3tfXzS8MUobP_65azcolSNo
