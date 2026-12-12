# Assignment 6 — AI-Assisted Terraform Drift and Policy Review

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Student Details

**Full Name:** ANGELA .C. CHIBUIKE
**GitHub Repository/Folder URL:** Add your GitHub URL here

---

## Purpose

Build a read-only Terraform drift and policy review workflow using Bash, Terraform plan data, `jq`, Claude Code, a reusable `/tf-drift-review` Skill, and a `PreToolUse` safety hook.

The workflow must follow this pattern:

```text
Gather Evidence
  --> Analyze with Agentic AI
  --> Human Reviews and Acts
  --> Verify the Result
```

The `/tf-drift-review` Skill and `tf-drift-check.sh` must never run `terraform apply`, `terraform destroy`, or commands using `-auto-approve`.

---

# Task 1 — Confirm the Clean Baseline and Create the Workspace

## Goal

Confirm that your Terraform configuration and deployed infrastructure are currently aligned before building the drift-review workflow.

## Evidence

### Screenshot 1 — Clean Terraform Plan

Add a screenshot of `terraform plan` showing no pending changes.

[Assignment screenshot](screenshots/week8-6a.png)

---

### Screenshot 2 — Assignment Workspace

Add a screenshot of the folder structure showing `AI Assignment/`, `reports/`, and the Terraform project.

[Assignment screenshot](screenshots/week8-6b.png)

## Questions

### 1. What does `No changes` tell you about the current relationship between Terraform and the deployed infrastructure?

It means Terraform's configuration matches the current infrastructure state, and there are no pending changes to apply.

### 2. Why is a clean baseline important before introducing a test change?

A clean baseline provides a reliable starting point. It helps to identify which changes are caused by our controlled test rather than existing infrastructure differences.

---

# Task 2 — Create Project Context and Safety Rules in `CLAUDE.md`

## Goal

Provide Claude Code with clear project context, evidence requirements, and safety boundaries.

## Evidence

### Screenshot 3 — Project Context and Safety Rules

Add a screenshot of `CLAUDE.md` open in VS Code showing the Project Overview, Review Workflow, Safety Rules, and Output Rules.

[Assignment screenshot](screenshots/week8-6c.png)

## Questions

### 1. Why should Claude receive project-specific rules about what counts as valid evidence?

Project-specific rules help Claude use the correct Terraform reports and evidence when analyzing infrastructure changes. They also reduce unsupported assumptions.

### 2. Why must the human remain responsible for running `terraform apply`?

Terraform apply can modify or destroy infrastructure. Human approval ensures that changes are reviewed and understood before execution.

### 3. Which rule prevents Claude from declaring a change safe without evidence?

The rule stating that Claude must not claim a change is safe unless the available evidence supports that conclusion.

---

# Task 3 — Build the Terraform Drift and Policy Check Script

## Goal

Create a Bash script that gathers Terraform plan evidence and checks it for destructive actions and unsafe ingress rules.

## Evidence

### Screenshot 4 — Script Variables and Checks Array

Add a screenshot of the top section of `tf-drift-check.sh` showing the variables and `checks` array.

[Assignment screenshot](screenshots/week8-6d.png)

---

### Screenshot 5 — Destructive-Action and Open-Ingress Checks

Add a screenshot showing `check_destructive_actions` and `check_open_ingress`, including the `jq` checks.

[Assignment screenshot](screenshots/week8-6e1.png)
[Assignment screenshot](screenshots/week8-6e2.png)

---

### Screenshot 6 — Script Validation and Permissions

Add a screenshot showing successful `bash -n` and `ls -l` output.

[Assignment screenshot](screenshots/week8-6f.png)

## Questions

### 1. What does `terraform plan -detailed-exitcode` return for exit codes `0`, `1`, and `2`?

- 0 means no changes are required.
- 1 means Terraform encountered an error.
- 2 means Terraform detected pending changes.

### 2. Why is Terraform plan JSON easier and safer to automate against than parsing human-readable Terraform output?

JSON provides structured information that tools like jq can query directly. This is more reliable than searching through human-readable output that may change in formatting.

### 3. What type of resource action does `check_destructive_actions` search for?

