# TravelMemory Deployment Evidence

This document records the deployment checks I completed for the TravelMemory application on AWS.

For security, I have not included passwords, private keys, `.env` files, or complete MongoDB connection strings.

## Deployment screenshots and validation

### EC2 instances

![VM1 instance details and security group](evidence/01-vm1-instance-details-and-security-group.png)

![VM2 instance details and security group](evidence/02-vm2-instance-details-and-security-group.png)

Both EC2 instances are running in the same AWS region. The screenshots show their instance IDs, public IP addresses, and security-group settings.

### MongoDB Atlas

![MongoDB Atlas network access](evidence/03-mongodb-atlas-network-access.png)

![MongoDB Atlas cluster overview](evidence/04-mongodb-atlas-cluster-overview.png)

The MongoDB Atlas cluster is active, and the public IP addresses of both EC2 instances are present in the Atlas IP access list.

### Backend health checks

![VM1 backend health check](evidence/05-vm1-health-check.png)

![VM2 backend health check](evidence/06-vm2-health-check.png)

I checked the backend health endpoint on both instances. Both returned:

```json
{"status":"ok","db":"connected"}
```

### nginx status

![VM2 nginx status](evidence/13-vm2-nginx-status.png)

![VM1 nginx status](evidence/14-vm1-nginx-status.png)

nginx is loaded, enabled, and active on both EC2 instances.

### Application Load Balancer

![Application Load Balancer overview and listener](evidence/17-alb-https-listener.png)

![Application Load Balancer healthy target group](evidence/08-alb-target-group-healthy.png)

The ALB is active and has listeners on HTTP port `80` and HTTPS port `443`. Both EC2 instances are registered targets and are healthy.

### Cloudflare and HTTPS

I added `tastekart.store` to Cloudflare and updated the GoDaddy nameservers to:

```text
kenia.ns.cloudflare.com
piers.ns.cloudflare.com
```

I configured `travel.tastekart.store` in Cloudflare as a proxied CNAME pointing to the ALB DNS name. I also created DNS-only records for `directvm1.tastekart.store` and `directvm2.tastekart.store` so I can access the individual EC2 instances directly.

I requested and DNS-validated an AWS Certificate Manager public certificate for `travel.tastekart.store` in `ap-southeast-2` (Sydney). The certificate status is **Issued**, and it is attached to the ALB HTTPS listener on port `443`.

Cloudflare SSL/TLS is configured as **Full (strict)**. I verified that the application is accessible through both:

```text
https://travel.tastekart.store
```

The AWS-generated ALB hostname may display a certificate warning when opened directly because the certificate is issued for `travel.tastekart.store`, not the ALB hostname. The custom domain is the correct public URL.

![Cloudflare DNS records](evidence/20-cloudflare-dns-records.png)

This screenshot shows the DNS records used for the deployment. The `travel` CNAME points to the Application Load Balancer, while the two DNS-only records provide direct names for the individual EC2 instances. The ACM validation CNAME is also present.

![AWS Certificate Manager issued certificate](evidence/16-acm-certificate-issued.png)

This screenshot confirms that AWS Certificate Manager successfully issued the public certificate for `travel.tastekart.store` in the Sydney region. The certificate is ready to be used by the ALB.

![ALB HTTPS listener using the ACM certificate](evidence/17-alb-https-listener.png)

This screenshot shows the ALB HTTPS listener on port `443`. It uses the ACM certificate for `travel.tastekart.store` and forwards HTTPS requests to the healthy TravelMemory target group.

![Cloudflare SSL/TLS Full strict](evidence/18-cloudflare-full-strict.png)

This screenshot shows Cloudflare configured with **Full (strict)** encryption. This verifies encryption both from the browser to Cloudflare and from Cloudflare to the ALB.

![TravelMemory through the HTTPS custom domain](evidence/19-application-through-https-domain.png)

This screenshot confirms that the TravelMemory home page opens successfully through the `HTTPS` custom domain. It verifies the complete browser-to-Cloudflare-to-ALB path.

![Trip created successfully through the HTTPS custom domain](evidence/21-trip-created-through-https-domain.png)

This screenshot confirms that I created a new travel experience through the `HTTPS` custom domain and that the application displayed the successful-save message.

![Saved trip visible through the HTTPS custom domain](evidence/22-trip-visible-through-https-domain.png)

This screenshot confirms that the newly created trip is visible on the home page after saving. It verifies that the HTTPS frontend, backend API, and MongoDB Atlas integration are working together.


## Final status

At this stage, both EC2 instances are running, both backend health checks show a connected MongoDB database, nginx is active on both instances, the ALB is active, both ALB targets are healthy, ACM has issued the certificate, Cloudflare is using Full (strict), and the application is accessible through the `HTTPS` custom domain.

## Architecture diagram

The diagram below summarizes the final deployment flow from the user browser through Cloudflare and the Application Load Balancer to both EC2 instances and MongoDB Atlas.

![TravelMemory deployment architecture](TravelMemory_Architecture.svg)

Editable source: [TravelMemory_Architecture.drawio](TravelMemory_Architecture.drawio)
