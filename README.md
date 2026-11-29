# Kubeflow with GPU notebooks on Kubernetes

A working **Kubeflow** deployment where Jupyter notebook servers run on a
**Kubernetes** cluster and can use an **NVIDIA GPU**. This repository holds the
evidence: what was deployed, on what hardware, and screenshots of it running.

## What the screenshots show

| | |
|---|---|
| **Cluster** | 2-node [kind](https://kind.sigs.k8s.io) cluster (`kubeflow-control-plane`, `kubeflow-worker`), `kindest/node:v1.37.0` |
| **Kubeflow** | Central Dashboard, Dex sign-in, notebook servers (`jupyter-scipy:v1.11.0`), Istio sidecars (`proxyv2:1.30.1`) |
| **GPU access** | Docker's default runtime set to `nvidia` (NVIDIA Container Toolkit), so the kind node containers see the GPU; `nvidia-smi` works **inside a Kubeflow notebook** |
| **Host** | Ubuntu 26.04 LTS, kernel 7.0.0-43, 24 CPUs, 59 GiB RAM |
| **GPU** | NVIDIA RTX PRO 4000 Blackwell, 24 GB, driver 595.99.02, CUDA 13.2 |
| **Notebook** | JupyterLab server `testing` in the `kubeflow-user-example-com` profile, scheduled to `kubeflow-worker`, with a PersistentVolumeClaim workspace and shared memory |
| **Date** | 28 November 2026 |

## How it fits together

```
Jupyter notebook (pod) ──► kind worker node (a Docker container) ──► Docker, nvidia runtime ──► RTX PRO 4000
        ▲
Kubeflow Central Dashboard ── Dex sign-in ── Istio
```

- The **NVIDIA Container Toolkit** is Docker's default runtime, so containers
  Docker starts, including kind's node containers, get the GPU devices and driver.
- **kind** runs Kubernetes nodes as Docker containers, so the GPU reaches the
  cluster without a separate VM.
- **Kubeflow** schedules each notebook server as a pod in the user's profile
  namespace, with its own persistent volume, behind Dex sign-in and Istio.

## Evidence

| # | Screenshot | What it proves |
|---|---|---|
| 1 | [Host and GPU](screenshots/01-host-and-gpu.png) | OS, CPUs, memory, and the RTX PRO 4000 Blackwell with its driver |
| 2 | [Docker runtime and kind nodes](screenshots/02-docker-gpu-runtime-and-kind-nodes.png) | `nvidia` is Docker's default runtime; both kind nodes are up |
| 3 | [nvidia-smi inside a notebook](screenshots/03-nvidia-smi-inside-notebook.png) | The GPU is visible from inside a Kubeflow notebook pod (CUDA 13.2) |
| 4 | [Notebook overview](screenshots/04-notebook-overview.png) | The `testing` notebook: volumes, shared memory, CPU settings |
| 5 | [nvidia-smi in a notebook cell](screenshots/05-nvidia-smi-in-a-notebook-cell.png) | The GPU queried from a notebook cell |
| 6 | [Resources and conditions](screenshots/06-notebook-resources-and-conditions.png) | The notebook's resources, image, and healthy pod conditions |
| 7 | [Volumes](screenshots/07-volumes.png) | The notebook's PersistentVolumeClaim, bound |
| 8 | [Notebook logs](screenshots/08-notebook-logs.png) | The Jupyter server starting inside the pod |
| 9 | [Notebook events](screenshots/09-notebook-events.png) | Image pull, scheduling to `kubeflow-worker`, container start |
| 10 | [JupyterLab launcher](screenshots/10-jupyterlab-launcher.png) | JupyterLab running in the browser through Kubeflow |
| 11 | [Dashboard activity](screenshots/11-dashboard-activity.png) | Kubeflow's activity feed for the profile |
| 12 | [Dashboard home](screenshots/12-dashboard-home.png) | The Kubeflow Central Dashboard |
| 13 | [Dex sign-in](screenshots/13-dex-sign-in.png) | Kubeflow's sign-in page |

## Earlier work: university clusters (April 2026)

Before this deployment, I built Kubernetes and Kubeflow on university servers:

- a 4-node **Kubernetes** cluster with **kubeadm** on Intel i7 servers, after
  first evaluating **k3s**;
- a 2-node GPU cluster on **MicroK8s** with the **NVIDIA GPU Operator** and
  **Kubeflow**, running parallel notebooks;
- private **Tailscale** networking for SSH access to the servers from any network.

While doing this I hit an upstream bug in the Kubeflow manifests (the Argo RBAC
patch) on Kubernetes v1.35, and reported it with a fix:
**REPLACE-WITH-LINK-TO-YOUR-ISSUE-OR-PR**

The screenshots above come from the later deployment on my own GPU workstation,
not from the university servers.
