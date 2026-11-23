---
layout: post
title:  "Collector Showcase: OTLP Exporter"
author: alex
categories: [ opentelemetry, collector ]
image: assets/images/showcase-2.png
featured: true
hidden: false

---

## What's it do?

The OTLP (OpenTelemetry Protocol) gRPC exporter can be configured to export telemetry (traces, metrics, logs, profiles) from your Collector to an OTLP backend. It was historically configured as the `otlp` exporter which caused confusion as it only supports gRPC, unlike the OTLP receiver which supports both gRPC and HTTP. It is now aliased to `otlp_grpc`, which matches the name in the OpenTelemetry Declarative Configuration Schema.

## Do I need it?

Maybe! Whether you're sending telemetry to another Collector or to a backend, it's likely that you'll want to use either this exporter or the OTLP HTTP exporter. Many open source and vendor backends support OTLP out of the box. Check to see which protocol is right for you.

## What's a minimum config look like?

```yaml
exporters:
  otlp_grpc:
    endpoint: https://yourbackend:443
```

## Where do I learn more?

- [https://explorer.opentelemetry.io/collector/components/core/otlpexporter](https://explorer.opentelemetry.io/collector/components/core/otlpexporter)
- [https://opentelemetry.io/docs/collector/configuration/#exporters](https://opentelemetry.io/docs/collector/configuration/#exporters)
- [https://github.com/open-telemetry/opentelemetry-collector/tree/main/exporter/otlpexporter](https://github.com/open-telemetry/opentelemetry-collector/tree/main/exporter/otlpexporter)