It searches for resource actions containing delete.

### 4. Why does finding a `delete` action also help detect replacements?

Terraform replacements involve deleting the existing resource and creating a replacement, so the delete action identifies them.

### 5. Why must this script never run `terraform apply`?

Because the script is designed to collect evidence and identify risks, not make infrastructure changes. Applying changes must remain under human control.

---

# Task 4 — Run the Script Against the Clean Baseline

## Goal

Verify that the review workflow reports a healthy result against your clean Terraform environment.

## Evidence

### Screenshot 7 — Healthy Baseline Report

Add a screenshot of the drift script output showing your full name and a `HEALTHY` result.

[Assignment screenshot](screenshots/week8-6g1.png)
[Assignment screenshot](screenshots/week8-6g2.png)
[Assignment screenshot](screenshots/week8-6g3.png)

---

### Screenshot 8 — Baseline Script Exit Code

Add a screenshot showing the captured script exit code `0`.

[Assignment screenshot](screenshots/week8-6g2.png)

## Questions

### 1. What is the Overall Status of your baseline?

HEALTHY

### 2. Which evidence proves there are currently no pending Terraform changes?

Terraform returned plan exit code 0, and the report recorded that no pending changes were found.

### 3. Was `reports/tfplan.json` created? Explain why or why not.

No. The script only generates the Terraform plan JSON when Terraform returns exit code 2, indicating that pending changes exist.

---

# Task 5 — Create and Run the `/tf-drift-review` Claude Code Skill

## Goal

Turn the Bash evidence-gathering workflow into a reusable Agentic AI review process.

## Evidence

### Screenshot 9 — `/tf-drift-review` Skill Configuration

Add a screenshot of `SKILL.md` showing the frontmatter, allowed tools, and safety rules.

[Assignment screenshot](screenshots/week8-6h1.png)
[Assignment screenshot](screenshots/week8-6h2.png)

---

### Screenshot 10 — Clean Agentic AI Review

Add a screenshot of `/tf-drift-review` showing the clean `HEALTHY` result.

[Assignment screenshot](screenshots/week8-6i.png)

## Questions

### 1. Why does this Skill have `Bash`, `Read`, and `Grep`, but not `Write`?

Bash is required to execute the read-only checking script, while Read and Grep allow Claude to inspect and analyze the evidence. Write is excluded to prevent the Skill from modifying project files.

### 2. Why is manual invocation useful for this type of high-impact infrastructure review?

It ensures the engineer deliberately starts the review and remains aware of when infrastructure analysis is being performed.

### 3. Which part of the workflow is deterministic Bash automation?

Running Terraform plan, collecting its exit code, converting plan data into JSON, checking destructive actions and unsafe ingress rules, and generating the report.

### 4. Which part requires Claude's reasoning?

Interpreting the evidence, explaining the potential impact of changes, assessing risks, and recommending the next step.

### 5. Why is this workflow better than simply asking Claude, “Is my infrastructure safe?”

It gives Claude actual Terraform plan evidence and automated policy-check results instead of relying on assumptions or unsupported answers.

---

# Task 6 — Introduce a Controlled Difference and Detect It

## Goal

Create a safe, intentional difference and confirm that Terraform and Claude detect and explain it.

## Evidence

### Screenshot 11 — Controlled Difference

Add a screenshot of the controlled change you introduced, with sensitive details hidden.

[Assignment screenshot](screenshots/week8-6j.png)

---

### Screenshot 12 — Detected Difference and Risk Assessment

Add a screenshot of `/tf-drift-review` showing the detected difference and risk assessment.

[Assignment screenshot](screenshots/week8-6k.png)

---

### Screenshot 13 — Detected Drift Report

Add a screenshot of `drift-detected-report.txt` showing your full name and the `WARN` or `FAIL` result.

[Assignment screenshot](screenshots/week8-6l.png)

## Questions

### 1. What change did you introduce?

I changed the SSH inbound rule that was previously open to the internet (0.0.0.0/0) by restricting access to my own public IP address (/32). This improves security by ensuring that only my IP address can access the web servers through SSH.

### 2. Was it true infrastructure drift or a Terraform configuration change?

