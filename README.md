# Secure Container Pipeline

![GitHub Actions](https://github.com/fahdamg/Secure-Container-Pipeline/actions/workflows/security-scan.yml/badge.svg)
![Docker](https://img.shields.io/badge/Docker-Containerised-blue?logo=docker)
![Alpine Linux](https://img.shields.io/badge/Alpine-Linux-0D597F?logo=alpinelinux)
![Trivy](https://img.shields.io/badge/Security-Trivy-1904DA?logo=aquasecurity)
![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
A hands-on DevSecOps project demonstrating container security hardening, automated vulnerability scanning and CI/CD security enforcement using Docker, Alpine Linux, Trivy and GitHub Actions.

## Project Overview

This project implements a secure container build and scanning pipeline for a lightweight Python application.

The objective is to demonstrate how security can be integrated into the container development lifecycle, from image construction through to automated vulnerability assessment and CI/CD enforcement.

The pipeline builds a hardened Docker image, scans it for HIGH and CRITICAL vulnerabilities, and prevents vulnerable images from passing the security gate.

## Architecture


```mermaid
flowchart TD
    A["Developer"] -->|"Git push"| B["GitHub Repository"]
    B --> C["GitHub Actions"]
    C --> D["Build Docker Image"]
    D --> E["Alpine Linux Container"]
    E --> F["Trivy Vulnerability Scan"]
    F --> G{"HIGH / CRITICAL findings?"}
    G -->|"Yes"| H["Fail Security Gate"]
    G -->|"No"| I["Pass Security Gate"]
    I --> J["Generate SARIF Report"]
    J --> K["GitHub Code Scanning"]
    K --> L["Successful Pipeline"]
    H --> M["Remediate Vulnerabilities"]
    M --> B
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Docker | Containerisation |
| Python 3.12 | Application runtime |
| Alpine Linux | Lightweight container base |
| GitHub Actions | CI/CD automation |
| Trivy | Container vulnerability scanning |
| GitHub Code Scanning | Security findings and reporting |
| SARIF | Standardised security report format |
| Git | Source control |

## Security Implementations

### 1. Minimal container image

Uses `python:3.12-alpine` to reduce the container footprint and minimise unnecessary operating system packages.

### 2. Operating system security updates

The Dockerfile runs:

```dockerfile
RUN apk upgrade --no-cache
```

This updates installed Alpine packages during the image build.

### 3. Non-root execution

A dedicated application user is created:

```dockerfile
RUN adduser -D -H appuser
USER appuser
```

The application runs without root privileges by default.

### 4. Removal of unnecessary packaging tools

Pip and setuptools are removed because the application uses Python's standard library and does not require these tools at runtime.

```dockerfile
RUN python -m pip uninstall -y pip setuptools
```

### 5. Automated vulnerability scanning

Trivy scans the container image for HIGH and CRITICAL vulnerabilities.

The pipeline uses a strict security gate:

```yaml
severity: HIGH,CRITICAL
exit-code: '1'
```

A scan that identifies vulnerabilities at the configured severities fails the build step.

### 6. Security reporting

Trivy produces SARIF reports which are uploaded to GitHub Code Scanning. Reports are also retained as GitHub Actions workflow artifacts.
### Container Security Architecture

```mermaid
flowchart TD
    A["Python 3.12 Alpine Base Image"] --> B["Update Alpine Packages"]
    B --> C["Copy Python Application"]
    C --> D["Remove pip and setuptools"]
    D --> E["Create Non-root User: appuser"]
    E --> F["Run Application Without Root Privileges"]
    F --> G["Expose Port 5000"]
    G --> H["Python HTTP Server"]
    H --> I["Health Endpoint: /health"]
```

## Application

The Python application provides a health endpoint:

```text
GET /health
```

Example response:

```json
{
  "application": "Secure Container Pipeline",
  "status": "healthy",
  "security": "Container security monitoring enabled"
}
```

## Running the Project Locally

### Clone the repository

```bash
git clone https://github.com/fahdamg/Secure-Container-Pipeline.git
cd Secure-Container-Pipeline
```

### Build the hardened Alpine image

```bash
docker build --no-cache -f Dockerfile.alpine -t secure-container-pipeline:latest .
```

### Run the container

```bash
docker run -d -p 5000:5000 --name secure-pipeline secure-container-pipeline:latest
```

### Test the application

```bash
curl http://localhost:5000/health
```

### Scan with Trivy

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock ghcr.io/aquasecurity/trivy:0.76.2 image --severity HIGH,CRITICAL --format table secure-container-pipeline:latest
```

## Security Results

During local development, successive image builds demonstrated a reduction in HIGH vulnerability findings.

| Image version | HIGH findings |
|---|---:|
| Debian v8 | 53 |
| Alpine v9 | 16 |
| Alpine v10 | 0 |
| Alpine v11 | 0 |

The v11 image also passed local application health testing and verification that pip and setuptools were no longer installed.

The GitHub Actions workflow subsequently completed successfully with the strict HIGH/CRITICAL security gate enabled.

*Results reflect the Trivy vulnerability database and scan configuration used at the time of testing. Zero HIGH and CRITICAL findings does not mean the image is free of all vulnerabilities.*

## Project Objectives Demonstrated

- Container security hardening
- Docker image optimisation
- Linux user privilege management
- Vulnerability identification and remediation
- Automated security testing
- CI/CD security integration
- SARIF security reporting
- GitHub Code Scanning

## Repository

[Secure Container Pipeline – GitHub](https://github.com/fahdamg/Secure-Container-Pipeline)

## Future Improvements

- Add Docker image signing and verification.
- Introduce Software Bill of Materials (SBOM) generation.
- Add container runtime security monitoring.
- Integrate additional static application security testing.
- Introduce dependency and secret scanning.
