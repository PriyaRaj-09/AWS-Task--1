# AWS-Task--1

1. Create a Key Pair

Open the AWS Management Console → EC2 → Key Pairs

Create a new key pair (.pem format) and download it.

2. Create a Security Group

Add an Inbound Rule for RDP (TCP, port 3389).

Source: My IP (for security).

3. Launch a Windows EC2 Instance

Choose Windows Server 2019 Base AMI.

Instance type: t2.micro or t3.micro (free-tier eligible).

Attach the key pair and security group created earlier.

Launch the instance.

4. Connect to the Instance

Wait for the instance status to show Running.

Get the Administrator password using your .pem key file.

Use RDP (Remote Desktop Connection) to connect using:

Computer: Public DNS or IPv4

Username: Administrator

Password: Decrypted password

5. Verify System Info

Inside the Windows VM → open Command Prompt (cmd)

Run:

systeminfo