It was a Terraform configuration change because I manually modified the Terraform configuration file to restrict SSH access to my IP address, rather than an unexpected change made directly to the live infrastructure.

### 3. What Terraform plan evidence proves that a change is pending?

The Terraform detailed exit code was 2, which indicates that Terraform detected changes in the configuration that would modify the infrastructure. This confirms that there are pending changes that need to be reviewed before applying them.

### 4. Was the action an update, deletion, replacement, or security-rule change?

It was a security-rule change because I modified the SSH inbound rule to restrict access from the internet to my specific public IP address.

### 5. What did Claude recommend?

Claude recommended the following steps:
1. Confirm my current public IP address using curl ifconfig.me and check that it matches 129.222.206.136.
2. Inspect the live web security group using the AWS Console or the AWS CLI command to confirm whether any SSH rule still allows access from 0.0.0.0/0.
3. If the live security group still allows SSH access from anywhere, do not apply the changes yet. Investigate the existing security rule first.
4. If the checks are satisfactory, manually run terraform apply tfplan.out. However, if my public IP changes, I should generate a new Terraform plan before applying it because the saved plan may no longer reflect the intended configuration

### 6. Why should you review the recommendation before taking action?

Because the recommendation involves making changes to live infrastructure. It is important to review and verify the proposed changes before applying them to avoid introducing security vulnerabilities, losing access to the server, or causing service disruptions.

---

# Task 7 — Add a `PreToolUse` Hook to Block Unsafe Apply Attempts

## Goal

Add a Claude Code safety control that prevents `terraform apply` from running through Claude Code when the most recent drift report contains:

```text
Overall Status: FAIL
```

## Evidence

### Screenshot 14 — `PreToolUse` Safety Hook

Add a screenshot of `.claude/settings.json` showing the `PreToolUse` safety hook.


[Assignment screenshot](screenshots/week8-6m.png)

---

### Screenshot 15 — Blocked Apply Attempt

Add a screenshot of Claude Code showing the blocked `terraform apply` attempt.


[Assignment screenshot](screenshots/week8-6n.png)

## Questions

### 1. What is the difference between the `/tf-drift-review` Skill and the `PreToolUse` hook?

Skill (/tf-drift-review): It runs the drift check, reads the report, and writes a review for you. It can't stop anything. It's a workflow.

PreToolUse hook: It runs automatically on every Bash command Claude tries. If the command is terraform apply and the latest report says FAIL, the hook denies it. It's a gate, not a report.

Simply put, the skill tells you what's wrong, and the hook prevents Claude from applying while it's wrong.

### 2. Which component performs analysis?

Claude Code performs the analysis using the /tf-drift-review Skill and the evidence collected by the Bash script.

### 3. Which component enforces the safety gate?

The PreToolUse hook enforces the safety gate by blocking terraform apply when the latest report shows FAIL.

### 4. Why does the hook inspect the existing report rather than making an infrastructure decision itself?

The report already contains the results of the Terraform checks. The hook uses this evidence to enforce the safety rule instead of making its own infrastructure assessment.

### 5. Why is a deterministic guard useful for high-impact commands?

It applies the same safety rule consistently every time, reducing the risk of accidental or unsafe infrastructure changes.
---

# Task 8 — Resolve the Difference and Verify the Final State

## Goal

Resolve the detected difference intentionally, verify the infrastructure returns to the intended state, and document the complete review process.

## Evidence

### Screenshot 16 — Human-Reviewed Resolution

Add a screenshot of the human-reviewed resolution or `terraform apply` output where applicable.

[Assignment screenshot](screenshots/week8-6o1.png)
[Assignment screenshot](screenshots/week8-6o2.png)

---

### Screenshot 17 — Final Healthy Review

Add a screenshot of the final `/tf-drift-review` showing `HEALTHY`.

[Assignment screenshot](screenshots/week8-6p1.png)
[Assignment screenshot](screenshots/week8-6p2.png)
[Assignment screenshot](screenshots/week8-6p3.png)

---

### Screenshot 18 — Saved Reports

Add a screenshot of `ls -lah reports` showing both:

