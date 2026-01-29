# Build A Secure Google Cloud Network  
  
## Overview:  
Create the appropriate security configuration for a web site.  Set up firewall rules and virtual machine tags.  Ensure that SSH is only available to the bastion via Identity Aware Proxy (IAP).  
For the firewall rules, make sure that:  
* The bastion host does not have a public IP address.  
* You can only SSH to the bastion and only via IAP.  
* You can only SSH to juice-shop via the bastion.  
* Only HTTP is open to the world for juice-shop.  
  
![• Google cloud Piattorm](Attachments/80CA5CCB-3B1E-47C7-9105-5C814E378BCA.png)  

## Task:  
 1. Check the firewall rules and remove the overly permissive rules.  
   
 2. Navigate to Compute Engine in the Cloud Console and identify the bastion host and start the instance.  
   
 3. Create a firewall rule that allows SSH (TCP/22) from the IAP service and add network tag on bastion.  
  
 4. Create a firewall rule that allows traffic on HTTP (TCP/80) to any address. The firewall rule must be enabled for the web site using a network tag of HTTP network tag.  
  
 5. Create a firewall rule that allows traffic on SSH (TCP/22) from a subnet network address. The firewall rule must be enabled for the site instance using a network tag of SSH internal network tag.  
  
 6. SSH to the bastion host via IAP and site instance via bastion host.