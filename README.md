# Service Monitoring and Alerting

A bundle of components that cover the process of developing, tracking, serving and monitoring a Machine Learning application.
Everything is glued together via docker-compose so that you can run it locally. We also encourage to try out [Okteto-Cloud](https://www.okteto.com/) for a free and convenient way of deploying the stack on a managed Kubernetes.

## Components

### `Model-Service`🍟: Serving Model via REST
[FastAPI-Application](service/main.py) for loading the trained Model Artifact from MLFlow and serving it via http


### `Prometheus 💯`: Saving Serving Metrics
[Prometheus](prometheus/prometheus.yml) tracks the metrics collected on every model call. E.g.
* How often is an endpoint called?
* Are there errors?
* How long does it take?
* What does the model predict?

### `Grafana`📊: Visualising Serving Metrics
[Grafana](grafana/provisioning/datasources/prometheus_ds.yml) can visualise the metrics stored in Prometheus


## Running Locally
For running locally you need to have docker and docker-compose installed on your machine. Then run

`docker-compose up`