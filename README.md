# AWS CloudWatch CPU Monitoring & SNS Email Alerting

## Project Overview

This project demonstrates how to monitor CPU utilization of an Amazon EC2 instance using Amazon CloudWatch and send automatic email notifications using Amazon SNS.

A CloudWatch alarm is configured with a CPU utilization threshold of 70%. When CPU usage exceeds this threshold, an alert is triggered and an email notification is sent through SNS.

## Problem Statement

Monitoring CPU utilization manually can be difficult. High CPU usage may affect server performance. This project implements an automated monitoring and alerting solution to identify high CPU utilization and notify the administrator through email.

## Technologies Used

- AWS EC2
- Amazon CloudWatch
- Amazon SNS (Simple Notification Service)
- Amazon Linux 2023
- stress-ng
- AWS Management Console

## Project Implementation

### Step 1: Launch EC2 Instance
- Launched an Amazon Linux 2023 EC2 instance.
- Configured instance settings and security group.
- Verified that the instance was running.

### Step 2: Create SNS Topic
- Created an SNS topic named `CloudWatch-CPU-Alerts`.
- Added an email subscription.
- Confirmed the email subscription.

### Step 3: Create CloudWatch Alarm
- Selected the EC2 CPUUtilization metric.
- Configured the threshold to 70%.
- Set the monitoring period to 1 minute.
- Connected the alarm to the SNS topic.

### Step 4: Generate CPU Load
- Connected to the EC2 instance.
- Installed stress-ng.
- Generated CPU load to test the monitoring system.

### Step 5: Verify Email Alert
- Checked CPU utilization in CloudWatch.
- Verified that the alarm entered the In alarm state.
- Received an email notification through SNS.
- Verified that the alarm returned to OK after CPU usage decreased.

### Step 6: Clean Up Resources
- Terminated the EC2 instance.
- Deleted the CloudWatch alarm.
- Deleted the SNS topic.

## Project Architecture

EC2 Instance → CloudWatch Monitoring → CloudWatch Alarm → SNS Notification → Email Alert

## Screenshots

### 1. EC2 Instance
![EC2 Instance](screenshots/ec2-instance.png)

### 2. SNS Topic
![SNS Topic](screenshots/sns-topic.png)

### 3. SNS Email Confirmation
![SNS Confirmation](screenshots/sns-confirmation.png)

### 4. CloudWatch Alarm
![CloudWatch Alarm](screenshots/cloudwatch-alarm.png)

### 5. CPU Stress Test
![CPU Stress Test](screenshots/cpu-stress-test.png)

### 6. Email Alert
![Email Alert](screenshots/email-alert.png)

## Project Outcome

Successfully implemented an automated CPU monitoring and email alerting system using Amazon CloudWatch and Amazon SNS.

## What I Learned

- Monitoring EC2 performance using CloudWatch.
- Configuring CloudWatch alarms.
- Integrating SNS with CloudWatch.
- Generating CPU load for testing.
- Automating email notifications using AWS services.


## Conclusion

This project demonstrates how AWS monitoring and notification services can work together to monitor EC2 performance and send automatic email alerts when CPU utilization becomes high.