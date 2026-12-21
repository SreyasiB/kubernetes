# Kubernetes

This repository serves as the central repository for all related projects utilizing kubernetes.

## Projects in brief

1.  [AI-log-analysis-for-kubernetes](https://github.com/SreyasiB/datadog/tree/main/AI-log-analysis-for-kubernetes): This project demonstrates an **AI-powered Kubernetes troubleshooting assistant** using **Gemini** and **Google Kubernetes Engine** which collects logs, events, and telemetry from Kubernetes resources and sends them to Gemini for **AI-driven Root Cause Analysis (RCA), troubleshooting guidance, and suggested remediation commands**—cutting **initial incident triage time by ~60–70%**(from ~20 mins to <5 mins) and empowering L1/L2 engineers to diagnose complex GKE issues independently.
2.  [secure-k8s-deployment](https://github.com/SreyasiB/datadog/tree/main/secure-k8s-deployment): This project demonstrates a production-grade architecture for securely deploying and managing workloads on a **private Google Kubernetes Engine (GKE) cluster** using **private VPC networking**, **IAP-tunneled bastion access**, **RBAC, Pod Security Standards (PSS)**, and **container-native Ingress with Network Endpoint Groups (NEGs)**.
3.  [gke-cloudsql](https://github.com/SreyasiB/datadog/tree/main/gke-cloudsql): This project implements a two-tier **Python (Flask)** and **Cloud SQL (MySQL)** deployment on **Google Kubernetes Engine** utilizing **Workload Identity**, a **Cloud SQL Auth Proxy** sidecar, **ConfigMaps/Secrets**, and a **LoadBalancer service**—securely connecting to the managed MySQL database on Cloud SQL.
4.  [gke-gcs-integration](https://github.com/SreyasiB/datadog/tree/main/gke-gcs-integration): This project explains secure, keyless object storage integration for a containerized application deployed on **Google Kubernetes Engine (GKE)** uploads files to a **Google Cloud Storage (GCS)** bucket using **GKE Workload Identity**—completely **eliminating static service account JSON keys**.
