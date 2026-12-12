# Assignment — Deploy EpicBook with Terraform and Ansible Roles

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will deploy the EpicBook web application using Terraform and Ansible roles.

Terraform provisions the cloud infrastructure, including one Ubuntu VM and one managed MySQL database. Ansible roles configure the VM, install required software, deploy the EpicBook application, configure Nginx, connect the app to the managed MySQL database, and verify the deployment.

---

# Task 1 — Set Up the Project Folder Layout

## Goal

Create the project folder structure for Terraform and Ansible roles.

Terraform will be used to provision the cloud infrastructure. Ansible roles will be used to configure the VM and deploy the EpicBook application.

### Evidence

#### Screenshot 1 — Terminal showing the completed `epicbook-prod` project structure

[Assignment screenshot](screenshots/week9-5a.png)

---

### Notes

Answer the following in your own words:

**1. Which cloud provider did you choose for this assignment?**

AWS

---

**2. Why is it useful to keep Terraform files and Ansible files in separate folders?**

It keeps the project organised by separating infrastructure provisioning from server configuration and application deployment. This makes the files easier to manage, update, and troubleshoot.

---

**3. What is the purpose of the `roles` directory in Ansible?**

The roles directory is used to organise Ansible tasks into reusable sections based on their functions. It makes playbooks easier to read, maintain, and reuse across different projects.

---

# Task 2 — Provision the Infrastructure with Terraform

## Goal

Run Terraform to provision the cloud infrastructure for the EpicBook deployment.

Terraform will create the VM, managed MySQL database, networking, security rules, and required outputs.

### Evidence

#### Screenshot 2 — `terraform apply` completed successfully

[Assignment screenshot](screenshots/week9-5b.png)

---

#### Screenshot 3 — Output of `terraform output`

[Assignment screenshot](screenshots/week9-5b.png)

---

#### Screenshot 4 — Azure Portal or AWS Console showing the VM running

[Assignment screenshot](screenshots/week9-5c.png)

---

#### Screenshot 5 — Azure Portal or AWS Console showing the managed MySQL database created

[Assignment screenshot](screenshots/week9-5b.png)

---

### Notes

Answer the following in your own words:

**1. What resources did Terraform create for this assignment?**

Terraform created the networking resources, an Ubuntu virtual machine, a managed MySQL database, security groups & rules, and the required outputs for accessing the infrastructure.
---

**2. Why should you review `terraform plan` before running `terraform apply`?**

It allows us to see what resources Terraform will create, modify, or delete before making changes. This helps identify mistakes and avoid unexpected changes or unnecessary costs.

---

**3. Why should database passwords not be shown in Terraform output?**

Database passwords are sensitive information. Exposing them could allow unauthorized people to access the database and compromise its data.

---

# Task 3 — Verify SSH Key-Based Access

## Goal

Verify that the cloud VM can be accessed from the Ansible controller using SSH key-based authentication.

### Evidence

#### Screenshot 6 — Successful SSH hostname check from the Ansible controller

[Assignment screenshot](screenshots/week9-5c1.png)

---

### Notes

Answer the following in your own words:

**1. What command did you use to verify SSH access?**

ssh -i ~/.ssh/myinstancekey.pem ubuntu@98.92.226.24

---

**2. What proves that SSH key-based access worked successfully?**

The successful connection to the Ubuntu VM without requesting a password, along with the welcome message and remote terminal prompt, confirms that SSH key-based authentication worked.

---

**3. What would you check if SSH returned `Permission denied (publickey)`?**

I would check that I am using the correct private key, the SSH username is correct, the public key is configured on the VM, and the SSH security rule allows access from my controller's public IP.

---

# Task 4 — Create the Ansible Inventory and Configuration

## Goal

Create the Ansible inventory file and local Ansible configuration for the EpicBook VM.

The inventory tells Ansible which VM to manage and which SSH user to use.

