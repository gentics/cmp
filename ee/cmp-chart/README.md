# Gentics CMP — Umbrella Helm Chart

Deploys the Gentics Content Management Platform: **CMS**, **Mesh**, **Portal | Java**,
**Portal | PHP** and an optional bundled **MariaDB**, wired together automatically.

Each sub-chart also works standalone; the umbrella adds cross-component wiring:

| Wiring | Mechanism |
|---|---|
| Database host/credentials for CMS & Mesh | `global.mariadb.enabled` + generated `<release>-cms-db` / `<release>-mesh-db` secrets + db-init job |
| License key for all components | `global.license.key` → shared `<release>-license` secret |
| Portal Java → Mesh connection | `global.mesh.enabled` → `<release>-mesh:80` (override via `portal-java.mesh.host`/`port`) |
| Portal PHP → Mesh connection | `global.mesh.enabled` → `http://<release>-mesh:80` (override via `portal-php.mesh.url`) |
| Mesh API key for the portals | the mesh chart always renders the (empty) secret `<release>-mesh-secret` (key `apikey`); enable `mesh.generateApiKey=true` (e.g. `--set` on first install) to have a Job generate the key and patch it in. Create-once — an existing key is never regenerated. Bring your own via `portal-java.mesh.secretName` / `portal-php.mesh.secretName` |
| Image pull secrets | `global.imagePullSecrets` (overridable per chart) |
| Registry mirror | `global.imageRegistry` rewrites the registry of **all** images |
| Telemetry (OpenTelemetry) and monitoring | `global.otel.enabled` → OTel Java agent in CMS, Mesh, Portal Java, OTel PHP instrumentation in Portal PHP + optional bundled monitoring stack, see [Telemetry and monitoring](#telemetry-and-monitoring) |

## Quick start

```bash
helm install cmp . \
  --set global.license.key="<YOUR_LICENSE_KEY>"
```

Portal | Java has no pre-built image — build your portal project image and set
`portal-java.image.repository`/`tag` before enabling `portal-java.enabled`.

## Telemetry and monitoring

The Java components (CMS, Mesh, Portal | Java) can send traces, metrics and logs via
OpenTelemetry. The OpenTelemetry Java agent is part of the CMS and Mesh images; the chart
only switches it on. Portal | PHP sends traces and, with `portal-php.otel.metricsEnabled=true`,
metrics, when its image contains the OpenTelemetry PHP extension and Composer packages (see below).

### Modes

| Mode | Values | Result |
|---|---|---|
| Off (default) | — | No telemetry, no monitoring stack. Rendered output is unchanged. |
| Bundled | `global.otel.enabled=true` | Telemetry goes to a monitoring stack installed with this release: OpenTelemetry Collector, Prometheus, Loki, Tempo, Grafana (with the CMP dashboards) and a Blackbox exporter for availability probes. |
| External | `global.otel.enabled=true`<br>`monitoring.enabled=false`<br>`global.otel.endpoint=http://<collector>:4318` | Telemetry goes to an existing OTLP endpoint; no stack is installed. |
| One component | e.g. `mesh.otel.enabled=true`<br>`mesh.otel.endpoint=http://<collector>:4318` | Only that component sends telemetry. |

```bash
# Bundled
helm upgrade --install cmp . --set global.otel.enabled=true

# Bundled on OpenShift (Helm 3.17 or newer): my-openshift-values.yaml holds the
# commented "OpenShift" securityContext lines from values.yaml, set to ~
helm upgrade --install cmp . --set global.otel.enabled=true -f my-openshift-values.yaml

# External: send to the bundled stack of another CMP release, e.g. "cmp" in namespace "cmp-prod"
helm upgrade --install cmp-test . --set global.otel.enabled=true --set monitoring.enabled=false \
  --set global.otel.endpoint=http://cmp-opentelemetry-collector.cmp-prod.svc:4318
```

The resource attribute `service.namespace` (default `<namespace>-<release>`, override with
`global.otel.serviceNamespace`) keeps several CMP installations apart in one stack.

### What a component gets

With telemetry on, a component's pod gets these environment variables:

| Variable | Value |
|---|---|
| `JDK_JAVA_OPTIONS` | Java components only: `-javaagent:<agentPath>`. `JAVA_TOOL_OPTIONS` (heap settings) is not touched. |
| `OTEL_PHP_AUTOLOAD_ENABLED` | Portal \| PHP only: `true`, switches on the zero-code instrumentation |
| `OTEL_METRICS_EXPORTER` | Portal \| PHP only: `none`; `otlp` with `portal-php.otel.metricsEnabled=true` |
| `OTEL_LOGS_EXPORTER` | Portal \| PHP only: `otlp` |
| `OTEL_PHP_EXCLUDED_URLS` / `OTEL_PHP_EXCLUDED_REQUEST_HEADERS` | Portal \| PHP only: `^/api/health/,^/up$,^/up\?` / `User-Agent: Blackbox Exporter/*` (see "Request tracing (Portal \| PHP)") |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` | Portal \| PHP with metrics only: `delta` (see below) |
| `OTEL_SERVICE_NAME` | `Gentics CMS`, `Gentics Mesh`, `Gentics Portal Java`, `Gentics Portal PHP` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` / `_PROTOCOL` | component → global → bundled Collector `http://<release>-opentelemetry-collector:4318`; protocol default `http/protobuf` |
| `OTEL_RESOURCE_ATTRIBUTES` | `service.namespace`, `k8s.namespace.name`, `k8s.pod.name`; Portal \| PHP also `process.command=apache2` |
| `OTEL_EXPORTER_OTLP_HEADERS` | only with `headersSecret` (see below) |

Every setting under `global.otel` can be overridden per component under `cms.otel`,
`mesh.otel`, `portal-java.otel` and `portal-php.otel` (`enabled`, `endpoint`, `protocol`,
`headersSecret`, `serviceName`, and `agentPath` for the Java components). A variable that
you set yourself in the component's `extraEnv` (`cms.cms.extraEnv` for the CMS) always wins.

- **Portal | Java:** portal images are project-specific, so `portal-java.otel.agentPath`
  must point at the agent jar in your image. The JVM does not start if the file is missing.
- **Portal | PHP:** portal images are project-specific, so your image needs the PHP extension
  `opentelemetry` and the OpenTelemetry Composer packages, as described in the Portal | PHP
  documentation ("OpenTelemetry"). Without them the portal runs normally but sends no traces.
- **Portal | PHP metrics:** `portal-php.otel.metricsEnabled=true`. Every PHP request exports
  its own metrics when it ends, so they are sent with delta temporality. The bundled
  Collector gives every PHP worker process its own series (`service.instance.id` =
  `<pod>/<process.pid>`, processor `transform/php_instance`) and adds up the deltas
  (`delta_to_cumulative`) for Prometheus. Sum over `instance` in queries. An external
  Collector needs both processors (see `templates/monitoring-otelcol-config.yaml`) before a
  Prometheus exporter.
- **Don't load the agent twice:** remove any `-javaagent` you added to `JAVA_TOOL_OPTIONS`
  yourself before switching telemetry on.
- **Authenticated endpoints:** `global.otel.headersSecret` (or `<component>.otel.headersSecret`)
  names a Secret whose key `headers` holds the OTLP headers, e.g.
  `kubectl create secret generic otel-auth --from-literal=headers='Authorization=Bearer <token>'`.
  Not needed for the bundled stack.

### The bundled monitoring stack

| Component | Service | Port |
|---|---|---|
| OTLP input (Collector) | `<release>-opentelemetry-collector` | 4317 (gRPC), 4318 (HTTP) |
| Grafana | `<release>-grafana` | 80 |
| Prometheus | `<release>-prometheus-server` | 80 |
| Loki | `<release>-loki` | 3100 |
| Tempo | `<release>-tempo` | 3200 (query), 4317 / 4318 (OTLP) |
| Blackbox exporter | `<release>-blackbox-exporter` | 9115 |

- **One stack per namespace:** the ConfigMaps `loki` and `tempo` (named by the Loki and
  Tempo charts) and the target ConfigMaps `cmp-blackbox-targets` and
  `cmp-prometheus-targets` have fixed names.
- **Grafana access:** not exposed by default (set `grafana.ingress.*`; OpenShift creates
  a Route from the Ingress):
  ```bash
  kubectl port-forward svc/<release>-grafana 3000:80
  kubectl get secret <release>-grafana -o jsonpath='{.data.admin-password}' | base64 -d
  ```
- **Dashboards:** "CMP", "CMP Service Overview", "CMP CMS", "CMP Mesh",
  "CMP Portal Java" and "CMP Portal PHP" (`dashboards/` in this chart) are
  provisioned into the Grafana folder "CMP". They are read-only and updated with every
  chart version. To customise one, use "Save as": the copy is stored in Grafana's database
  (on its volume) and kept across upgrades.
- **Availability probes:** the Blackbox exporter probes each enabled component's Service
  using its rendered name and configured HTTP port. It sends the User-Agent
  `Blackbox Exporter/cmp`; the portals exclude those requests from tracing.
- **CMS metrics:** the umbrella chart defaults `cms.cms.metrics.enabled` to `true`.
  CMS charts with application metrics support then collect publishing, session, transaction
  and cache metrics and forward them through OpenTelemetry when enabled. Set
  `cms.cms.metrics.enabled=false` to disable collection, including on installations
  without bundled monitoring.
- **Mesh metrics:** the `mesh` job uses EndpointSlice discovery to scrape
  `/api/v2/metrics` on each ready pod behind the Mesh Service's named `monitoring`
  port. Discovery uses the resolved endpoint port, so changes to
  `mesh.service.monitoring.port` need no Prometheus override. Set
  `mesh.monitoring.enabled=false` to omit the scrape job.
- **Portal | Java metrics:** the `portal-java` job discovers each ready Portal Java
  pod's named `monitoring` port (normally 3001) and scrapes `/metrics` when the
  component and its monitoring server are enabled.
- **Discovery access:** Prometheus uses a namespace-scoped Role and RoleBinding to
  discover these targets. Both jobs add a `pod` label. If you maintain a custom
  Prometheus configuration, remove the old Service-level Mesh and Portal Java scrape
  jobs before enabling the generated jobs.
- **Retention and storage:** Loki 7 days, Tempo 48 hours, Prometheus 15 days, each on a
  10Gi volume; Grafana 2Gi. All components set explicit resource requests and limits,
  because a namespace LimitRange may otherwise apply very low defaults.
- **OpenShift:** `values.yaml` contains commented "OpenShift" lines (`runAsUser`,
  `runAsGroup`, `fsGroup: ~`) in the security settings of Grafana, Prometheus, Loki, Tempo
  and the Blackbox exporter. Copy them into your own values file, so the SCC can assign
  its own IDs; this requires Helm 3.17 or newer. Older Helm versions ignore the nulls, so
  the chart stops with an error when it detects OpenShift and the UIDs are still set.

### Request tracing (CMS)

The CMS images restrict the traces to the requests to the REST API (`/rest/*`) and the
GenticsImageStore (`/GenticsImageStore/*`). The trace of a request contains everything done
for it (database statements, requests to Mesh, jobs continued in the background). The publish
process, scheduler tasks and other background work are not traced (see the CMS
documentation, "Metrics", section "Tracing").

- **Find a request:** the dashboard "CMP CMS", row "Requests", lists the requests. Filter
  them with the variables "User login", "Route" and "Min. duration" (regular expressions and
  a duration such as `500ms`). Click a trace ID to open the trace.
- **Trace of a known request:** the response header `X-Trace-Id` (e.g. in the browser's
  developer tools) holds the trace ID. Enter it in the variable "Trace ID".
- **Logs:** "Logs for this span" in a trace shows the log lines of the trace; a log line
  with a trace ID links to its trace ("View trace").
- **Trace everything:** set `OTEL_TRACES_SAMPLER=parentbased_always_on` in `cms.cms.extraEnv`.

The spans of the requests contain the login of the user (`user.name`).

### Request tracing (Mesh)

The Mesh images trace the requests to the API, except the health, event bus and monitoring
endpoints, and the requests that Portal | Java sends while handling a request it does not trace
itself (marked with `gentics=excluded` in the `tracestate` header). Background work (jobs such
as schema migrations, full search index syncs, bulk requests to Elasticsearch, binary checks)
gets traces of its own (see the Mesh documentation, "Tracing").

- **Find a request:** the dashboard "CMP Mesh", row "Requests", lists the requests. Filter
  them with the variables "User ID", "Route" and "Min. duration". Routes start with
  `/api/:apiversion`, e.g. `/api/:apiversion/:project/nodes/.*`. The panel "Request steps"
  shows where the time goes (e.g. "Worker queue", "Transaction", "Wait for search idle").
- **Trace of a known request:** enter the response header `X-Trace-Id` in the variable
  "Trace ID". Clients without tracing can send their own `X-Request-Id`; enter it in the
  variable "Request ID".
- **Jobs:** the row "Jobs" lists the jobs (when they have finished) with their batch counts,
  and the index syncs, search bulks and binary checks. A job is not part of the trace of the
  request that enqueued it: enter the job UUID (from the table "Jobs", or from the attribute
  `mesh.job.uuid` of the request span) in the variable "Job UUID" to see the job and its request.
- **Logs:** requests that are not traced (e.g. health checks) still log a trace ID. That trace
  is never stored, so "View trace" on such a log line shows "trace not found".
- **Trace everything:** set `OTEL_TRACES_SAMPLER=parentbased_always_on` in `mesh.extraEnv`.
- **Metrics:** the row "Metrics" of the dashboard "CMP Mesh" shows the requests, transactions,
  database connections, caches, search index sync and JVM of the Mesh nodes selected in the
  variable "Mesh node" (see "Mesh metrics" above).

The spans of the requests contain the UUID of the user (`user.id`), not the login.

### Request tracing (Portal | Java)

Portal | Java traces the requests on its main port when your image contains the OpenTelemetry
Java agent and the portal's agent extension (`com.gentics.mesh.portal:mesh-portal-otel-extension`)
and sets `OTEL_JAVAAGENT_EXTENSIONS` (path of the extension) and
`OTEL_TRACES_SAMPLER=gentics_portal_java` (see the Portal | Java documentation, "Tracing"). The
chart only loads the agent (`portal-java.otel.agentPath`). If the sampler is set but the
extension is missing, the agent does not start and nothing is traced. The agent traces only
requests that reach the portal over HTTP/1.1: with `portal-java.service.useHttp2=true` (h2c
between the router or ingress and the portal), the requests are not traced.

The trace of a request contains the requests to Mesh, Mesh plugins and Keycloak, the page cache
lookup and the template rendering; the spans of Mesh join it. Not traced: the health checks and
metrics (`/health/live`, `/health/ready`, `/metrics`), static files (`/static/`, `/formgen/`;
`OTEL_GENTICS_PORTAL_EXCLUDED_PATH_PREFIXES` replaces this list), requests whose User-Agent
starts with `Blackbox Exporter/`, and background work such as data provider refreshes. Mesh does
not trace the requests sent for the excluded requests either; the Mesh requests of background
work appear as Mesh traces of their own.

- **Find a request:** the dashboard "CMP Portal Java", row "Requests", lists the requests.
  Filter them with the variables "User ID", "Route" and "Min. duration", e.g. route `/[*]` for
  the content pages (`[*]` matches the `*` of the route `/*`), `/GenticsImageStore/.*` or
  `/auth/.*`. With route `.*`, requests without a route are listed too.
- **Trace of a known request:** enter the response header `X-Trace-Id` in the variable
  "Trace ID".
- **Logs:** the agent sends the log events via OTLP with the trace ID of the request; "Logs for
  this span" in a trace shows them.
- **Trace everything:** set `OTEL_TRACES_SAMPLER=parentbased_always_on` in
  `portal-java.extraEnv`.
- **Metrics:** the row "Metrics" of the dashboard "CMP Portal Java" shows the requests and the
  JVM (from the agent, selected in the variable "Portal (metrics)") and the requests to Mesh
  (from the portal's own metrics, see "Portal | Java metrics" above). The row "Span metrics"
  shows rate, errors and duration of the traced requests and their steps, computed by Tempo.

The spans of the requests contain the Keycloak ID of a logged-in user (`user.id`), not the
login. Anonymous requests have none.

### Request tracing (Portal | PHP)

Portal | PHP traces the requests that reach PHP (Apache serves the static files) when your image
contains the PHP extension `opentelemetry` and the OpenTelemetry Composer packages (see the
Portal | PHP documentation, "OpenTelemetry"). The trace of a request contains the requests to
Mesh, Mesh plugins and Keycloak, cache lookups and the rendering; the spans of Mesh join it.

With telemetry on, the chart also sets (a variable in `portal-php.extraEnv` replaces it):

- `OTEL_PHP_EXCLUDED_URLS=^/api/health/,^/up$,^/up\?`: the health checks of the chart and
  Laravel's `/up` are not traced. Each comma-separated entry is a regular expression for the
  request URI and must contain neither `|` nor `,`. Adjust it when the portal runs with a
  router prefix.
- `OTEL_PHP_EXCLUDED_REQUEST_HEADERS=User-Agent: Blackbox Exporter/*`: the Blackbox probes are
  not traced.
- `OTEL_LOGS_EXPORTER=otlp`: the log records go to Loki; those of traced requests carry the
  trace ID.
- `process.command=apache2` in `OTEL_RESOURCE_ATTRIBUTES`: under mod_php the SDK would otherwise
  record the query string of the request there when `register_argc_argv` is on (the default
  without a `php.ini`), including the codes of the Keycloak login.

`OTEL_PHP_AUTOLOAD_ENABLED=true` applies to the whole pod, so console commands such as
`php artisan DataProvider:prefetch` run with `kubectl exec` are traced too. Run them with
`OTEL_SDK_DISABLED=true`.

- **Find a request:** the dashboard "CMP Portal PHP", row "Requests", lists the requests.
  Filter them with the variables "User ID", "Route" and "Min. duration". Routes have no
  leading slash, e.g. `[{]path[}]` for the content pages (route `{path}`),
  `GenticsImageStore/.*` or `auth/.*`. Requests that fail before routing have no route; they
  are listed with route `.*`.
- **Trace of a known request:** enter the response header `X-Trace-Id` in the variable
  "Trace ID".
- **Logs:** "Logs for this span" in a trace shows the log records of the request.
- **Metrics:** with `portal-php.otel.metricsEnabled=true`, the row "Metrics" of the dashboard
  "CMP Portal PHP" shows the requests, the requests to Mesh, the caches and the rendering of
  views (selected in the variable "Portal (metrics)"). The row "Span metrics" shows rate,
  errors and duration of the traced requests and their steps, computed by Tempo, also without
  `metricsEnabled`.

The spans of the requests contain the Keycloak ID of a logged-in user (`user.id`), not the
login. Anonymous requests have none.

## Generated credentials

On plain `helm install`, these secrets are generated once (random) and reused on upgrades:

| Secret | Key | Bring-your-own value |
|---|---|---|
| `<release>-mariadb` (root password) | `root-password` | `mariadb.auth.existingSecret` |
| `<release>-cms-db` (CMS DB user) | `password` | `cms.database.passwordSecret` |
| `<release>-mesh-db` (Mesh DB user) | `password` | `mesh.database.passwordSecret` |
| `<release>-cms` (CMS node user) | `node-user-password` | `cms.cms.nodeUserPasswordSecret` |
| `<release>-mesh-admin` (Mesh admin) | `password` | `mesh.initialAdminPassword.existingSecret` |
| `<release>-mesh-mcp-server-auth` (MCP bearer token, only when `mesh.mcpServer.enabled` with http transport) | `MCP_AUTH_TOKEN` | `mesh.mcpServer.transport.auth.existingSecret` |
| `<release>-mesh-secret` (Mesh API key for the portals — secret rendered empty by Helm, key patched in by the apikey Job when `mesh.generateApiKey=true`) | `apikey` | `portal-java.mesh.secretName` / `portal-php.mesh.secretName` |

When a bring-your-own value is set, the chart does **not** create that secret; your secret
must exist in the release namespace with the key listed above.

## Deploying with Argo CD

The generated credentials above use Helm's `lookup` function, which returns nothing when
Argo CD renders the chart (it uses `helm template` without cluster access). Without
countermeasures every sync would regenerate the random passwords: the app stays
permanently OutOfSync and credentials rotate under the running pods.

### Recommended: bring your own secrets

Set **all five** bring-your-own values from the table above (e.g. backed by
External Secrets Operator, Sealed Secrets, or SOPS). The rendered manifests are then fully
deterministic — verify with two identical `helm template` runs.

```yaml
# Application values example
mariadb:
  auth:
    existingSecret: cmp-mariadb-root
cms:
  database:
    passwordSecret: cmp-cms-db
  cms:
    nodeUserPasswordSecret: cmp-cms-node
mesh:
  database:
    passwordSecret: cmp-mesh-db
  initialAdminPassword:
    existingSecret: cmp-mesh-admin
```

### Fallback: keep chart-generated passwords

If you accept chart-generated passwords, tell Argo CD to ignore (and not overwrite)
Secret data:

```yaml
# Application spec
syncPolicy:
  syncOptions:
    - RespectIgnoreDifferences=true
ignoreDifferences:
  - kind: Secret
    jsonPointers:
      - /data
```

With `RespectIgnoreDifferences=true` the first sync creates the random passwords and later
syncs never overwrite them. Note this ignores data diffs on **all** Secrets of the app.

### Helm hooks under Argo CD

The db-init job (Helm `post-install` hook) runs as an Argo CD **PostSync** hook on
*every* sync. It is idempotent (`CREATE ... IF NOT EXISTS`) — do not remove those guards.

### The Mesh API-key job under Argo CD

The apikey job (`mesh.generateApiKey=true`) is deliberately a **plain Job**, not a Helm
hook — a PostSync hook would deadlock (Argo waits for the portals to be healthy before
PostSync, while the portals wait for the job's key). The job is deterministic and
idempotent: it exits immediately when the key is already present. After the
`ttlSecondsAfterFinished` cleanup Argo re-creates it on the next sync, where it no-ops.

⚠️ The `<release>-mesh-secret` secret is rendered **empty** by the chart while the live
object carries the patched-in key — with auto-sync + `selfHeal` Argo would revert (wipe)
it. Use the Secret `ignoreDifferences` recipe above, or bring your own secret via
`portal-*.mesh.secretName` and leave `mesh.generateApiKey` off.

## Uninstall & data retention

All PersistentVolumeClaims (MariaDB data, CMS data/cache/backup, Mesh shared/snapshots,
Portal shared) are annotated with `helm.sh/resource-policy: keep` and
`argocd.argoproj.io/sync-options: Delete=false` by default. **`helm uninstall` (or
deleting the Argo CD Application) keeps all data volumes** — an accidental uninstall is
not a data-loss event.

```bash
helm uninstall <release>              # workloads gone, volumes kept
```

For throwaway/test installs where uninstall should delete the volumes too:

```bash
helm install t . --set global.persistence.keepOnUninstall=false ...
helm uninstall t                      # everything gone, including PVCs
```

Per-component override (wins over the global switch): set `keepOnUninstall` in the
component's persistence section — `mariadb.persistence.keepOnUninstall`,
`cms.cms.persistence.keepOnUninstall` (governs all CMS volumes),
`mesh.persistence.keepOnUninstall`, `portal-java.persistence.keepOnUninstall`.
Note the flag is baked into the applied manifests: to change it on a running release,
`helm upgrade` with the new value first, then uninstall.

Reinstalling under the same release name re-uses the kept volumes (PVC names are
release-derived; if Helm refuses to adopt an existing PVC, reference it explicitly via
the corresponding `persistence.*.existingClaim` value).

To **permanently delete all CMP data** after uninstalling:

```bash
kubectl delete pvc -l app.kubernetes.io/instance=<release>
```
