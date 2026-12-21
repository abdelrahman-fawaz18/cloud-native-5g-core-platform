# Cloud-Native 5G Core Platform

[![Hosted checks](https://github.com/abdelrahman-fawaz18/cloud-native-5g-core-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/abdelrahman-fawaz18/cloud-native-5g-core-platform/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-3b5266)](LICENSE)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.36.1-466b8c)](versions/kubernetes-runtime.env)

Five simulated devices share an Open5GS core on Kubernetes. Three connect
to the `internet` data network and two to `enterprise`. Automated tests
verify network isolation, measure TCP throughput and track how long it
takes to restore service after a core function fails.

[Project case study](https://abdelrahman-elsayed.com/work/cloud-native-5g/) ·
[Architecture](docs/architecture/complete-system-architecture.md) ·
[Deployment](docs/platform-operations.md) · [Test reports](reports/README.md)

![Five devices share a UERANSIM base station and an Open5GS core. The UPF routes traffic to two isolated data networks.](docs/images/platform-overview.png)

## Platform architecture

The [Helm charts](charts/README.md) deploy the mobile network and monitoring
services on a local `kind` cluster. The [deployment scripts](scripts/README.md)
provision subscribers, install return routes and check connectivity from
each device.

UERANSIM supplies the devices and base station. The base station exchanges
signaling with Open5GS over N2 and sends user traffic over N3. The core's
User Plane Function (UPF) removes the GTP-U tunnel header and uses the
device's session address to select a routing table.

[Trace registration, session setup and user traffic](https://abdelrahman-elsayed.com/work/cloud-native-5g/#overview)

## Network isolation

Device 3 received `10.61.0.3` in the recorded deployment. Its session address
selects table 1061, whose only permitted destination is the enterprise endpoint.
The default route returns an unreachable error for any other destination.

| Devices | Session pool | internet | enterprise |
| --- | --- | --- | --- |
| 0, 1, 2 | `10.60.0.0/24` | Allowed | Blocked |
| 3, 4 | `10.61.0.0/24` | Blocked | Allowed |

The validator binds requests to `uesimtun0` and checks the tunnel counters.
All five devices reached their assigned servers over HTTP and ICMP. All five
cross-network HTTP requests failed. A sixth device without a subscriber
record received no service.

[Access matrix](https://abdelrahman-elsayed.com/work/cloud-native-5g/#isolation) ·
[UPF policy](charts/cn5g/templates/deployments-open5gs.yaml#L83-L91) ·
[Path checks](scripts/validate-platform.sh#L255-L405) ·
[Validation report](reports/platform-validation.md)

<details>
<summary>Subscriber sessions dashboard</summary>

[![Grafana showing three internet sessions, two enterprise sessions and device probes](docs/images/dashboards/telecom-sessions-and-dnns-healthy.png)](docs/images/dashboards/telecom-sessions-and-dnns-healthy.png)

</details>

## Service monitoring

A sidecar in each device Pod sends HTTP requests from the mobile session
address. Prometheus collects the response status and timing. Grafana displays
the results alongside core session counts and Kubernetes workload status.
Alloy forwards logs and events to Loki.

[![Service overview showing five registered devices, five PFCP sessions and five working data paths](docs/images/dashboards/service-overview-healthy.png)](docs/images/dashboards/service-overview-healthy.png)

The tests simulated an unavailable monitoring target, a missing device
registration and a failed tunnel probe. Prometheus raised each alert and
cleared it when the corresponding metric returned to normal.

[Device probe](charts/cn5g/templates/configmap-ue-metrics.yaml) ·
[Grafana gallery](https://abdelrahman-elsayed.com/work/cloud-native-5g/#monitoring) ·
[Dashboard documentation](docs/dashboard-gallery.md) ·
[Alert validation](reports/observability-validation.md)

## Concurrent traffic

The test runner started one, three or five devices and repeated each condition
three times. Forward TCP ran without a rate cap. All devices registered and
established data sessions in every accepted run.

| Devices | Total Mbit/s | Per device Mbit/s | TCP retransmissions |
| ---: | ---: | ---: | ---: |
| 1 | 114.70 | 114.70 | 233 |
| 3 | 79.38 | 26.19 | 729 |
| 5 | 91.70 | 17.61 | 1,919 |

Each result is the median of three runs. The per-device value uses the
median device rate in each run.

The five-device runs included two enterprise devices alongside the three
on `internet`. Total throughput rose from 79.38 to 91.70 Mbit/s, while the
median per device fell from 26.19 to 17.61 Mbit/s. At this load the device
containers and base station showed the highest CPU demand on the simulated path.

### Endpoint restarts and reverse traffic

Early tests exposed a stale forwarding rule when the data endpoints changed
addresses. The runner now restarts the endpoints before rebuilding the
session chain so the UPF resolves the current destinations. Separate reverse
TCP stalls led to a fixed offered load of 10 Mbit/s per device for the
downlink service check.

[Throughput chart](https://abdelrahman-elsayed.com/work/cloud-native-5g/#performance) ·
[All runs](benchmarks/performance/results/condition-summary.csv) ·
[Device measurements](benchmarks/performance/results/per-ue.csv) ·
[Performance analysis](reports/performance-results.md)

<details>
<summary>Performance dashboard</summary>

[![Grafana showing reviewed traffic measurements for one, three and five devices](docs/images/dashboards/performance-reviewed.png)](docs/images/dashboards/performance-reviewed.png)

</details>

## Session recovery after Pod deletion

The recovery runner deleted one Pod at a time for the access (AMF), session
(SMF) and user plane (UPF) functions. Kubernetes replaced each Pod. After
a 90-second observation window, all nine runs required the assisted recovery
procedure to restore and validate the complete service.

| Function | Pod ready | Path disruption | Validated restoration |
| --- | ---: | ---: | ---: |
| AMF | 4.481 s | 119.406 s | 212.187 s |
| SMF | 4.432 s | 72.274 s | 210.757 s |
| UPF | 6.581 s | 155.825 s | 210.866 s |

Each value is the median of three trials. Readiness and validation start at
the deletion request. Disruption runs from the first sample with fewer than
five working paths to the next sample with all five.

The repair script pauses the devices, restarts the network functions in
dependency order, checks service discovery and reconnects the devices.
The runner then verifies routing, session state and monitoring.

[Trial timelines](https://abdelrahman-elsayed.com/work/cloud-native-5g/#recovery) ·
[Repair script](scripts/platform-lifecycle.sh#L392-L424) ·
[Trial records](benchmarks/resilience/results/attempt-summary.csv) ·
[Recovery analysis](reports/resilience-results.md)

<details>
<summary>Recovery dashboard</summary>

[![Grafana showing the nine assisted recovery trials across three core functions](docs/images/dashboards/resilience-reviewed.png)](docs/images/dashboards/resilience-reviewed.png)

</details>

## Local deployment

Review the [Linux prerequisites and permissions](docs/platform-operations.md)
before deploying. The default profile includes five devices, two networks
and monitoring.

```bash
git clone https://github.com/abdelrahman-fawaz18/cloud-native-5g-core-platform.git
cd cloud-native-5g-core-platform
sudo ./scripts/cn5g-platform.sh preflight
sudo ./scripts/cn5g-platform.sh deploy
sudo ./scripts/cn5g-platform.sh validate
```

<details>
<summary>Dashboard access, profiles and cleanup</summary>

Run `sudo ./scripts/cn5g-platform.sh dashboard` to forward Grafana to
`127.0.0.1:13000`. Stop the command to close the connection.

The [deployment profiles](profiles/README.md) cover smaller deployments.
A profile change requires replacing the cluster. The
[cleanup procedure](docs/platform-operations.md) removes the project cluster
and its local persistent volumes.

</details>

## Verification and licensing

[Hosted checks](https://github.com/abdelrahman-fawaz18/cloud-native-5g-core-platform/actions/workflows/ci.yml)
validate tracked inputs and saved evidence. The
[release report](reports/release-qualification.md) records a separate
clean-cluster deployment and scoped teardown on Linux.

[Documentation](docs/README.md) · [Design decisions](docs/adr/README.md) ·
[Supply chain checks](reports/supply-chain-assurance.md) ·
[Apache License 2.0](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
