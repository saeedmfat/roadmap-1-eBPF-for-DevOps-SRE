# eBPF for DevOps / SRE — 78-step learning roadmap

---

## Phase 0 — Orientation (0)

**0. Goal & prerequisites check**

* **Concept:** Define your objective (observability, networking, security) and confirm prerequisites: basic Linux, clang, git, Docker, and comfort with C and Python.
* **Why it matters:** Keeps your learning focused on DevOps-relevant outcomes and hiring expectations.
* **Outcome:** Clear study plan & environment checklist.
* **Lab:** Create a `README.md` with goals, a list of tools to install, and a weekly timeline.
* **Tools/links:** GitHub, personal notes repo.

---

## Beginner — Foundation (1–15)

**1. Linux basics refresh: processes, filesystems, permissions**

* **Concept:** Processes, PID, UID/GID, file permissions, systemd basics.
* **Why:** eBPF hooks system behavior; you must know Linux primitives.
* **Outcome:** Can inspect processes, logs, and services.
* **Lab:** Use `ps`, `top`, `ss`, `journalctl`. Write scripts to collect process info.
* **Tools:** `ps`, `htop`, `journalctl`.

**2. Linux networking basics: sockets, TCP/UDP, netstat/ss**

* **Concept:** How sockets work, ports, basic stack.
* **Why:** eBPF often attaches to networking layers (XDP, TC, socket filters).
* **Outcome:** Trace network flows locally.
* **Lab:** Capture traffic with `tcpdump`, analyze with `ss`.
* **Tools:** `tcpdump`, `ss`, `iptables/nft`.

**3. Intro to system calls & strace**

* **Concept:** What syscalls are and how to trace them.
* **Why:** eBPF can instrument syscalls and replace `strace` style tracing in production.
* **Outcome:** Trace and interpret common syscalls.
* **Lab:** Run `strace` on simple programs; map syscalls to app behavior.
* **Tools:** `strace`.

**4. Basic C language refresh (for eBPF C)**

* **Concept:** Pointers, structs, types, minimal system programming in C.
* **Why:** Most low-level eBPF programs are written in restricted C.
* **Outcome:** Write simple C programs and compile with `clang`.
* **Lab:** Hello-world C program, compile with `clang`.
* **Tools:** `clang`, `gcc`.

**5. LLVM/Clang toolchain basics (emit BPF)**

* **Concept:** How clang/llvm produce BPF bytecode and object files.
* **Why:** You compile eBPF C to object files for loader libraries.
* **Outcome:** Compile C to eBPF object (`.o`) with proper flags.
* **Lab:** `clang -target bpf -O2 -c prog.c -o prog.o`.
* **Tools:** clang, llvm.

**6. Introduction to eBPF — concept & architecture**

* **Concept:** What eBPF is, sandboxed VM, verifier, maps, helpers.
* **Why:** Foundation for everything that follows.
* **Outcome:** Explain eBPF’s role and safety model.
* **Lab:** Read official eBPF intro articles and diagram architecture.
* **Tools/docs:** eBPF documentation (kernel.org), Brendan Gregg posts.

**7. eBPF maps & helpers — the primitives**

* **Concept:** Maps (hash, array, perf ring buffer), helpers (bpf_probe_read, get_current_pid_tgid).
* **Why:** Data exchange between kernel eBPF programs and userspace loaders.
* **Outcome:** Choose appropriate map type per use case.
* **Lab:** Write minimal eBPF object that updates a hash map; read it from userspace.
* **Tools:** libbpf examples.

**8. BPF verifier & safety model**

* **Concept:** The kernel verifier, why some programs are rejected.
* **Why:** DevOps must debug verifier errors to deploy safely.
* **Outcome:** Interpret common verifier messages.
* **Lab:** Intentionally trigger verifier errors (unbounded loops, bad pointer access) and fix them.
* **Tools:** `dmesg`, kernel logs.

**9. bpftrace basics (high-level tracing)**

* **Concept:** One-liners and simple scripts in `bpftrace`.
* **Why:** Rapid observability prototyping for DevOps.
* **Outcome:** Write `bpftrace` scripts to inspect syscalls and sched events.
* **Lab:** `bpftrace -e 'tracepoint:syscalls:sys_enter_open { printf("%s\n", comm); }'`
* **Tools:** `bpftrace`, sample repository.

