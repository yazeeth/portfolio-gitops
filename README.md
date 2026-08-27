

# Portfolio GitOps Deployment

GitOps repository for deploying the **Yazeeth Najeeb Cloud & DevOps Engineer portfolio** to a Kubernetes (K3s) cluster running on Oracle Cloud Infrastructure.

The application source code and Docker build are maintained separately in the [`yazeeth/portfolio`](https://github.com/yazeeth/portfolio) repository. This repository contains only the Kubernetes deployment configuration and Argo CD application definition.

## Architecture

```text
GitHub: yazeeth/portfolio
        |
        | GitHub Actions
        v
Docker Hub: yazeeth/portfolio:v1.0.0
        |
        | Kubernetes image
        v
GitHub: yazeeth/portfolio-gitops
        |
        | Argo CD
        v
Oracle Cloud VM
        |
        v
K3s
        |
        +-- Traefik Ingress
        |
        v
Portfolio Namespace
        |
        +-- Deployment
        +-- Service
        +-- Traefik Middleware
        +-- Ingress
```

## Repository Structure

```text
portfolio-gitops/
├── argocd/
│   └── portfolio.yaml       # Argo CD Application
├── portfolio/
│   ├── namespace.yaml       # Portfolio namespace
│   ├── deployment.yaml      # Portfolio Deployment
│   ├── service.yaml         # ClusterIP Service
│   ├── middleware.yaml      # Traefik StripPrefix middleware
│   └── ingress.yaml         # Traefik Ingress routing
└── README.md
```

## Technologies

- Kubernetes / K3s
- Argo CD
- GitOps
- Docker
- Docker Hub
- Traefik Ingress Controller
- Nginx
- Oracle Cloud Infrastructure
- GitHub

## Deployment Flow

1. Application changes are committed to the [`yazeeth/portfolio`](https://github.com/yazeeth/portfolio) repository.
2. GitHub Actions builds a multi-architecture Docker image.
3. The image is published to Docker Hub.
4. The desired Kubernetes configuration is maintained in this repository.
5. Argo CD monitors this repository and reconciles the manifests into the K3s cluster.
6. Traefik routes HTTP traffic to the portfolio Service.

## Current Image

```text
yazeeth/portfolio:v1.0.0
```

The portfolio image is built for both:

- `linux/amd64`
- `linux/arm64`

This allows the same image to run on x86-64 and ARM64 Kubernetes nodes.

## Temporary Access

During the DNS setup period, the portfolio is intended to be available through the Oracle VM public IP using:

```text
http://145.241.114.24/portfolio
```

The Traefik `StripPrefix` middleware removes `/portfolio` before forwarding the request to the Nginx container, allowing the static application to continue serving its files from `/`.

Once DNS is configured, the Ingress can be changed to use the portfolio domain and HTTPS.

## GitOps Principle

This repository is the **source of truth for the portfolio's Kubernetes deployment configuration**. Kubernetes resources should be changed through Git rather than manually modified in the cluster.

Argo CD is responsible for continuously reconciling the desired state stored in Git with the actual state of the K3s cluster.

## Related Repository

- Application: [`yazeeth/portfolio`](https://github.com/yazeeth/portfolio)
- GitOps: [`yazeeth/portfolio-gitops`](https://github.com/yazeeth/portfolio-gitops)

## Maintainer

**Yazeeth Najeeb**  
Cloud & DevOps Engineer | SRE | IT Infrastructure & Operations

- GitHub: https://github.com/yazeeth
- LinkedIn: https://www.linkedin.com/in/yazeethnajeeb
- Portfolio: https://yazeeth.org.lk/