## Week 4: Infrastructure as Code with OpenTofu

**Sprint 2 | Due before Sprint 2 Review**

### Overview

In this lab, you define your Kubernetes infrastructure declaratively using OpenTofu, the open-source Linux Foundation-governed fork of Terraform. OpenTofu uses HCL, the same configuration language, same workflow, and the same provider ecosystem. You will write OpenTofu configuration that targets your k3d cluster through the Kubernetes provider, configure a local backend to store state on your team's VM, and predict how OpenTofu will behave when that configuration is planned and applied, including whether it is idempotent and self-consistent. You will also extend the Ansible playbook with an OpenTofu setup role. After completing this lab, you will have your Kubernetes infrastructure defined as HCL code, and a Prediction Log that your team will check against real output when you rebuild the full stack on an empty VM for your live demo.

> **How this lab works:** This week you write OpenTofu and Ansible code, but you do **not** run `tofu init`, `tofu plan`, `tofu apply`, or `ansible-playbook`. OpenTofu is already installed on your team's VM by the instructor. Steps marked **[PREDICT ONLY]** show the command your team will run later. Instead of running it, you write down what you expect it to do in the **Prediction Log** in your team's Google Doc. The Actual column stays blank until the live rebuild, when you run the commands on an empty VM and compare.
>
> **OpenTofu rules enforced throughout this lab:**
>
> - The command is `tofu`, not `terraform`
> - Link only to opentofu.org for documentation
> - Use a local backend explicitly in every configuration file

### Learning Objectives

- Write an OpenTofu configuration with an explicit local backend
- Write HCL resources using the Kubernetes provider to manage Deployments and Services
- Predict the output of `tofu plan` before changes are applied
- Predict whether `tofu apply` is idempotent (applying twice produces no additional changes)
- Extend the Ansible playbook with an OpenTofu setup role

### Prerequisites

- Week 3 complete: k3d cluster running with application manifests deployed
- `kubectl` is configured and cluster is reachable
- OpenTofu is installed on your team's VM by the instructor (you will not run it this week)

### Pulling This Week's Starter Content Into Your Team Repo

**Role: System Admin leads this step.**

