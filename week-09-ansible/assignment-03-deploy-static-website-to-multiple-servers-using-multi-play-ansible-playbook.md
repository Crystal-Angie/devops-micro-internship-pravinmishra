# Assignment 03 — Deploy a Static Website to Multiple Servers Using a Multi-Play Ansible Playbook

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Student Details

**Full Name:** Angela Chinyere Chibuike
**Cloud Platform Used:** AWS / Azure  
**Server 1 URL:** `http://135.119.48.130`  
**Server 2 URL:** `http://172.173.95.241`

---

## Purpose

In this assignment, you will create a multi-play Ansible playbook to install Nginx, deploy a static website to two Ubuntu servers, and verify that the website is accessible from both servers.

You may use either AWS EC2 instances or Azure Virtual Machines as your managed servers.

---

# Task 1 — Create the Project Structure

## Goal

Create the required folders and files for the Ansible project.

## Evidence

### Screenshot 1 — Terminal or VS Code showing the complete `static-web` project structure

[Assignment screenshot](screenshots/week9-3a.png)

---

# Task 2 — Configure the Ansible Inventory

## Goal

Add both Ubuntu servers to the Ansible inventory.

## Evidence

### Screenshot 2 — Output of `ansible-inventory -i inventory.ini --graph` showing `web1` and `web2`

[Assignment screenshot](screenshots/week9-3b.png)
---

## Configuration File

Copy and paste the complete contents of your `inventory.ini` file below:

```ini
[web]
172.173.95.241
135.119.48.130

[app]
20.29.69.255

[db]
20.12.215.223

[all:vars]
ansible_user=azureuser
ansible_ssh_private_key_file=~/.ssh/id_ed2****
```

---

# Task 3 — Verify Ansible Connectivity

## Goal

Confirm that the Ansible controller can connect to both servers.

## Evidence

### Screenshot 3 — Ansible ping output showing `SUCCESS` and `pong` for both servers

[Assignment screenshot](screenshots/week9-3c.png)

---

# Task 4 — Download and Personalize the Static Website

## Goal

Download `index.html` to the Ansible controller and personalize the website with your full name.

## Evidence

### Screenshot 4 — Edited `files/index.html` showing the footer line with your full name

[Assignment screenshot](screenshots/week9-3d.png)

---

# Task 5 — Create the Multi-Play Ansible Playbook

## Goal

Create a single Ansible playbook containing separate plays for installation, deployment, and verification.

## Configuration File

Copy and paste the complete contents of your `site.yml` file below:

```yaml
# PLAY 1: Install and configure Web server (Nginx)
- name: Install and configure Nginx
  hosts: web
  become: true

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Ensure nginx is running and enabled
      service:
        name: nginx
        state: started
        enabled: true


# PLAY 2: Deploy Website (Static Content)
- name: Deploy static website
  hosts: web
  become: true

  tasks:
    - name: Copy index.html to web server
      copy:
        src: files/index.html
        dest: /var/www/html/index.html
        owner: www-data
        mode: '0644'
      notify: Restart nginx

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted


# PLAY 3: Verify Deployment
- name: Verify website is live from controller
  hosts: localhost
  gather_facts: false

  tasks:
    - name: Check website response
      uri:
        url: "http://{{item}}"
        status_code: 200
      loop: "{{ groups['web'] }}"
```

---

# Task 6 — Validate the Playbook Syntax

## Goal

Check the playbook for YAML or Ansible syntax errors before running it.

## Evidence

### Screenshot 5 — Successful syntax-check output showing `playbook: site.yml`

[Assignment screenshot](screenshots/week9-3e.png)

---

# Task 7 — Run the Multi-Play Playbook

## Goal

Install Nginx, deploy the website, and verify both servers in one playbook run.

## Evidence

### Screenshot 6 — Play 3 verification showing HTTP `200` for both servers

[Assignment screenshot](screenshots/week9-3f.png)

---

### Screenshot 7 — Final play recap showing `unreachable=0` and `failed=0` for `web1`, `web2`, and `localhost`

[Assignment screenshot](screenshots/week9-3f.png)

---

# Task 8 — Verify Idempotency

## Goal

Run the playbook again and confirm that it does not make unnecessary changes.

## Evidence

### Screenshot 8 — Second playbook run showing the play recap with `changed=0`, `unreachable=0`, and `failed=0` for both web servers

[Assignment screenshot](screenshots/week9-3g.png)

---

# Task 9 — Test Both Websites Manually

## Goal

Confirm that the static website is accessible from both public IP addresses.

## Evidence

### Screenshot 9 — `curl -I` output showing HTTP `200 OK` from both servers

[Assignment screenshot](screenshots/week9-3h1.png)
[Assignment screenshot](screenshots/week9-3h2.png)

---

### Screenshot 10 — Browser showing the website from Server 1 with the public IP and your full name visible

[Assignment screenshot](screenshots/week9-3i.png)

---

### Screenshot 11 — Browser showing the website from Server 2 with the public IP and your full name visible

[Assignment screenshot](screenshots/week9-3j.png)

---

## Website URLs

Add both deployed website URLs below:

```text
Server 1: http://135.119.48.130 
Server 2: http://172.173.95.241
```

---

# Task 10 — Complete the Project README

## Goal

Document how the project works and record what you learned.

## README Content

Copy and paste the complete contents of your `README.md` file below:

