# Capstone Assignment — Deploy the Book Review App Using Terraform and Claude Code Agentic AI

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Student Details

**Full Name:** ANGELA .C. CHIBUIKE 
**Cloud Platform:** AWS or Azure
**GitHub Repository URL:** https://github.com/pravinmishraaws/book-review-app
**Public Application URL / Load-Balancer DNS:** ' http://public-alb-1718771357.us-east-1.elb.amazonaws.com '

---

## Purpose

Deploy the Book Review App using Terraform on AWS or Azure in a secure, highly available, production-style three-tier architecture. Use Claude Code, specialized subagents, Terraform MCP, and validation hooks to support the engineering workflow while keeping all infrastructure-changing operations under human control.

---

# Task 0 — Prepare the Project and Agentic AI Environment

## Goal

Prepare the Book Review App project and configure the provided Claude Code Agentic AI starter kit with project context, specialized subagents, Terraform MCP, validation hooks, and safety guardrails.

## Evidence

### Screenshot 1 — Project `CLAUDE.md`

Add a screenshot of the project `CLAUDE.md` showing the three-tier architecture, security boundaries, Terraform requirements, and human-approval rules.

[Assignment screenshot](screenshots/week8-5a1.png)
[Assignment screenshot](screenshots/week8-5a2.png)
[Assignment screenshot](screenshots/week8-5a3.png)

---

### Screenshot 2 — Terraform Engineer Subagent

Add a screenshot showing the Terraform Engineer subagent configuration.

[Assignment screenshot](screenshots/week8-5b1.png)
[Assignment screenshot](screenshots/week8-5b2.png)

---

### Screenshot 3 — Architecture and Security Reviewer Subagent

Add a screenshot showing the Architecture and Security Reviewer subagent configuration.

[Assignment screenshot](screenshots/week8-5c1.png)
[Assignment screenshot](screenshots/week8-5c2.png)

---

### Screenshot 4 — Terraform MCP Connection

Add a screenshot showing Terraform MCP connected and available.

[Assignment screenshot](screenshots/week8-5d.png)

---

### Screenshot 5 — Validation Hooks

Add a screenshot showing the configured Claude Code validation hooks.

[Assignment screenshot](screenshots/week8-5e.png)

---

# Task 1 — Design the Three-Tier Architecture

## Goal

Design the required secure, highly available three-tier architecture and create an architecture diagram before building the infrastructure.

The diagram must show:

- VPC or VNet
- Availability Zones or equivalent availability locations
- Six subnets
- Internet connectivity
- NAT or outbound design
- Public load balancer
- Web Tier
- Internal load balancer
- Application Tier
- Managed MySQL
- Read replica
- Main traffic flow

## Architecture Diagram

[Assignment screenshot](screenshots/week8-5f.png)

---

# Task 2 — Build the Terraform Networking and Security Layers

## Goal

Create the modular Terraform project and implement the network and security layers across the required public and private subnets.

## Evidence

### Screenshot 6 — Modular Terraform Project Structure

Add a screenshot showing the modular Terraform project structure.

[Assignment screenshot](screenshots/week8-5g.png)

---

### Screenshot 7 — Six-Subnet Architecture

Add a screenshot showing the six-subnet architecture across two availability locations.

[Assignment screenshot](screenshots/week8-5f.png)

---

### Screenshot 8 — Public and Private Tier Separation

Add a screenshot showing the public and private tier separation, including routing and security boundaries.

[Assignment screenshot](screenshots/week8-5h1.png)
[Assignment screenshot](screenshots/week8-5h2.png)

---

# Task 3 — Build the Load-Balancing and Compute Layers

## Goal

Deploy the public and internal load balancers and the Web and Application compute resources required by the Book Review App.

## Evidence

### Screenshot 9 — Web and Application Compute

Add a screenshot showing the Web and Application compute resources in their required subnets.

[Assignment screenshot](screenshots/week8-5i.png)

---

### Screenshot 10 — Public Load Balancer

Add a screenshot showing the internet-facing public load balancer.

[Assignment screenshot](screenshots/week8-5j.png)

---

### Screenshot 11 — Internal Load Balancer

Add a screenshot showing the private internal load balancer.

[Assignment screenshot](screenshots/week8-5k.png)

---

### Screenshot 12 — Healthy Targets

Add a screenshot showing healthy target groups or backend pools.

[Assignment screenshot](screenshots/week8-5j.png)
[Assignment screenshot](screenshots/week8-5k.png)