**10. BCC tools overview (Python wrappers)**

* **Concept:** BCC library & existing tools (tcplife, opensnoop).
* **Why:** Lots of ready-made tooling for troubleshooting production systems.
* **Outcome:** Run BCC tools and inspect outputs.
* **Lab:** Use `opensnoop`, `execsnoop`, `tcplife`.
* **Tools:** BCC GitHub.

**11. Running eBPF programs safely in containers**

* **Concept:** Kernel compatibility, capabilities, mounting BPF FS in containers.
* **Why:** DevOps must know permissions for eBPF inside containerized infra.
* **Outcome:** Run a containerized tracer with correct privileges.
* **Lab:** Launch a privileged container with access to `/sys/fs/bpf` and run `bpftrace`.
* **Tools:** Docker, Podman.

**12. Intro to libbpf and user-space loaders**

* **Concept:** libbpf as the canonical loader and CO-RE support.
* **Why:** Most production eBPF deployments use libbpf-based loaders.
* **Outcome:** Build and run a libbpf example.
* **Lab:** Compile and run `libbpf-bootstrap` example.
* **Tools/repos:** `libbpf`, `libbpf-bootstrap`.

**13. CO-RE (Compile Once — Run Everywhere) basics**

* **Concept:** BTF and relocations for portable eBPF programs.
* **Why:** Essential for production portability across kernels.
* **Outcome:** Understand role of BTF and using `bpftool`/clang options.
* **Lab:** Use CO-RE example to run same object across kernels.
* **Tools:** `bpftool`, `clang`, `pahole` for BTF.

**14. bpftool & introspection**

* **Concept:** Inspect loaded programs, maps, and BTF with `bpftool`.
* **Why:** Core debugging & inventory tool for DevOps.
* **Outcome:** Query loaded eBPF programs and maps.
* **Lab:** `bpftool prog show`, `bpftool map dump`.
* **Tools:** `bpftool`.

**15. Simple observability lab: replace a `strace` use case with bpftrace**

* **Concept:** Move from development `strace` to low-overhead kernel tracing.
* **Why:** Demonstrate production-safe tracing.
* **Outcome:** Reduced overhead tracing using eBPF.
* **Lab:** Monitor `open()` calls across a server with `bpftrace` and export results to CSV.
* **Tools:** `bpftrace`, `awk`, `jq`.

---

## Intermediate — Practical eBPF for DevOps (16–40)

**16. kprobes & uprobes — dynamic instrumentation**

* **Concept:** Kernel function probes (kprobes) and user-space function probes (uprobes).
* **Why:** Pinpoint kernel & app-level behavior in production systems.
* **Outcome:** Write eBPF programs that attach to kprobes/uprobes.
* **Lab:** Trace `tcp_sendmsg` or a user binary function using uprobes.
* **Tools:** `bpftrace`, libbpf examples.

**17. Tracepoints & perf events**

* **Concept:** Stable tracepoints and perf events for low-overhead metrics.
* **Why:** More stable than kprobes for long-term production use.
* **Outcome:** Use tracepoints to gather metrics.
* **Lab:** Monitor `sched_switch` or block I/O tracepoints.
* **Tools:** `perf`, `bpftrace`.

**18. fentry / fexit & function boundary tracing**

* **Concept:** Newer attach types for tracing function entry/exit efficiently.
* **Why:** Lower overhead than kprobes; useful in performance-sensitive production.
* **Outcome:** Implement entry/exit probes and collect timing.
* **Lab:** Use `bpftool` to list attachable functions and implement fentry.
* **Tools:** `bpftool`, libbpf.

**19. XDP (eXpress Data Path) fundamentals**

* **Concept:** Earliest point packet processing in kernel for high-performance networking.
* **Why:** Use when you need to manipulate/measure packets at line-rate (DDoS mitigation, load balancing).
* **Outcome:** Deploy a simple XDP program that drops or counts packets.
* **Lab:** Load an XDP program with `ip link set dev eth0 xdp obj prog.o` (or via libbpf).
* **Tools:** `ip`, `xdp-tools`, libbpf examples.