```markdown

# Multi-Play Ansible Static Website Deployment

## Project Overview

This project demonstrates how to use Ansible to install Nginx and deploy a static website to two Ubuntu servers. A multi-play playbook handles installation, website deployment, and HTTP verification.

## Environment

- Cloud platform: Azure
- Operating system: Ubuntu 22.04 LTS
- Number of managed servers: 2
- Web server: Nginx

## How to Run the Playbook

First, activate the Python virtual environment:

source <path-to-your-virtual-environment>/bin/activate eg. .venv/bin/activate 

Validate the playbook:

ansible-playbook -i inventory.ini site.yml --syntax-check

Run the playbook:

ansible-playbook -i inventory.ini site.yml

```

---

# LinkedIn Post Required

## Evidence

### LinkedIn Post URL

Paste your LinkedIn post URL here:

`https://www.linkedin.com/posts/angela-chibuike_last-week-i-worked-hands-on-with-%F0%9D%97%94%F0%9D%97%BB%F0%9D%98%80%F0%9D%97%B6%F0%9D%97%AF%F0%9D%97%B9%F0%9D%97%B2-ugcPost-7447360025326587904-V7q-?utm_source=share&utm_medium=member_desktop&rcm=ACoAADn-PSABhIre4cnftTYXk433XaYMG-l_k9Y  `

---

### Screenshot — Published LinkedIn post

[Assignment screenshot](screenshots/week9-2n.png)

---

# Assignment Questions

Answer the following in your own words:

**1. What issue did you face while completing this assignment, and how did you fix it?**

Issues faced:
- Playbook verification failed due to an undefined variable (ansible_host) in the inventory.ini.
- The index.html file was initially left empty/missing content, causing the web server to return an empty response.

Solutions / Fix:
- Updated the playbook to properly reference hosts in the web group.
- Added the missing content to files/index.html and re-ran the playbook to redeploy the website.
- Re-executed the Ansible playbook to apply changes and verified successful deployment.


---

**2. What did you learn from this assignment?**

- Learnt how to write a playbook from Ansible documentation
- Learned how a single Ansible playbook can contain multiple plays, each targeting different hosts or roles (e.g., web, handlers,etc).
- Understood how multi-play structure helps separate responsibilities like provisioning, deployment, and verification.
- Learned that each play runs independently, allowing better organization and clearer debugging when issues occur in the real DevOps pipeline.

---

**3. Why is it useful to split installation, deployment, and verification into separate plays?**

Separating installation, deployment and verification into different plays makes the playbook easier to organise, understand, maintain, and troubleshoot.

---

**4. What is one benefit of using the Ansible `copy` module instead of cloning the website directly from Git on every managed server?**

The copy module transfers website files directly from the controller to managed servers. It also avoids having to clone the website repository separately on every server.

---

**5. What does idempotency mean in this assignment?**

Idempotency means running the playbook repeatedly produces the same desired result without unnecessary changes. The second run should show changed=0 when everything is already configured correctly.

Even though, it doesn't show in my screenshot above due to not taking the screenshot when I carried out the test, however my idempotency tests aligned i.e. changed = 0.

---

**6. What does the Ansible `uri` module verify in Play 3?**

The URI module sends HTTP requests to both web servers to check whether the websites are accessible. An HTTP status code of 200 confirms that the requests were successful.

---

# Required Files

Confirm that the following files are included in your assignment folder:

- [ ] `inventory.ini`
- [ ] `site.yml`
- [ ] `files/index.html`
- [ ] `README.md`

---

# Submission Instructions

- Add all required screenshots in the correct order.
- Full Name must be visible in required screenshots.
- Include both deployed website URLs.
- Paste `inventory.ini`, `site.yml`, and `README.md` as editable text.
- Answer all assignment questions clearly in your own words.
- Add your LinkedIn post URL.
- Do not expose SSH private keys, passwords, cloud account IDs, or other sensitive information.

---

# Completion Checklist

- [ ] Task 1: `static-web` folder structure is complete
- [ ] Task 2: Both servers are listed under the `[web]` group in `inventory.ini`
- [ ] Task 2: Inventory graph shows `web1` and `web2`
- [ ] Task 3: Ansible ping returns `SUCCESS` and `pong` for both servers
- [ ] Task 4: `files/index.html` contains your full name
- [ ] Task 5: `site.yml` contains three separate plays
- [ ] Task 5: Play 1 installs, starts, and enables Nginx
- [ ] Task 5: Play 2 deploys `index.html` using the `copy` module
- [ ] Task 5: Nginx reload handler is included
- [ ] Task 5: Play 3 verifies both web servers from the controller
- [ ] Task 6: Playbook syntax check passes
- [ ] Task 7: First playbook run completes with `unreachable=0` and `failed=0`
- [ ] Task 7: URI verification returns HTTP `200` for both servers
- [ ] Task 8: Second playbook run demonstrates idempotency
- [ ] Task 8: Second run shows `changed=0` for both web servers
- [ ] Task 9: Both `curl -I` commands return HTTP `200 OK`
- [ ] Task 9: Website loads from Server 1
- [ ] Task 9: Website loads from Server 2
- [ ] Task 9: Full name is visible on both deployed websites
- [ ] Task 10: `README.md` contains all required explanations
- [ ] Screenshots 1–11 are included
- [ ] `inventory.ini`, `site.yml`, and `README.md` are pasted as editable text
- [ ] Both website URLs are included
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