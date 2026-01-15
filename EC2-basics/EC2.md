# IP addresses 
- Public IP: for internet access
- Private IP: for internal communication
- Elastic IP: static (rare in modern architectures)

# Launching an instance
- Instance type: defines hardware profile and cost
- AMI: defines the configuration like the OS 
- EBS snapshot: point-in-time backup /used for recovery and cloning
- Key note: never put access keys on an EC2 instance, instead attach an IAM role to it.

# User data 
- Scripts that run at instance startup
- Used for bootstrapping and automation

# EC2 Auto Scaling
- scaling is horizontal
- responds to status checks and cloudwatch metrics
- can scale based on demand(performance) or on a schedule 
- Configured with minimum, desired, and maximum capacity
- scaling policies defines how to respond to changes in demand 

# Elastic load balancer 
1. **Application load balancer** : 
 - web apps with L7 routing(http/https) 
 - microservices architecture 
 - lambda targets
2. **Network load balancer** : 
 - TCP and UDP based apps 
 - ultra high performance, low latency
3. **Gateway load balancer** : 
 - deploy and manage 3rd party network appliances 
 - centralized inspection and monitoring 
 - firewalls, intrusion detection and prevention systems
 - deep packet inspection systems 
