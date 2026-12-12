# Assignment 6 — AI-Assisted Ansible Change Risk Review

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will build an AI-assisted Ansible risk-review workflow using `ansible-playbook --check --diff`, Bash scripting, and Claude Code.

You will review possible server changes before applying them, classify risky tasks, and keep the final apply decision under human control.

---

# Task 1 — Confirm EpicBook Connectivity and Create the Workspace

## Goal

Confirm that your previous EpicBook Ansible project is working before creating the risk-review automation.

### Evidence

#### Screenshot 1 — Output of `ansible web -i inventory.ini -m ping`

[Assignment screenshot](screenshots/week9-6a.png)

---

#### Screenshot 2 — Output of `ansible-playbook -i inventory.ini site.yml --syntax-check`

[Assignment screenshot](screenshots/week9-6b.png)

---

#### Screenshot 3 — Output of `pwd` and `find . -maxdepth 4 -type d | sort`

[Assignment screenshot](screenshots/week9-6c.png)

---

### Notes

Answer the following in your own words:

**1. What proves that Ansible can reach your EpicBook VM?**

A successful Ansible ping that returns "ping": "pong" , like the screenshot above, proves that Ansible can connect to my  EpicBook VM.

---

**2. Why should you confirm playbook syntax before building a risk-review script?**

It helps identify syntax errors early and confirms that the playbook is valid before using the script to review possible changes.

---

# Task 2 — Create Project Context and Safety Rules in CLAUDE.md

## Goal

Create a `CLAUDE.md` file that tells Claude Code how this project must behave.

### Evidence

#### Screenshot 4 — `CLAUDE.md` open in VS Code or terminal showing the safety rules

[Assignment screenshot](screenshots/week9-6d.png)
[Assignment screenshot](screenshots/week9-6e.png)

---

### Notes

Answer the following in your own words:

**1. Why should Claude Code have project-specific safety rules?**

They guide Claude Code on how to work safely within the project and prevent it from making unwanted changes to the infrastructure.

---

**2. Why should the human run the real Ansible playbook manually?**

The human should review the proposed changes and risks first, then decide whether to apply them. This keeps important infrastructure decisions under human control.

---

**3. Which rule prevents Claude Code from applying changes automatically?**

The rule that says: Never apply, converge, or fix the playbook automatically.
---

# Task 3 — Ask Claude Code to Plan the Risk Review

## Goal

Use Claude Code to produce a read-only plan before writing the Bash script.

### Evidence

#### Screenshot 5 — Claude Code showing the four-category risk-classification plan

[Assignment screenshot](screenshots/week9-6f1.png)
[Assignment screenshot](screenshots/week9-6f2.png)
[Assignment screenshot](screenshots/week9-6f3.png)


---

### Notes

Answer the following in your own words:

**1. Which part of this task represents the Gather phase?**

Reading CLAUDE.md and proposing a Bash script that runs Ansible with --check --diff to collect information about possible changes represents the Gather phase.

---

**2. Which part represents the Analyze phase?**

Classifying the changed tasks into the four risk categories, explaining their possible real-world impact, and recommending human review represents the Analyze phase.

---

**3. How did you verify Claude Code did not create or edit files?**

I instructed Claude Code not to create or edit files. It confirmed that it only read CLAUDE.md, searched for one pattern, and created or edited nothing.

---

# Task 4 — Build the Ansible Risk Review Script

## Goal

Create a Bash script that runs an Ansible dry run and classifies risky changes.

### Evidence

#### Screenshot 6 — Top section of `ansible-check-review.sh` showing `full_name`, `playbook_path`, `inventory_path`, and the `checks` array

[Assignment screenshot](screenshots/week9-6g1.png)
---

#### Screenshot 7 — Middle section showing `extract_changed_tasks` and `check_tasks_matching_pattern`

[Assignment screenshot](screenshots/week9-6g2.png)
[Assignment screenshot](screenshots/week9-6g3.png)

---

#### Screenshot 8 — Bottom section showing the loop, summary, and exit behavior

[Assignment screenshot](screenshots/week9-6g4.png)
[Assignment screenshot](screenshots/week9-6g5.png)

---

#### Screenshot 9 — Output of `bash -n ansible-check-review.sh` and `ls -l ansible-check-review.sh`

[Assignment screenshot](screenshots/week9-6h.png)

---

### Notes

Answer the following in your own words:

**1. What is stored in the `changed_tasks` array?**

It stores the names of Ansible tasks that are expected to make changes to the VM when the playbook is applied.

---

**2. Which function finds changed tasks from the Ansible output?**

The extract_changed_tasks() function searches the Ansible output and collects the names of tasks that report changes.

