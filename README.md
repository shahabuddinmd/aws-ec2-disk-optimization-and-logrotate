# AWS EC2 Disk Optimization & Automated Log Rotation

## Project Overview
This project demonstrates troubleshooting disk space issues on an AWS EC2 Ubuntu instance and configuring automated log management using `logrotate` to prevent system storage exhaustion.

## Step-by-Step Execution

### 1. Disk Space Audit
Inspected total partition utilization to identify space allocation.
```bash
df -h