- `drift-detected-report.txt`
- `resolved-report.txt`

[Assignment screenshot](screenshots/week8-6q.png)

---

### Screenshot 19 — Drift Review Summary

Add a screenshot of `drift-review-summary.md` showing all required sections and your full name.

[Assignment screenshot](screenshots/week8-6r.png)

## Terraform Drift Review Summary

### 1. Change Introduced

Explain the controlled change you introduced.

State whether it was:

- True infrastructure drift, or
- A Terraform configuration change

I modified the SSH inbound security rule (web_sg_ssh_inbound) to restrict access from the internet (0.0.0.0/0) to my public IP address (129.222.206.136/32).

This was a Terraform configuration change rather than true infrastructure drift because I modified the Terraform configuration without manually changing the deployed infrastructure.

### 2. Evidence Collected

Describe the Terraform plan evidence and affected resource.

Terraform plan returned detailed exit code 2, indicating that a change was pending.
The Bash script converted the plan into JSON and generated a drift review report. The report identified the pending change and returned an overall status of FAIL.
The affected resource was the SSH inbound security rule. 

### 3. Risk Assessment

Explain the risk identified by the Bash check and Claude Code.

The Bash script checked for destructive resource actions and unsafe ingress rules.
Claude Code analyzed the generated report, identified the security-rule change, the overall FAIL status and blocked terraform apply. IT also recommended verifying the public IP and reviewing the live security group before taking action.

### 4. Human-Approved Action

Explain the action you reviewed and executed manually.

I reviewed the Terraform plan and Claude's recommendation. After confirming the proposed change, I manually executed the Terraform apply to update the SSH security rule and restrict access to my public IP address.

### 5. Verification

Explain the evidence proving the environment returned to the intended state.

After applying the reviewed change, I ran /tf-drift-review again. The final review returned HEALTHY, confirming that no pending Terraform changes or policy issues were detected.

### 6. Safety Decision

Explain why Claude was allowed to gather and analyze evidence but not automatically perform infrastructure-changing actions.

Claude Code was allowed to collect and analyze Terraform evidence, identify potential security risks, and recommend corrective actions. However, it was not allowed to execute infrastructure-changing commands.
This separation ensures that important infrastructure decisions remain under human control. The PreToolUse hook provides an additional safety check by blocking terraform apply when the latest drift report contains Overall Status: FAIL.

### 7. Agentic Loop Mapping

Explain how your workflow followed:

```text
Gather --> Analyze --> Human Act --> Verify
```

The workflow followed the four stages of the Agentic AI process:

Gather: Bash executed Terraform plan, collected evidence and generated the review report.

Analyze: The /tf-drift-review Skill used the generated report and plan evidence to explain the detected changes and their potential security risks.

Human Act: I reviewed the Terraform plan and Claude's recommendations before manually applying the approved change. The PreToolUse hook also provided a safety check by blocking terraform apply when the report showed FAIL.

Verify: I ran /tf-drift-review again after applying the change and confirmed that the final review returned HEALTHY.

## Questions

### 1. What action did you execute to resolve the difference?

I manually executed terraform apply after reviewing and approving the proposed change. This updated the SSH inbound rule to allow access only from my public IP address.

### 2. Did you review `terraform plan` before taking action?

Yes. I reviewed the Terraform plan and Claude Code's recommendations to understand the proposed change and its potential risks before applying it.

### 3. What evidence proves the environment is now aligned?

The second /tf-drift-review returned an overall status of HEALTHY. This confirmed that there were no pending Terraform changes or policy issues.

### 4. Why is a second drift review required after the fix?

A second review confirms that the applied change resolved the identified issue and that the infrastructure now matches the intended Terraform configuration.

### 5. What could go wrong if an AI agent automatically applied every detected Terraform change?

It could apply incorrect or unsafe changes, delete important resources, expose infrastructure to security risks or cause service downtime without human approval.

### 6. In one sentence, explain the difference between asking an AI chatbot “Is my infrastructure okay?” and using this evidence-based Agentic AI workflow.

A chatbot may give an answer based on the information provided, while an evidence-based Agentic AI workflow collects actual Terraform evidence, analyzes risks before changes and verifies the final result.