### Evidence

#### Screenshot 7 — `inventory.ini` showing the VM under the `web` group

[Assignment screenshot](screenshots/week9-5e.png)

---

#### Screenshot 8 — Output of `ansible-inventory -i inventory.ini --graph`

[Assignment screenshot](screenshots/week9-5d.png)

---

#### Screenshot 9 — Output of `ansible web -i inventory.ini -m ping`

[Assignment screenshot](screenshots/week9-5d.png)

---

### Notes

Answer the following in your own words:

**1. What is the purpose of `inventory.ini`?**

It tells Ansible which servers to manage, how they are grouped, and the connection details needed to access them.

---

**2. What does `ansible_host` store?**

It stores the IP address of the remote server Ansible needs to connect to.

---

**3. What does `ansible_ssh_private_key_file` tell Ansible?**

It tells Ansible which private SSH key to use when connecting to the remote server.

---

**4. Why is `host_key_checking = False` used only for this temporary lab?**

In this temporary lab, It prevents Ansible from interrupting the connection to ask for SSH host fingerprint confirmation. However, it reduces security, so 'host key checking' should normally remain enabled in production environments.

---

# Task 5 — Create the Main Ansible Playbook

## Goal

Create the main Ansible playbook that runs the required roles in the correct order.

The `site.yml` file will call the `common`, `nginx`, and `epicbook` roles.

### Evidence

#### Screenshot 10 — `site.yml` showing the roles in the correct order

[Assignment screenshot](screenshots/week9-5f.png)

---

#### Screenshot 11 — Output of `ansible-playbook -i inventory.ini site.yml --syntax-check`

[Assignment screenshot](screenshots/week9-5g.png)

---

### Notes

Answer the following in your own words:

**1. What is the purpose of `site.yml`?**

It is the main Ansible playbook that defines which hosts to configure and calls the required roles to deploy the application.

---

**2. Why should the roles run in the order `common`, `nginx`, and `epicbook`?**

The common role prepares the server and installs basic packages first. The nginx role then installs and configures Nginx, while the epicbook role deploys the application and its dependencies.

---

**3. What does `become: true` allow Ansible to do?**

It allows Ansible to execute tasks with elevated privileges (sudo), which are needed for installing packages and making system-level configurations.

---

# Task 6 — Create the `common` Role

## Goal

Create the `common` role to prepare the Ubuntu VM with the basic packages required for the EpicBook deployment.

This role handles the common server setup before Nginx and the application are configured.

### Evidence

#### Screenshot 12 — `roles/common/tasks/main.yml` showing the common setup tasks

[Assignment screenshot](screenshots/week9-5h.png)

---

### Notes

Answer the following in your own words:

**1. What is the responsibility of the `common` role?**

The common role prepares the server by updating the apt cache and installing basic packages such as Git, curl, unzip, and the Python MySQL dependency.

---

**2. Why should Nginx installation not be placed inside the `common` role?**

Nginx has its own dedicated role, so keeping its installation there separates responsibilities and makes the playbook easier to manage and maintain

---

**3. Why is `mysql-client` useful in this deployment?**

mysql-client allows us to connect to the MySQL database from the server and run commands to test the database connection and verify that it is working.
---

# Task 7 — Create the `nginx` Role

## Goal

Create the `nginx` role to install Nginx and configure it as a reverse proxy for the EpicBook application.

Nginx will receive browser traffic on port `80` and forward it to the EpicBook Node.js application running on the VM.

### Evidence

#### Screenshot 13 — `roles/nginx/tasks/main.yml` showing Nginx installation and site configuration tasks

[Assignment screenshot](screenshots/week9-5i.png)

---

#### Screenshot 14 — `roles/nginx/templates/epicbook.conf.j2` showing the reverse proxy configuration

[Assignment screenshot](screenshots/week9-5j.png)

---

### Notes

Answer the following in your own words:

