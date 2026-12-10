

\# DevSecOps Container Security



\## Project Overview



A practical DevSecOps engineering project focused on integrating security controls throughout the container lifecycle, from vulnerability scanning and Kubernetes policy enforcement to CI/CD security automation and runtime threat detection.



Developed as part of my Bachelor of Engineering thesis in Information and Communication Technology at JAMK University of Applied Sciences, Finland.



\## Technical Stack



| Technology | Purpose |

|---|---|

| Proxmox VE | Virtualized infrastructure |

| Ubuntu Server 24.04 LTS | Linux server environment |

| Docker | Containerization |

| Kubernetes / Minikube | Container orchestration |

| Trivy | Container vulnerability scanning |

| OPA / Gatekeeper | Policy enforcement |

| kube-bench | Kubernetes security auditing |

| GitHub Actions | CI/CD security automation |

| Falco | Runtime security monitoring |

| eBPF | Linux kernel-level monitoring |

| YAML / Rego | Configuration and security policies |

| Bash | Linux command-line operations |



\## Security Architecture



```mermaid

flowchart TD

&#x20;   A\[Container Image] --> B\[Trivy Vulnerability Scanning]

&#x20;   B --> C\[GitHub Actions CI/CD]

&#x20;   C --> D\[Automated Security Checks]

&#x20;   D --> E\[Kubernetes Admission Control]

&#x20;   E --> F\[OPA / Gatekeeper]

&#x20;   F --> G\[Container Deployment]

&#x20;   G --> H\[Falco Runtime Monitoring]

&#x20;   H --> I\[Security Alerts]

&#x20;   J\[kube-bench] --> E

```



The diagram represents the proposed security architecture. Individual security mechanisms were validated through separate practical experiments.



\## Practical Implementation



\### Experiment 1 - Container Vulnerability Scanning



Performed vulnerability assessments on four container images using Trivy.



| Container Image | Total Vulnerabilities |

|---|---:|

| Node.js 18 | 12,432 |

| Nginx | 507 |

| Python 3.9 Alpine | 125 |

| Ubuntu 18.04 | 0\* |



\*Ubuntu 18.04 produced an end-of-life warning. The zero-vulnerability result does not indicate that the image is secure.



Implemented and evaluated:



\- Container image vulnerability scanning

\- Vulnerability severity classification

\- Operating system lifecycle assessment

\- Security report interpretation

\- Pre-deployment security validation



\### Experiment 2 - Kubernetes Security and Policy Enforcement



Implemented Kubernetes security controls using Minikube, OPA/Gatekeeper and kube-bench.



Tested security controls:



\- Non-root container execution

\- CPU and memory resource limits

\- Role-Based Access Control (RBAC)

\- Wildcard permission restrictions

\- Kubernetes admission policies

\- CIS Kubernetes security auditing



Results:



\- Insecure Kubernetes configurations were rejected.

\- Corrected configurations passed admission control.

\- kube-bench identified additional security issues.

\- A non-root Nginx container exposed application compatibility limitations.



\### Experiment 3 - CI/CD Security Automation



Implemented automated security checks using GitHub Actions, OPA and Trivy.



Key implementation areas:



\- YAML-based CI/CD workflows

\- Automated policy validation

\- Container vulnerability scanning

\- CRITICAL vulnerability security gates

\- Workflow failure analysis

\- Security pipeline troubleshooting



| Workflow Execution | Result |

|---|---|

| Run 1 | Failed |

| Run 2 | Failed |

| Run 3 | Failed |

| Run 4 | Passed |



The experiment demonstrated that automated security checks can prevent workflows from progressing when security requirements are not satisfied.



The successful workflow validated individual security checks, rather than a complete end-to-end deployment of a single application.



\### Experiment 4 - Runtime Security Monitoring



Implemented runtime security monitoring using Falco and the modern eBPF driver.



Tested runtime activities:



| Runtime Activity | Detection Result |

|---|---|

| Interactive container shell | NOTICE |

| Access to /etc/shadow | WARNING |

| Outbound HTTP connection | WARNING - Custom Rule |



Key implementation areas:



\- Container runtime monitoring

\- Linux system call monitoring

\- Security event detection

\- Custom Falco rule configuration

\- Security alert analysis

\- Runtime security troubleshooting



\## Security Standards and Frameworks



The project was informed by the following security standards and guidelines:



\- NIST SP 800-190 - Application Container Security Guide

\- CIS Docker Benchmark

\- CIS Kubernetes Benchmark

\- OWASP Docker Security guidance

\- ISO/IEC 27001:2022



\## Repository Structure



```text

devsecops-container-security/

├── README.md

├── .gitignore

├── configs/

├── docs/

├── experiments/

├── results/

└── screenshots/

```



\## Engineering Skills Demonstrated



\- Linux server administration

\- Virtualized infrastructure management

\- Docker container management

\- Kubernetes administration

\- Infrastructure security

\- Vulnerability assessment

\- CI/CD pipeline automation

\- Policy as Code

\- Runtime security monitoring

\- Security troubleshooting

\- Technical documentation



\## Research and Comparative Analysis



Additional security technologies evaluated through literature and comparative analysis:



\- Snyk

\- Clair

\- Kyverno

\- HashiCorp Vault



These technologies were studied as complementary security solutions and were not part of the four practical validation experiments.



\## Project Limitations



\- Experiments were conducted in a controlled virtual laboratory.

\- Managed cloud Kubernetes services were outside the experimental scope.

\- Vulnerability results reflect the images and databases available at the time of testing.

\- Production-scale performance and end-to-end deployment validation were outside the experimental scope.



\## Author



\*\*Imran Al-Gayyali\*\*



ICT Engineering | DevOps | Cloud Infrastructure | Network Engineering | DevSecOps



JAMK University of Applied Sciences, Finland



GitHub: https://github.com/eng-imran-alazawe