---

# LinkedIn Post — Mandatory

## Goal

Publish a LinkedIn post in your own words describing:

- The Terraform drift-and-policy review workflow you built
- The Bash evidence-gathering script
- The Claude Code `/tf-drift-review` Skill
- The controlled difference you introduced
- How the workflow identified the risk
- How the `PreToolUse` hook acted as a safety gate
- Why human review remained part of the process
- One lesson you learned about reviewing `terraform plan`

Include a screenshot of the detected change and a screenshot of the final `HEALTHY` review in your post.

Suggested tags:

```text
#DMIByPravinMishra #Terraform #AgenticAI #ClaudeCode #DevOps
```

## LinkedIn Evidence

### LinkedIn Post URL

https://www.linkedin.com/posts/angela-chibuike_dmibypravinmishra-terraform-agenticai-ugcPost-7536382474315046912-Hr23/?utm_source=share&utm_medium=member_desktop&rcm=ACoAADn-PSABhIre4cnftTYXk433XaYMG-l_k9Y 

### Published LinkedIn Post Screenshot — Mandatory

Add a screenshot of the published LinkedIn post here.

[Assignment screenshot](screenshots/week8-6s.png)

---

# Required Assignment Files

Confirm that the following files are included in your GitHub repository:

- `CLAUDE.md`
- `AI Assignment/tf-drift-check.sh`
- `.claude/skills/tf-drift-review/SKILL.md`
- `.claude/settings.json` containing the safety hook
- `reports/drift-detected-report.txt`
- `reports/resolved-report.txt`
- `drift-review-summary.md`

---

# Submission Instructions

- Complete Tasks 1–8 in sequence.
- Include Screenshots 1–19 exactly as specified.
- Answer every question under Tasks 1–8 in your own words.
- Complete all seven sections of the Terraform Drift Review Summary.
- Include the GitHub repository/folder URL containing the assignment files.
- Include your full name in the required reports and screenshots.
- Include the LinkedIn post URL and a screenshot of the published LinkedIn post.
- Do not expose access keys, passwords, tokens, account IDs, private keys, Terraform secrets, or other sensitive information.
- Review all screenshots carefully and hide or redact sensitive details where necessary.

---

# Completion Checklist

- [ ] Confirmed a clean Terraform baseline
- [ ] Created the required assignment workspace
- [ ] Created or updated `CLAUDE.md`
- [ ] Added project context and safety rules
- [ ] Created `tf-drift-check.sh`
- [ ] Added my full name to the report
- [ ] Validated the Bash script
- [ ] Made the script executable
- [ ] Used `terraform plan -detailed-exitcode`
- [ ] Used Terraform plan JSON
- [ ] Used `jq` to inspect destructive actions
- [ ] Used `jq` to inspect unsafe ingress
- [ ] Confirmed the baseline returns `HEALTHY`
- [ ] Created `/tf-drift-review`
- [ ] Restricted the Skill to appropriate tools
- [ ] Confirmed the Skill remains read-only
- [ ] Confirmed the Skill never runs `terraform apply`
- [ ] Confirmed the Skill never runs `terraform destroy`
- [ ] Introduced a controlled detectable difference
- [ ] Correctly identified whether it was true drift or a configuration change
- [ ] Saved `drift-detected-report.txt`
- [ ] Added the `PreToolUse` safety hook
- [ ] Verified the hook blocks `terraform apply` when the report is `FAIL`
- [ ] Reviewed the Terraform evidence before resolving the change
- [ ] Performed any infrastructure-changing action manually
- [ ] Ran the drift review again after resolution
- [ ] Confirmed the final status is `HEALTHY`
- [ ] Saved `resolved-report.txt`
- [ ] Completed `drift-review-summary.md`
- [ ] Mapped the workflow to `Gather --> Analyze --> Human Act --> Verify`
- [ ] Included all 19 numbered screenshots
- [ ] Answered all required questions
- [ ] Published the required LinkedIn post
- [ ] Added the LinkedIn post URL and screenshot
- [ ] Included the GitHub repository/folder URL
- [ ] Confirmed that no sensitive information is exposed

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