---

**3. Why does the script use `--check --diff`?**

--check performs a dry run without applying changes, while --diff shows the differences Ansible expects to make. Together, they help us review potential changes before applying them.

---

**4. Why does the script use different exit codes for healthy, warning, and failed results?**

Different exit codes help identify the outcome of the review. They allow users and other tools to distinguish between no detected changes, changes requiring review, and failures or risky results.

---

# Task 5 — Run the Baseline Dry-Run Review

## Goal

Run the script against your current EpicBook playbook and confirm the baseline risk status.

### Evidence

#### Screenshot 10 — Output of `./ansible-check-review.sh`

[Assignment screenshot](screenshots/week9-6i.png)

---

#### Screenshot 11 — Output of `echo "Captured Exit Code: $script_exit_code"` and `cat reports/ansible-risk-report.txt`

[Assignment screenshot](screenshots/week9-6j.png)

---

### Notes

Answer the following in your own words:

**1. What was the overall status of your baseline run?**

The overall status was FAIL. The dry run could not complete successfully because one host was unreachable (I stopped the EC2 temporary to reduce cost). Ansible reported unreachable=1 and failed=0.

---

**2. Did any tasks report `changed`?**

No. The script detected no changed tasks in the Ansible output.

---

**3. Were any changed tasks flagged as risky?**

No. There were no changed tasks to classify under the four risk categories: service restarts or handlers, firewall changes, user or sudo changes, and package or file removal.

---

**4. What does the script exit code mean?**

The script returned exit code 2, meaning that a failure or execution problem was detected during the review. In this case, the Ansible dry run did not complete successfully because the host was unreachable.

---

# Task 6 — Create and Run the Claude Code Skill

## Goal

Turn the Bash script into a reusable Claude Code skill called `/ansible-risk-review`.

### Evidence

#### Screenshot 12 — `SKILL.md` showing the frontmatter, allowed tools, and safety rules

[Assignment screenshot](screenshots/week9-6k1.png)
[Assignment screenshot](screenshots/week9-6k2.png)

---

#### Screenshot 13 — Claude Code output after running `/ansible-risk-review`

[Assignment screenshot](screenshots/week9-6m1.png)
[Assignment screenshot](screenshots/week9-6m2.png)
[Assignment screenshot](screenshots/week9-6l1.png)
[Assignment screenshot](screenshots/week9-6l2.png)

After, getting my instance running again, I reran the review script and also ran the /ansible-risk-review skill.md, both confirmed a healthy baseline for my project.
---

### Notes

Answer the following in your own words:

**1. Why does this skill allow `Bash`, `Read`, and `Grep`?**

These tools allow Claude Code to execute the risk-review script, read the generated reports, and search for important information in the Ansible output. They provide everything needed to review the changes without modifying the project.

---

**2. Why does this skill not allow file editing?**

The skill is designed for review only. Preventing file editing ensures Claude Code does not accidentally modify the playbook, configuration, or other project files.

---

**3. What part is handled by Bash?**

Bash runs the Ansible dry-run script using --check --diff, collects the output, checks for changed tasks and possible risks, and generates the risk-review report.

---

**4. What part is handled by Claude Code?**

Claude Code reads the project instructions and generated reports, interprets the results, explains the possible risks and their real-world impact, and recommends whether human review is needed before applying changes.

---

**5. Why is this better than asking Claude Code if the playbook is safe without giving it evidence?**

It is better because Claude Code uses actual Ansible dry-run results instead of guessing. This makes the review more reliable because its recommendations are based on observed task changes, errors, and risk indicators rather than assumptions.

---

# Task 7 — Introduce a Controlled Risky Change and Let the Skill Catch It

## Goal

Add a small controlled risky change in your lab playbook and confirm the script and Claude Code catch it before applying.

### Evidence

#### Screenshot 14 — The added risky task inside the role file

[Assignment screenshot](screenshots/week9-6n1.png)
[Assignment screenshot](screenshots/week9-6n2.png)

First, Created a temporary file on the VM. After verifying file exists, I proceeded to Add the removal task to my playbook under "roles/nginx/tasks/main.yml"
---

#### Screenshot 15 — Output of `./ansible-check-review.sh`

[Assignment screenshot](screenshots/week9-6o.png)

Flagged it immediately

---

#### Screenshot 16 — Claude Code `/ansible-risk-review` output showing the risky finding

[Assignment screenshot](screenshots/week9-6q1.png)
[Assignment screenshot](screenshots/week9-6q2.png)

---

#### Screenshot 17 — Output of `cat reports/risky-change-report.txt`

[Assignment screenshot](screenshots/week9-6p.png)

