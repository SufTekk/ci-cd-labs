# CI/CD Labs: GitHub Actions Pipelines

Two automated pipelines built with **GitHub Actions** for the CoderCo CI/CD module:

1. **Terraform Lint:** a quality gate that checks formatting and validates Terraform code on every push
2. **Docker Build & Push:** builds a container image and publishes it to Docker Hub on every push, with no manual steps

Nothing is built or pushed by hand: `git push` is the only command.

---

## Repository structure

```
ci-cd-labs/
├── .github/workflows/
│   ├── terraform-lint.yml     # Pipeline 1: fmt -check + init + validate
│   └── docker-publish.yml     # Pipeline 2: build + push to Docker Hub
├── terraform/                 # Terraform code checked by Pipeline 1 (EC2 + cloud-init)
├── app/
│   ├── Dockerfile             # nginx:alpine + custom page
│   └── index.html
└── screenshots/
```

> GitHub only runs workflows from `.github/workflows/` at the **root** of a repository, which is why these pipelines live in their own repo instead of a subfolder of my main [devops-learning](https://github.com/SufTekk/devops-learning) repo.

---

## Pipeline 1: Terraform Lint

```mermaid
flowchart LR
    A[git push<br/>terraform/**] --> B[Runner<br/>ubuntu-latest]
    B --> C[terraform fmt -check]
    C -->|pass| D[terraform init<br/>-backend=false]
    D --> E[terraform validate]
    C -->|fail| X[❌ Job stops<br/>diff shows the problem]
    E --> F[✅ Code accepted]
```

| Step | Purpose |
|---|---|
| `terraform fmt -check -recursive -diff` | Fails if any file isn't in Terraform's standard format, and shows the exact diff |
| `terraform init -backend=false` | Downloads the AWS provider without connecting to any state backend |
| `terraform validate` | Catches syntax errors and broken references (e.g. "Reference to undeclared resource") |

**It needs no AWS credentials.** The pipeline only reads and checks code. It never runs `plan` or `apply`, so nothing in AWS can be created or changed.

**Path filter:** it only runs when files in `terraform/` (or the workflow itself) change.

### Proving the gate works
I pushed badly formatted code on purpose (`instance_type=var.instance_type`). The pipeline failed and showed the diff. Then I ran `terraform fmt` locally, which fixed the layout automatically, pushed again, and it passed.

| Deliberate failure | After `terraform fmt` |
|---|---|
| ![](screenshots/ci-01-lint-fail.png) | ![](screenshots/ci-02-lint-pass.png) |

---

## Pipeline 2: Docker Build & Push

```mermaid
flowchart LR
    A[git push to main<br/>app/**] --> B[Runner<br/>ubuntu-latest]
    B --> C[Log in to Docker Hub<br/>token from GitHub Secrets]
    C --> D[Build image<br/>from app/Dockerfile]
    D --> E[Push to Docker Hub]
    E --> F[sufftekk/hello-app:latest<br/>sufftekk/hello-app:&lt;commit SHA&gt;]
```

| Step | Action used |
|---|---|
| Check out code | `actions/checkout@v4` |
| Log in to Docker Hub | `docker/login-action@v3` |
| Set up Buildx | `docker/setup-buildx-action@v3` |
| Build and push | `docker/build-push-action@v6` |

### Two tags per image
- **`latest`**: always the newest build
- **`<commit SHA>`**: the exact Git commit that produced the image, so every image can be traced back to its source code and older versions can be rolled back to

### Secrets
Docker Hub credentials are stored as encrypted **GitHub Actions repository secrets** (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`) and referenced as `${{ secrets.… }}`. They never appear in the code, and GitHub masks them as `***` in the logs.

### Result
| Pipeline passed | Image on Docker Hub (2 tags) | Pulled and running locally |
|---|---|---|
| ![](screenshots/ci-05-docker-pass.png) | ![](screenshots/ci-06-dockerhub-tags.png) | ![](screenshots/ci-07-app-running.png) |

Run it yourself:
```bash
docker run -d -p 8080:80 --name hello sufftekk/hello-app:latest
# open http://localhost:8080
docker rm -f hello
```

---

## Issues I hit and how I fixed them

### 1. `Error: Username and password required`
![](screenshots/ci-03-docker-no-secrets.png)

The login step received empty values. The secrets page showed **no repository secrets**: they hadn't been saved in this repo as *Repository secrets*. **Fix:** added `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` under *Settings → Secrets and variables → Actions → Repository secrets*. Secret names must match the workflow exactly.

### 2. `401 Unauthorized: access token has insufficient scopes`
![](screenshots/ci-04-docker-scope-fail.png)

This time the login **and** the build succeeded, and only the push failed. The Docker Hub access token had been created with read-only access. **Fix:** generated a new token with **Read & Write** access, updated the secret and re-ran the job.

**Lesson:** reading each error carefully shows how far the pipeline got. The first failure was at login (missing secrets), and the second was at push (permissions). A CI token should have exactly the permissions the job needs: here, Read & Write to push images, and nothing more.

### 3. An empty workflow file
An empty `ci.yml` left in `.github/workflows/` would have shown up as a separate failing workflow. Every `.yml` in that folder is treated as a workflow, so I removed it before pushing.

---

## What I learnt

- **CI** means every push is automatically checked, so problems are caught before anyone else pulls the code
- GitHub Actions concepts: **workflow, trigger (`on`), job, runner, step, action** (`uses:` for a ready-made action, `run:` for my own command)
- When a step fails, the job stops, so later steps never run on broken code
- Secrets belong in the platform's secret store, never in the repository
- Tagging images with the commit SHA makes every build traceable

## Next improvements

- Run the Terraform checks on pull requests and block merging until they pass (branch protection)
- Add `tflint` and a security scanner (e.g. Trivy or Checkov)
- Push to Amazon ECR using GitHub OIDC instead of long-lived credentials
- Deploy the image automatically to ECS