**1. What is the responsibility of the `nginx` role?**

The nginx role installs and configures Nginx to handle incoming web requests and forward them to the EpicBook application.

---

**2. Why is Nginx configured as a reverse proxy in this deployment?**

It acts as an intermediary between users and the application, forwarding requests to the application while allowing Nginx to manage incoming web traffic.

---

**3. Why should the application port come from `group_vars/web.yml` instead of being hard-coded?**

It makes the port easier to manage and change in one place without having to modify multiple configuration files.

---

# Task 8 — Create the `epicbook` Role

## Goal

Create the `epicbook` role to deploy the EpicBook application, connect it to the managed MySQL database, and run the application on port `8080` using PM2.

### Evidence

#### Screenshot 15 — `roles/epicbook/tasks/main.yml` showing application deployment tasks

[Assignment screenshot](screenshots/week9-5k.png)

---

#### Screenshot 16 — Task or file showing how the database connection is configured, with secrets hidden

[Assignment screenshot](screenshots/week9-5l.png)

---

#### Screenshot 17 — Task or output showing the EpicBook application managed by PM2

[Assignment screenshot](screenshots/week9-5m.png)

---

### Notes

Answer the following in your own words:

**1. What is the responsibility of the `epicbook` role?**

The epicbook role deploys the EpicBook application, installs its dependencies, configures its connection to the managed MySQL database, and starts the application using PM2.

---

**2. Why is PM2 used for the EpicBook Node.js application?**

PM2 keeps the application running in the background, automatically restarts it if it crashes, and makes it easier to manage and monitor.

---

**3. Why should database passwords not be hard-coded in public files?**

Hard-coded passwords can expose sensitive database credentials to unauthorized people, potentially allowing them to access or compromise the database.
---

**4. What does it mean for the application to run on port `8080` while Nginx listens on port `80`?**

The application receives requests internally on port 8080, while Nginx accepts public web traffic on port 80 and forwards requests to the application.

---

# Task 9 — Create Group Variables

## Goal

Create reusable variables for the EpicBook deployment.

The `group_vars/web.yml` file stores values that can be reused across the Ansible roles.

### Evidence

#### Screenshot 18 — `group_vars/web.yml` showing the application, PM2, and database variables, with passwords hidden or masked

[Assignment screenshot](screenshots/week9-5n.png)

---

### Notes

Answer the following in your own words:

**1. What is the purpose of `group_vars/web.yml`?**

It stores shared configuration values for the web servers so they can be managed centrally instead of repeating them in different Ansible files.
---

**2. Which values did you store in `group_vars/web.yml`?**

I stored the application directory, database host, port, username, password and name, GitHub repository URL, application destination, application user, and Node.js application port (8080).

---

**3. How did you handle the database password securely?**

I stored the database password as a variable in group_vars/web.yml instead of writing it directly into the application tasks. However, the password should ideally be encrypted using Ansible Vault to prevent unauthorized access.

---

# Task 10 — Run the Ansible Playbook

## Goal

Run the Ansible playbook to configure the VM and deploy the EpicBook application.

The playbook should run the roles in this order:

1. `common`
2. `nginx`
3. `epicbook`

### Evidence

#### Screenshot 19 — Ansible playbook output showing the roles running

[Assignment screenshot](screenshots/week9-5o.png)
[Assignment screenshot](screenshots/week9-5p.png)
[Assignment screenshot](screenshots/week9-5q.png)

---

#### Screenshot 20 — Final Ansible recap showing `failed=0`

[Assignment screenshot](screenshots/week9-5r.png)

---

#### Screenshot 21 — Output of `ansible web -i inventory.ini -m command -a "systemctl is-active nginx" --become`

[Assignment screenshot](screenshots/week9-5s.png)

---

#### Screenshot 22 — Output of `ansible web -i inventory.ini -m command -a "pm2 status"`

[Assignment screenshot](screenshots/week9-5d.png)