This repo (`inet4031-week04`) is instructor-provided starter/reference content for Week 4, not something you clone standalone. Pull only what you need into your team's single repo.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week04.git temp-week04
rm -rf temp-week04/.git
cp -r temp-week04/docs/. docs/
cp temp-week04/scripts/check-week4.sh scripts/
rm -rf temp-week04
```

> **Why remove `temp-week04/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week04`, so none of the starter files would actually show up when you check `git status`.

`infrastructure/main.tf`, `infrastructure/flask.tf`, and the `opentofu-setup` Ansible role are **not** provided as files to pull, you write them yourself below. When you add the `opentofu-setup` play to `ansible/site.yml`, append it below your existing Week 1 (`docker-setup`) and Week 3 (`k3d-setup`) plays. Do not rewrite the whole file.

---

### Sprint 2 Context

Use the same Sprint 2 role assignments your team recorded in Week 3. The Scrum Master owns the sprint board and keeps it updated. Pull tickets as you work. Coordinate so each role contributes to its section. **No single team member should complete the entire lab.**

- **System Admin:** pulls the starter content, leads Part 1 (OpenTofu configuration, Steps 1 to 4) and Part 5 (Ansible role and play, Steps 17 to 21), and runs the Storage Check
- **Developers:** lead Part 2 (write `flask.tf` and remove the Week 3 Flask manifests, Steps 5 to 8) and Part 3 (make the replica change and predict idempotency, Steps 9 to 12). If your team has five members, split the Developer steps between two people
- **QA:** leads Part 4 (resilience validation, Steps 13 to 16), runs all Validation Checks, and is the final approver before deliverables are marked Done
- **Scrum Master:** creates the Prediction Log table before work starts, keeps the board current, resolves blockers, opens the Week 5 tickets, and participates in at least one Part (pair with the Developers on Part 3)

The role that leads a part writes the Prediction Log entries and Google Doc discussion answers for that part, and the whole team reads and edits them before the part is marked Done. The Role column in the Prediction Log shows who drafts each entry.

---

**SCRUM MASTERS:** As your team works through this week's lab, take a look in your `docs/` folder to locate the `sprint-2-retrospective.md` file. Keep in mind what questions are being asked in the document and write down observations and answers as you go.

---

### The Prediction Log

**Role: Scrum Master creates the table. Each lead role fills in its own rows.**

Copy this table into your team's Google Doc under "Week 4 Prediction Log." Fill in the Prediction column **before** you reach the step that asks for it, and include one sentence of reasoning with every answer. Do not edit a prediction after the fact. A wrong prediction with clear reasoning teaches more than a lucky guess.

Leave the Actual column blank. Your team fills it in during the live rebuild. **P8 is the one exception:** QA runs that step this week, so record what was observed right away.

| # | Step | Role | Question | Prediction and reasoning | Actual |
|---|------|------|----------|--------------------------|--------|
| P1 | 3 | System Admin | What does `tofu init` create, and why must it run before `plan`? | | |
| P2 | 6 | Developers | What would `tofu apply` do if a `flask` Deployment already existed but was not in OpenTofu's state? | | |
| P3 | 7 | Developers | What will the first `tofu plan` show (symbols and counts)? | | |
| P4 | 8 | Developers | What will `tofu apply` ask you, and what will the Flask Deployment's READY column show afterward? | | |
| P5 | 10 | Developers | What will `tofu plan` show after the replica change? | | |
| P6 | 11 | Developers | What will the READY column show after applying the change? | | |
| P7 | 12 | Developers | What will a second `tofu apply` with no edits report? | | |
| P8 | 14 | QA | What happens when you delete a Flask pod, and how long until recovery? | | |
| P9 | 16 | QA | What will `tofu plan` report after the pod was replaced? | | |
| P10 | 20 | System Admin | What happens to the `opentofu-setup` play if `tofu` is missing from the VM? | | |

---

### Part 1: Configure OpenTofu

**Lead: System Admin**

> **Background:** OpenTofu is an open-source infrastructure-as-code tool governed by the Linux Foundation. It uses HCL (HashiCorp Configuration Language) to describe infrastructure declaratively. OpenTofu maintains full compatibility with the Terraform provider ecosystem. The command-line tool is `tofu`. Documentation is at opentofu.org.

**Step 1. [System Admin]** Create the OpenTofu directory in your repository.

```bash
mkdir -p infrastructure
```

**Step 2. [System Admin]** Create `infrastructure/main.tf`. This file defines the required providers and the backend. The local backend stores the state file on disk. This must be explicit.

```hcl
terraform {
  required_version = ">= 1.0"

  backend "local" {
    path = "terraform.tfstate"
  }

  required_providers {
    kubernetes = {
      source  = "opentofu/kubernetes"
      version = "~> 2.0"
    }
  }
}

provider "kubernetes" {
  config_path = "~/.kube/config"
}
```

> **Note on the `terraform {}` block name:** OpenTofu uses `terraform {}` as the settings block name for backwards compatibility with the provider ecosystem. The tool, command, and project are OpenTofu. The block name is a technical compatibility detail, not a vendor reference.

**Step 3. [System Admin] [PREDICT ONLY]** Initialize the OpenTofu working directory. Your team will run this later, from inside `infrastructure/`:

```bash
cd infrastructure
tofu init
```

Do not run this. Answer **P1** in the Prediction Log: which directory and files will `tofu init` create inside `infrastructure/`, where will it get the Kubernetes provider, and why must init run before `tofu plan`?

**Step 4. [System Admin]** Add OpenTofu's state and working-directory files to `.gitignore`. State files can contain resource metadata that should not be in version control, even when they contain no credentials. The `.terraform/` directory holds downloaded provider binaries, which are large and are re-downloaded by `tofu init`. In production, state lives in a remote backend with access controls.

```bash
echo "infrastructure/terraform.tfstate" >> .gitignore
echo "infrastructure/terraform.tfstate.backup" >> .gitignore
echo "infrastructure/.terraform/" >> .gitignore
git add .gitignore
git commit -m "chore: ignore OpenTofu state and working-directory files"
git push
```

**Discussion (add to Google Doc), led by System Admin:** What is a provider in OpenTofu? How does the Kubernetes provider differ from, for example, an AWS provider? What does "provider" mean in the context of infrastructure as code? The Kubernetes provider reads your kubeconfig, which points at a local k3d cluster. What would you need to change if you wanted to target a cloud-hosted Kubernetes cluster instead?

---

### Part 2: Define Kubernetes Resources with OpenTofu

**Lead: Developers**

**Step 5. [Developers]** Create `infrastructure/flask.tf`. This file defines a Kubernetes Deployment and Service for the Flask application.

```hcl
resource "kubernetes_deployment" "flask" {
  metadata {
    name      = "flask"
    namespace = "default"
    labels = {
      app = "flask"
    }
  }

  spec {
    replicas = 2

    selector {
      match_labels = {
        app = "flask"
      }
    }

    strategy {
      type = "RollingUpdate"

      rolling_update {
        max_surge       = "1"
        max_unavailable = "0"
      }
    }

    template {
      metadata {
        labels = {
          app = "flask"
        }
      }

      spec {
        container {
          name              = "flask"
          image             = "week-2-flask:latest"
          image_pull_policy = "IfNotPresent"

          env_from {
            secret_ref {
              name = "flask-credentials"
            }
          }

          port {
            container_port = 5000
          }

          resources {
            limits = {
              cpu    = "500m"
              memory = "256Mi"
            }
            requests = {
              cpu    = "100m"
              memory = "128Mi"
            }
          }
        }
      }
    }
  }
}