**20. Traffic Control (TC) / clsact eBPF**

* **Concept:** Attach eBPF programs at TC ingress/egress for shaping & metrics.
* **Why:** Useful for per-flow telemetry and QoS enforcement.
* **Outcome:** Implement a TC eBPF program to measure per-socket latency.
* **Lab:** Attach a TC eBPF program and analyze packet metadata.
* **Tools:** `tc`, `iproute2`.

**21. Socket filters & skb-level tracing**

* **Concept:** Attach socket filters to inspect packets at the socket layer.
* **Why:** Good for application-level filtering and tracing without full XDP complexity.
* **Outcome:** Create a socket filter to log certain packets.
* **Lab:** Use `SO_ATTACH_BPF` via a small userspace loader or libbpf.
* **Tools:** libbpf.

**22. Perf ring buffers & user-kernel messaging**

* **Concept:** Push events from kernel eBPF to userspace efficiently.
* **Why:** Critical for exporting traces/metrics to userspace collectors.
* **Outcome:** Implement event streaming with ring buffers.
* **Lab:** Implement an eBPF program that writes events to a perf ring buffer and a Python reader that consumes them.
* **Tools:** libbpf, `bpftrace` alternatives.

**23. Writing eBPF in C — patterns & limitations**

* **Concept:** Restricted C subset used in eBPF programs; no loops (or bounded loops), no globals, limited stack.
* **Why:** You must adapt C coding style to avoid verifier rejections.
* **Outcome:** Write verifier-friendly eBPF C code.
* **Lab:** Convert a “normal” C function into verifier-acceptable code.
* **Tools:** libbpf examples.

**24. eBPF in Go & Python — user space integration**

* **Concept:** Use wrappers and libraries (e.g., `cilium/ebpf` in Go, BCC in Python).
* **Why:** DevOps often build controllers and agents in these languages.
* **Outcome:** Build a small Go-based loader that reads a map.
* **Lab:** Use `cilium/ebpf` to load an object and read a map value.
* **Tools/repos:** `cilium/ebpf`.

**25. Building reusable tooling (libbpf-bootstrap)**

* **Concept:** Project templates and bootstraps for eBPF apps.
* **Why:** Accelerates production-grade tooling creation.
* **Outcome:** Kickstart an eBPF agent repo scaffold.
* **Lab:** Clone `libbpf-bootstrap` and build a custom sample.
* **Tools/repos:** `libbpf-bootstrap`.

**26. Observability patterns: metrics vs traces vs logs with eBPF**

* **Concept:** How eBPF outputs map to observability signals.
* **Why:** Design correct instrumentation pipelines.
* **Outcome:** Map use cases to appropriate signal (e.g., latency → traces).
* **Lab:** Implement a trace-to-metrics exporter using perf ring buffers.
* **Tools:** Prometheus, OpenTelemetry.

**27. Flame graphs & profiling with eBPF (perf + BPF)**

* **Concept:** CPU & stack profiling using perf/eBPF to create flame graphs.
* **Why:** Root-cause performance issues with low overhead.
* **Outcome:** Produce flame graphs of an application under load.
* **Lab:** Profile a CPU-bound app, generate flame graph via `FlameGraph` scripts.
* **Tools:** `perf`, `FlameGraph` repo, `bcc` tools.

**28. Latency tracing (histograms & percentiles)**

* **Concept:** Collect histograms in eBPF maps to compute latency distributions.
* **Why:** Percentiles are more useful than averages for SLOs.
* **Outcome:** Export percentile metrics to Prometheus.
* **Lab:** Build eBPF program that samples request latencies and aggregates histogram.
* **Tools:** `Prometheus`, `Pushgateway`, bpftrace examples.

**29. Container instrumentation basics: cgroups, namespaces, and eBPF**

* **Concept:** Identify containers (cgroup v1/v2, PID namespaces) from eBPF.
* **Why:** Per-container observability is central to DevOps.
* **Outcome:** Attribute traces/metrics to pods/containers.
* **Lab:** Use `bpf_get_current_cgroup_id()` or cgroup-based maps to tag events.
* **Tools:** Kubernetes, container runtimes.

**30. Kubernetes basics for eBPF deployment**

