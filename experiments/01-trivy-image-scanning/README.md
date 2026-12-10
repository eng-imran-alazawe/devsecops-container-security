\# Experiment 1 — Container Image Vulnerability Scanning



\## Objective



Identify and evaluate known security vulnerabilities in Docker container images before deployment using Trivy.



\## Technologies



\- Docker

\- Trivy v0.76.2

\- Linux

\- JSON vulnerability reports

\- CVE analysis

\- Container image security



\## Implementation



Four container images were scanned using the Trivy CLI.

The results were exported in JSON format and evaluated

according to vulnerability severity and available fixes.



\## Reproduction Commands



The following commands reproduce the documented scanning

method. They are reconstructed from the thesis methodology.



```bash

trivy image nginx

trivy image node:18

trivy image python:3.9-alpine

trivy image ubuntu:18.04

```



\### JSON Report Export



```bash

trivy image --format json --output nginx-results.json nginx

trivy image --format json --output node-results.json node:18

trivy image --format json --output python-results.json python:3.9-alpine

trivy image --format json --output ubuntu-results.json ubuntu:18.04

```



\## Experimental Results



| Container Image | Total | HIGH | CRITICAL |

|---|---:|---:|---:|

| nginx | 507 | 123 | 1 |

| node:18 | 12432 | 2523 | 228 |

| python:3.9-alpine | 125 | 31 | 2 |

| ubuntu:18.04 | 0\* | 0\* | 0\* |



\## Key Findings



\- Node.js 18 produced the highest vulnerability count.

\- Python Alpine produced fewer findings but still contained critical vulnerabilities.

\- Commonly used container images require security assessment before deployment.

\- Vulnerability counts alone do not determine actual exploitability.

\- Ubuntu 18.04 returned zero findings with an end-of-life warning. This does not demonstrate that the image is secure.



\## Limitations



Results depend on image versions, installed packages,

vulnerability database updates and operating system support.

Future scans may produce different results.



\## Documentation



\[Bachelor's Thesis — Section 7.3](../../docs/Bachelor-Thesis.pdf)



\## Author



Imran Al-Gayyali

ICT Engineering — JAMK University of Applied Sciences



