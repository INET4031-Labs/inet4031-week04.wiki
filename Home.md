## Week 4: Infrastructure as Code with OpenTofu

**Sprint 2 | Due before Sprint 2 Review**

### Overview

In this lab, you manage your Kubernetes infrastructure declaratively using OpenTofu, the open-source Linux Foundation-governed fork of Terraform. OpenTofu uses HCL, the same configuration language, same workflow, and the same provider ecosystem. You will write OpenTofu configuration that targets your k3d cluster through the Kubernetes provider, use a local backend to store state inside the team container, and verify that your infrastructure is idempotent and self-consistent. You will also extend the Ansible playbook with OpenTofu installation. After completing this lab, you will have your Kubernetes infrastructure defined as HCL code managed declaratively through OpenTofu.

> **OpenTofu rules enforced throughout this lab:**
> - The command is `tofu`, not `terraform`
> - Link only to opentofu.org for documentation and downloads
> - Use a local backend explicitly in every configuration file

### Learning Objectives

- Install OpenTofu from opentofu.org and initialize a local backend configuration
- Write HCL resources using the Kubernetes provider to manage Deployments and Services
- Run `tofu plan` to preview changes before applying them
- Verify that `tofu apply` is idempotent (applying twice produces no additional changes)
- Extend the Ansible playbook with OpenTofu installation

### Prerequisites

- Week 3 complete: k3d cluster running with application manifests deployed
- `kubectl` is configured and cluster is reachable

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week04`) is instructor-provided starter/reference content for Week 4, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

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

### Part 1: Install OpenTofu and Initialize

> **Background:** OpenTofu is an open-source infrastructure-as-code tool governed by the Linux Foundation. It uses HCL (HashiCorp Configuration Language) to describe infrastructure declaratively. OpenTofu maintains full compatibility with the Terraform provider ecosystem. The command-line tool is `tofu`. Documentation and downloads are at opentofu.org.

**Step 1.** Install OpenTofu inside your team container.

```bash
curl -Lo /tmp/tofu.tar.gz \
  https://github.com/opentofu/opentofu/releases/download/v1.8.0/tofu_1.8.0_linux_amd64.tar.gz
tar -xzf /tmp/tofu.tar.gz -C /tmp
mv /tmp/tofu /usr/local/bin/tofu
chmod +x /usr/local/bin/tofu
rm /tmp/tofu.tar.gz
```

Verify:

```bash
tofu version
```

Expected: output beginning with `OpenTofu v1.x.x`.

**Step 2.** Create the OpenTofu directory in your repository.

```bash
mkdir -p infrastructure
```

**Step 3.** Create `infrastructure/main.tf`. This file defines the required providers and the backend. The local backend stores the state file on disk. This must be explicit.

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

**Step 4.** Initialize the OpenTofu working directory.

```bash
cd infrastructure
tofu init
```

Expected: output ending with `OpenTofu has been successfully initialized!`

**Step 5.** Add `infrastructure/terraform.tfstate` to `.gitignore`. State files can contain resource metadata that should not be in version control, even when they contain no credentials. In production, state lives in a remote backend with access controls.

```bash
echo "infrastructure/terraform.tfstate" >> .gitignore
echo "infrastructure/terraform.tfstate.backup" >> .gitignore
git add .gitignore
git commit -m "chore: ignore OpenTofu state files"
git push
```

**Discussion (add to Google Doc):** What is a provider in OpenTofu? How does the Kubernetes provider differ from, for example, an AWS provider? What does "provider" mean in the context of infrastructure as code? The Kubernetes provider reads your kubeconfig, which points at a local k3d cluster. What would you need to change if you wanted to target a cloud-hosted Kubernetes cluster instead?

---

### Part 2: Define Kubernetes Resources with OpenTofu

**Step 6.** Create `infrastructure/flask.tf`. This file defines a Kubernetes Deployment and Service for the Flask application.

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
          name  = "flask"
          image = "week-2-flask:latest"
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
      port        = 80
      target_port = 5000
    }
  }
}
```

This uses the same `week-2-flask:latest` image you built and imported into your k3d cluster's nodes in Week 3 (`docker compose build` + `k3d image import`). `image_pull_policy = "IfNotPresent"` tells Kubernetes not to try pulling from a registry, since the image only exists locally in the cluster's node containers.

**Step 6a.** **Step 6a.** Remove the Flask `Deployment` and `Service` that Week 3's `kubectl apply -f manifests/` created directly.

OpenTofu is about to take over managing these same two resources. If you leave the old copies in place, `tofu apply` will fail because Kubernetes won't let it create objects that already exist under those names.

```bash
kubectl delete deployment flask
kubectl delete service flask
```