---

#### Screenshot 23 — Output of `ansible web -i inventory.ini -m command -a "curl -I http://localhost:8080"`

[Assignment screenshot](screenshots/week9-5d.png)

---

### Notes

Answer the following in your own words:

**1. What command did you run to execute the Ansible playbook?**

ansible-playbook -i inventory.ini site.yml

---

**2. How do you know all roles completed successfully?**

The playbook finished without errors and displayed a successful PLAY RECAP, with no failed tasks.

---

**3. What proves that Nginx is active?**

The command ansible web -i inventory.ini -m command -a "systemctl is-active nginx" --become returned active, confirming that Nginx is running.

---

**4. What proves that PM2 is managing the EpicBook application?**

Running pm2 list showed the EpicBook application in the PM2 process list with an online status.

---

**5. What proves that the EpicBook application responds on port `8080`?**

Running curl http://localhost:8080 returned a response from the EpicBook application, confirming that it was accessible on port 8080.

---

# Task 11 — Verify the EpicBook Deployment

## Goal

Verify that the EpicBook application is running, accessible in the browser, and connected to the managed MySQL database.

### Evidence

#### Screenshot 24 — Output of `curl -I http://<public_ip>`

[Assignment screenshot](screenshots/week9-5d.png)

---

#### Screenshot 25 — Output of the cart API test command

[Assignment screenshot](screenshots/week9-5t.png)

---

#### Screenshot 26 — Output of the `/cart` HTTP status check

[Assignment screenshot](screenshots/week9-5t.png)

---

#### Screenshot 27 — Browser showing the EpicBook application loaded from `http://<public_ip>`

[Assignment screenshot](screenshots/week9-5t.png)

---

### Notes

Answer the following in your own words:

**1. What HTTP response did you receive from the public application URL?**

The public application URL returned HTTP 200 OK, indicating that the EpicBook application loaded successfully.

---

**2. What did the cart API test prove?**

It tested whether the cart API endpoint was working and could process requests from the EpicBook application.

---

**3. What did the `/cart` status check return?**

It checked the HTTP status of the /cart endpoint to confirm whether it was responding successfully.

---

**4. What issue did you face during verification, and how did you fix it?**

I encountered an issue with the MySQL command syntax when testing the database connection. I corrected the spacing and command flags in roles/epicbook/tasks/main.yml, allowing the database check to run correctly.

---

# LinkedIn Post Required

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

`https://www.linkedin.com/posts/angela-chibuike_ansible-devops-automation-ugcPost-7447739183764226048-CgQz?utm_source=share&utm_medium=member_desktop&rcm=ACoAADn-PSABhIre4cnftTYXk433XaYMG-l_k9Y `

---

#### Screenshot — Published LinkedIn post

[Assignment screenshot](screenshots/week9-5u.png)

---

# Assignment Questions

Answer the following in your own words:

**1. Why is Terraform used for infrastructure provisioning?**

Terraform automates the creation and management of cloud infrastructure, making it easier to deploy resources consistently and repeat the process when needed.

---

**2. Why are Ansible roles useful for production-style deployments?**

Ansible roles organize tasks into separate, reusable sections, making deployments easier to manage, maintain, and troubleshoot.

---

**3. What is the purpose of `group_vars/web.yml`?**

It stores shared configuration variables for the web server group, such as application settings, database connection details, and application port.

---

**4. Why should database passwords not be committed to GitHub?**

Public repositories can expose passwords to unauthorized people, potentially allowing them to access the database and compromise sensitive information.
---

**5. What is the purpose of Nginx in this deployment?**

Nginx acts as a reverse proxy, receiving public web requests on port 80 and forwarding them to the EpicBook application running on port 8080.
---

**6. Why should the managed MySQL database not be publicly accessible?**

Keeping the database private reduces exposure to external attacks and ensures that only authorized resources, such as the application server, can connect to it.

