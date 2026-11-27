Create a custom VPC

1. Open AWS Console.
2. Search for VPC.
3. Select Your VPCs from the left menu.
4. Click Create VPC.
5. Select VPC only.


Name tag	my-vpc
IPv4 CIDR	10.0.0.0/16
IPv6 CIDR	No IPv6 CIDR block
Tenancy	Default

Open VPC → Subnets.

vpc= my-vpc
Click Create subnet.

Create two private subnets
Go to VPC → Subnets → Create subnet.
Create and attach an Internet Gateway

Go to VPC → Route Tables.
Click Create route table.

Configure the public route table
1. Go to VPC → Route Tables.
2. Click Create route table.

Create EC2 security group
Open Network & Security → Security Groups.
Click Create security group.

Launch Ubuntu EC2 instance
Install Apache web server
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl status apache2


Create RDS security group
Open EC2 → Security Groups.
Click Create security group.

Create RDS DB subnet group
Create Amazon RDS MySQL database