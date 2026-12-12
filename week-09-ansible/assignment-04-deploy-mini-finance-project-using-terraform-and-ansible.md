# Assignment 04 — Deploy Mini Finance on Azure Using Terraform and Ansible

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will provision Azure infrastructure using Terraform and deploy the Mini Finance website using an Ansible multi-play playbook.

Terraform will create the Azure Virtual Machine and networking resources. Ansible will install Nginx, clone the Mini Finance repository, deploy the website, and verify the deployment.

---

# Task 1 — Create the Project Structure

## Goal

Create separate directories and files for the Terraform infrastructure and Ansible configuration.

### Evidence

#### Screenshot 1 — Terminal or VS Code showing the complete `mini-finance` project structure

[Assignment screenshot](screenshots/week9-4a.png)

---

### Notes

Folder Layout I Used:

mini-finance-ansible/
├─ terraform/
│  ├─ providers.tf
│  ├─ main.tf
│  
├─ ansible/
│  ├─ inventory.ini
│  └─ site. yml       # multi-play
└─ README.md


---

# Task 2 — Create the Azure Infrastructure Using Terraform

## Goal

Use Terraform to provision an Ubuntu Virtual Machine with the required Azure networking and security resources.

### Evidence

#### Screenshot 2 — Terraform code showing the `Allow-SSH` rule for port `22` and the `Allow-HTTP` rule for port `80`

[Assignment screenshot](screenshots/week9-4a.png)

---

#### Screenshot 3 — Terraform code showing the association between `nsg-mini-finance` and `nic-mini-finance`

[Assignment screenshot](screenshots/week9-4b.png)

---

### Notes

Used a subnet-level NSG association allowing the security rules to apply to all resources connected to that subnet, rather than associating the NSG with only one network interface. This provides a simpler and more centralised way to manage network security for resources within the subnet.

---

# Task 3 — Initialize and Apply the Terraform Configuration

## Goal

Format and validate the Terraform configuration, review the execution plan, and provision the Azure infrastructure.

### Evidence

#### Screenshot 4 — End of the `terraform apply` output showing `Apply complete!` with no errors

[Assignment screenshot](screenshots/week9-4c.png)

---

#### Screenshot 5 — Output of `terraform output public_ip` showing the VM’s public IP address

[Assignment screenshot](screenshots/week9-4c.png)

---

### Notes

Setting up, creating project infrastructure (layout) and deployment of full infrastructure on Azure using Terraform
Infrastructure: Azure Resource Group, VNet, Subnet, NSG,  Ubuntu VM, NSG rules for SSH (22) and HTTP (80)

---

# Task 4 — Verify Passwordless SSH Access

## Goal

Confirm that the Ansible controller can connect to the Terraform-provisioned Azure VM using SSH key authentication.

### Evidence

#### Screenshot 6 — Passwordless SSH command and the returned `mini-finance` hostname

[Assignment screenshot](screenshots/week9-4d.png)

---

### Notes

Passwordless ssh check was successful from the Ansible controller, hostname is alsi shown in the image above.

---

# Task 5 — Create the Ansible Inventory and Verify Connectivity

## Goal

Add the Terraform-provisioned Azure VM to the Ansible inventory and confirm that Ansible can connect to it.

### Evidence

#### Screenshot 7 — Ansible ping output showing `SUCCESS` and `pong` from the Azure VM

[Assignment screenshot](screenshots/week9-4d.png)

---

### Configuration File

Copy and paste the complete contents of your `ansible/inventory.ini` file below:

```ini
[web]
20.29.96.25
 
[web:vars]
ansible_user=azureuser
ansible_ssh_private_key_file=~/.ssh/id_ed25***
```

---

# Task 6 — Create the Multi-Play Ansible Playbook

## Goal

Create one Ansible playbook containing separate plays to install Nginx, deploy the Mini Finance website, and verify the deployment.

### Evidence

#### Screenshot 8 — `site.yml` showing Play 1 and the beginning of Play 2

Screenshot must show:

- Play 1 targeting the `web` group
- Installation of `nginx`, `git`, and `rsync`
- Nginx service configured as started and enabled
- Beginning of Play 2 with the Git repository URL and synchronization task

[Assignment screenshot](screenshots/week9-4e.png)