---

# Task 4 — Build the Managed MySQL Database Layer

## Goal

Deploy a private, highly available managed MySQL database with a read replica and restrict database connectivity to the Application Tier.

## Evidence

### Screenshot 13 — Managed MySQL Database

Add a screenshot showing the managed MySQL database deployment.

[Assignment screenshot](screenshots/week8-5l1.png)

---

### Screenshot 14 — High Availability

Add a screenshot showing the Multi-AZ or high-availability configuration.

[Assignment screenshot](screenshots/week8-5l2.png)

---

### Screenshot 15 — Read Replica

Add a screenshot showing the read replica configuration.

[Assignment screenshot](screenshots/week8-5l2.png)

---

### Screenshot 16 — Private Database Access

Add a screenshot showing that the database is private and accepts MySQL traffic only from the Application Tier.

[Assignment screenshot](screenshots/week8-5m.png)

---

# Task 5 — Validate, Review, and Apply the Terraform Configuration

## Goal

Validate the Terraform configuration, review the execution plan using both Agentic AI and human judgment, and apply the infrastructure changes only after all required checks pass.

## Evidence

### Screenshot 17 — Terraform Validation

Add a screenshot showing successful `terraform validate` output.

[Assignment screenshot](screenshots/week8-5n.png)

---

### Screenshot 18 — Terraform Plan

Add a screenshot showing the Terraform plan output.

[Assignment screenshot](screenshots/week8-5n2.png)

---

### Screenshot 19 — Terraform Apply

Add a screenshot showing successful `terraform apply` completion.

[Assignment screenshot](screenshots/week8-5o.png)

---

# Task 6 — Deploy and Configure the Book Review Application

## Goal

Deploy and configure the Book Review App across the Web, Application, and Database tiers and verify the complete application functionality.

## Evidence

### Screenshot 20 — Homepage

Add a screenshot showing the Book Review App homepage through the public endpoint.

[Assignment screenshot](screenshots/week8-5p.png)

---

### Screenshot 21 — Login or Authentication

Add a screenshot showing successful login or authentication.

[Assignment screenshot](screenshots/week8-q1.png)
[Assignment screenshot](screenshots/week8-5q.png)

---

### Screenshot 22 — Book Data

Add a screenshot showing the book listing or book details.

[Assignment screenshot](screenshots/week8-5q.png)

---

### Screenshot 23 — Review Functionality

Add a screenshot showing the review functionality working successfully.

[Assignment screenshot](screenshots/week8-5r.png)

---

### Screenshot 24 — Backend or API Evidence

Add a screenshot showing that the backend or API is working successfully.

[Assignment screenshot](screenshots/week8-5r.png)

---

### Screenshot 25 — Database Reads and Writes

Add a screenshot showing successful database reads and writes.

[Assignment screenshot](screenshots/week8-5r.png)

## Public Application URL

**Public Application URL / DNS:** ' http://public-alb-1718771357.us-east-1.elb.amazonaws.com '

---

# Task 7 — Demonstrate the Agentic AI Workflow

## Goal

Demonstrate how Claude Code assisted with Terraform generation, architecture and security review, and evidence-based troubleshooting while infrastructure-changing decisions remained under human control.

You do not need to submit your complete Claude Code conversation history. Include only focused evidence.

## Evidence

### Screenshot 26 — AI-Assisted Terraform Generation

Add a screenshot showing one useful example of AI-assisted Terraform generation or improvement.

[Assignment screenshot](screenshots/week8-5s.png)

---

### Screenshot 27 — Architecture or Security Review

Add a screenshot showing one structured architecture or security review result.

[Assignment screenshot](screenshots/week8-5t.png)

---

### Screenshot 28 — AI-Assisted Troubleshooting

Add a screenshot showing one AI-assisted troubleshooting interaction based on collected evidence.

[Assignment screenshot](screenshots/week8-5u.png)

---

# Task 8 — Complete the Final Architecture Review

## Goal

Review the completed infrastructure against the original capstone requirements and resolve significant architecture, security, reliability, and cost issues.

Confirm that the final review covers:

- Tier separation
- Availability
- Public exposure
- Routing
- Security rules
- Load balancing
- Database privacy
- Secrets
- Terraform quality
- Module structure
- Reliability
- Obvious cost risks

Use Screenshot 27 as the focused evidence for the structured architecture or security review.

---

# Task 9 — Answer the Reflection Questions

## Goal

