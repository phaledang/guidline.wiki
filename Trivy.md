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
## Save output to file
`trivy fs /path/to/project > trivy_report.txt`
## Generate json
`trivy fs --format json -o /home/user/security_reports/trivy_fs.json /path/to/project`
## Python Script: Convert Each Target to a Separate CSV


# Integrating Trivy with CI/CD Pipelines
```
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - script: |
      az login --identity || az login
      az acr login --name $(ACR_NAME)
    displayName: "Authenticate with Azure (Use Current User if Available)"

  - script: |
      curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh
    displayName: "Install Trivy"

  - script: |
      trivy image --exit-code 1 --severity HIGH,CRITICAL $(ACR_NAME).azurecr.io/$(IMAGE_NAME):$(IMAGE_TAG) > trivy_scan_report.txt
    displayName: "Run Trivy Scan on ACR Image"

  - task: PublishBuildArtifacts@1
    displayName: "Upload Trivy Scan Report"
    inputs:
      pathToPublish: trivy_scan_report.txt
      artifactName: SecurityReports

```