resource "kubernetes_service" "flask" {
  metadata {
    name      = "flask"
    namespace = "default"
  }

  spec {
    selector = {
      app = "flask"
    }

    port {
      port        = 5000
      target_port = 5000
    }
  }
}
```

This uses the same `week-2-flask:latest` image you built and imported into your k3d cluster's nodes in Week 3 (`docker compose build` + `k3d image import`). `image_pull_policy = "IfNotPresent"` tells Kubernetes not to try pulling from a registry, since the image only exists locally in the cluster's node containers.

The Service listens on port 5000, the same port as your Week 3 Service, so nginx's `proxy_pass http://flask:5000;` does not change. Leave `manifests/nginx-cm0-configmap.yaml` and `week-2/nginx.conf` as they are.

**Step 6. [Developers]** Remove the Week 3 Flask Deployment and Service manifests from your repository.

OpenTofu is about to take over managing these same two resources, so the repository should not define them twice. Check the file names, then remove them:

```bash
ls manifests/
git rm manifests/flask-deployment.yaml manifests/flask-service.yaml
git commit -m "chore: move Flask Deployment and Service to OpenTofu"
git push
```

Keep `manifests/flask-secret.yaml`. The Deployment in `flask.tf` reads the `flask-credentials` Secret.

**Do not run `kubectl delete`.** Your live cluster keeps running the Week 3 Flask pods, which later weeks depend on. Only the repository changes.

> **Why this matters:** OpenTofu tracks what it manages in its own state file, which starts empty. It has no way of knowing that the Week 3 manifests already created a Deployment and Service named `flask`. If both the manifests and your OpenTofu files defined `flask`, a fresh apply would try to create objects that Kubernetes already has, and Kubernetes would reject the duplicate names. Removing the old definitions from the repository means only OpenTofu owns Flask on a rebuilt cluster.

Answer **P2** in the Prediction Log: what would `tofu apply` do if a `flask` Deployment already existed in the cluster but was not in OpenTofu's state, and why?

**Step 7. [Developers] [PREDICT ONLY]** Preview what would be created or modified. Your team will run this later, from inside `infrastructure/`:

```bash
tofu plan
```

Do not run it. Answer **P3** in the Prediction Log: how many resources will be added, changed, and destroyed? Which symbols (`+`, `~`, `-`) will appear, and next to which resources?

**Discussion (add to Google Doc), led by Developers:** `tofu plan` shows what WOULD change before you change it. How does this differ from running `kubectl apply`? What is the advantage of seeing a plan in a team environment before applying changes? You manage Kubernetes resources with OpenTofu instead of `kubectl` directly - what is the tradeoff? When would a team choose `kubectl` directly over an IaC tool?

**Step 8. [Developers] [PREDICT ONLY]** Apply the configuration. Your team will run this later:

```bash
tofu apply
kubectl get deployment flask
```

Do not run it. Answer **P4** in the Prediction Log: what will OpenTofu ask you before it changes anything, and what will the READY column of the `flask` Deployment show afterward?

---

### Part 3: Make a Change and Predict Idempotency

**Lead: Developers | Scrum Master participates**

**Step 9. [Developers]** Change the Flask Deployment replica count from 2 to 3 in `infrastructure/flask.tf`. This is a file edit only. Do not apply it to your cluster.

**Step 10. [Developers] [PREDICT ONLY]** Preview the change. Your team will run this later:

```bash
tofu plan
```

Do not run it. Answer **P5** in the Prediction Log: which resource will the plan show as changed, with which symbol, and which attribute? How many resources will be added, changed, and destroyed?

**Step 11. [Developers] [PREDICT ONLY]** Apply the change and check the result. Your team will run this later:

```bash
tofu apply
kubectl get deployment flask
```

