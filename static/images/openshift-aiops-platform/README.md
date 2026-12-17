# OpenShift AIOps Platform images

Diagrams for the OpenShift AIOps Self-Healing Platform pattern.
Each diagram shows one OpenShift cluster.

## aiops-logical-architecture.png

One cluster with Red Hat OpenShift AI, KServe, the coordination engine, OpenShift GitOps, and Prometheus.
A Git repository syncs into OpenShift GitOps.
Prometheus sends metrics to KServe.
Model files sit in S3-compatible object storage.

## aiops-dataflow.png

Six steps: detect, analyze, request remediation, orchestrate, execute, and feed the outcome back into the next training run.

## aiops-decision-flow.png

The coordination engine detects how the application was deployed, then either syncs the Argo CD application or recreates the pod.

## aiops-ml-pipeline.png

Jupyter notebooks train models.
A Tekton pipeline runs the notebooks.
Model files are stored in S3.
KServe serves them.
The coordination engine calls the predict API.