Reflect on the architecture, Terraform implementation, and Agentic AI workflow. Answer each question briefly in your own words.

## Architecture

### 1. Why did you separate the Web, Application, and Database tiers?

Separating the infrastructure into distinct tiers enforces a strict defense-in-depth and separation of concerns strategy. By isolating the frontend, backend business logic, and database, a security compromise or traffic spike in one layer does not automatically expose or compromise the others. It significantly limits the radius of potential failures or attacks.

### 2. Why is the Application Tier private?

The backend handles sensitive business logic. Making it private ensures people on the internet cannot access it directly. It only receives authenticated, balanced traffic routed through the internal load balancer.

### 3. Why is MySQL private?

The database holds persistent, sensitive application data. Keeping MySQL entirely private with no internet route or public accessibility prevents direct external threats and database attacks.

### 4. Why are multiple Availability Zones used?

Using multiple Availability Zones ensures high availability and fault tolerance. If an entire data center or power outage affects one Availability Zone, resources deployed in the secondary zone continue running, preventing total application downtime.

### 5. What is the difference between Multi-AZ/high availability and a read replica?

- Multi-AZ / High Availability provides automatic failover and redundancy. If the primary database instance fails or crashes, the cloud provider automatically promotes the standby replica in another AZ to maintain uptime.

- Read Replica focuses on performance and scalability. It handles read-heavy queries by offloading read operations away from the primary database instance.

## Terraform

### 6. How did you divide your Terraform into modules?

The project was structured into logical, reusable functional boundaries:

- Network Module: Manages the VPC, subnets across multiple AZs, Internet Gateway, and route tables.

- Security Module: Manages tier-specific Security Groups and least-privilege access rules.

- Load-Balancer Module: Provisions public and internal load balancers, listeners, and target groups.

- Compute Module: Provisions the frontend and backend instances along with bootstrap configurations.

- Database Module: Provisions the managed MySQL database, subnet groups, and read replicas.

### 7. How do the modules communicate through variables and outputs?

Modules help pass data between resources while maintaining clean interfaces:

- Variables allow the root module to pass configuration settings (like VPC IDs, subnet IDs, or security group rules) down into child modules.

- Outputs expose generated resource attributes (like subnet IDs or database endpoints) from child modules so the root module can capture them and pass them as inputs to other dependent modules.


### 8. What did you specifically check in `terraform plan`?

- I checked that Terraform was adding the right resources without accidentally deleting anything important, and ensured that the overall count of added, changed, or destroyed resources matched expectations. I also made sure no private backend or database servers were assigned public IP addresses. I also checked for correct distribution of resources across Availability Zones.

## Agentic AI

### 9. What was the purpose of `CLAUDE.md`?

It acted as the rulebook/core instruction manual for Claude Code. It defined project-specific constraints, told the AI how our 3-tier setup worked, which ports to use, secret-handling rules, validation standards, and the requirement for human approval before applying changes.


### 10. What work did the Terraform Engineer subagent perform?

The Terraform Engineer subagent assisted with architecture planning, designing modules, writing initial HCL resource configurations, structuring variables and outputs, establishing module relationships, and resolving syntax or validation errors.

### 11. What did the Architecture and Security Reviewer identify?

The Architecture and Security Reviewer audited configurations for security and design flaws, specifically checking for unintended public exposure, missing private subnet isolation, overly broad security group ingress rules, secret leakage risks, and proper load-balancer placement.

### 12. Why did you use Terraform MCP instead of relying only on Claude's existing Terraform knowledge?

Because Terraform tools update often. Terraform MCP provided direct access to current, up-to-date provider documentation, resource arguments, and module style guidelines. This prevented reliance on potentially outdated pre-training knowledge and ensured that resource blocks matched current provider schemas.

### 13. What was the purpose of your validation hooks?

They ran automatic checks (like code formatting and validation tests) whenever changes were made. This caught simple mistakes early before any infrastructure changes were attempted.

### 14. Describe one real issue Claude helped you troubleshoot.

Claude helped analyze connection errors between the backend application and the database by checking the security group firewall rules. It traced the issue to missing port 3306 access and helped fix the configuration so the backend could successfully talk to MySQL.

### 15. Describe one recommendation you reviewed, modified, or rejected instead of accepting blindly.

Claude initially suggested a broad security group rule that allowed wider internal access than necessary. I modified the rule to restrict access strictly to the single Application Tier security group, ensuring it followed the principle of least privilege.

---