* **Concept:** K8s primitives required for eBPF agents (DaemonSets, RBAC, SecurityContext).
* **Why:** Production eBPF tools almost always run on K8s nodes.
* **Outcome:** Package an eBPF agent as a DaemonSet.
* **Lab:** Create a DaemonSet YAML to run an agent with `SYS_ADMIN`/capabilities (or use recommended capabilities).
* **Tools:** kubectl, kustomize, Helm.

**31. Cilium & eBPF networking introduction**

* **Concept:** How Cilium uses eBPF for networking, policy enforcement, and observability.
* **Why:** Cilium is a major production project combining eBPF + K8s.
* **Outcome:** Understand Cilium architecture and basic configuration.
* **Lab:** Install Cilium in a test cluster and observe flows.
* **Tools/repos:** Cilium docs.

**32. Pixie / Parca / Inspektor Gadget overview**

* **Concept:** Modern observability projects using eBPF for tracing/metrics/profiling.
* **Why:** Know the ecosystem and what you can reuse.
* **Outcome:** Sketch integration patterns for each tool.
* **Lab:** Install and capture a simple trace/profile.
* **Tools/repos:** Pixie, Parca, Inspektor Gadget docs.

**33. eBPF security basics — Falco & detection engines**

* **Concept:** Using eBPF to monitor syscalls & detect anomalies.
* **Why:** eBPF provides runtime visibility for security signals.
* **Outcome:** Deploy Falco/Tetragon for simple detections.
* **Lab:** Configure a rule to detect suspicious `execve` usage.
* **Tools/repos:** Falco, Tetragon.

**34. Tuning & minimizing eBPF overhead**

* **Concept:** Strategies to minimize CPU/memory overhead of tracing (sampling, aggregation).
* **Why:** Observability must not degrade production services.
* **Outcome:** Implement sampling and aggregation at kernel side.
* **Lab:** Convert full event stream to sampled histograms.
* **Tools:** map types, ring buffers.

**35. Testing eBPF programs locally (unit & integration)**

* **Concept:** Unit testing patterns for eBPF logic and integration tests on VMs/containers.
* **Why:** Ensure correctness and prevent regressions when changing kernel interaction.
* **Outcome:** Set up CI to run eBPF tests on ephemeral nodes.
* **Lab:** Use QEMU or Vagrant to run small test harnesses validating map behavior.
* **Tools:** `kselftest`, QEMU.

**36. bpftool advanced usage: disassembly & exploration**

* **Concept:** Disassemble programs, inspect BTF, and see instruction-level layout.
* **Why:** Needed when debugging weird verifier or runtime behavior.
* **Outcome:** Read eBPF bytecode and map to sources.
* **Lab:** Use `bpftool prog dump xlated` to inspect instruction stream.
* **Tools:** `bpftool`.

**37. Metrics export: collecting eBPF data to Prometheus**

* **Concept:** Export aggregated eBPF counters to Prometheus (via node-exporter or a custom exporter).
* **Why:** Integrate eBPF telemetry into existing monitoring stacks.
* **Outcome:** Expose eBPF-generated metrics for dashboards/alerts.
* **Lab:** Build a small exporter that reads maps every N seconds and posts to Prometheus.
* **Tools:** Prometheus, exporters.

**38. Building dashboards and alerts using eBPF metrics**

* **Concept:** Visualizing histograms, flame graphs, and flow metrics.
* **Why:** Turn raw telemetry into actionable alerts for SRE.
* **Outcome:** Create Grafana dashboards for eBPF metrics.
* **Lab:** Create panels for p95/p99 latencies and packet drop rates.
* **Tools:** Grafana.

**39. CI/CD considerations for eBPF programs**

* **Concept:** Build/test/release pipelines, kernel compatibility matrix.
* **Why:** Safe rollout and rollback of kernel-attached code.
* **Outcome:** CI pipeline that builds CO-RE objects and runs tests.
* **Lab:** Add eBPF build & kernel compatibility checks to GitHub Actions.
* **Tools:** GitHub Actions, GitLab CI.

**40. Inventory & capability detection across fleet**

