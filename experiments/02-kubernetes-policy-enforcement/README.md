\# Experiment 2 — Kubernetes Policy Enforcement



\## Objective



Detect and prevent insecure Kubernetes configurations

using admission control policies and CIS security benchmarks.



\## Technologies



\- Kubernetes

\- Minikube

\- OPA (Open Policy Agent)

\- Gatekeeper

\- Rego

\- YAML

\- kube-bench v0.16.0

\- CIS Kubernetes Benchmark

\- RBAC (Role-Based Access Control)



\## Implementation



A local Kubernetes cluster was created using Minikube.

OPA/Gatekeeper was installed to enforce security policies

during the Kubernetes admission process.



Three security scenarios were tested using insecure

configurations followed by corrected configurations.



\## Test 1 — Non-Root Container Enforcement



\- Created a policy requiring runAsNonRoot.

\- Submitted a Pod without the required security setting.

\- Verified that Gatekeeper rejected the Pod.

\- Added runAsNonRoot: true.

\- Verified that Kubernetes accepted the corrected Pod.



The accepted Nginx Pod failed to start because the selected

container image attempted to run as root.



This demonstrated that admission compliance does not

necessarily guarantee runtime compatibility.



\## Test 2 — CPU and Memory Resource Limits



\- Configured a policy requiring container resource limits.

\- Submitted a Pod without CPU and memory limits.

\- Verified that Gatekeeper rejected the configuration.

\- Added CPU and memory limits.

\- Verified that the corrected configuration was accepted.



\## Test 3 — RBAC Least Privilege



\- Created a Kubernetes Role with wildcard permissions.

\- Verified that Gatekeeper rejected the insecure Role.

\- Replaced wildcard permissions with specific permissions.

\- Verified that Kubernetes accepted the corrected Role.



\## Admission Policy Results



| Security Test | Insecure | Corrected |

|---|---|---|

| Non-root enforcement | Rejected | Accepted |

| Resource limits | Rejected | Accepted |

| RBAC wildcard permissions | Rejected | Accepted |



\## CIS Kubernetes Security Assessment



kube-bench v0.16.0 was used to evaluate the Kubernetes

environment against CIS Benchmark recommendations.



| Status | Number of Checks |

|---|---:|

| PASS | 56 |

| FAIL | 14 |

| WARN | 61 |

| INFO | 0 |

| Total | 131 |



\## Key Findings



\- Admission policies prevented all three tested insecure configurations.

\- Corrected configurations passed admission validation.

\- Policy compliance and application runtime compatibility must be evaluated separately.

\- RBAC restrictions support the principle of least privilege.

\- Resource limits support consistent workload resource management.

\- CIS benchmark assessments complement admission policy enforcement.



\## Limitations



The experiment was conducted in a local Minikube environment.

The results should not be interpreted as production cluster

certification or complete Kubernetes security compliance.



\## Documentation



\[Bachelor's Thesis — Section 7.4](../../docs/Bachelor-Thesis.pdf)



\## Author



Imran Al-Gayyali

ICT Engineering — JAMK University of Applied Sciences



