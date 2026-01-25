# EC2 Deployment Guide - Docker Compose

## Prerequisites
- AWS Account
- Key pair for SSH access
- Security group configured

## Step 1: Launch EC2 Instance

### AWS Console:
1. Go to **EC2** → **Instances** → **Launch Instance**
2. **Name**: `webcode-server`
3. **AMI**: Amazon Linux 2023
4. **Instance type**: t2.medium (minimum for 3 containers)
5. **Key pair**: Select or create new
6. **Network settings**:
   - Auto-assign public IP: **Enable**
   - Security group: Create new
     - SSH (22): Your IP
     - HTTP (80): 0.0.0.0/0
     - Custom TCP (5000): 0.0.0.0/0
7. **Storage**: 20 GB gp3
8. Click **Launch Instance**

## Step 2: Connect to EC2

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ec2-user@<public-ip>
```

## Step 3: Install Git and Docker

```bash
sudo yum update -y
sudo yum install -y git docker
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -a -G docker ec2-user
```

**Logout and login again** for group changes to take effect:
```bash
exit
ssh -i your-key.pem ec2-user@<public-ip>
```

## Step 4: Verify Installations

```bash
git --version
docker --version
```

## Step 5: Install Docker Compose

```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

## Step 6: Transfer Project Files

```bash
# On EC2 instance
git clone https://github.com/Satyajit0709/abacus-game-aws.git
cd abacus-game-aws
```

## Step 7: Start Application

```bash
cd ~/WebCode
docker-compose up -d
```

## Step 8: Get EC2 Public IP

```bash
curl http://169.254.169.254/latest/meta-data/public-ipv4
```

## Step 9: Verify Deployment

```bash
# Check containers
docker-compose ps

# Check logs
docker-compose logs -f

# Test backend
curl http://localhost:5000/api
```

## Step 10: Test Application

Open browser and navigate to:
```
http://<ec2-public-ip>
```

Or test via curl:
```bash
curl http://<ec2-public-ip>
```

## Step 11: Create Security Groups for ALB

### ALB Security Group:
1. Go to **EC2** → **Security Groups** → **Create security group**
2. **Name**: `webcode-alb-sg`
3. **Inbound rules**:
   - HTTP (80): 0.0.0.0/0
   - HTTPS (443): 0.0.0.0/0
4. **Outbound rules**: All traffic (default)
5. Click **Create security group**

### Update EC2 Security Group:
1. Go to **EC2** → **Security Groups** → Select `webcode-server` security group
2. **Inbound rules** → **Edit**:
   - Remove HTTP (80) and Custom TCP (5001) from 0.0.0.0/0
   - Add HTTP (80): Source = `webcode-alb-sg`
   - Add Custom TCP (5000): Source = `webcode-alb-sg`
3. Click **Save rules**

## Step 12: Create Application Load Balancer

1. Go to **EC2** → **Load Balancers** → **Create load balancer**
2. Select **Application Load Balancer**
3. **Name**: `webcode-alb`
4. **Scheme**: Internet-facing
5. **IP address type**: IPv4
6. **Network mapping**:
   - Select your VPC
   - Select at least 2 availability zones
7. **Security groups**: Select `webcode-alb-sg`
8. Click **Next**

## Step 13: Create Target Group

1. **Target type**: Instances
2. **Name**: `webcode-targets`
3. **Protocol**: HTTP
4. **Port**: 80
5. **VPC**: Select your VPC
6. **Health check**:
   - Protocol: HTTP
   - Path: `/`
   - Port: 80
   - Healthy threshold: 1
   - Unhealthy threshold: 1
   - Timeout: 5 seconds
   - Interval: 30 seconds
7. Click **Next**
8. **Register targets**: Select your EC2 instance
9. Click **Create target group**

## Step 14: Configure ALB Listener

1. Go to **EC2** → **Load Balancers** → Select `webcode-alb`
2. **Listeners and rules** → **Add listener**:
   - Protocol: HTTP
   - Port: 80
   - Default action: Forward to `webcode-targets`
3. Click **Add**

## Step 15: Issue ACM Certificate

1. Go to **AWS Certificate Manager** → **Request certificate**
2. **Certificate type**: Public certificate
3. **Domain names**: 
   - `webcode1.satyajitlembhe.com`
   - `*.satyajitlembhe.com` (optional)
4. **Validation method**: DNS validation
5. Click **Request**
6. **Pending validation** → Click domain → **Create records in Route 53**
7. Wait for certificate status to change to **Issued** (usually 5-10 minutes)

## Step 16: Add HTTPS Listener to ALB

1. Go to **EC2** → **Load Balancers** → Select `webcode-alb`
2. **Listeners and rules** → **Add listener**:
   - Protocol: HTTPS
   - Port: 443
   - Certificate: Select your ACM certificate
   - Default action: Forward to `webcode-targets`
3. Click **Add**

## Step 17: Create A Record in Route 53

1. Go to **Route 53** → **Hosted zones** → Select `satyajitlembhe.com`
2. **Create record**:
   - **Name**: `webcode1`
   - **Record type**: A
   - **Alias**: Yes
   - **Route traffic to**: Application Load Balancer
   - **Region**: Select your ALB region
   - **Choose load balancer**: Select `webcode-alb`
3. Click **Create records**

## Step 18: Verify Connectivity

```bash
# Test DNS resolution
nslookup webcode1.satyajitlembhe.com

# Test HTTP
curl http://webcode1.satyajitlembhe.com

# Test HTTPS
curl https://webcode1.satyajitlembhe.com

# Check ALB target health
# Go to EC2 → Load Balancers → webcode-alb → Target groups → webcode-targets
# Verify target status shows "Healthy"
```

## Useful Commands

### View Logs
```bash
docker-compose logs -f
docker-compose logs backend
docker-compose logs database
docker-compose logs frontend
```

### Restart Services
```bash
docker-compose restart
docker-compose restart backend
```

### Stop Services
```bash
docker-compose down
```

### Rebuild and Restart
```bash
docker-compose down
docker-compose up -d --build
```

### Update Application
```bash
# Pull latest code
git pull

# Rebuild and restart
docker-compose down
docker-compose up -d --build
```

## Troubleshooting

### Issue: Port 80 already in use
```bash
sudo netstat -tulpn | grep :80
sudo systemctl stop httpd  # If Apache is running
```

### Issue: Permission denied
```bash
sudo chmod 666 /var/run/docker.sock
```

### Issue: Out of disk space
```bash
docker system prune -a
```

### Issue: Container keeps restarting
```bash
docker-compose logs <container-name>
```

## Backup Database

```bash
# Backup
docker exec webcode-database pg_dump -U postgres abacus_game > backup.sql

# Restore
docker exec -i webcode-database psql -U postgres abacus_game < backup.sql
```

## Cost Optimization

- Use t2.micro for testing (free tier)
- Use t2.medium for production
- Stop instance when not in use
- Use Reserved Instances for long-term