* **Concept:** Detect kernels, BTF availability, XDP support across nodes.
* **Why:** Decide where features are deployable in production.
* **Outcome:** Fleet capability matrix and automated gating.
* **Lab:** Write an agent that reports `uname -r`, BTF presence, and `bpftool` output to central DB.
* **Tools:** Node inventory scripts.

---

## Advanced — Production-grade eBPF (41–65)

**41. Deep dive: BTF, DWARF, and debug info for CO-RE**

* **Concept:** How BTF encodes kernel types and enables relocations.
* **Why:** Ensures portability and more robust loaders.
* **Outcome:** Produce and inspect BTF, fix missing debug info issues.
* **Lab:** Use `pahole` to generate BTF and test CO-RE relocations across kernels.
* **Tools:** `pahole`, `bpftool`.

**42. Advanced libbpf patterns: program skeletons & error handling**

* **Concept:** libbpf's skeletons API and lifecycle management.
* **Why:** Write maintainable, production loaders in C.
* **Outcome:** Build reliable agent with graceful reloads.
* **Lab:** Implement hot-reloadable eBPF loader.
* **Tools:** libbpf.

**43. Tail calls & program chaining**

* **Concept:** Use tail calls to split logic across programs and save stack.
* **Why:** Overcome verifier and complexity limitations.
* **Outcome:** Implement modular eBPF pipelines with tail calls.
* **Lab:** Chain packet parsing to protocol-specific handlers via tail call table.
* **Tools:** libbpf examples.

**44. Custom map types & map-in-map**

* **Concept:** Use advanced map types like map-in-map for hierarchical state.
* **Why:** Efficiently model per-namespace/per-service state.
* **Outcome:** Implement nested state for multi-tenant telemetry.
* **Lab:** Build per-pod connection tracking using map-in-map.
* **Tools:** libbpf docs.

**45. LSM eBPF hooks & security enforcement**

* **Concept:** LSM attach points (security hooks) with eBPF.
* **Why:** Implement enforcement or richer detection inside kernel security path.
* **Outcome:** Create detections/enforcements for file exec/credential changes.
* **Lab:** Build a minimal LSM-based eBPF program to log/deny certain execs.
* **Tools:** Tetragon examples.

**46. eBPF program verification & formal reasoning**

* **Concept:** Techniques to reason about verifier acceptance and correctness.
* **Why:** Prevent regressions & crashes in production.
* **Outcome:** Adopt code patterns that minimize verifier surprises.
* **Lab:** Review complex program with `bpftool` and static checks.
* **Tools:** `clang` warnings, test harnesses.

**47. eBPF and service meshes (Envoy, Istio integrations)**

* **Concept:** How eBPF can complement or replace proxy-based telemetry.
* **Why:** Lower overhead observability and potential for sidecar-free telemetry.
* **Outcome:** Prototype replacing certain sidecar metrics with eBPF hooks.
* **Lab:** Compare Envoy stats vs eBPF-derived metrics for same traffic.
* **Tools:** Envoy, Istio, Cilium.

**48. eBPF-based load balancing & service routing (Maglev, XDP LB ideas)**

* **Concept:** Implement L4/L3 load balancing with eBPF in kernel.
* **Why:** Lower latency & hops compared to userland LB.
* **Outcome:** Build a simple kernel-level LB prototype.
* **Lab:** Implement destination selection in XDP or TC.
* **Tools:** XDP examples.

**49. High-throughput designs: batching & map design**

* **Concept:** Design for low CPU usage and high throughput: batching events, preaggregation.
* **Why:** Needed for telemetry at scale.
* **Outcome:** Low-overhead design patterns for hot paths.
* **Lab:** Profile and optimize a heavy-load tracing agent.
* **Tools:** perf, flame graphs.

**50. Observability pipeline integration: OpenTelemetry**

* **Concept:** Convert eBPF events into OT traces/metrics and ship to collectors.
* **Why:** Standardized telemetry for cloud-native infra.
* **Outcome:** Create exporter mapping kernel events to OT spans.
* **Lab:** Implement a small collector that converts ring buffer events to OT spans.
* **Tools:** OpenTelemetry, collectors.

**51. Real-time streaming: connecting eBPF to Kafka/Fluentd**

