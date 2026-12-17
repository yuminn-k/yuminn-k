## Hello, I'm Yumin 🥔

### 👨‍💻 My Career
- [nextbeat Co., Ltd.](https://www.nextbeat.co.jp/) Site Reliability Engineer (Tokyo, Japan, 26.09 ~ )
- [OpenTelemetry](https://opentelemetry.io/) Organization Member (26.12 ~ )
- [LIFULL Co., Ltd.](https://lifull.com/) Product Engineer (Tokyo, Japan, 25.04 ~ 26.08)

### 🌟 Areas of Interest
- ☁️ Cloud Native & Infrastructure
- 🚥 Site Reliability Engineering
- 🚉 Platform Engineering
- 👀 Observability

### 🤝 Open Source Contributions

<!-- OSS_CONTRIBUTIONS_START -->
Merged pull requests in OpenTelemetry, Prometheus, and other open source projects. [![OpenTelemetry merged PRs](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Amerged%20author%3Ayuminn-k%20org%3Aopen-telemetry&label=OpenTelemetry%20merged%20PRs)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Ayuminn-k+org%3Aopen-telemetry&type=pullrequests)

#### 🔭 OpenTelemetry

**Collector**

- **Kafka**: Stopped fetching AWS credentials again for every MSK IAM broker authentication ([#51686](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51686))
- **TCP logs**: Capped memory at the configured limit instead of buffering the whole connection when one log is sent per connection ([#53047](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53047))
- **File logs**: Replaced a startup panic on an invalid polling interval with a clear config error ([#53145](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53145))

**Go**

- **Errors**: Kept apps from crashing when a nil error pointer is logged or recorded ([go #9650](https://github.com/open-telemetry/opentelemetry-go/pull/9650), [go #9652](https://github.com/open-telemetry/opentelemetry-go/pull/9652), [go-contrib #10448](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10448))
- **AWS ECS**: Let telemetry show which ECS task it came from ([#10087](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10087))
- **HTTP client**: Added an opt-in metric for requests in flight ([#10069](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10069))

**Rust & Lambda**

- **Rust**: Stopped batch exports from including spans that were not sampled ([#3858](https://github.com/open-telemetry/opentelemetry-rust/pull/3858))
- **Lambda**: Showed the real config error when the collector fails to start, instead of only its closed state ([#2735](https://github.com/open-telemetry/opentelemetry-lambda/pull/2735))

<details>
<summary>More in OpenTelemetry</summary>

- [opentelemetry-collector #16410](https://github.com/open-telemetry/opentelemetry-collector/pull/16410): Link team code owners to their GitHub team page
- [opentelemetry-collector-contrib #49326](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49326): Link to the warnings section from the SSH check receiver docs
- [opentelemetry-collector-contrib #52874](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52874): Revert the Consul API v2 upgrade in resource detection
- [opentelemetry-collector-contrib #53147](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53147): Stop writing empty service version and environment values from Faro
- [opentelemetry-collector-contrib #53149](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53149): Keep a literal `+` in `OTEL_RESOURCE_ATTRIBUTES`
- [opentelemetry-collector-contrib #53151](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53151): Correct the case-sensitivity note in the cumulative-to-delta docs
- [opentelemetry-collector-contrib #54250](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/54250): Add a missing issue number to the changelog
- [opentelemetry-go #9506](https://github.com/open-telemetry/opentelemetry-go/pull/9506): Validate the minimum scale of exponential histograms
- [opentelemetry-go-contrib #10086](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10086): Add EC2 instance tags as resource attributes
- [opentelemetry-go-contrib #10128](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10128): Fall back to `DockerId` for the ECS container ID
- [opentelemetry-go-contrib #10238](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10238): Add no resource labels when the configured list is empty
- [opentelemetry-go-contrib #10321](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10321): Add a README for the Gin instrumentation
- [opentelemetry-go-contrib #10336](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10336): Accept whitespace around every part of the X-Ray header
- [opentelemetry-go-contrib #10526](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10526): Keep ECS task attributes when other metadata is missing
- [opentelemetry-go-contrib #10517](https://github.com/open-telemetry/opentelemetry-go-contrib/pull/10517): Apply configured event and link limits that were ignored
- [opamp-go #663](https://github.com/open-telemetry/opamp-go/pull/663): Refresh request headers on every retry
- [opentelemetry-js-contrib #3777](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3777): Fix a wrong option value in the Winston docs
- [opentelemetry-kotlin #1484](https://github.com/open-telemetry/opentelemetry-kotlin/pull/1484): Support environment variables in declarative config
- [opentelemetry-kotlin #1490](https://github.com/open-telemetry/opentelemetry-kotlin/pull/1490): Combine multiple `tracestate` headers
- [opentelemetry-operator #5728](https://github.com/open-telemetry/opentelemetry-operator/pull/5728): Report remaining scrape targets per job and namespace
- [opentelemetry-rust #3860](https://github.com/open-telemetry/opentelemetry-rust/pull/3860): Isolate an OTLP test from environment variables

</details>

#### 🔥 Prometheus ecosystem

- **Thanos**: Made range queries reuse cached results from compatible smaller steps ([#8876](https://github.com/thanos-io/thanos/pull/8876))
- **Cortex**: Added Alibaba Cloud OSS as a storage backend for blocks, ruler, and alertmanager ([#7907](https://github.com/cortexproject/cortex/pull/7907))
- **Prometheus Operator**: Made `Probe` report whether a PrometheusAgent selected or rejected it ([#8930](https://github.com/prometheus-operator/prometheus-operator/pull/8930))

<details>
<summary>More in the Prometheus ecosystem</summary>

- [prometheus/alertmanager #5324](https://github.com/prometheus/alertmanager/pull/5324): Test how Discord and Webex notification failures are classified
- [prometheus/statsd_exporter #714](https://github.com/prometheus/statsd_exporter/pull/714): Add an endpoint to clear metrics without a restart

</details>

#### 🧩 More projects

<details>
<summary>Kubernetes &amp; infrastructure</summary>

- [Azure/azure-functions-core-tools #5914](https://github.com/Azure/azure-functions-core-tools/pull/5914): Support load balancers that expose only a hostname
- [backube/volsync #2209](https://github.com/backube/volsync/pull/2209): Compile controller tests with any mover disabled
- [bpg/terraform-provider-proxmox #3331](https://github.com/bpg/terraform-provider-proxmox/pull/3331): Resize a grown container mount point in place
- [buildpacks/lifecycle #1760](https://github.com/buildpacks/lifecycle/pull/1760): Show a clear error when the run image is missing
- [buildpacks/pack #2734](https://github.com/buildpacks/pack/pull/2734): Write warnings to stderr in quiet mode
- [carvel-dev/kapp #1150](https://github.com/carvel-dev/kapp/pull/1150): Drop empty annotations left after removing history
- [carvel-dev/ytt #1029](https://github.com/carvel-dev/ytt/pull/1029): Preserve leading whitespace in triple-quoted strings
- [chaos-mesh/chaos-mesh #5243](https://github.com/chaos-mesh/chaos-mesh/pull/5243): Keep schedules from stalling after a temporary API read failure
- [cloud-custodian/cloud-custodian #11341](https://github.com/cloud-custodian/cloud-custodian/pull/11341): Skip unattached EBS volumes with a warning
- [containers/podman-compose #1615](https://github.com/containers/podman-compose/pull/1615): Fix a single object-form `env_file` in included files
- [containers/podman-compose #1627](https://github.com/containers/podman-compose/pull/1627): Test container build arguments
- [cozystack/cozystack #5338](https://github.com/cozystack/cozystack/pull/5338): Remove MySQL-only options from the MariaDB config
- [devfile/registry #723](https://github.com/devfile/registry/pull/723): Update the Minikube setup action in CI
- [enix/kube-image-keeper #840](https://github.com/enix/kube-image-keeper/pull/840): Load the global config once per ConfigMap update
- [enix/kube-image-keeper #878](https://github.com/enix/kube-image-keeper/pull/878): Keep truncated lists and counts stable across restarts
- [enix/kube-image-keeper #879](https://github.com/enix/kube-image-keeper/pull/879): Set the mirror self-check metric on the first reconcile
- [fluent/fluentd #5589](https://github.com/fluent/fluentd/pull/5589): Fix errors on malformed syslog messages in the string parser
- [fluent/fluentd #5590](https://github.com/fluent/fluentd/pull/5590): Fix errors on truncated syslog messages in the regexp parser
- [fluent/fluentd #5591](https://github.com/fluent/fluentd/pull/5591): Handle escaped brackets in RFC 5424 structured data
- [flux-iac/tofu-controller #1950](https://github.com/flux-iac/tofu-controller/pull/1950): Add Windows builds of `tfctl`
- [freelensapp/freelens #2939](https://github.com/freelensapp/freelens/pull/2939): Read UTF-16 kubeconfig files
- [freelensapp/freelens #2948](https://github.com/freelensapp/freelens/pull/2948): Keep the path of a custom extension registry URL
- [freelensapp/freelens #3063](https://github.com/freelensapp/freelens/pull/3063): Open a node shell on hosts without bash
- [freelensapp/freelens #3131](https://github.com/freelensapp/freelens/pull/3131): Hide the service account of pods that have none
- [grafana/grafana-influxdb-datasource #147](https://github.com/grafana/grafana-influxdb-datasource/pull/147): Skip empty InfluxQL queries
- [helm/helm-www #2367](https://github.com/helm/helm-www/pull/2367): Fix frontmatter quoting with js-yaml 5
- [inspektor-gadget/inspektor-gadget #5939](https://github.com/inspektor-gadget/inspektor-gadget/pull/5939): Honor default values from gadget metadata
- [jupyter-infra/jupyter-k8s #510](https://github.com/jupyter-infra/jupyter-k8s/pull/510): Warn when template defaults change under a locked policy
- [k8up-io/k8up #1303](https://github.com/k8up-io/k8up/pull/1303): Keep syncing when a snapshot already exists
- [k8up-io/k8up #1305](https://github.com/k8up-io/k8up/pull/1305): Show the required hostname flag in help
- [kai-scheduler/KAI-Scheduler #2628](https://github.com/kai-scheduler/KAI-Scheduler/pull/2628): Sync a GPU group when its reservation pod is deleted
- [kiali/kiali #10496](https://github.com/kiali/kiali/pull/10496): Avoid copying the whole config for every trace span
- [knative/func #4130](https://github.com/knative/func/pull/4130): Validate invoke extension names
- [kubefleet-dev/kubefleet #1034](https://github.com/kubefleet-dev/kubefleet/pull/1034): Use the right override key for namespaced staged updates
- [kubernetes-csi/csi-driver-iscsi #488](https://github.com/kubernetes-csi/csi-driver-iscsi/pull/488): Use the target portal when no portal list is set
- [kubernetes-csi/csi-driver-iscsi #491](https://github.com/kubernetes-csi/csi-driver-iscsi/pull/491): Keep discovery CHAP settings off the node record
- [kubernetes-sigs/cluster-api-provider-azure #6827](https://github.com/kubernetes-sigs/cluster-api-provider-azure/pull/6827): Report conformance experiments after measurements
- [kumahq/kuma #19357](https://github.com/kumahq/kuma/pull/19357): Return row errors when listing from Postgres
- [linki/chaoskube #716](https://github.com/linki/chaoskube/pull/716): Exclude static pods from termination candidates
- [longhorn/longhorn-manager #5461](https://github.com/longhorn/longhorn-manager/pull/5461): Stop pulling backups the cluster already knows about
- [nautobot/nautobot #9849](https://github.com/nautobot/nautobot/pull/9849): Fix a command that audits saved GraphQL queries
- [nuclio/nuclio #4505](https://github.com/nuclio/nuclio/pull/4505): Allow Node.js responses without `new`
- [NVIDIA/NVSentinel #2300](https://github.com/NVIDIA/NVSentinel/pull/2300): Fail a node reboot attempt when the kubelet rejects its pod
- [open-cluster-management-io/sdk-go #244](https://github.com/open-cluster-management-io/sdk-go/pull/244): Make gRPC broker queue sizes configurable
- [project-copacetic/copacetic #1804](https://github.com/project-copacetic/copacetic/pull/1804): Export preserved platforms of a local image index
- [project-stacker/stacker #819](https://github.com/project-stacker/stacker/pull/819): Log which paths caused an import cache miss
- [rancher-sandbox/rancher-desktop #11311](https://github.com/rancher-sandbox/rancher-desktop/pull/11311): Require usage text on every `rdctl set` flag
- [rancher-sandbox/rancher-desktop #11376](https://github.com/rancher-sandbox/rancher-desktop/pull/11376): Hide the muted count when nothing is muted
- [saltstack/salt #70696](https://github.com/saltstack/salt/pull/70696): Fix a crash loop when worker pools are disabled
- [saltstack/salt #70715](https://github.com/saltstack/salt/pull/70715): Let workers receive requests when worker pools are disabled
- [saltstack/salt #70716](https://github.com/saltstack/salt/pull/70716): Stop saltclass from duplicating merged list entries
- [updatecli/updatecli #11216](https://github.com/updatecli/updatecli/pull/11216): Fail pipelines whose repository could not be cloned
- [updatecli/updatecli #11430](https://github.com/updatecli/updatecli/pull/11430): Report the platform running the binary
- [zalando/postgres-operator #3212](https://github.com/zalando/postgres-operator/pull/3212): Sort node readiness labels in generated affinity

</details>

<details>
<summary>Developer tools &amp; libraries</summary>

- [a2aproject/a2a-go #573](https://github.com/a2aproject/a2a-go/pull/573): Tell a stopped agent apart from a crashed one
- [callstack/agent-device #4346](https://github.com/callstack/agent-device/pull/4346): Normalize rejected cleanup of durable resources
- [cedar-policy/cedar #2681](https://github.com/cedar-policy/cedar/pull/2681): Apply action groups from the schema without an entities file
- [chicio/ID3TagEditor #119](https://github.com/chicio/ID3TagEditor/pull/119): Test recording-time frame creation
- [cloudevents/sdk-go #1360](https://github.com/cloudevents/sdk-go/pull/1360): Support the sampled-rate extension
- [dagucloud/dagu #3649](https://github.com/dagucloud/dagu/pull/3649): Record what triggered a directly dispatched run
- [fortio/fortio #1188](https://github.com/fortio/fortio/pull/1188): Show the warmup count when a load test finishes
- [goblint/analyzer #2341](https://github.com/goblint/analyzer/pull/2341): Stop printing solver stats after solving
- [jhillyerd/enmime #444](https://github.com/jhillyerd/enmime/pull/444): Stop quoting decoded email headers that contain `=`
- [joist-orm/joist-orm #2180](https://github.com/joist-orm/joist-orm/pull/2180): Shorten index names that exceed the Postgres limit
- [jpype-project/jpype #1589](https://github.com/jpype-project/jpype/pull/1589): Fix static varargs calls on an instance
- [krahabb/meross_lan #757](https://github.com/krahabb/meross_lan/pull/757): Fix an import error on Python 3.13
- [kvark/blade #426](https://github.com/kvark/blade/pull/426): Log GPU adapters rejected during selection
- [metrics-rs/metrics #730](https://github.com/metrics-rs/metrics/pull/730): Quiet a noisy connection log
- [mozilla-ai/cq #591](https://github.com/mozilla-ai/cq/pull/591): Reject SQLite URLs that carry a host
- [mozilla-ai/cq #600](https://github.com/mozilla-ai/cq/pull/600): Pin the license checker in its own module
- [mozilla/rust-code-analysis #1264](https://github.com/mozilla/rust-code-analysis/pull/1264): Count short-circuit operators in JavaScript complexity
- [mozilla/rust-code-analysis-output #9](https://github.com/mozilla/rust-code-analysis-output/pull/9): Update snapshots for the complexity change
- [nats-io/nats.ex #251](https://github.com/nats-io/nats.ex/pull/251): Validate the port in connection settings
- [neutrinolabs/xrdp #3970](https://github.com/neutrinolabs/xrdp/pull/3970): Test graphics protocol output byte for byte
- [open-feature/rust-sdk-contrib #179](https://github.com/open-feature/rust-sdk-contrib/pull/179): Migrate the flagd resolver to its v2 evaluation API
- [open-feature/rust-sdk-contrib #180](https://github.com/open-feature/rust-sdk-contrib/pull/180): Require a compatible Flagsmith version
- [OpenCTI-Platform/connectors #8288](https://github.com/OpenCTI-Platform/connectors/pull/8288): Parse the modified timestamp at a mid-run checkpoint
- [oxigraph/oxigraph #2024](https://github.com/oxigraph/oxigraph/pull/2024): Parse RDF/XML objects without inventing a namespace
- [yoheimuta/protolint #599](https://github.com/yoheimuta/protolint/pull/599): Add an exclude option to the field comment rule

</details>

[See all merged pull requests →](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Ayuminn-k+-user%3Ayuminn-k+-org%3Anextbeat-dev+-org%3Aformona+merged%3A%3E%3D2026-06-01&type=pullrequests)
<!-- OSS_CONTRIBUTIONS_END -->
