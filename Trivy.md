# Introduction
Trivy is an open-source security scanner developed by Aqua Security that helps identify vulnerabilities, misconfigurations, and security issues in containers, Kubernetes, and various cloud environments. It is widely used due to its ease of use, speed, and accuracy in detecting Common Vulnerabilities and Exposures (CVEs) in software components.


# Installation & Setup
## Install Trivy on Linux/macOS

`curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh`

## Install Trivy on Windows (via Chocolatey)

`choco install trivy`

## Verify Installation

`trivy --version`

# Using
## Run a Basic Image Scan

`trivy image nginx:latest`

## Scan a Local Directory for Vulnerabilities

`trivy fs /path/to/project`

## Scan a Kubernetes Cluster
`trivy k8s cluster`

## Scan an Infrastructure-as-Code (IaC) File
`trivy config /path/to/docker-compose.yml`


