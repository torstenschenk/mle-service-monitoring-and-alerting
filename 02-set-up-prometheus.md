# Prometheus

## What is Prometheus?

**Prometheus** is an open-source monitoring and alerting system. It is a project that was started at SoundCloud in 2012. Since 2016 it is a standalone open source project and maintained by the **Cloud Native Computing Foundation**. It is written in Go and licensed under the Apache 2 License.

It is a monitoring system that collects **metrics** from monitored targets by **scraping metrics HTTP endpoints** on these targets. It stores all scraped samples in a database and runs rules over this data to either aggregate and record new time series from existing data or generate alerts. It can visualize the collected data in graphs and tables. But the main task of Prometheus is to **monitor and alert** and the visualization is done with other tools like **Grafana**.

It will track metrics like:
- How often is an endpoint called?
- Are there errors?
- How long does it take?

## Why Prometheus?

Prometheus is the **defacto standard** for monitoring in the cloud native space. It is widely adopted by the community, is easy to use and has a powerful query language called **PromQL**. Also it is easy to integrate with other tools like Grafana.

## Setup Prometheus

First we will create a new directory called prometheus. Here we will create a **`prometheus.yml` file**. This file will contain the configuration for our prometheus server. We will use the default configuration and only add the configuration for our API. We will add the following lines to the file:

```yml
global:
  # How frequently to scrape targets
  scrape_interval: 30s
  # How long until a scrape request times out.
  scrape_timeout: 10s

# Rule files specifies a list of globs. Rules and alerts are read from
# all matching files.
rule_files:
  - alert.yml

# A list of scrape configurations.
scrape_configs:
  # The job name assigned to scraped metrics.
  - job_name: services
    # The HTTP resource path on which to fetch metrics from targets.
    metrics_path: /metrics
    # A static_config allows specifying a list of targets and a common label set for them. 
    # It is the canonical way to specify static targets in a scrape configuration.
    static_configs:
      - targets:
          - 'prometheus:9090'
          - 'model-service:8080'
          - 'MLfLow:5000'
```          

The first two lines are the **global configuration**. Here we define how often **Prometheus** should scrape the metrics and how long it should wait for a response. The next line defines the **rule files**. We will only use a demo alert in this tutorial. The last part is the **scrape configuration**. Here we define the job name, the path to the metrics endpoint and the **targets**. The targets are the services we want to monitor. In our case we want to monitor the **Prometheus** server itself and the model service. We will use the **docker container names** as the targets, which we will define later in the docker-compose file.

Now we can also create a demo alert. We will create a file called **`alert.yml`** in the **Prometheus** directory. Here we will add the following lines:

```yml
groups:
  - name: DemoAlerts
    rules:
      - alert: InstanceDown
        expr: up{job="services"} < 1
        for: 5m
```

This alert will fire if the instance is **down for more than 5 minutes**. We will use this alert to test our alerting setup.