* **Concept:** Stream high-volume events to centralized pipelines.
* **Why:** For large fleets, you need scalable ingestion.
* **Outcome:** Prototype a Kafka producer that consumes perf ring buffers.
* **Lab:** Setup small Kafka cluster and stream eBPF events.
* **Tools:** Kafka, Fluentd.

**52. Security hardening & safe permissions model**

* **Concept:** Minimizing privileges of eBPF agents, use of seccomp, capabilities.
* **Why:** Avoid giving agents unnecessary rights while maintaining functionality.
* **Outcome:** Harden agent container configs and RBAC.
* **Lab:** Harden an agent to the minimal set of capabilities and test behavior.
* **Tools:** PodSecurityPolicy, seccomp, K8s securityContext.

**53. Telemetry correlation: tying eBPF events to traces/logs**

* **Concept:** Use IDs, timestamps, and context to correlate kernel events with app-level logs.
* **Why:** Faster root-cause analysis in SRE workflows.
* **Outcome:** Cross-link kernel events to distributed traces.
* **Lab:** Attach request IDs at ingress and propagate into eBPF events.
* **Tools:** OpenTelemetry, logs.

**54. Canary & progressive rollout strategies for eBPF changes**

* **Concept:** Gradual rollout, circuit-breakers, and safe rollback of eBPF agents.
* **Why:** Kernel-attached code can cause system-wide issues if buggy.
* **Outcome:** A rollout policy and automated rollback plan.
* **Lab:** Implement a canary DaemonSet targetting subset of nodes, gather metrics, and roll out gradually.
* **Tools:** Kubernetes controllers.

**55. Observability at scale: sharding & aggregation strategies**

* **Concept:** Avoid central bottlenecks by sharding collection and pre-aggregation nodeside.
* **Why:** Prevent overload of central collectors when fleet is large.
* **Outcome:** Design for aggregating per-node metrics before shipping.
* **Lab:** Simulate many nodes producing events and test collector throughput.
* **Tools:** Load generators.

**56. Benchmarks & performance acceptance tests**

* **Concept:** Define acceptable overhead and run benchmarks.
* **Why:** Ensure telemetry doesn’t blow SLOs.
* **Outcome:** Baseline performance and automated regression checks.
* **Lab:** Run controlled benchmarks under different sampling and aggregation settings.
* **Tools:** `wrk`, `ab`, custom load tools.

**57. Debugging production eBPF incidents**

* **Concept:** Playbook for failures: verifier issues, kernel oops, map miscounts.
* **Why:** SREs must recover quickly and investigate root cause.
* **Outcome:** A runbook for eBPF incidents.
* **Lab:** Simulate an agent-caused CPU spike and run the playbook.
* **Tools:** Logs, `dmesg`, `bpftool`, tracing tools.

**58. Compliance, audit logs & privacy considerations**

* **Concept:** Make sure tracing respects PII rules and data retention policies.
* **Why:** Observability must comply with internal & external regulations.
* **Outcome:** Policies and filtering at collection point.
* **Lab:** Implement filters in eBPF to strip sensitive fields.
* **Tools:** Data governance docs.

**59. Integrating eBPF into GitOps workflows**

* **Concept:** Treat eBPF agents/config as code and deploy via GitOps (ArgoCD, Flux).
* **Why:** Maintain reproducibility, reviews, and safe rollouts.
* **Outcome:** Automated, auditable deployments.
* **Lab:** Add an eBPF agent helm chart to a GitOps repo and promote from dev to prod.
* **Tools:** ArgoCD, Flux, Helm.

**60. eBPF + Cloud provider constraints & features**

* **Concept:** Differences in managed nodes (e.g., kernel versions in node pools) and cloud-specific tooling.
* **Why:** Production clusters in cloud environments may restrict some features.
* **Outcome:** Account for kernel differences and plan node pools accordingly.
* **Lab:** Inventory cloud node kernels and map feature support.
* **Tools:** Cloud CLI, node metadata.

**61. Advanced network telemetry: flow records & eBPF L7 parsing**

* **Concept:** Enrich flow telemetry with application-level information (e.g., HTTP paths).
* **Why:** Powerful troubleshooting of microservices.
* **Outcome:** Produce enriched flow records with minimal overhead.
* **Lab:** Implement rudimentary HTTP path extraction in socket layer (be mindful of complexity & privacy).
* **Tools:** Cilium Hubble as reference.

