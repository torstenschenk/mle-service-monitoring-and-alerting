# Combine the services 

Now we have all the services we need to run and monitor our application. We will combine them in a docker-compose file. We will create a new file called `docker-compose.yml` in the root directory of our project. Here we will add the following lines:

```yml
services:
    model-service:
        build:
            context: service
            dockerfile: Dockerfile
        ports:
            - 8080:8080


    prometheus:
        image: prom/prometheus:latest
        ports:
            - 9090:9090
        volumes:
            - ./prometheus:/etc/prometheus
            - prometheus-data:/prometheus
        command: --web.enable-lifecycle  --config.file=/etc/prometheus/prometheus.yml

    grafana:
        image: grafana/grafana
        ports:
            - 3000:3000
        restart: unless-stopped
        volumes:
            - ./grafana:/etc/grafana/
            - grafana-data:/var/lib/grafana

volumes:
    dbdata:
    prometheus-data:
    grafana-data:
```


Now we can start the services with the following command:

```bash
docker-compose up -d
```

You can now access the services on the following urls:

- **Model service**: http://localhost:8080
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3000

In Grafana you can login with the following credentials:

- **Username**: `admin`
- **Password**: `admin`

Now you can look at the dashboard and see the metrics of the model service. Also try making some requests to the model service and see how the metrics change.

Also try stopping the model service and watch if you can see the alerts in Prometheus.

We can also add a panel to the dashboard that shows the alerts. 
First we need to click on:
![Add panel](images/grafana_add_panel.png)

Then we need to click on:
- Visualization
and then on:

![Singlestat](images/grafana_alerts.png)

In this menu we can choose the Alert List as a panel and if you shut down the model service you should see the alert in the panel already. Now you can click on `Apply` and the panel should be added to the dashboard.