---

#### Screenshot 9 — `site.yml` showing the deployment destination, handler, and Play 3 verification

Screenshot must show:

- Website destination `/var/www/html/`
- Ownership set to `www-data:www-data`
- Nginx reload handler
- Play 3 targeting `localhost`
- The `uri` verification and `assert` condition

[Assignment screenshot](screenshots/week9-4f.png)
[Assignment screenshot](screenshots/week9-4g.png)

---

### Configuration File

Copy and paste the complete contents of your `ansible/site.yml` file below:

```yaml
#Play 1: Install & Configure Nginx
- name: Install Nginx
  hosts: web
  become: true

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install nginx + git
      apt:
        name:
          - nginx
          - git
        state: present

    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes


# Play 2: Clone & Deploy Mini Finance Site
- name: Deploy Mini Finance Site
  hosts: web
  become: true

  tasks:
    - name: Clone repository
      git:
        repo: https://github.com/pravinmishraaws/mini_finance
        dest: /tmp/mini-finance
        depth: 1

    - name: Copy site to nginx folder
      copy:
        src: /tmp/mini-finance/
        dest: /var/www/html/
        remote_src: yes
        mode: preserve
      notify: reload nginx

    - name: Set permissions
      file:
        path: /var/www/html/
        owner: www-data
        group: www-data
        recurse: yes

  handlers:
    - name: reload nginx
      service:
        name: nginx
        state: reloaded        

#Play 3: Verify Deployment
- name: Verify Website
  hosts: localhost
  tasks:
    - name: Check website status
      uri:
        url: "http://20.29.96.25"
        method: GET
        status_code: 200
      register: result

    - name: Show response
      debug:
        var: result.status

    - name: Assert site is working
      assert:
        that:
          - result.status == 200
        fail_msg: "Website is NOT reachable"
        success_msg: "Website is live and returning HTTP 200"
        
```

---

# Task 7 — Validate and Run the Ansible Playbook

## Goal

Validate the syntax of the multi-play Ansible playbook and run it to install Nginx, deploy the Mini Finance website, and verify the deployment.

### Evidence

#### Screenshot 10 — Successful playbook syntax check showing `playbook: site.yml`

[Assignment screenshot](screenshots/week9-4h.png)

---

#### Screenshot 11 — Play 3 output showing the successful HTTP verification and assertion

[Assignment screenshot](screenshots/week9-4i.png)

---

#### Screenshot 12 — Final `PLAY RECAP` showing `failed=0` and `unreachable=0`

[Assignment screenshot](screenshots/week9-4i.png)

---

### Notes

Set up and ran Ansible multi-playbook - 3 plays -to deploy Mini Finance site.
Later Updated play 3 to ensure; 
Ansible checks my site
It gets HTTP 200 and
Output clearly shows success.


---

# Task 8 — Test the Mini Finance Website in a Browser

## Goal

Confirm that the Mini Finance website is publicly accessible through the Azure VM’s public IP address.

### Evidence

#### Screenshot 13 — Mini Finance website successfully loading in the browser, with the Azure VM’s public IP address visible in the address bar

[Assignment screenshot](screenshots/week9-4j.png)

---

### Website URL

Add your deployed website URL below:

```text
"http://20.29.96.25" 
```

---

# Task 9 — Create the Project README

## Goal

Create a `README.md` file to document the Mini Finance infrastructure and deployment project.

### Evidence

#### Screenshot 14 — Completed `README.md` displayed in the VS Code Markdown preview or terminal

[Assignment screenshot](screenshots/week9-4k.png)

---

### README Content

Copy and paste the complete contents of your `README.md` file below:

```markdown
v# Mini Finance on Azure

Provisions an Azure VM with Terraform, then uses Ansible to install Nginx and deploy the [mini_finance](https://github.com/pravinmishraaws/mini_finance) static site to it.

## Project layout

```
terraform/   Azure infrastructure (resource group, network, NSG, public IP, Ubuntu VM)
ansible/     Configuration and deployment (Nginx + site files)
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads)
- [Ansible](https://docs.ansible.com/) (run from Linux, macOS, or WSL)
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), logged in with `az login`
- An SSH key pair at `~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub`