**62. Building resilient collectors & backpressure handling**

* **Concept:** Handling bursty telemetry and dropped events.
* **Why:** Prevent telemetry from overloading control plane.
* **Outcome:** Collector with backpressure and graceful degradation.
* **Lab:** Implement batching and queueing with bounded buffers.
* **Tools:** Kafka, buffers in Go.

**63. Multi-kernel compatibility strategies**

* **Concept:** Test and adapt to differences in kernel features across fleet.
* **Why:** Rolling kernels across fleet happens; compatibility avoids outages.
* **Outcome:** Maintain compatibility matrix and fallback implementations.
* **Lab:** Run agent against several kernel versions in CI.
* **Tools:** matrix testing harness.

**64. Observability-driven SLO improvement using eBPF data**

* **Concept:** Use eBPF telemetry to set SLOs and detect regressions.
* **Why:** Data-driven reliability practice.
* **Outcome:** New SLOs informed by kernel-level signals.
* **Lab:** Create SLO for p99 tail latency derived from eBPF traces.
* **Tools:** SLO tooling.

**65. Advanced security use cases: syscall whitelisting & attestation**

* **Concept:** Use eBPF to detect/mitigate suspicious behavior and integrate with incident response.
* **Why:** Rapid detection and mitigation of threats at kernel level.
* **Outcome:** Reduced mean time to detect and respond to host-level threats.
* **Lab:** Implement a rule that flags unexpected binaries executing in a cluster.
* **Tools:** Tetragon, Falco.

---

## Expert — Research & Leadership (66–78+)

**66. Contribute to upstream projects (libbpf, bpftool, Cilium)**

* **Concept:** Move from consumer to contributor — fix bugs, add features.
* **Why:** Deepens knowledge and raises your profile.
* **Outcome:** Open-source commits and PRs.
* **Lab:** Pick a small issue in Cilium or libbpf and submit a PR.
* **Tools/repos:** GitHub projects.

**67. Design & implement a production-grade eBPF-based observability product**

* **Concept:** End-to-end design: agent, collector, storage, query.
* **Why:** Demonstrate senior-level system design capabilities.
* **Outcome:** Architectural docs & a working prototype.
* **Lab:** Build an agent that exports aggregated per-pod latency to Prometheus and visualizes in Grafana.
* **Tools:** libbpf, Go, Prometheus, Grafana.

**68. Advanced kernel internals & patching knowledge**

* **Concept:** Study kernel subsystems e.g., networking stack internals, scheduler paths.
* **Why:** Allows precise instrumentation and lower-level optimizations.
* **Outcome:** Ability to reason about kernel behavior and propose improvements.
* **Lab:** Read kernel source for a subsystem and write instrumentation around critical code paths.
* **Tools:** kernel source (git.kernel.org).

**69. Kernel module vs eBPF tradeoffs & when to propose kernel changes**

* **Concept:** Understand when eBPF is inappropriate and kernel patches are needed.
* **Why:** Provide correct engineering recommendations.
* **Outcome:** Properly scoped proposals and RFC-style writeups.
* **Lab:** Draft a kernel feature request or discuss an enhancement on LKML.
* **Tools:** LKML, kernel docs.

**70. Research & prototyping advanced features: e.g., eBPF for scheduling decisions**

* **Concept:** Use eBPF for non-traditional tasks like scheduling hints or custom telemetry at unusual attach points.
* **Why:** Pushes infra capabilities and innovation.
* **Outcome:** Prototype and evaluate feasibility.
* **Lab:** Prototype a scheduler hint producer using tracepoints and consumers in userspace.
* **Tools:** kernel tracing APIs.

**71. Scalability engineering & operational readiness**

* **Concept:** Create runbooks, capacity planning, and multi-region telemetry strategies.
* **Why:** Ensure system works under organizational scale.
* **Outcome:** Operational runbooks and onboarding docs.
* **Lab:** Conduct chaos tests and scale tests for your eBPF stack.
* **Tools:** chaos engineering frameworks.

**72. Teach & evangelize eBPF in your organization**

