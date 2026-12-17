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

[See OSS merged pull requests →](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Ayuminn-k+-user%3Ayuminn-k+-org%3Anextbeat-dev+-org%3Aformona+-org%3Aryokushaka+merged%3A%3E%3D2026-06-01&type=pullrequests)
<!-- OSS_CONTRIBUTIONS_END -->