## 1. Create the infrastructure (Terraform)

```bash
cd terraform
terraform init
terraform apply
```
This creates:

- Resource group `rg-mini-finance` (Central US)
- Virtual network `10.0.0.0/16` with subnet `10.0.1.0/24`
- Network security group allowing inbound SSH (22) and HTTP (80)
- Static public IP and a NIC
- Ubuntu 22.04 VM `vm-mini-finance` (`Standard_B1s`), user `azureuser`, SSH key login only

When it finishes, Terraform prints the `public_ip` output. Use that value for Ansible.

## 2. Configure and deploy (Ansible)

Set the VM's IP in `ansible/inventory.ini`:

```ini
[web]
<public_ip>

[web:vars]
ansible_user=azureuser
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```
Then run the playbook:

```bash
cd ansible
ansible-playbook -i inventory.ini site.yml
```
The playbook runs three plays:

1. **Install Nginx**: installs Nginx and Git, and starts and enables Nginx.
2. **Deploy the site**: clones the mini_finance repo, copies it to `/var/www/html/`, sets ownership to `www-data`, and reloads Nginx.
3. **Verify**: checks that `http://<ip>` returns HTTP 200 and fails the run if it does not.

## Access the site

Open `http://<public_ip>` in a browser.

## Cleanup

```bash
cd terraform
terraform destroy
```
## Notes

- The IP `20.29.96.25` is hardcoded in `ansible/site.yml` (the verify play). If the VM is recreated and gets a new IP, update that line too.
- The NSG allows SSH and HTTP from any source address.
- `terraform/terraform.tfstate` and its backup hold Terraform's record of the Azure resources and may contain sensitive values. Keep them locally and do not share them. The root `.gitignore` excludes them, so they stay out of git if you add this folder to a repository.

```
---

# LinkedIn Post Required

## Evidence

#### Screenshot 15 — Published LinkedIn post showing the text and at least one deployment screenshot

[Assignment screenshot](screenshots/week9-4l.png)

---

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

`https://www.linkedin.com/posts/angela-chibuike_last-week-i-worked-hands-on-with-%F0%9D%97%94%F0%9D%97%BB%F0%9D%98%80%F0%9D%97%B6%F0%9D%97%AF%F0%9D%97%B9%F0%9D%97%B2-ugcPost-7447360025326587904-V7q-?utm_source=share&utm_medium=member_desktop&rcm=ACoAADn-PSABhIre4cnftTYXk433XaYMG-l_k9Y `

---

### LinkedIn Submission Notes

**One challenge you faced and how you fixed it:**

- Issues Faced:
Playbook initially kept throwing unresolved error at play 2 - during git clone

- Solution:
I was able to get the right directory and updated this in my playbook, after which it ran successfully.


---

**One real-world example where you can use this learning:**

Deploying a company website or a simple internal business application, such as an employee leave-management or inventory-tracking application.
Terraform can provision the required infrastructure, while Ansible installs the necessary software, configures the servers, deploys the application, and verifies that it is running. This reduces manual work, saves time, and makes application deployment easier to manage and repeat.
---

# Assignment Questions

Answer the following in your own words:

**1. What did you provision using Terraform in this assignment?** 

I used Terraform to provision the Azure infrastructure and networking required for the project. This included a resource group, virtual network, subnet, network security group, static public IP, network interface, and Ubuntu virtual machine.
---

**2. What did Ansible configure and deploy in this assignment?**

Ansible ran three plays to install, deploy, and verify the Mini Finance website. It installed Nginx and Git, started and enabled Nginx, cloned the website from GitHub, copied the files to /var/www/html/, and set the correct ownership. Finally, it checked that the website returned HTTP status 200.

---

**3. Why is SSH access on port `22` restricted to your public IP address?**

SSH is used to remotely access and manage the server. Restricting port 22 to my public IP prevents unauthorised users from attempting to connect to the VM.

---

**4. Why is HTTP port `80` open to the internet?**

The website is a public site, so visitors need port 80 to reach it. The NSG allows HTTP from any address for this reason.

---

**5. What is the purpose of the Ansible inventory file?**

The inventory tells Ansible which hosts to manage and how to connect to them. In this project, inventory.ini lists the VM's IP under [web], SSH username, and private key location.