---

### Notes

Answer the following in your own words:

**1. Which risk category did the added task fall into?**

It fell under Package or file removal because the task was designed to delete a file from the managed VM.

---

**2. What evidence proves the task would change something?**

The Ansible dry-run report identified Remove temporary EpicBook risk test file as a changed task. This showed that Ansible expected the task to make a change by removing the temporary file.

---

**3. Did Claude Code apply the playbook?**

No. Claude Code only ran the risk-review script, read the generated reports, and explained the risks. It did not execute the playbook or apply the removal.

---

**4. Why is it important that Claude Code only analyzed the risk?**

It ensures that potentially destructive changes are reviewed before they are applied. This keeps the human in control and prevents unintended deletion or damage to the server.

---

**5. Which phase of the Agentic Loop is represented by the Bash report?**

The Analyze phase. The Bash script examines the Ansible dry-run output, identifies expected changes, checks for risky tasks, and produces a report for Claude Code to interpret.

---

# Task 8 — Apply as the Human, Verify, and Write the Change Summary

## Goal

Review the risky-change report, apply the playbook manually as the human operator, and verify the result.

### Evidence

#### Screenshot 18 — Output of the real playbook run showing the final recap with `failed=0`

[Assignment screenshot](screenshots/week9-6r.png)
[Assignment screenshot](screenshots/week9-6s.png)

---

#### Screenshot 19 — Output of `ansible web -i inventory.ini -m ping`

[Assignment screenshot](screenshots/week9-6s.png)

---

#### Screenshot 20 — Second `/ansible-risk-review` output after applying the change

[Assignment screenshot](screenshots/week9-6t1.png)

---

#### Screenshot 21 — Output of `ls -lah reports`

[Assignment screenshot](screenshots/week9-6t2.png)

---

#### Screenshot 22 — `change-summary.md` showing all required sections and your Full Name

[Assignment screenshot](screenshots/week9-6u1.png)
[Assignment screenshot](screenshots/week9-6u2.png)

---

### Notes

Answer the following in your own words:

**1. What command did you run to apply the change for real?**

ansible-playbook -i inventory.ini site.yml

---

**2. Who made the final decision to apply the playbook?**

I made the final decision after reviewing the proposed changes.

---

**3. What evidence proves the VM is still reachable?**

The Ansible playbook completed with unreachable=0, and the VM responded successfully to Ansible commands and ping.

---

**4. Why should the risk review be run again after applying?**

To confirm that the changes were applied successfully and identify any remaining changes or risks.
---

**5. What could go wrong if an AI agent applied Ansible changes automatically?**

It could apply incorrect or risky changes, delete important files, disrupt services, or damage the server without human approval.

---

# LinkedIn Post Required

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

`https://www.linkedin.com/posts/angela-chibuike_dmibypravinmishra-terraform-agenticai-ugcPost-7536382474315046912-Hr23/?utm_source=share&utm_medium=member_desktop&rcm=ACoAADn-PSABhIre4cnftTYXk433XaYMG-l_k9Y `

---

#### Screenshot — Published LinkedIn post

[Assignment screenshot](screenshots/week8-6s.png)

---

# Required Files

Confirm that the following files are included in your GitHub repository or assignment folder:

- [ ] `CLAUDE.md`
- [ ] `ansible-check-review.sh`
- [ ] `.claude/skills/ansible-risk-review/SKILL.md`
- [ ] `reports/risky-change-report.txt`
- [ ] `reports/post-apply-report.txt`
- [ ] `change-summary.md`

---

# Submission Instructions

- Add all required screenshots in your submission.
- Full Name must be visible in required screenshots and reports.
- All required notes must be answered clearly.
- Do not expose SSH private keys, passwords, cloud credentials, database credentials, or secret environment variables.
- Add your GitHub repository or folder URL inside this document.

---

# Completion Checklist

- [ ] Task 1: EpicBook connectivity confirmed and workspace created
- [ ] Task 2: `CLAUDE.md` created with safety rules
- [ ] Task 3: Claude Code produced a read-only risk-review plan
- [ ] Task 4: `ansible-check-review.sh` created and syntax checked
- [ ] Task 5: Baseline dry-run review completed
- [ ] Task 6: Claude Code `/ansible-risk-review` skill created and tested
- [ ] Task 7: Controlled risky change introduced and detected
- [ ] Task 8: Human applied the change and verified the result
- [ ] Risky-change report saved
- [ ] Post-apply report saved
- [ ] Change summary completed
- [ ] All screenshots added
- [ ] All notes answered
- [ ] LinkedIn post published
- [ ] LinkedIn post URL added
- [ ] No sensitive information exposed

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