Do not run it. Answer **P6** in the Prediction Log: what will the READY column show after the apply?

**Step 12. [Developers + Scrum Master] [PREDICT ONLY]** Run the apply again without making any changes. Your team will run this later:

```bash
tofu apply
```

Do not run it. Answer **P7** in the Prediction Log: what will the summary line of the second apply report, and why? The Scrum Master drafts the first answer for this step and the Developers review it.

> **Enterprise Pattern:** Idempotency means that applying the same configuration multiple times produces the same result. This is a fundamental requirement for infrastructure-as-code tooling used in automated pipelines: if running the same configuration twice causes changes, the tool cannot be safely automated.

**Discussion (add to Google Doc), led by Developers and Scrum Master:** If a second `tofu apply` reports no changes, what does that tell you about how OpenTofu tracks state? Where is that state stored, and what happens if the state file is lost or corrupted? If two team members both run `tofu apply` simultaneously against the same cluster, what happens, and how do production teams solve this? Your local backend stores state on disk on your team's VM - what happens to your state file if the VM is wiped, and what would need to change about your OpenTofu setup to survive a VM wipe?

---

### Part 4: k3s Resilience Validation

**Lead: QA**

Steps 13 to 15 use only `kubectl` against your live Week 3 cluster, so QA runs them for real. Step 16 is a prediction.

**Step 13. [QA]** Get the name of one of the Flask pods.

```bash
kubectl get pods -l app=flask
```

Copy one pod name from the output.

**Step 14. [QA]** Before you delete anything, answer **P8** in the Prediction Log: what will happen to the pod you delete, what will happen next, and how long until all Flask pods are `Running` again? Then delete the pod:

```bash
kubectl delete pod <pod-name>
```

**Step 15. [QA]** Watch what happens.

```bash
kubectl get pods -l app=flask --watch
```

Press `Ctrl+C` once all Flask pods are `Running` again. Compare what you saw with your prediction and record the result in the Actual column for P8. **Take a screenshot showing the pod cycling.**

**Step 16. [QA] [PREDICT ONLY]** Run a plan after the pod recovery. Your team will run this later, after the apply:

```bash
tofu plan
```

Do not run it. Answer **P9** in the Prediction Log: after OpenTofu has applied your configuration and a Flask pod has been deleted and replaced, what will the plan report, and why?

**Discussion (add to Google Doc), led by QA:** Kubernetes automatically replaced the deleted pod. What is the boundary of what Kubernetes can recover from automatically? Give one example of a failure that Kubernetes cannot recover from without human intervention. You wrote HCL configuration that describes what your cluster should look like - if you deleted the cluster entirely and re-ran `tofu apply`, would it recreate everything? What would NOT be recreated automatically?

---

### Part 5: Ansible Update

**Lead: System Admin**

**Step 17. [System Admin]** Create the opentofu-setup role.

```bash
mkdir -p ansible/roles/opentofu-setup/tasks
```

> **Common mistake:** If you create this file directly at `ansible/roles/opentofu-setup/main.yml` instead of `ansible/roles/opentofu-setup/tasks/main.yml`, Ansible will not report an error. The role will just silently contribute zero tasks. If your play recap shows only `Gathering Facts` before jumping straight to `PLAY RECAP`, double-check the file is nested under the `tasks/` subdirectory.

**Step 18. [System Admin]** Create `ansible/roles/opentofu-setup/tasks/main.yml`. The instructor installs OpenTofu on the VM, so this role only confirms that it is available and initializes the working directory.

```yaml
---
- name: Confirm OpenTofu is installed
  command: tofu version
  changed_when: false

- name: Initialize OpenTofu working directory
  command: tofu init
  args:
    chdir: "{{ playbook_dir }}/../infrastructure"
  changed_when: false
```

**Step 19. [System Admin]** Add the opentofu-setup role to `ansible/site.yml`.

```yaml
- name: Initialize OpenTofu
  hosts: localhost
  connection: local
  roles:
    - opentofu-setup
```

> **Why no `become`?** Installing a binary into `/usr/local/bin` needs root, but initializing a working directory does not. If `tofu init` ran as root, `infrastructure/.terraform/` would end up owned by root, and `~/.kube/config` would resolve to root's home directory instead of yours.

**Step 20. [System Admin]** Write and commit the role and playbook changes above, but **do not run** `ansible-playbook` on the lab VM. Because of how the university's lab environment is set up, running playbooks there causes problems. Writing them is still good practice, and your committed files will be reviewed. Your team will run the full playbook on an empty VM during the live rebuild.

