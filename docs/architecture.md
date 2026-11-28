# SRE Incident Lab — Local Architecture

![SRE Incident Lab - Local Architecture](images/sre-incident-lab-architecture.png)

## Overview

The SRE Incident Lab runs locally on a Windows 11 notebook using WSL2,
Docker Desktop and a single-node kind Kubernetes cluster.

The architecture was designed to keep the laboratory lightweight,
reproducible and initially free of cloud infrastructure costs.

## Current environment

The currently implemented architecture includes:

- Windows 11 as the host operating system;
- WSL2 with Ubuntu as the development environment;
- Docker Desktop as the container platform;
- kind as the local Kubernetes environment;
- a single node named `sre-lab-control-plane`;
- containerd as the container runtime;
- kubectl for Kubernetes administration;
- Helm for application release management;
- Terraform for infrastructure and platform automation;
- Incident API running in the `sre-lab` namespace;
- Metrics Server running in `kube-system`;
- Terraform-managed namespace `sre-lab-tf`;
- ResourceQuota `sre-lab-quota`.

## Infrastructure as Code

Terraform manages platform components using two providers.

The Kubernetes provider manages:

- namespace `sre-lab-tf`;
- ResourceQuota `sre-lab-quota`.

The Helm provider manages:

- Metrics Server in the `kube-system` namespace.

The application itself continues to be managed as a Helm release in the
`sre-lab` namespace.

This separation keeps application lifecycle and platform infrastructure
independent.

## Observability

Datadog is the next planned layer of the laboratory.

The planned architecture includes:

- Datadog Agent;
- Datadog Cluster Agent;
- infrastructure and Kubernetes metrics;
- application logs;
- APM and distributed traces;
- dashboards;
- monitors;
- alerts;
- SLOs.

The Datadog components remain represented with dashed lines in the architecture
until they are implemented.

## Diagram convention

Solid lines represent components and integrations already implemented.

Dashed lines represent components planned for later phases.

## Editable source

The editable diagrams.net source is available at:

`docs/diagrams/sre-incident-lab-architecture.drawio`