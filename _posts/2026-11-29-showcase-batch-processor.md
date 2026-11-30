---
layout: post
title:  "Collector Showcase: Batch Processor"
author: alex
categories: [ opentelemetry, collector ]
image: assets/images/showcase-4.png
featured: true
hidden: false

---

## What's it do?

The batch processor takes telemetry from receivers and batches the data before sending it to the exporters. This is useful for compressing data points and reducing the size and frequency of the data leaving the Collector.

## Do I need it?

Absolutely NOT! The batch processor is being deprecated, the functionality to batch data has been moved to exporters and a helpful [migration guide](https://opentelemetry.io/blog/2026/collector-batching-migration/) can be found on opentelemetry.io.

## What's a minimum config look like?

Don't worry about the batch processor, you don't need it anymore :) But if you're a current user of the processor and are looking for help to migrate, check out [https://codeboten.github.io/batch-migration-tool/](https://codeboten.github.io/batch-migration-tool/)

## Where do I learn more?

- [https://opentelemetry.io/blog/2026/collector-batching-migration/](https://opentelemetry.io/blog/2026/collector-batching-migration/)
- [https://explorer.opentelemetry.io/collector/components/core/batchprocessor](https://explorer.opentelemetry.io/collector/components/core/batchprocessor)
- [https://github.com/open-telemetry/opentelemetry-collector/tree/main/processor/batchprocessor](https://github.com/open-telemetry/opentelemetry-collector/tree/main/processor/batchprocessor)