---

**6. Why does the playbook use separate plays for install, deploy, and verify?**

The playbook uses different plays to seperate roles and organise the workflow. Each play has a specific job: install the software, deploy the site, then verify the result. If something fails, you can see which stage failed. Separate plays also let you run one stage again without repeating the others.This makes the playbook easier to understand, maintain, and troubleshoot.

---

**7. Why is `rsync` useful when deploying website files?**

Rsync is useful because it transfers only new or modified files, making deployment faster and reducing unnecessary data transfer. 

I used the Ansible copy module because the website files had already been cloned onto the VM. It allowed me to copy the files from /tmp/mini-finance/ to Nginx's web directory, /var/www/html/. I also used it to preserve file permissions during deployment. For this assignment, copy was a straightforward way to deploy the website without needing an additional synchronisation process.

---

**8. What does the Ansible `uri` module verify in this assignment?**

The uri module sends an HTTP GET request to the website's public IP address to check whether it is accessible. An HTTP status code of 200 means the request was successful. If the website does not return the expected status, the verification fails with "Website is NOT reachable."
---

**9. What issue did you face during this assignment, and how did you fix it?**

I initially encountered an error in Play 2 during the Git clone task. I fixed it by correcting the destination directory in my playbook. After updating the path, the playbook ran successfully.

---

**10. What did you learn from using Terraform and Ansible together?**

I learned how Terraform and Ansible work together to automate infrastructure and application deployment. Terraform creates the required Azure resources, while Ansible configures the VM and deploys the website. Using both tools makes the process more organised and repeatable.

---

# Required Files

Confirm that the following files are included in your assignment folder:

- [ ] `.gitignore`
- [ ] `README.md`
- [ ] `terraform/providers.tf`
- [ ] `terraform/main.tf`
- [ ] `terraform/variables.tf`
- [ ] `terraform/outputs.tf`
- [ ] `ansible/inventory.ini`
- [ ] `ansible/site.yml`

---

# Submission Instructions

- Add all required screenshots in the correct order.
- Full Name must be visible in required screenshots.
- Add the Azure VM public IP address.
- Add the final Mini Finance website URL.
- Paste `inventory.ini`, `site.yml`, and `README.md` as editable text.
- Answer all assignment questions clearly in your own words.
- Add your LinkedIn post URL.
- Do not expose SSH private keys, passwords, Azure credentials, subscription IDs, Terraform state contents, or other sensitive information.

---

# Completion Checklist

- [ ] Task 1: `mini-finance` project structure created
- [ ] Task 1: `.gitignore` created
- [ ] Task 2: Terraform Azure infrastructure code created
- [ ] Task 2: `Allow-SSH` rule configured for port `22`
- [ ] Task 2: `Allow-HTTP` rule configured for port `80`
- [ ] Task 2: NSG associated with the Network Interface
- [ ] Task 3: `terraform fmt` completed
- [ ] Task 3: `terraform init` completed
- [ ] Task 3: `terraform validate` completed successfully
- [ ] Task 3: `terraform apply` completed successfully
- [ ] Task 3: `terraform output public_ip` displayed the VM public IP
- [ ] Task 4: Passwordless SSH works from the Ansible controller
- [ ] Task 5: `inventory.ini` created
- [ ] Task 5: Ansible ping returns `SUCCESS` and `pong`
- [ ] Task 6: `site.yml` contains three separate plays
- [ ] Task 6: Play 1 installs Nginx, Git, and rsync
- [ ] Task 6: Play 2 clones and deploys the Mini Finance website
- [ ] Task 6: Play 3 verifies HTTP status code `200`
- [ ] Task 7: Playbook syntax check passes
- [ ] Task 7: Ansible playbook completes successfully
- [ ] Task 7: Final recap shows `failed=0` and `unreachable=0`
- [ ] Task 8: Mini Finance website loads in the browser
- [ ] Task 8: Azure VM public IP is visible in the browser screenshot
- [ ] Task 9: `README.md` completed
- [ ] Screenshots 1–15 are included
- [ ] `inventory.ini`, `site.yml`, and `README.md` are pasted as editable text
- [ ] Assignment questions are answered
- [ ] LinkedIn post published with Anyone visibility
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