> **Why this matters:** OpenTofu tracks what it manages in its own state file, which starts empty. It has no way of knowing the Week 3 manifests already created a Deployment and Service named `flask`. It just tries to create new ones and Kubernetes rejects the duplicate names. Removing the old, unmanaged copies first lets OpenTofu create and own them going forward.

**Step 7.** Run `tofu plan` to preview what would be created or modified.

```bash
tofu plan
```

Read the output carefully. It shows additions (`+`), modifications (`~`), and deletions (`-`). **Take a screenshot of the plan output and add it to your team's Google Doc.**

**Discussion (add to Google Doc):** `tofu plan` showed you what WOULD change before you changed it. How does this differ from running `kubectl apply`? What is the advantage of seeing a plan in a team environment before applying changes? You managed Kubernetes resources with OpenTofu instead of `kubectl` directly - what is the tradeoff? When would a team choose `kubectl` directly over an IaC tool?

**Step 8.** Apply the configuration.

```bash
tofu apply
```

Type `yes` when prompted. Watch the output as resources are created or updated.

**Step 9.** Verify the Deployment is healthy.

```bash
kubectl get deployment flask
```

Expected: `flask` deployment with `2/2` READY.

**Step 9a.** Update nginx's routing to match the new Service port.
Week 3's nginx config points at `flask:5000`, matching the old Service. Now that OpenTofu has recreated the flask Service listening on port 80 (`infrastructure/flask.tf`), nginx's `proxy_pass` target needs to match, or requests through nginx will 502.
Edit `manifests/nginx-cm0-configmap.yaml` and change:
```
proxy_pass http://flask:5000;
```
to:
```
proxy_pass http://flask:80;
```

Then apply it and restart nginx to pick up the change:
```
kubectl apply -f manifests/nginx-cm0-configmap.yaml
kubectl rollout restart deployment/nginx
```
> **Do not change `week-2/nginx.conf`.** That file is separately used by the Week 2 Docker Compose stack, where there's no Service-port abstraction and `flask:5000` connecting directly to the container is correct there.

---

### Part 3: Make a Change and Verify Idempotency

**Step 10.** Change the Flask Deployment replica count from 2 to 3 in `infrastructure/flask.tf`.

**Step 11.** Preview the change.

```bash
tofu plan
```

You should see a modification (`~`) to the Flask Deployment affecting `replicas` only.

**Step 12.** Apply the change.

```bash
tofu apply
```

**Step 13.** Verify the replica count updated.

```bash
kubectl get deployment flask
```

Expected: `3/3` READY.

**Step 14.** Run `tofu apply` again without making any changes.

```bash
tofu apply
```

Expected output ends with: `Apply complete! Resources: 0 added, 0 changed, 0 destroyed.`

This confirms the configuration is idempotent.

**Take a screenshot of `tofu apply` showing `No changes` after the second run. Add it to your team's Google Doc.**

> **Enterprise Pattern:** Idempotency means that applying the same configuration multiple times produces the same result. This is a fundamental requirement for infrastructure-as-code tooling used in automated pipelines: if running the same configuration twice causes changes, the tool cannot be safely automated.

**Discussion (add to Google Doc):** `tofu apply` ran a second time and made no changes. What does this tell you about how OpenTofu tracks state? Where is that state stored, and what happens if the state file is lost or corrupted? If two team members both run `tofu apply` simultaneously against the same cluster, what happens, and how do production teams solve this? Your local backend stores state on disk in the team container - what happens to your state file if the container is wiped, and what would need to change about your OpenTofu setup to survive a container wipe?

---

### Part 4: k3s Resilience Validation

**Step 15.** Get the name of one of the Flask pods.

```bash
kubectl get pods -l app=flask
```

Copy one pod name from the output.

**Step 16.** Delete that pod manually.

```bash
kubectl delete pod <pod-name>
```

**Step 17.** Watch what happens.

```bash
kubectl get pods -l app=flask --watch
```

You should see the deleted pod enter `Terminating` and a new pod appear in `ContainerCreating` almost immediately. Within 30-60 seconds, all three pods should be running again. **Take a screenshot showing the pod cycling.**

**Step 18.** Run `tofu plan` after the pod recovery.

```bash
tofu plan
```

Expected: `No changes. Your infrastructure matches the configuration.`

**Discussion (add to Google Doc):** Kubernetes automatically replaced the deleted pod. What is the boundary of what Kubernetes can recover from automatically? Give one example of a failure that Kubernetes cannot recover from without human intervention. You wrote HCL configuration that describes what your cluster should look like - if you deleted the cluster entirely and re-ran `tofu apply`, would it recreate everything? What would NOT be recreated automatically?

---

### Part 5: Ansible Update

**Step 19.** Create the opentofu-setup role.

