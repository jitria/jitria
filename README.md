## Hi, I'm jitria

Cloud-native engineer focused on **SRE**, **Observability**, and **Kernel-level Networking** in Kubernetes environments.

I build eBPF-based systems that provide deep visibility into network traffic and container behavior across distributed services with minimal overhead.

Member of **[BoanLab](https://boanlab.com)** @ Dankook University

---

### Tech Stack

[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://golang.org/)
[![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![eBPF](https://img.shields.io/badge/eBPF-FF6600?style=flat-square&logo=linux&logoColor=white)](https://ebpf.io/)
[![XDP](https://img.shields.io/badge/XDP-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.iovisor.org/technology/xdp)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Istio](https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white)](https://istio.io/)
[![Envoy](https://img.shields.io/badge/Envoy-AC6199?style=flat-square&logo=envoyproxy&logoColor=white)](https://www.envoyproxy.io/)
[![containerd](https://img.shields.io/badge/containerd-575757?style=flat-square&logo=containerd&logoColor=white)](https://containerd.io/)
[![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=google&logoColor=white)](https://grpc.io/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-F5A800?style=flat-square&logo=opentelemetry&logoColor=white)](https://opentelemetry.io/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

---

### Projects

#### Network Observability

| Project | Description |
|---------|-------------|
| [**cnFlow**](https://github.com/jitria/cnFlow) | Cloud-native network observability system that captures and analyzes L4–L7 protocols (HTTP, HTTP/2, DNS, Redis, Kafka, ICMP) in Kubernetes clusters using eBPF/TC |
| [**Reotina**](https://github.com/jitria/Reotina) | Network observability platform for **5G core networks**, capturing telecom protocols (SCTP, PFCP, GTP-U, HTTP/2) at the kernel level for real-time N2/N3/N4/SBI interface monitoring |

#### Distributed Tracing & Service Mesh

| Project | Description |
|---------|-------------|
| [**TraceHub**](https://github.com/jitria/TraceHub) | Distributed tracing system combining kernel-level packet capture with Istio/Envoy WASM plugins for comprehensive service mesh observability |
| [**KubeCarto**](https://github.com/jitria/KubeCarto) | Real-time Kubernetes observability system built on Istio/Envoy that collects API logs, Envoy metrics, and cluster events via OpenTelemetry-compatible streaming |

#### Security & Defense

| Project | Description |
|---------|-------------|
| [**Medusa (DDOS)**](https://github.com/jitria/DDOS) | Real-time DDoS defense system with kernel-level packet filtering, Z-score anomaly detection, and IP/MAC blocking with a web-based monitoring dashboard |
| [**KubeWard**](https://github.com/jitria/KubeWard) | Container activity analysis system that monitors syscalls (file, network, process, memory, signals) using eBPF with CRD-based dynamic probe management |
