### Kamon:

In order to have metrics exposed we should only add following somewhere in the beginning of your code: 

    import kamon.prometheus.PrometheusReporter
    Kamon.addReporter(new PrometheusReporter())

and add section to application.conf:

    kamon.prometheus {
      # Enable or disable publishing the Prometheus scraping enpoint using a embedded server.
      start-embedded-http-server = yes
      embedded-server {
        # Hostname and port used by the embedded web server to publish the scraping enpoint.
        hostname = 0.0.0.0
        port = 9095
      }
    }

You now can see collected metrics on localhost:9095

### Prometheus:
We need to pull exposed metrics and store them somewhere. I'm using docker for this.
https://prometheus.io/docs/prometheus/latest/installation/

    vi /tmp/prometheus.yml

```
global:
  scrape_interval:     15s # By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
    monitor: 'codelab-monitor'

scrape_configs:
# The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'automl'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s

    static_configs:
      - targets: ['192.168.0.136:9095']
```
And run container:

    deil@Spiridonovs-MacBook-Pro $ docker run --network automl-net -p 9090:9090 -v /tmp/prometheus.yml:/etc/prometheus/prometheus.yml  prom/prometheus

### Grafana:

Grafana has connector for Prometheus so we can run it for visualisation

    docker run -d -p 3000:3000 --name=grafana  grafana/grafana

Open http://localhost:3000/ in your browser.

Demo:

<p align="center">
  <img src="https://github.com/deil87/automl-genetic/raw/master/doc/images/Grafana_configuration.gif" width="100%"/>
</p>