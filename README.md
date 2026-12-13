# Kubernetes and Container Orchestration – Lab Experiments

## Overview

This repository contains my Kubernetes lab experiments for the course **26CS52B1E – Kubernetes and Container Orchestration**. It covers cluster creation, application deployment, Kubernetes internal components, custom controllers, operator development, testing, monitoring and packaging.

---

## Experiment 1: Multi-Node Kubernetes Cluster Using Kind

**Aim:** To create a 3-node Kubernetes cluster, identify control-plane components, deploy an application, and test scaling and self-healing.

**What We Did:**
- Checked Docker Desktop, Kind, and kubectl.
- Created a 3-node cluster with 1 control-plane node and 2 worker nodes.
- Identified Kubernetes control-plane components.
- Deployed Nginx with 3 replicas.
- Deleted a Pod and observed automatic self-healing.
- Scaled the Deployment from 3 to 5 and then 2 replicas.
- Exposed the application using a Service.
- Accessed the Nginx application through localhost:8080.

**Concepts Learned:** Cluster, Nodes, Pods, Deployments, Control Plane, Services, Scaling, and Self-healing.

---

## Experiment 2: Trace kubectl Create Deployment End to End

**Aim:** To understand how Kubernetes components work together when a Deployment is created.

**What We Did:**
- Created an Nginx Deployment with 2 replicas.
- Used kubectl verbose mode to observe HTTP requests sent to the API Server.
- Examined Kubernetes events and their source components.
- Traced the ownership chain: Deployment → ReplicaSet → Pods.
- Inspected Kubernetes objects stored in etcd.
- Used crictl to inspect Pod sandboxes and containers.
- Examined Pod IP addresses and kubelet logs.
- Created a Service and inspected EndpointSlices and kube-proxy networking rules.
- Tested a 409 Conflict using an outdated YAML file and resourceVersion.

**Concepts Learned:** API Server, etcd, Controllers, Scheduler, kubelet, Container Runtime, Service Networking, Events, and Resource Version Conflict.

---

## Experiment 3: Write Your First Kubernetes Controller

**Aim:** To develop a custom Kubernetes controller using Go and client-go.

**What We Did:**
- Installed Go and configured the Windows PATH environment variable.
- Created a Go project using `go mod init`.
- Added the controller program (`main.go`).
- Installed Kubernetes client-go libraries.
- Used `go mod tidy` to manage dependencies.
- Ran the controller using `go run .`.
- Created a namespace named `team-a`.
- Added the label `klu.edu/managed=true`.
- Used Informer, Work Queue, and Reconcile to monitor namespaces.
- Automatically created a ConfigMap named `welcome` in labelled namespaces.
- Studied self-healing, catching up, running two controllers, and removing the label.

**Concepts Learned:** Go, client-go, Custom Controllers, Desired State, Actual State, Informer, Work Queue, Reconciliation, Namespace, and ConfigMap.

---

## Experiment 4: Read the Scheduler and Find Why Pods Stay Pending

**Aim:** To understand Kubernetes scheduler plugins and identify why Pods remain in the Pending state.

**What We Did:**
- Downloaded and explored the Kubernetes scheduler source code.
- Identified default Filter and Score plugins and their weights.
- Created Pods with scheduling problems.
- Tested CPU resource limits, missing node labels, taints, and tolerations.
- Tested hostPort conflicts and cordoned nodes.
- Examined FailedScheduling events to identify why Pods could not be scheduled.

**Concepts Learned:** kube-scheduler, Scheduling, Filter Plugins, Score Plugins, Weights, Pending Pods, Taints, Tolerations, nodeSelector, hostPort, and Cordon.

---

## Experiment 5: Create the Website Operator with Kubebuilder

**Aim:** To create a Kubernetes operator using Kubebuilder and define a custom Website resource.

**What We Did:**
- Set up Ubuntu on WSL2 and connected Docker Desktop.
- Installed Go, Make, kubectl, Kind, and Kubebuilder.
- Created the operator project using `kubebuilder init`.
- Created the Website API using `kubebuilder create api`.
- Defined the Website specification with message and replicas.
- Added validation markers to the API.
- Generated and installed the Website Custom Resource Definition (CRD).
- Created Website resources and tested validation rules.
- Added logging to the Reconcile function.

**Concepts Learned:** Kubebuilder, Kubernetes Operators, CRDs, Custom Resources, API Groups, Spec, Status, Validation, and Reconciliation.

---

## Experiment 6: Write Reconcile and Deploy the Website Operator

**Aim:** To implement Reconcile so that the operator creates and manages a ConfigMap, Deployment, and Service for every Website.

**What We Did:**
- Implemented the Website Reconcile function.
- Generated RBAC permissions using `make manifests`.
- Created the `home-html` ConfigMap.
- Created an Nginx Deployment with 2 replicas.
- Created a Service named `home`.
- Used owner references to connect child resources to the Website.
- Tested scaling, message updates, and self-healing.
- Accessed the website using port-forwarding.
- Tested operator permissions and deployment.

**Concepts Learned:** Reconcile, CreateOrUpdate, ConfigMap, Deployment, Service, Owner References, RBAC, Garbage Collection, Scaling, and Self-healing.

---

## Experiment 7: Add Status, Conditions and a Finalizer to the Website Operator

**Aim:** To make the operator report Website status and perform cleanup before deleting a Website resource.

**What We Did:**
- Added `readyReplicas` and URL fields to Website status.
- Added an Available condition to report whether replicas are ready.
- Used the status subresource to update status separately from spec.
- Created a shared ConfigMap named `website-registry`.
- Added a finalizer named `web.klu.edu/registry-cleanup`.
- Implemented registry cleanup when a Website is deleted.
- Tested the Available condition and deletion process.

**Concepts Learned:** Spec, Status, Status Subresource, Conditions, Observed Generation, Finalizers, Deletion Timestamp, Registry, and Kubernetes Garbage Collection.

---

## Experiment 8: Test, Measure and Package the Website Operator

**Aim:** To test the Website operator using envtest, monitor metrics, and package it for installation.

**What We Did:**
- Used envtest to test the operator with a local Kubernetes API server and etcd.
- Wrote controller tests using Ginkgo and Gomega.
- Ran tests using `make test`.
- Added and inspected custom Prometheus metrics.
- Examined built-in controller-runtime metrics.
- Built the operator Docker image.
- Loaded the image into the Kind cluster.
- Generated the combined `dist/install.yaml` installer.
- Created a Helm chart for configurable installation.
- Tested Helm installation and upgrade.

**Concepts Learned:** envtest, Unit Testing, Integration Testing, Ginkgo, Gomega, Prometheus Metrics, Docker Images, install.yaml, Helm Charts, and Operator Packaging.

---

## Tools Used

- Docker Desktop
- Kind
- Kubernetes `kubectl`
- Go
- Kubernetes `client-go`
- Kubebuilder
- Ubuntu on WSL2
- Make
- Git and GitHub
- Helm
- Prometheus Metrics
- Nginx

---

## Conclusion

These experiments provided practical experience with Kubernetes cluster management, scheduling, application deployment, custom controllers, operator development, resource reconciliation, testing, monitoring, and packaging. They helped build an understanding of how Kubernetes manages applications and maintains the desired state of resources.
