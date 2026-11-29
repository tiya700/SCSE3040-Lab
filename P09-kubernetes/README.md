# Practical 09 --- Describing the Service to a Cluster

*Deployment, Service and probes, written as YAML and checked before they run*

SCSE3040 Machine Learning Operations · Bennett University · Session 2026-27

## Contents

- `P09.ipynb` --- notebook, run end to end (self-check 10/10)
- `work/deployment.yaml` --- Deployment for `delivery-api:1.0` with readiness and liveness probes
- `work/service.yaml` --- ClusterIP Service `delivery-api-svc` (80 -> 8000)
- `work/service-v2.yaml` --- Task T1: NodePort Service `delivery-api-v2-svc`
