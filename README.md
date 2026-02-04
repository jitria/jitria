## Hi, I'm jitria

Cloud-native engineer focused on **SRE**, **Observability**, and **Kernel-level Networking** in Kubernetes environments.

I build eBPF-based systems that provide deep visibility into network traffic and container behavior across distributed services with minimal overhead.

Member of **BoanLab** @ Dankook University

---

### Projects

#### Network Observability

| Project | Description | Key Tech |
|---------|-------------|----------|
| [**cnFlow**](https://github.com/jitria/cnFlow) | Cloud-native network observability system that captures and analyzes L4–L7 protocols (HTTP, HTTP/2, DNS, Redis, Kafka, ICMP) in Kubernetes clusters using eBPF/TC | `eBPF/TC` `Go` `gRPC` `K8s` |
| [**Reotina**](https://github.com/jitria/Reotina) | Network observability platform for **5G core networks**, capturing telecom protocols (SCTP, PFCP, GTP-U, HTTP/2) at the kernel level for real-time N2/N3/N4/SBI interface monitoring | `eBPF/TC` `Go` `gRPC` `5G` |

#### Distributed Tracing & Service Mesh

| Project | Description | Key Tech |
|---------|-------------|----------|
| [**TraceHub**](https://github.com/jitria/TraceHub) | Distributed tracing system combining kernel-level packet capture with Istio/Envoy WASM plugins for comprehensive service mesh observability | `eBPF/TC` `Go` `Envoy WASM` `Istio` |
| [**KubeCarto**](https://github.com/jitria/KubeCarto) | Real-time Kubernetes observability system built on Istio/Envoy that collects API logs, Envoy metrics, and cluster events via OpenTelemetry-compatible streaming | `Go` `gRPC` `OpenTelemetry` `Istio` |

#### Security & Defense

| Project | Description | Key Tech |
|---------|-------------|----------|
| [**Medusa (DDOS)**](https://github.com/jitria/DDOS) | Real-time DDoS defense system with kernel-level packet filtering, Z-score anomaly detection, and IP/MAC blocking with a web-based monitoring dashboard | `eBPF/XDP` `Go` `MySQL` |
| [**KubeWard**](https://github.com/jitria/KubeWard) | Container activity analysis system that monitors syscalls (file, network, process, memory, signals) using eBPF with CRD-based dynamic probe management | `eBPF` `Go` `K8s CRD` `containerd` |

---

### Tech Stack

```
Language        Go, C
eBPF            XDP, TC
Infrastructure  Kubernetes, Docker, Istio, Envoy, containerd
Communication   gRPC
Observability   OpenTelemetry
Database        MySQL, MongoDB
```
