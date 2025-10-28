# Service Monitoring and Alerting

In this repository we will explore how to monitor a deployed service and how to set up alerts for it. We will us Prometheus to track the metrics collected on every model call. E.g.

* How often is an endpoint called?
* Are there errors?
* How long does it take?
  And we will use Grafana to visualise the metrics.

To run the example you need to have docker and docker-compose installed on your machine.

## Running Locally

For running locally you need to have docker and docker-compose installed on your machine. Then run

`docker-compose up`

In the branch `deployment` you will find the instructions to set this up in GCP. Feel free to explore Prometheus and Grafana and add more metrics and Graphs in your dashboard.
