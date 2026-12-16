# TravelMemory EC2 Deployment Plan

This document explains how I deployed the TravelMemory application on AWS and records the final configuration, validation checks, and remaining submission tasks.

## Final architecture

```text
Browser
  ↓
Cloudflare DNS and proxy: travel.tastekart.store
  ↓
AWS Application Load Balancer
  ├── EC2 VM1: nginx :80 → PM2/Node.js :3001
  └── EC2 VM2: nginx :80 → PM2/Node.js :3001
          ↓
       MongoDB Atlas
```

Cloudflare provides the public domain and proxy. The ALB distributes requests between the two EC2 instances. nginx serves the React frontend and forwards `/api` requests to the local Node.js backend. Both backends use the same MongoDB Atlas database.

The architecture diagram is available here:

- [Editable draw.io diagram](TravelMemory_Architecture.drawio)
- [Diagram preview](TravelMemory_Architecture.svg)

## Main configuration

| Component | Configuration |
| --- | --- |
| AWS region | Asia Pacific (Sydney), `ap-southeast-2` |
| Frontend web server | nginx on each EC2 instance, port `80` |
| Backend process | Node.js managed by PM2, port `3001` |
| Load balancer | Application Load Balancer, `travelmemoryLBR` |
| Target group | `travelMemoryLBTargetGroup`, HTTP port `80` |
| Database | MongoDB Atlas |
| Public hostname | `travel.tastekart.store` |
| TLS certificate | AWS Certificate Manager certificate for `travel.tastekart.store` |
| Cloudflare mode | Full (strict) |

The repository README identifies port `3001` as the backend port. Port `3000` is used by the React development server only and is not used in the final nginx-based deployment.

## Requirements before starting

I needed the following before deploying:

- AWS account and access to EC2, security groups, target groups, ALB, and ACM.
- An EC2 key pair and the `.pem` file.
- Two EC2 instances in the same AWS region and VPC.
- A MongoDB Atlas project, database user, connection string, and network-access rules.
- A registered domain and access to its DNS settings.
- A GitHub repository for the sanitized project and documentation.

Secrets must be configured directly on the servers and must not be committed to GitHub. This includes `.env` files, passwords, private keys, and complete MongoDB connection strings.

## Deployment procedure

### 1. Prepare the first EC2 instance

1. Launch an EC2 instance and connect over SSH as `ec2-user`.
2. Install Git, Node.js/npm, nginx, and PM2.
3. Clone the TravelMemory repository.
4. Install backend and frontend dependencies.
5. Create the backend environment configuration with MongoDB Atlas details, backend port `3001`, CORS origin, and upload settings.
6. Start the backend with PM2 and configure PM2 to restart it after a reboot.
7. Configure the frontend to use `/api` for API requests.
8. Create the production frontend build.
9. Configure nginx to serve the build and proxy `/api/` to `127.0.0.1:3001`.
10. Enable nginx at startup and verify its configuration.
11. Test the backend locally:

```bash
curl http://127.0.0.1:3001/health
```

Expected response:

```json
{"status":"ok","db":"connected"}
```

### 2. Prepare the second EC2 instance

I repeated the same application setup on the second EC2 instance:

1. Installed Git, Node.js/npm, nginx, and PM2.
2. Cloned the repository and installed dependencies.
3. Configured the backend to use MongoDB Atlas and port `3001`.
4. Built the frontend and configured nginx to serve it.
5. Configured nginx to proxy `/api/` to the local backend.
6. Enabled PM2 and nginx to start after a reboot.
7. Confirmed the health response showed `db: connected`.

Both instances now run the same frontend and backend configuration and use the same MongoDB Atlas database.

### 3. Configure MongoDB Atlas

1. Create a MongoDB Atlas database user.
2. Add the public IP address of each EC2 instance to the Atlas IP access list.
3. Use the Atlas connection string in the backend environment on both instances.
4. Confirm the backend health endpoint reports:

```json
{"status":"ok","db":"connected"}
```

### 4. Create and test the Application Load Balancer

1. Create an internet-facing Application Load Balancer in the same VPC as the EC2 instances.
2. Create the target group `travelMemoryLBTargetGroup` using HTTP port `80`.
3. Register both EC2 instances in the target group.
4. Configure the health check to use the nginx application endpoint.
5. Confirm both targets are **Healthy**.
6. Add an HTTP listener on port `80` that forwards to the target group.
7. Test the application using the ALB DNS name.

The final setup keeps HTTP and HTTPS as separate working listeners. HTTP is not redirected to HTTPS because both protocols are required for this deployment.

### 5. Configure Cloudflare DNS

1. Add `tastekart.store` to Cloudflare.
2. Replace the GoDaddy nameservers with the Cloudflare-assigned nameservers.
3. Create the application record:

```text
Name: travel
Type: CNAME
Target: travelmemorylbr-795177261.ap-southeast-2.elb.amazonaws.com
Proxy status: Proxied
```

4. Create DNS-only records for direct VM access:

```text
directvm1 → VM1 public IP
directvm2 → VM2 public IP
```

The public application URL is `travel.tastekart.store`. The direct VM records are for troubleshooting and instance-level testing, not for the final public application path.

### 6. Configure AWS Certificate Manager and HTTPS

1. Open AWS Certificate Manager in `ap-southeast-2` (Sydney).
2. Request a public certificate for `travel.tastekart.store`.
3. Select DNS validation.
4. Add the ACM validation CNAME to Cloudflare with proxying disabled (**DNS only**).
5. Wait until the ACM certificate status is **Issued**.
6. Add an HTTPS listener to the ALB:

```text
Protocol: HTTPS
Port: 443
Certificate: ACM certificate for travel.tastekart.store
Default action: Forward to travelMemoryLBTargetGroup
```

7. In Cloudflare, set **SSL/TLS → Overview** to **Full (strict)**.
8. Confirm the application opens at:

```text
https://travel.tastekart.store
```

The AWS-generated ALB hostname is not covered by the custom-domain certificate. It may show a certificate warning when opened directly. The custom domain is the correct HTTPS endpoint.

## Validation completed

I confirmed the following:

- Both EC2 instances are running.
- MongoDB Atlas accepts connections from both instances.
- Both backend health checks return `db: connected`.
- nginx is active on both instances.
- Both ALB targets are healthy.
- The ACM certificate is issued and attached to the ALB HTTPS listener.
- Cloudflare is configured for Full (strict).
- The application opens through the HTTPS custom domain.
- A new trip can be created through the HTTPS application URL.
- The saved trip appears on the application home page.

Screenshots and explanations are available in [DEPLOYMENT_EVIDENCE.md](DEPLOYMENT_EVIDENCE.md).

## Final submission checklist

- Two EC2 instances deployed and running ✅
- nginx serving the frontend on both instances ✅
- PM2 managing the backend on both instances ✅
- MongoDB Atlas connected from both backends ✅
- AWS ALB created with both targets healthy ✅
- Cloudflare DNS configured ✅
- AWS ACM certificate issued and attached to the ALB ✅
- Cloudflare Full (strict) enabled ✅
- HTTPS application access tested ✅
- HTTPS trip creation tested ✅
- Architecture diagram prepared ✅

