---
name: aws-alb
description: Configure an AWS internet-facing Application Load Balancer and least-privilege backend routing in Terraform.
---

For an AWS application-load-balancer task:

1. Read the existing VPC, subnets, EC2, security groups, and RDS resources before editing.
2. Create or reference an ALB security group that allows only inbound HTTP/HTTPS as specified from the required CIDRs.
3. Place the `aws_lb` in both required public subnets and set `load_balancer_type = "application"` unless the task forbids it.
4. Keep `internal = false` or omit it only when internet-facing behavior is required.
5. Create an HTTP target group on the backend port and `/` health check unless the task specifies another path.
6. Register the existing backend instance or IP target explicitly; preserve the private subnet and public-IP settings.
7. Add a listener on the public port and forward to the target group.
8. Backend ingress must reference the ALB security group by `source_security_group_id` or `security_groups`; do not use CIDR ingress for that traffic.
9. Preserve existing private database ingress and unrelated security-group behavior.
10. Keep resource names and references consistent, and run local Terraform validation plus the task verifier.
