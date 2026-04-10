<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Creating a Private Subnet

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-private)

**Author:** Nii OB  
**Email:** niiobdavid@gmail.com

---

## Creating a Private Subnet

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-private_afe1fdbd)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a service that lets you create a logically isolated virtual network within AWS, where you can launch and manage cloud resources in a secure and controlled environment. It is useful because it gives you full control over your networking setup (including IP addressing, subnets, routing, and security), allowing you to build secure, scalable, and well-structured cloud architectures.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to design and build a secure virtual network by creating public and private subnets, configuring route tables and internet access, and applying security controls to understand how resources communicate within AWS.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is how quickly I sped through the creation process. I love how fast I'm learning.

### This project took me...

This project took me .

---

## Private vs Public Subnets

The difference between public and private subnets is that a public subnet allows resources to communicate directly with the internet through an Internet Gateway, while a private subnet does not have direct internet access and is used for internal resources that need to be more secure within AWS.

Having private subnets are useful because they enhance security by isolating sensitive resources (such as databases and internal services) from direct internet access, reducing the risk of unauthorized exposure while still allowing controlled communication within the network.

My private and public subnets cannot have the same CIDR block (IP address range), because each subnet within a VPC must have a unique, non-overlapping range of IP addresses to ensure proper routing and communication.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-private_afe1fdbd)

---

## A dedicated route table

By default, my private subnet is associated with the default route table of the VPC (i.e. a route table that has a route to an internet gateway).

I had to set up a new route table because my subnet can't have a route to an internet gateway.

My private subnet's dedicated route table only has one inbound and one outbound rule that allows internal communication among the resources within my VPC.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-private_b4b904b5)

---

## A new network ACL

By default, my private subnet is associated with the default
network ACL that's set up for every VPC created in my AWS
account.

I set up a dedicated network ACL for my private subnet because it allows me to apply specific inbound and outbound rules that tightly control traffic flow, ensuring that only approved communication is allowed while keeping sensitive resources isolated and secure.

My new network ACL has two simple rules - deny all inbound and deny all outbound traffic.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-private_1ed2cb07)

---

---
