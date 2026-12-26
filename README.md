# DevOps-Skills
 
Agent skills that plan and generate an application's deployment setup. The main skill, `deployment-orchestrator`, asks about your requirements, then uses specialist skills to create the files.
 
## Features
 
- Deploys the current project or a linked GitHub repo
- Targets AWS, Azure, GCP, self-managed servers and PaaS
- Generates what your choices need: Dockerfiles, infrastructure code, Kubernetes/Helm/Compose files, CI/CD pipelines
- Produces a deployment spec, architecture diagram (Mermaid) and runbook
- Asks before creating resources, pushing images or committing code
 
## Included Skills
 
| Area | Skills |
|---|---|
| Coordinator | deployment-orchestrator |
| Containers | docker-project-foundations, docker-build-strategies |
| Cloud and IaC | aws-containers, aws-iam, terraform-style-guide |
| Kubernetes | k8s-manifest-generator, helm-chart-scaffolding |
| CI/CD | github-actions-templates, jenkinsfile-generator, jenkinsfile-validator |
| GitOps | gitops-workflow |

Only `deployment-orchestrator` is my own work. All other skills belong to their respective authors (see Credits) and remain under their original licenses. You can replace any of them with an alternative skill that you prefer and does the same job; the orchestrator picks skills by their description.
 
## Installation (Claude Code)
 
All skills are in this repository, so a clone and copy is enough.
 
**Linux / macOS**
 
```bash
git clone https://github.com/vasuantala049/DevOps-Skills.git
mkdir -p ~/.claude/skills
find DevOps-Skills -name SKILL.md -exec sh -c 'cp -r "$(dirname "$1")" ~/.claude/skills/' _ {} \;
ls ~/.claude/skills
```
 
**Windows (PowerShell)**
 
```powershell
git clone https://github.com/vasuantala049/DevOps-Skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Get-ChildItem DevOps-Skills -Recurse -Force -Filter SKILL.md | ForEach-Object {
    Copy-Item $_.Directory.FullName "$HOME\.claude\skills" -Recurse -Force
}
Get-ChildItem "$HOME\.claude\skills"
```
 
## Usage
 
Start `claude` in your project folder and run:
 
```
/deployment-orchestrator deploy this project
```
 
Or for a GitHub repo:
 
```
/deployment-orchestrator deploy https://github.com/<owner>/<repo>
```
 
## How It Works
 
1. **Prepare:** clones the repo if linked and works on a separate branch
2. **Understand:** scans the project and reads the architecture, if any
3. **Decide:** asks questions one at a time
4. **Specify:** writes `deploy/deployment-spec.yaml` for your approval
5. **Generate:** creates and checks the required files
6. **Hand over:** lists secrets, deploy commands and rollback steps
 
## Safety
 
- Review all generated files before deploying.
- Review third-party skills and their scripts before use.
- Use a VM or container without credentials for untrusted repositories.
 
## Credits
 
Specialist skills are redistributed from their authors and remain under their original licenses: [Docker](https://github.com/docker/skills), [HashiCorp](https://github.com/hashicorp/agent-skills), [AWS](https://github.com/aws/agent-toolkit-for-aws), [wshobson](https://github.com/wshobson/agents) and [akin-ozer](https://github.com/akin-ozer/cc-devops-skills).
 
