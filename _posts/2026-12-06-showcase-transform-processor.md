---
layout: post
title:  "Collector Showcase: Transform Processor"
author: alex
categories: [ opentelemetry, collector ]
image: assets/images/showcase-3.png
featured: true
hidden: false

---

## What's it do?

The transform processor allows you to define a set of transformations that can be applied to telemetry (spans, metrics, logs, profiles) processed by the Collector. These transformations support a wide variety of operations such as converting values, combining data points, or adding and removing details. They are defined using the OpenTelemetry Transformation Language (OTTL).

## Do I need it?

At a certain point, it's very likely that you will need this processor. So much of the telemetry that is emitted in environments has grown organically over many iterations. This means it's very likely that there's some service in your environment that is emitting telemetry that doesn't conform for conventions or formats in your organization. The transform processor can definitely help there.

## What's a minimum config look like?

The following is an example of using a transform processor to update resource attributes on spans:

```yaml
processors:
    transform:
    trace_statements:
        - set(resource.attributes["namespace"], resource.attributes["k8s.namespace.name"])
        - delete_key(resource.attributes, "k8s.namespace.name")

```

This example and many more are available in the processor's documentation linked below.

## Where do I learn more?

- [https://explorer.opentelemetry.io/collector/components/contrib/transformprocessor](https://explorer.opentelemetry.io/collector/components/contrib/transformprocessor)
- [https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/transformprocessor](https://github.com/open-telemetry/opentelemetry-collector/tree/main/processor/transformprocessor)
- [https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl)
