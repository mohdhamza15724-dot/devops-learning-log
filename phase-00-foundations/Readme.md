# Phase 0: DevOps Foundations

> **Goal:** Understand how software goes from a developer's laptop to live users, how teams organize work, and how modern cloud apps are structured.

---

## 1. What DevOps Is (and Isn't) + CALMS

* **What DevOps IS**
  * Everyday: Chefs (Devs) and kitchen/power/safety managers (Ops) working as one team with shared tools so good food reaches customers fast without burning the kitchen down.
  * Technical: Culture, practices, and automation that bridge Development and Operations to ship software faster, safer, and more reliably—shortening the path from `git push` to running in production.
  * Why you care: You automate repetitive manual work, make deployments predictable, and help teams own uptime together.

* **What DevOps is NOT**
  * Everyday: Buying a fancy blender does not make you a chef; one person manually doing everyone else's chores is not teamwork.
  * Technical: Not just a list of tools (Docker, Jenkins, Terraform) and not a separate silo that manually deploys code while devs ignore production health.

* **CALMS (Five Core Habits)**
  * **C — Culture:** Shared ownership and fixing broken systems together without blame (everyday: teamwork, no finger-pointing; tech: blameless postmortems and dev-ops alignment).
  * **A — Automation:** Let scripts and pipelines repeat tasks instead of manual clicks (everyday: don't wash dishes by hand 20 times if a machine can; tech: CI/CD pipelines, Terraform, Ansible).
  * **L — Lean:** Ship small batches often and cut waste/bottlenecks (everyday: small frequent updates are easier to fix than one giant risky overhaul; tech: small PRs, fast feedback loops).
  * **M — Measurement:** Track real numbers instead of guessing (everyday: check speed and health signs, don't guess; tech: latency, error rates, uptime, DORA metrics).
  * **S — Sharing:** Write things down clearly so others can follow (everyday: leave clear recipes/notes; tech: READMEs, diagrams, runbooks, shared repos).

---

## 2. SDLC, Agile/Scrum/Kanban & Environments

* **SDLC (Software Development Life Cycle)**
  * Everyday: The full life story of a product—from idea and making it, to testing, putting it on the shelf, keeping it running, and watching how customers react.
  * Technical: Plan -> Code -> Build -> Test -> Release -> Deploy -> Operate -> Monitor (looping feedback back into Plan).

* **Waterfall vs. Agile (Scrum & Kanban)**
  * Everyday: Waterfall = drawing the whole house plan, building everything at once, and opening the door only at the end. Agile = building step by step in short rounds and adjusting early if something feels off.
  * Technical:
    * Waterfall: Sequential phases; slow feedback if requirements change late.
    * Agile: Iterative delivery with regular feedback.
    * Scrum: Fixed time-boxed Sprints (often 1–2 weeks), daily standups, sprint planning, and reviews.
    * Kanban: Visual flow board (`To Do -> In Progress -> Review -> Done`) with Work-In-Progress (WIP) limits—great for continuous support/ops/DevOps queues.

* **Environments (`dev -> test -> staging -> prod`)**
  * Everyday: Four rooms before real customers see a show—rough practice room, checking room, full dress rehearsal, and the live stage.
  * Technical:
    * `dev`: Active development; frequent changes, expected to break.
    * `test` (QA): Automated and functional testing of features/integrations.
    * `staging`: Production-like pre-release environment for final validation and smoke tests.
    * `prod`: Live environment serving real users; locked down, monitored, and protected with safe rollbacks.

---

## 3. CI vs. Continuous Delivery vs. Continuous Deployment + DORA

* **CI vs. Continuous Delivery vs. Continuous Deployment**
  * Everyday: Baking and packing cupcakes vs. having them ready by the van for a manager to approve vs. sending them straight onto the delivery truck automatically.
  * Technical:
    * CI (Continuous Integration): Every push/PR automatically runs checks/tests and builds/packages the artifact or container image.
    * Continuous Delivery: CI plus automated deploys to `dev`/`staging`, with a manual human approval gate before `prod`.
    * Continuous Deployment: Everything through automatic production deploy with no manual approval step once automated checks pass.

* **DORA Metrics (Delivery Speed + Stability)**
  * Everyday: How often you ship, how fast a change reaches customers, how often a release causes trouble, and how fast you fix things when they break.
  * Technical:
    1. Deployment Frequency: How often code is deployed to production.
    2. Lead Time for Changes: Time from code commit to running in production.
    3. Change Failure Rate: Percentage of production changes causing failures, rollbacks, or hotfixes.
    4. Time to Restore Service (MTTR): How quickly service is recovered after an incident/outage.

---

## 4. Monolith vs. Microservices, 12-Factor App, Client/Server, REST, JSON & YAML

* **Monolith vs. Microservices**
  * Everyday: Monolith = one giant shop under one roof where one problem can slow/shut down the whole place. Microservices = separate small stalls working together, each able to scale on its own, but needing coordination between stalls.
  * Technical:
    * Monolith: Single codebase/deployable unit; simpler early on, harder to scale/isolate faults as it grows.
    * Microservices: Independent services (e.g., auth, orders, payments) communicating over the network; independent scaling/deploys, more operational/observability complexity.

* **12-Factor App**
  * Everyday: Survival rules for apps running in clouds/containers so a restart or move doesn't lose data or break settings.
  * Technical: Keep one codebase across environments, store config/secrets in environment variables (never hard-coded), treat DBs/queues/caches as attached resources, keep apps stateless (don't rely on local ephemeral disk for persistent state), and stream logs to `stdout`.

* **Client/Server & REST APIs**
  * Everyday: You (the client) ask a waiter (API) who talks to the kitchen (server) and brings back your order.
  * Technical: Client requests resources; Server responds. REST APIs use HTTP methods over URLs: `GET` (read), `POST` (create), `PUT`/`PATCH` (update), `DELETE` (remove).

* **JSON & YAML**
  * Everyday: Two neat ways to write labeled lists (`key: value`). JSON uses braces/quotes; YAML uses clean indentation and spaces.
  * Technical: JSON is standard for REST APIs, cloud policies, and structured logs. YAML is heavily used in GitHub Actions, Docker Compose, Ansible, and Kubernetes—always use spaces (never tabs) and keep indentation exact.

---

## Quick Recall Self-Check (After 30+ Days)

1. Can I explain DevOps + CALMS and why manual releases fail without blaming people?
2. Can I trace `dev -> test -> staging -> prod` and explain CI vs. Continuous Delivery vs. Continuous Deployment?
3. Can I name all 4 DORA metrics and split them into speed vs. stability?
4. Can I spot why hard-coded secrets or stateful local files break cloud apps, and write valid space-indented YAML?