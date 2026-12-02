# Retrieve metrics

Source: https://northflank.com/docs/v1/api/retrieve-metrics.md

Use the Northflank [API](use-the-api.md) to query metrics for services, jobs, addons, volumes, and BYOC clusters and nodes. Select the resource, metrics, and time range that you need.

You can also retrieve metrics with the [CLI](retrieve-metrics.md#view-metrics-using-the-cli) and [JavaScript client](retrieve-metrics.md#view-metrics-using-the-javascript-client).

### View metrics using the API

Use [Get metrics for a resource](team/metrics/get-metrics-for-a-resource.md) (`GET /v1/metrics`) to query selected metrics. For a service, job, addon, or volume, supply `targetType`, `projectId`, and `targetId`.

Select at least one `metricTypes` value. Repeat the parameter to request multiple metrics. Available metrics depend on the target and source. The default source is `runtime`.

Set `NF_API_TOKEN` to a [team API token](use-the-api.md#authentication) with permission to read the target's metrics. For an organization token, [include the team in the request route](use-the-api.md#token-scope-and-request-routes). Replace the example project and service IDs with your own.

For example, query a service's CPU and memory usage over the past 20 minutes:

```shell
curl --get 'https://api.northflank.com/v1/metrics' \
  --header "Authorization: Bearer $NF_API_TOKEN" \
  --data-urlencode 'targetType=service' \
  --data-urlencode 'projectId=example-project' \
  --data-urlencode 'targetId=example-service' \
  --data-urlencode 'metricTypes=cpu' \
  --data-urlencode 'metricTypes=memory' \
  --data-urlencode 'queryType=range' \
  --data-urlencode 'duration=1200'
```

Use `queryType=range` for a time range or `queryType=single` for one evaluation time. Each metric includes `metricInfo` and a `values` array of timestamped data. Inspect any per-metric errors in the response. If every selected metric query fails, the API returns HTTP `502`.

For a BYOC cluster or node, supply `targetType` and `clusterId`. A node also requires `nodeName`. For other BYOC pods, use `targetType=clusterPod`, `clusterId`, and a recorded Kubernetes pod UID in `podId`.

For service and job builds, use `metricsSource=build`. Addon backup and restore metrics use `metricsSource=backup` or `restore` with `backupId`. Restores also require `restoreId`.

### View metrics using the CLI

You can view metrics using the Northflank CLI with the following commands:

- `northflank get service metrics` to view metrics of a list of containers for a service

- `northflank get service build-metrics` to view metrics of a service build container, or metrics for all builds

- `northflank get addon metrics` to view metrics of a list of replicas for an addon

- `northflank get job metrics` to view metrics of a list of containers for a job run

- `northflank get job build-metrics` to view metrics of a job build container, or metrics for all builds

You can use the `--metricsType` flag multiple times to specify which metrics to view, only CPU metrics will be returned by default.

Each command will open an interactive menu to select the project and resource to view metrics for, unless you have a default project and service set. You can also specify the project and resource using the `--project` and `--service`, `--addon` and `--addon` flags to specify a resource to view. You can also use `--container` and provide a container ID to view metrics for a specific container, otherwise metrics for all containers will be returned.

![Container metrics from a single point in time in the Northflank CLI](https://assets.northflank.com/documentation/v1/api/metrics/metrics-cli-single.png)

Returning metrics from a time range will display the results as a graph, rather than text.

![Container metrics from a time range displayed as a graph in the Northflank CLI](https://assets.northflank.com/documentation/v1/api/metrics/metrics-cli-graph.png)

### View metrics using the JavaScript client

You can retrieve metrics of a service, job, or addon using the Northflank JavaScript client. Requests are made asynchronously using the `get.{resource-type}.metrics` and `get.{resource-type}.buildMetrics` methods exposed by the client. For example, `apiClient.get.addon.metrics` would return metrics for a specified addon, and `apiClient.get.service.buildMetrics` would return build metrics for the specified service.

You must provide parameters for the `projectId` and either the `serviceId`, `jobId`, or `addonId`. For example:

```javascript
await apiClient.get.service.metrics({
  parameters: {
    "projectId": "default-project",
    "serviceId": "example-service"
  },
  options: {
    "startTime": "2023-02-16T14:00:00.000Z",
    "duration": 600
  }
});
```

The promise will resolve to an object in the same format as the API response.
