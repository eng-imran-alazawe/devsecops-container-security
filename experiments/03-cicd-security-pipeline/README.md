\# Experiment 3 — CI/CD Security Automation



\## Objective



Integrate automated security controls into a CI/CD

pipeline to detect insecure Kubernetes configurations

and critical container image vulnerabilities.



\## Technologies



\- GitHub Actions

\- Git

\- Docker

\- Kubernetes

\- OPA (Open Policy Agent)

\- Rego

\- Trivy

\- YAML

\- Policy as Code

\- Automated Security Gates



\## Pipeline Architecture



```mermaid

flowchart TD

&#x20;   A\[Git Push] --> B\[GitHub Actions]

&#x20;   B --> C\[OPA Policy Validation]

&#x20;   B --> D\[Trivy Vulnerability Scanning]

&#x20;   C --> E{Security Checks Passed?}

&#x20;   D --> E

&#x20;   E -->|Yes| F\[Workflow Success]

&#x20;   E -->|No| G\[Workflow Failure]

```



\## Implementation



A GitHub repository was configured to store Kubernetes

deployment manifests, OPA policies and GitHub Actions

workflow configurations.



Security checks were automatically triggered when

changes were pushed to the repository.



OPA was used for policy validation, while Trivy was

configured to fail the security check when CRITICAL

vulnerabilities were detected.



\## Workflow Run 1 — Policy Validation Failure



\- OPA detected two policy violations.

\- The security policy check failed.

\- The workflow completed with a failure status.

\- The Trivy check result was not confirmed.



\## Workflow Run 2 — Policy and Vulnerability Failures



\- OPA policy validation failed.

\- Trivy scanned the node:18 container image.

\- Trivy detected 228 CRITICAL vulnerabilities.

\- The workflow failed.



\## Workflow Run 3 — Vulnerability Scanning Failure



\- Corrected the configuration to satisfy OPA policies.

\- OPA policy validation passed.

\- Trivy scanned nginxinc/nginx-unprivileged.

\- One CRITICAL vulnerability was detected.

\- The workflow failed.



\## Workflow Run 4 — Successful Security Validation



\- OPA policy validation passed.

\- Changed the Trivy scan target to alpine:3.23.

\- No CRITICAL vulnerabilities causing scan failure were reported.

\- Both configured security checks passed.

\- The workflow completed successfully in approximately 33 seconds.



\## Experimental Results



| Run | OPA | Trivy | Workflow |

|---|---|---|---|

| 1 | Failed | Not confirmed | Failed |

| 2 | Failed | Failed | Failed |

| 3 | Passed | Failed | Failed |

| 4 | Passed | Passed | Success |



\## Security Controls Demonstrated



\- Automated security validation.

\- Policy as Code.

\- Container vulnerability scanning.

\- Severity-based security gates.

\- Kubernetes configuration validation.

\- CI/CD troubleshooting.

\- Iterative configuration remediation.

\- Shift-left security practices.



\## Key Findings



Automated security gates prevented the workflow from

completing successfully when policy violations or

critical vulnerabilities were detected.



Passing one security check was insufficient when

another security check failed.



The successful workflow demonstrated that both

configured security controls could operate correctly.



\## Limitations



OPA and Trivy did not assess the same application

image in the final successful workflow.



The experiment demonstrated automated security

control functionality rather than complete end-to-end

security validation of a single application.



\## Documentation



\[Bachelor's Thesis — Section 7.5](../../docs/Bachelor-Thesis.pdf)



\## Author



Imran Al-Gayyali

ICT Engineering — JAMK University of Applied Sciences



