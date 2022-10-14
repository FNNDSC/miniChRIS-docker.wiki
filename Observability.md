The [observability](https://github.com/FNNDSC/miniChRIS-docker/tree/observability) branch has additional services for monitoring of the _ChRIS_ backend and ChRIS containers.

```shell
git clone --branch=observability https://github.com/FNNDSC/miniChRIS-docker.git
```

## Links

| App        | URL                   |
|------------|-----------------------|
| Grafana    | http://localhost:9009 |
| Prometheus | http://localhost:9090 |
| cAdvisor   | http://localhost:9008 |

## Telemetry

### Abstract

We can use Grafana to scrape the SQL database used by CUBE to aggregate and visualize usage of ChRIS and answer questions like:

- Which _ChRIS_ plugin is most popular?
- What is the failure rate of a specific _ChRIS_ plugin?
- Which compute environment is preferred by users, which one is faster?

### Grafana SQL Connection

Refer to [secrets.env](https://github.com/FNNDSC/miniChRIS-docker/blob/master/secrets.env) for connection info.

![Grafana: chris_db settings](https://user-images.githubusercontent.com/20404439/195741388-04a87e55-0218-45f7-aabf-1a72357f04f7.png)