Answer **P10** in the Prediction Log: what will happen to this play if `tofu` is missing from the VM, and at which task?

**Step 21. [System Admin]** Commit everything. Developers should confirm their Part 2 and Part 3 files are pushed before this commit.

```bash
git add infrastructure/ ansible/
git commit -m "feat: add OpenTofu configuration for k8s resources; add opentofu-setup Ansible role"
git push origin main
```

---

### Storage Check

**Role: System Admin runs this and pastes the output into the Google Doc.**

```bash
df -h
docker system df
```

> **Note:** The state file (`infrastructure/terraform.tfstate`) will contain the current state of all managed resources once OpenTofu has been applied, and it is intentionally excluded from version control. In production, state lives in a remote backend with state locking to prevent two operators from applying simultaneously. The local backend also locks the state file while an operation runs, so a second simultaneous run on the same machine fails with a lock error. The risk with a local state file is different: because it is not in version control, each teammate's copy starts empty, and a copy that does not match the cluster causes duplicate-resource errors on apply. To re-read the actual cluster state into a state file, use `tofu apply -refresh-only`.

---

### Validation Checks

**Role: QA runs every check below and is the final approver.**

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-2.md` file in the `docs/` directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: Local Backend Is Explicit

```bash
grep -A3 "backend" infrastructure/main.tf
```

Expected: output showing `backend "local" { path = "terraform.tfstate" }`.

#### Validation Check: Flask Deployment Is Set to 3 Replicas

```bash
grep -n "replicas" infrastructure/flask.tf
```

Expected: a single line showing `replicas = 3`.

#### Validation Check: Week 3 Flask Manifests Removed

```bash
ls manifests/ | grep flask
```

Expected: only `flask-secret.yaml` is listed.

#### Validation Check: State and Working Files Ignored

```bash
grep -E "tfstate|\.terraform" .gitignore
```

Expected: three lines, one each for `terraform.tfstate`, `terraform.tfstate.backup`, and `.terraform/`.

#### Validation Check: Ansible Role Is in Place

```bash
ls ansible/roles/opentofu-setup/tasks/main.yml
grep -A5 "opentofu-setup" ansible/site.yml
```

Expected: the file exists at that exact path, and the play in `site.yml` lists the `opentofu-setup` role.

#### Validation Check: Live Cluster Is Still Healthy

```bash
kubectl get pods
```

Expected: all pods in `Running` state with `1/1` in READY. Nothing in this lab should have changed your live cluster.

#### Validation Check: Prediction Log Is Complete

Open your Google Doc and confirm that P1 through P10 each have a prediction with one sentence of reasoning, and that the Actual column is filled in for P8 only.

#### Validation Check: Check Script Passes

```bash
chmod +x scripts/check-week4.sh
./scripts/check-week4.sh
```

**Take a screenshot of `./scripts/check-week4.sh` passing. Add it to your team's Google Doc.**

**SCRUM MASTERS:** Before next week & the start of Sprint 3 with week 5's lab, fill out the sprint-2-retrospective and reflect with your team members on your team's work throughout the last two weeks in Sprint 2.

---

### Deliverables

- `infrastructure/main.tf` committed with explicit local backend and Kubernetes provider (System Admin)
- `infrastructure/flask.tf` committed with Deployment and Service, replicas set to 3 (Developers)
- Week 3 Flask Deployment and Service manifests removed from `manifests/` (Developers)
- `.gitignore` updated to exclude state and `.terraform/` files (System Admin)
- `ansible/site.yml` updated with opentofu-setup play (System Admin)
- `ansible/roles/opentofu-setup/tasks/main.yml` committed (System Admin)
- Prediction Log (P1 to P10) completed in your team's Google Doc, with the Actual column filled in for P8 (each lead role for its own rows; Scrum Master confirms it is complete)
- Screenshot of the pod cycling from Step 15 (QA)
- `./scripts/check-week4.sh` runs clean (QA)

---

### Sprint Backlog: Preparing for Week 5

**Role: Scrum Master**

Before leaving today, the Scrum Master ensures the following tickets are open:

- Install Helm and deploy kube-prometheus-stack
- Verify cAdvisor and kubelet metrics are being scraped by Prometheus
- Build the Grafana "Flask USE Dashboard" using the USE method
- Write smoke-test.js and generate load against the stack
- Capture a Prometheus screenshot confirming `container_cpu_cfs_throttled_periods_total` returns data, and label it clearly. Week 9 depends on this metric existing
- Update Google Doc with Week 5 reflections and storage check

---
