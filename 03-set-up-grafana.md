# Grafana

## What is Grafana?

**Grafana** is an open-source analytics and interactive visualization web application. It provides charts, graphs, and alerts for the web when connected to supported data sources. It is expandable through a plug-in system. End users can create complex monitoring dashboards using interactive query builders. A common use case is to show time series data like metrics you get from **Prometheus**.

## Why Grafana?

Grafana is widely adopted by the community and has a lot of plugins for different data sources. You can easily build **dashboards** and share them with your team. Grafana saves these dashboards as json. But it also offers a big community with a lot of dashboards you can use: [dashboard collection](https://grafana.com/grafana/dashboards/).

## Setup Grafana

First we will create a new directory called grafana. Here we will create a **`grafana.ini` file**. This file will contain the configuration for our grafana server because we will use the standard settings this will be empty. We will also create a `provisioning` directory. Here we will create a **`prometheus_ds.yml` file** under a folder named `datasources`. This file will contain the configuration for our **data sources**. We will add the following lines to the file:

```yml
datasources:
- name: Prometheus
  access: proxy
  type: prometheus
  url: http://prometheus:9090
  isDefault: true
```
+  `datasources:`: List of data sources to be configured in Grafana.
+  `- name: Prometheus`: The name assigned to this data source within Grafana.
+  `access: proxy`: Grafana queries Prometheus on behalf of the user.
+  `type: prometheus`: Specifies that this data source is of type Prometheus.
+  `url: http://prometheus:9090`: The URL where the Prometheus server can be accessed.
+  `isDefault: true`: Sets this data source as the default for Grafana.



Now we can create a folder `dashboards` and under this folder we will create a file named **`all.yml` file**. This file will contain the configuration for our dashboards. We will add the following lines to the file:

```yml
- name: 'default'       # name of this dashboard configuration (not dashboard itself)
  org_id: 1             # id of the org to hold the dashboard
  folder: '/etc/grafana/dashboards'            
  type: 'file'          # type of dashboard description (json files)
  options:
    folder: '/etc/grafana/dashboards' 
``` 

+ `name`: This is the name of the dashboard configuration (not the dashboard itself).
+ `org_id`: This is the ID of the organization in Grafana that will hold the dashboard.
+ `folder`: This specifies the folder where the dashboards are stored.
+ `type`: This indicates the type of the dashboard description, in this case, it is a file.
+ `options`: This section contains additional options for the dashboard configuration. 


Now we can create a **`service-dashboard.json` file**. This file will contain the configuration for our dashboard. We will create this in the `grafana/dashboards` directory. 

```json
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": "-- Grafana --",
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "gnetId": null,
  "graphTooltip": 0,
  "id": 1,
  "links": [],
  "panels": [
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "Prometheus",
      "description": "response time in seconds",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 9,
        "w": 12,
        "x": 0,
        "y": 0
      },
      "hiddenSeries": false,
      "id": 2,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.7",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": " rate(http_request_duration_seconds_sum[5m])\n/\n  rate(http_request_duration_seconds_count[5m])",
          "interval": "",
          "legendFormat": "{{ handler }}",
          "queryType": "randomWalk",
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "response time",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:42",
          "format": "s",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:43",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "Prometheus",
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 9,
        "w": 12,
        "x": 12,
        "y": 0
      },
      "hiddenSeries": false,
      "id": 4,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.5.7",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "exemplar": true,
          "expr": "increase(http_requests_total[1m])",
          "interval": "",
          "legendFormat": "{{method}} - {{handler}} ",
          "queryType": "randomWalk",
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Number of calls per minute",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "$$hashKey": "object:150",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "$$hashKey": "object:151",
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    }
  ],
  "schemaVersion": 27,
  "style": "dark",
  "tags": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-5m",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "",
  "title": "Model-Service-Dashboard",
  "uid": "7mEatdE7z",
  "version": 1
}
```

This dashboard contains two graphs. The first graph shows the response time of the API. The second graph shows the number of calls per minute. You can of course create your own dashboards and add more graphs to it. And you can do this directly in the Grafana web interface and export the dashboard as json.