* **Concept:** Create training, brown-bags, and onboarding docs for engineers.
* **Why:** Multiply impact and create adoption.
* **Outcome:** Internal training materials and a regular workshop.
* **Lab:** Host a hands-on half-day workshop with labs from this roadmap.
* **Tools:** slide decks, labs repo.

**73. Build a public portfolio of eBPF projects**

* **Concept:** Publish GitHub repos, blog posts, and demos.
* **Why:** Demonstrable evidence for senior roles and hiring.
* **Outcome:** Visible, documented projects showing end-to-end capability.
* **Lab:** Create a repo with at least one complete agent + dashboards + deployment manifests.
* **Tools:** GitHub Pages, Medium, Dev.to.

**74. Security review & threat modeling for eBPF agents**

* **Concept:** Formal threat modeling for agents that run with privileges.
* **Why:** Avoid supply-chain & runtime compromises.
* **Outcome:** Security checklist and mitigations.
* **Lab:** Conduct an internal threat modeling session and document mitigations.
* **Tools:** threat modeling templates.

**75. Publish a production case study or whitepaper**

* **Concept:** Document an eBPF deployment: problem, solution, metrics, ROI.
* **Why:** Leadership artifact and hiring portfolio asset.
* **Outcome:** Public writeup of impact.
* **Lab:** Collect before/after metrics and write a case study.
* **Tools:** Docs & blog platforms.

**76. Advanced verification & static analysis tooling for eBPF**

* **Concept:** Explore static analysis and linters for eBPF C.
* **Why:** Prevent common classes of errors early.
* **Outcome:** Integrate static checks into CI.
* **Lab:** Add static analyzer checks and run on all PRs.
* **Tools:** clang-tidy, custom scripts.

**77. Participate in standards & community: SIGs, conferences, eBPF Summit**

* **Concept:** Join community groups, present talks, and contribute RFCs.
* **Why:** Shape the direction of the ecosystem and recruit talent.
* **Outcome:** Conference talks and improved network.
* **Lab:** Submit a talk proposal to eBPF Summit.
* **Tools:** community mailing lists, conference CFPs.

**78. Capstone: Build a senior-level portfolio project (see below)**

* **Concept:** A polished, production-similar system showing breadth & depth (details below).
* **Why:** Demonstrate readiness for senior DevOps/SRE/Platform positions.
* **Outcome:** Deployed prototype with documentation, tests, dashboards, and security review.
* **Lab:** See Capstone project section below.

---

## Capstone & Portfolio Projects (pick 1–3)

### Capstone A — "Per-Pod Observability Agent" (recommended)

* **Goal:** Build an eBPF DaemonSet that collects per-pod network flows, latency histograms, and sample stacks, exports to Prometheus & Parca, with Grafana dashboards.
* **Deliverables:** Agent code (libbpf + Go loader), Helm chart, Grafana dashboard, CI pipeline, runbook.
* **Why hiring-relevant:** Demonstrates kernel-to-dashboard pipeline, K8s ops, security, and performance engineering.

### Capstone B — "Kernel-level Load Balancer & DDoS Mitigator"

* **Goal:** Implement an XDP-based lightweight LB with rate-limiting and blacklisting, with metrics and safe rollback.
* **Deliverables:** XDP program, userspace controller, metrics export, chaos test report.
* **Why hiring-relevant:** Shows high-performance networking and safety under stress.

### Capstone C — "Host Runtime Security Platform"

* **Goal:** Create detection rules (syscalls, exec patterns) using LSM eBPF hooks, streaming alerts to SIEM, with analyst dashboards.
* **Deliverables:** Tetragon/Falco-based rules, incident playbook, integration with Splunk/Elastic.
* **Why hiring-relevant:** Security + eBPF operator skills combined.

---

## Practical checklist & final notes

* **Weekly cadence:** Pair reading, small labs, and a mini-project every 2–4 steps.
* **CI/Testing:** Always test across at least 2 kernel versions (stock and latest LTS).
* **Safety:** Start with observability-only programs (read-only) before introducing enforcement.
* **Documentation:** For every project include design doc, runbook, and rollback procedure.
* **Portfolio:** Host code on GitHub, publish docs and demos, and prepare a short technical writeup for interviews.