# Task 10 — Publish the Mandatory LinkedIn Post

## Goal

Publish a LinkedIn post describing the capstone, the technical work completed, the Agentic AI workflow, and the lessons learned.

Write the post in your own words, include at least one project image or other proof, and ensure that it can be viewed by the submission reviewer.

## LinkedIn Post URL

**LinkedIn Post URL:** [https://www.linkedin.com/posts/angela-chibuike_terraform-aws-infrastructureascode-ugcPost-7444425485335453696-vNDu?utm_source=share&utm_medium=member_desktop&rcm=ACoAADn-PSABhIre4cnftTYXk433XaYMG-l_k9Y]

---

# Submission Instructions

- Complete Tasks 0–10 in sequence.
- Include all Screenshots 1–28 exactly as specified.
- Ensure that your full name is visible in the required screenshots.
- Include the selected cloud platform.
- Include the completed architecture diagram.
- Include the modular Terraform project structure.
- Include the working public application URL or public load-balancer DNS.
- Include all required Agentic AI workflow evidence.
- Answer all 15 reflection questions briefly in your own words.
- Include the published LinkedIn post URL.
- Do not expose cloud credentials, database passwords, SSH private keys, JWT secrets, access tokens, account IDs, Terraform state containing sensitive values, or other confidential information.
- Review all screenshots and project files carefully before submitting through GitHub.

---

# Completion Checklist

- [ ] Selected AWS or Azure
- [ ] Added and reviewed the Agentic AI starter files
- [ ] Configured `CLAUDE.md`
- [ ] Configured the Terraform Engineer subagent
- [ ] Configured the Architecture and Security Reviewer subagent
- [ ] Connected Terraform MCP
- [ ] Configured validation hooks and safety guardrails
- [ ] Created the architecture diagram
- [ ] Created the six-subnet design
- [ ] Configured public Web Tier routing
- [ ] Kept the Application Tier private
- [ ] Kept the Database Tier private
- [ ] Configured tier-specific Security Groups or NSGs
- [ ] Restricted backend port `3001`
- [ ] Restricted MySQL port `3306` to the Application Tier
- [ ] Created the public load balancer
- [ ] Created the internal load balancer
- [ ] Configured listeners and health checks
- [ ] Deployed the Web Tier compute resources
- [ ] Deployed the private Application Tier compute resources
- [ ] Provisioned private managed MySQL
- [ ] Configured Multi-AZ or high availability
- [ ] Configured a read replica
- [ ] Created the modular Terraform project
- [ ] Used variables, outputs, and module dependencies
- [ ] Used current Terraform documentation through MCP
- [ ] Used hooks for deterministic validation
- [ ] Completed `terraform fmt`
- [ ] Completed `terraform validate`
- [ ] Reviewed `terraform plan`
- [ ] Completed the Terraform Engineer review
- [ ] Completed the Architecture and Security review
- [ ] Applied the infrastructure only after human approval
- [ ] Deployed and configured the backend
- [ ] Deployed and configured the frontend
- [ ] Configured Nginx where required
- [ ] Configured the internal backend endpoint
- [ ] Configured the public frontend endpoint
- [ ] Verified the homepage
- [ ] Verified login or authentication
- [ ] Verified book data
- [ ] Verified review functionality
- [ ] Verified the backend API
- [ ] Verified database reads and writes
- [ ] Verified healthy load-balancer targets
- [ ] Included AI-assisted Terraform generation evidence
- [ ] Included one architecture or security review
- [ ] Included one AI-assisted troubleshooting example
- [ ] Completed the final architecture review
- [ ] Answered all 15 reflection questions
- [ ] Published the mandatory LinkedIn post
- [ ] Added the LinkedIn post URL
- [ ] Captured all 28 required screenshots
- [ ] Confirmed that my full name is visible in the required screenshots
- [ ] Checked that no secrets or sensitive information are exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory), focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations through hands-on experience.

---

## Resources

- Book Review App Repository: [https://github.com/pravinmishraaws/book-review-app](https://github.com/pravinmishraaws/book-review-app)
- DMI Official Website: [https://dmi.pravinmishra.com](https://dmi.pravinmishra.com)
- University: [https://university.pravinmishra.com](https://university.pravinmishra.com)
- Discord Community: [https://discord.pravinmishra.com](https://discord.pravinmishra.com)
- Blog: [https://dmi.pravinmishra.com/blog](https://dmi.pravinmishra.com/blog)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra on LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory on LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