```bash
mkdir -p ansible/roles/opentofu-setup/tasks
```
> **Common mistake:** If you create this file directly at `ansible/roles/opentofu-setup/main.yml` instead of `ansible/roles/opentofu-setup/tasks/main.yml`, Ansible will not report an error. The role will just silently contribute zero tasks. If your play recap shows only `Gathering Facts` before jumping straight to `PLAY RECAP`, double-check the file is nested under the `tasks/` subdirectory.

**Step 20.** Create `ansible/roles/opentofu-setup/tasks/main.yml`.

```yaml
---
- name: Check if OpenTofu is installed
  command: which tofu
  register: tofu_check
  failed_when: false
  changed_when: false

- name: Download and install OpenTofu
  block:
    - name: Download OpenTofu tarball
      get_url:
        url: https://github.com/opentofu/opentofu/releases/download/v1.8.0/tofu_1.8.0_linux_amd64.tar.gz
        dest: /tmp/tofu.tar.gz
        mode: '0644'

    - name: Extract OpenTofu binary
      unarchive:
        src: /tmp/tofu.tar.gz
        dest: /usr/local/bin
        remote_src: yes
        extra_opts: ['--wildcards', 'tofu']

    - name: Ensure tofu is executable
      file:
        path: /usr/local/bin/tofu
        mode: '0755'

    - name: Remove tarball
      file:
        path: /tmp/tofu.tar.gz
        state: absent
  when: tofu_check.rc != 0

- name: Initialize OpenTofu working directory
  command: tofu init
  args:
    chdir: "{{ playbook_dir }}/../infrastructure"
  changed_when: false
```

**Step 21.** Add the opentofu-setup role to `ansible/site.yml`.
```yml
- name: Install and initialize OpenTofu
  hosts: localhost
  connection: local
  become: yes
  environment:
    PATH: "/usr/local/bin:{{ ansible_env.PATH }}"
  roles:
    - opentofu-setup
```

> **Why the `environment: PATH` line?** Tools like `tofu` install to `/usr/local/bin`, but when Ansible tasks run under `become` (root), root's PATH doesn't always include `/usr/local/bin`. Without this override, `tofu init` fails with `No such file or directory` even though `tofu` is installed and works fine outside Ansible.

**Step 22.** Run the playbook and confirm it passes.

```bash
ansible-playbook -i ansible/inventory ansible/site.yml -K
```

**Step 23.** Commit everything.

```bash
git add infrastructure/ ansible/
git commit -m "feat: add OpenTofu configuration for k8s resources; add opentofu-setup Ansible role"
git push origin main
```

---

### Storage Check

```bash
df -h
docker system df
```

> **Note:** The state file (`infrastructure/terraform.tfstate`) contains the current state of all managed resources and is intentionally excluded from version control. In production, state lives in a remote backend with state locking to prevent two operators from applying simultaneously. If two team members run `tofu apply` simultaneously against the same cluster, the second will read stale state. If this happens, run `tofu refresh` to re-read actual cluster state before running `tofu plan` again.

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-2.md` file in the `docs/` directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: OpenTofu Applies Without Error

```bash
tofu plan
```

Expected: `No changes. Your infrastructure matches the configuration.`

#### Validation Check: Flask Deployment Has 3 Replicas

```bash
kubectl get deployment flask -o jsonpath='{.spec.replicas}'
```

Expected output: `3`

#### Validation Check: infrastructure/main.tf Has Local Backend

```bash
grep -A3 "backend" infrastructure/main.tf
```

Expected: output showing `backend "local" { path = "terraform.tfstate" }`.

#### Validation Check: Check Script Passes

```bash
./scripts/check-week4.sh
```

**Take a screenshot of `./scripts/check-week4.sh` passing. Add it to your team's Google Doc.**

**SCRUM Masters:** Before next week & the start of Sprint 3 with week 5's lab, fill out the sprint-2-retrospective and reflect with your team members on your team's work throughout the last two weeks in Sprint 2.

---

### Deliverables

- `infrastructure/main.tf` committed (with explicit local backend and Kubernetes provider)
- `infrastructure/flask.tf` committed (Deployment and Service)
- `.gitignore` updated to exclude state files
- Screenshot of `tofu plan` output showing planned changes from Part 3
- `ansible/site.yml` updated with opentofu-setup play
- `ansible/roles/opentofu-setup/tasks/main.yml` committed
- `./scripts/check-week4.sh` runs clean

---
### Sprint Backlog: Preparing for Week 5

Before leaving today, the Scrum Master ensures the following tickets are open:

- Install Helm and deploy kube-prometheus-stack
- Verify cAdvisor and kubelet metrics are being scraped by Prometheus
- Build the Grafana "Flask USE Dashboard" using the USE method
- Write smoke-test.js and generate load against the stack
- Capture a Prometheus screenshot confirming `container_cpu_cfs_throttled_periods_total` returns data — label it clearly, Week 9 depends on this metric existing
- Update Google Doc with Week 5 reflections and storage check

---

