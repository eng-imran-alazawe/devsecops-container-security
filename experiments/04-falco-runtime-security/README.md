\# Experiment 4 — Falco Runtime Security Monitoring



\## Objective



Implement runtime security monitoring to detect

potentially suspicious activities inside running

Docker containers using Falco and eBPF.



\## Technologies



\- Falco v0.45.2

\- Modern eBPF Driver

\- Ubuntu Server 24.04 LTS

\- Docker

\- Alpine Linux 3.23

\- Linux System Calls

\- YAML Security Rules

\- Runtime Threat Detection

\- Security Event Monitoring



\## Environment



| Component | Configuration |

|---|---|

| Operating System | Ubuntu Server 24.04 LTS |

| Container Runtime | Docker |

| Security Tool | Falco v0.45.2 |

| Driver | Modern eBPF |

| Container Image | alpine:3.23 |

| Container Name | falco-exp4 |



\## Implementation



Falco was installed and configured using the modern

eBPF driver to monitor security-related activities

inside running Docker containers.



Three runtime security scenarios were implemented

and evaluated in an isolated laboratory environment.



\## Test 1 — Interactive Shell Detection



An interactive shell was opened inside the running

container using the following command:



```bash

docker exec -it falco-exp4 sh

```



Falco successfully generated a NOTICE alert.



The alert identified an interactive shell spawned

inside a container with an attached terminal.



A separate shell execution without an attached

terminal did not trigger the same default rule.



\## Test 2 — Sensitive File Access Detection



Access to the container's shadow password file

was tested using the following command:



```bash

docker exec falco-exp4 cat /etc/shadow

```



Falco successfully generated a WARNING alert,

identifying sensitive file access by a non-trusted

program.



\## Test 3 — Outbound Network Connection Detection



An outbound HTTP request to example.com was

performed using wget.



The initial request did not trigger an alert

under the existing Falco rules.



A custom rule named:



Experiment 4 Unexpected Outbound Connection



was implemented to detect outbound IPv4 connections

originating from the falco-exp4 container.



The custom rule was validated, Falco was restarted,

and the network activity was repeated.



Falco generated three WARNING alerts containing

destination IP addresses and port numbers.



\## Experimental Results



| Security Event | Detection | Severity | Rule Type |

|---|---|---|---|

| Interactive shell | Detected | NOTICE | Default |

| Sensitive file access | Detected | WARNING | Default |

| Outbound HTTP connection | Detected | WARNING | Custom |



\## Detection Time Observation



An additional test measured the approximate time

between initiating the Docker command and the

recorded Falco alert.



Observed time difference: approximately 176 ms.



This measurement included Docker command execution

and event generation overhead. It does not represent

the precise internal detection latency of Falco.



\## Security Capabilities Demonstrated



\- Container runtime monitoring.

\- eBPF-based security monitoring.

\- Interactive shell detection.

\- Sensitive file access monitoring.

\- Outbound network activity detection.

\- Custom Falco rule development.

\- Security rule validation.

\- Security alert analysis.

\- Runtime security troubleshooting.



\## Key Findings



Falco detected all three security activities under

the tested conditions.



Two scenarios were detected using existing rules,

while outbound network monitoring required a

custom detection rule.



Runtime security monitoring provides visibility

into activities that cannot be identified through

container image scanning alone.



\## Limitations



Detection coverage depends on enabled rules,

rule conditions and runtime configuration.



The experiment was performed in a controlled

laboratory environment and does not establish

complete production threat detection coverage.



\## Documentation



\[Bachelor's Thesis — Section 7.6](../../docs/Bachelor-Thesis.pdf)



\## Author



Imran Al-Gayyali

ICT Engineering — JAMK University of Applied Sciences