---

**7. Why is PM2 used for the EpicBook Node.js application?**

PM2 manages the application process, keeps it running in the background, and automatically restarts it if it crashes.

---

**8. What does idempotency mean in Ansible?**

Idempotency means that running the same playbook multiple times should produce the same desired system state without making unnecessary changes each time.

---

**9. What issue did you face during the deployment, and how did you fix it?**

I encountered SSH authentication issues, undefined database variables, and incorrect MySQL command syntax. I fixed them by adding the correct private key to the SSH agent, defining the variables in group_vars/web.yml, and correcting the MySQL command.

---

**10. What security improvement would you make before using this setup in production?**

I would use Ansible Vault to encrypt database credentials, restrict SSH access to trusted IP addresses, and ensure the application and database use secure connections.

---

# Required Files

Confirm that the following files are included in your GitHub repository or assignment folder:

- [ ] `README.md`
- [ ] Terraform files under either `terraform/azure/` or `terraform/aws/`
- [ ] `ansible/ansible.cfg`
- [ ] `ansible/inventory.ini`
- [ ] `ansible/site.yml`
- [ ] `ansible/group_vars/web.yml`
- [ ] `ansible/roles/common/tasks/main.yml`
- [ ] `ansible/roles/nginx/tasks/main.yml`
- [ ] `ansible/roles/nginx/templates/epicbook.conf.j2`
- [ ] `ansible/roles/epicbook/tasks/main.yml`

---

# Submission Instructions

- Add all required screenshots in your submission.
- Full Name must be visible in required screenshots.
- Mention the cloud provider used: Azure or AWS.
- Add the VM public IP address.
- Add the final application URL.
- Add Terraform output proof.
- Add Ansible role tree proof.
- Add all required notes and assignment question answers.
- Add your LinkedIn post URL.
- Do not expose SSH private keys, passwords, cloud credentials, database credentials, Terraform state files, subscription IDs, or account IDs.

---

# Completion Checklist

- [ ] Task 1: Project folder layout created
- [ ] Task 2: Terraform infrastructure provisioned
- [ ] Task 3: SSH key-based access verified
- [ ] Task 4: Ansible inventory and configuration created
- [ ] Task 5: Main Ansible playbook created
- [ ] Task 6: `common` role created
- [ ] Task 7: `nginx` role created
- [ ] Task 8: `epicbook` role created
- [ ] Task 9: Group variables created
- [ ] Task 10: Ansible playbook run completed
- [ ] Task 11: EpicBook deployment verified
- [ ] Terraform files created under only one cloud provider folder
- [ ] One Ubuntu VM was created
- [ ] One managed MySQL database was created
- [ ] SSH port `22` is restricted to the controller public IP
- [ ] HTTP port `80` is accessible
- [ ] MySQL port `3306` is not publicly open
- [ ] `ansible web -i inventory.ini -m ping` returns `SUCCESS`
- [ ] `site.yml` calls the roles in the correct order
- [ ] Database secrets are hidden or handled securely
- [ ] Nginx is active
- [ ] PM2 shows the EpicBook application running
- [ ] EpicBook responds on port `8080`
- [ ] Public URL loads in the browser
- [ ] Cart API verification works
- [ ] Playbook completes with `failed=0`
- [ ] Screenshots 1–27 are included
- [ ] Assignment questions are answered
- [ ] LinkedIn post published
- [ ] LinkedIn post URL added
- [ ] No sensitive information is exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra and The CloudAdvisory, focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## Resources

- DMI Official Website: [https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme)
- University: [https://university.pravinmishra.com?utm_source=github&utm_medium=readme](https://university.pravinmishra.com?utm_source=github&utm_medium=readme)
- Discord Community: [https://discord.pravinmishra.com?utm_source=github&utm_medium=readme](https://discord.pravinmishra.com?utm_source=github&utm_medium=readme)
- Blog: [https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*