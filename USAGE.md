# Trace your own services with NexusTrace

Follow a request from a caller to a dependency. Check which service reported a failure, whether a retry succeeded and how much time the attempts took.

[Download and verify v1.15.0-beta.1](https://github.com/arkarjinz/NexusTrace-Releases#choose-a-download) · [Evaluation terms](https://github.com/arkarjinz/NexusTrace-Releases#evaluation-terms)

**Use a local development environment and synthetic requests.** This beta is for evaluation only. Keep endpoints, traces and reports private. They can contain identifiers, headers and database statements. Use a fresh shell without production credentials or exporter headers.

| I want to… | Start here |
| --- | --- |
| See what a recovered retry looks like | [Check the sample](#check-the-sample) |
| Trace a running application | [Choose the services](#choose-the-services) |
| Try a second service without building one | [Add a Python caller](#add-a-python-caller) |
| Read an export or look up a trace in Jaeger or Tempo | [Inspect a request](#inspect-a-request) |
| Understand a live alert | [Read live incidents](#read-live-incidents) |
| Find out why a service is missing | [Troubleshooting](#troubleshooting) |

## Check the sample

Extract the entire package into a new private folder. For the Mac disk image, copy the NexusTrace folder out first. Open a terminal there. NexusTrace runs without Java, a model or a database. Your application still needs its own runtime.

On macOS and Linux, run the following commands. In PowerShell, replace `./nexustrace` with `.\nexustrace.exe` throughout.

```sh
./nexustrace doctor --json
./nexustrace traces list harbor.pb
./nexustrace traces show harbor.pb --trace-id 48000000000000000000000000000042
```

Look for `offlineReady` set to `true` and three requests. The **104 ms** request is worth opening even though it succeeded.

| Evidence | What you can conclude |
| --- | --- |
| `tide-feed` returned HTTP 503 | The dependency reported a failure. Its underlying cause still needs investigation. |
| `harbor-board` linked client attempt `…04` to `…02` | One original call led to two attempts, or 2× the calls for that operation. |
| The second attempt took 26 ms and returned HTTP 200 | The request recovered. The 50 ms gap before the retry could include backoff or other waits. |
| A different request lacks its root span | The outcome stays `UNKNOWN` even with successful child spans. |

## Choose the services

Suppose a browser calls `orders`, which calls `inventory`. Start with both services on one machine.

```text
Request     curl  →  orders (server → client)  →  inventory (server)
Telemetry            orders  ────┐
                     inventory ──┴──→  NexusTrace on 127.0.0.1
```

Instrument the entry point, the component that makes or retries the outgoing call, and the receiving dependency. Include any gateway in between. For database calls, enable database client instrumentation in the calling service. Keep statements and parameters free of sensitive data.

Each service needs a stable name. Replicas share that name and have distinct instance IDs. Both processes export spans to the **same NexusTrace URL**. Separately, the HTTP client injects [W3C trace context](https://opentelemetry.io/docs/concepts/context-propagation/) into the request and the server extracts it. That is how both services get the same trace ID. Exporting to one receiver alone cannot join two traces.

Prepare your application and any instrumentation before starting a timed capture.

## Start a receiver

In **terminal A**, choose one mode. Use fresh file names. Opening existing history can upgrade it immediately, so keep a backup if you need to roll back.

### Live monitoring on all platforms

Use this mode for alerts, incident groups and baselines. It saves summaries. Keep a separate trace export or backend if you need the individual spans later. The 100 ms threshold below is just for this example.

```sh
./nexustrace traces watch --history incidents.json --baseline baseline.json --latency-ms 100
```

Windows PowerShell users can run this directly in a private local NTFS folder.

```powershell
.\nexustrace.exe traces watch --history incidents.json --baseline baseline.json --latency-ms 100
```

### Timed capture on macOS and Linux

Use this mode for a detailed timeline. Run these commands in the same shell so `$WORK` remains available. This beta needs a local POSIX filesystem with private permissions, hard links and directory sync.

```sh
WORK=$(mktemp -d)
printf 'Capture folder: %s\n' "$WORK"
./nexustrace traces capture --seconds 120 --save-otlp "$WORK/session.pb"
```

Start your app and send a few requests within the two minutes. Stay within 128 batches, 8 MiB of framed data, 10,000 span deliveries and 512 traces. Let the timer finish and check that the save succeeded. Use a new filename for every capture. An interrupted or invalid capture fails. Windows users can [inspect an existing export](#inspect-a-request) or use live monitoring.

**In either mode**, look for `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=` in terminal A. Copy only the full URL after the equals sign, including its private path and final `/v1/traces`. It changes on every start. Keep terminal A open.

## Connect your application

In **terminal B**, open the application folder. Use the following settings for an app with OpenTelemetry instrumentation. Paste the URL when prompted, then run the remaining commands. Repeat in a separate terminal for `inventory`, changing the name to `inventory` and the instance ID to `inventory-1`.

### macOS and Linux

```sh
printf 'Paste the NexusTrace URL and press Return\n'
read -r OTEL_EXPORTER_OTLP_TRACES_ENDPOINT
```

```sh
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT
export OTEL_SERVICE_NAME=orders
export OTEL_RESOURCE_ATTRIBUTES=service.instance.id=orders-1
export OTEL_TRACES_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf
export OTEL_BSP_SCHEDULE_DELAY=200
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

### Windows PowerShell

```powershell
$env:OTEL_EXPORTER_OTLP_TRACES_ENDPOINT = Read-Host 'Paste the NexusTrace URL'
$env:OTEL_SERVICE_NAME = 'orders'
$env:OTEL_RESOURCE_ATTRIBUTES = 'service.instance.id=orders-1'
$env:OTEL_TRACES_EXPORTER = 'otlp'
$env:OTEL_EXPORTER_OTLP_TRACES_PROTOCOL = 'http/protobuf'
$env:OTEL_BSP_SCHEDULE_DELAY = '200'
$env:OTEL_METRICS_EXPORTER = 'none'
$env:OTEL_LOGS_EXPORTER = 'none'
```

### Start the instrumented process

Environment variables configure an exporter. Your application needs an agent or SDK to create spans. Start it from the shell you just configured.

- **Java or Spring Boot** — If you have no tracing yet, download the [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/getting-started/). Put the agent beside your app JAR and substitute the real JAR name below. Skip the extra agent if your app already instruments the same calls.
- **C# and .NET** — Enable incoming ASP.NET Core and outgoing HttpClient instrumentation. Configure the [OTLP trace exporter](https://opentelemetry.io/docs/languages/dotnet/exporters/) for `OtlpExportProtocol.HttpProtobuf`.
- **C++** — Use the [OTLP HTTP exporter](https://opentelemetry.io/docs/languages/cpp/exporters/) with `OtlpHttpExporterOptions`. Instrument client and server operations and propagate context across them.
- **Other SDKs** — If your exporter ignores [OpenTelemetry environment variables](https://opentelemetry.io/docs/specs/otel/protocol/exporter/), set the same full trace URL and binary HTTP/protobuf protocol in its configuration. Avoid adding a second `/v1/traces`.

```sh
java -javaagent:./opentelemetry-javaagent.jar -jar ./orders.jar
```

```powershell
java "-javaagent:.\opentelemetry-javaagent.jar" -jar .\orders.jar
```

In **terminal C**, call a safe local route that reaches your dependency. Replace the example address with your **application** URL. The private NexusTrace URL is only for the exporter.

```sh
curl --noproxy '*' -i http://127.0.0.1:8080/orders/1
```

```powershell
curl.exe --noproxy '*' -i http://127.0.0.1:8080/orders/1
```

Try an existing test record and a missing one. Let the exporter flush. Stop the application gracefully before closing the receiver. Now [inspect your capture](#inspect-a-request) or [check live incidents](#read-live-incidents). A fast successful request can be silent in live mode.

## Add a Python caller

Already have one HTTP service? This optional caller creates a second service called `test-caller`. It prints the trace ID so you can find the exact request. Use a local, instrumented server with a safe GET route. For this exercise, a timed capture or a trace export lets you see both sides.

<details>
<summary>Set up and run the caller with Python and HTTPX</summary>

In a separate test folder, create a Python virtual environment before starting the receiver. Use `python3 -m venv .venv` on macOS or Linux, or `py -m venv .venv` on Windows. Install the packages with the environment’s Python. On macOS and Linux, run the following command.

```sh
.venv/bin/python -m pip install httpx==0.28.1 opentelemetry-sdk==1.46.1 opentelemetry-instrumentation-httpx==0.67b1 opentelemetry-exporter-otlp-proto-http==1.46.1
```

On Windows, use this PowerShell command to install the same dependencies.

```powershell
.\.venv\Scripts\python.exe -m pip install httpx==0.28.1 opentelemetry-sdk==1.46.1 opentelemetry-instrumentation-httpx==0.67b1 opentelemetry-exporter-otlp-proto-http==1.46.1
```

Save the following as `caller.py`. The [HTTPX instrumentation](https://opentelemetry-python-contrib.readthedocs.io/en/latest/instrumentation/httpx/httpx.html) creates the outgoing client span and passes the trace context to your service.

```python
import os
import sys
from urllib.parse import urlsplit

import httpx
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor

endpoint = os.environ["OTEL_EXPORTER_OTLP_TRACES_ENDPOINT"]
target = sys.argv[1]
for url in (endpoint, target):
    parsed = urlsplit(url)
    if parsed.scheme != "http" or parsed.hostname != "127.0.0.1":
        raise SystemExit("Use local HTTP URLs on 127.0.0.1 for this example.")

provider = TracerProvider(resource=Resource.create({
    "service.name": "test-caller",
    "service.instance.id": "caller-1",
}))
provider.add_span_processor(SimpleSpanProcessor(OTLPSpanExporter(endpoint=endpoint)))
try:
    with httpx.Client(trust_env=False, timeout=10) as client:
        HTTPXClientInstrumentor.instrument_client(client, tracer_provider=provider)
        with provider.get_tracer("demo").start_as_current_span("test request") as root:
            response = client.get(target)
            print("Trace ID", format(root.get_span_context().trace_id, "032x"))
            print("HTTP", response.status_code)
            root.set_status(trace.StatusCode.OK if response.is_success else trace.StatusCode.ERROR)
finally:
    provider.shutdown()
```

With the receiver and application running, paste the same private receiver URL when prompted. Run the last line separately, replacing the example route with your app's route.

```sh
printf 'Paste the NexusTrace URL and press Return\n'
read -r OTEL_EXPORTER_OTLP_TRACES_ENDPOINT
```

```sh
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT
.venv/bin/python caller.py http://127.0.0.1:8080/orders/1
```

```powershell
$env:OTEL_EXPORTER_OTLP_TRACES_ENDPOINT = Read-Host 'Paste the NexusTrace URL'
.\.venv\Scripts\python.exe caller.py http://127.0.0.1:8080/orders/1
```

Keep the printed trace ID. In a saved export, the matching row should include `test-caller` and the target service. In our local Spring PetClinic example, `/owners/1` returned HTTP 200 and `/owners/99999` returned HTTP 500. Both traces contained the caller and `petclinic`. Your app's routes and status codes will differ.

</details>

## Inspect a request

After a successful capture, return to terminal A. For an existing export, replace `"$WORK/session.pb"` with your own file path. NexusTrace reads OTLP JSON, JSONL, protobuf and Collector files, including gzip, plus saved Jaeger v3 and Tempo v2 trace responses.

```sh
./nexustrace traces list "$WORK/session.pb"
```

Find the row with your service names or the ID from the caller. Copy its full 32-character trace ID. Run the prompt first and paste the ID, then run `show`.

```sh
printf 'Paste the trace ID and press Return\n'
read -r TRACE_ID
```

```sh
./nexustrace traces show "$WORK/session.pb" --trace-id "$TRACE_ID"
```

On Windows, put your export in the current folder and use its actual file name.

```powershell
.\nexustrace.exe traces list .\session.pb
$TRACE_ID = Read-Host 'Paste the trace ID'
.\nexustrace.exe traces show .\session.pb --trace-id $TRACE_ID
```

Look for both service names under one trace ID. Read the root outcome first. Find the first observed downstream failure, then follow the parent IDs from the caller's `CLIENT` span to the dependency's `SERVER` span. Check the retry links and durations. Parallel attempts can overlap. Summing them can overstate the time a user waited. A successful response alone cannot establish whether a business transaction committed.

| Next question | Example command for local files |
| --- | --- |
| Which requests need investigation? | `./nexustrace traces list session.pb --unresolved` |
| Which service should I inspect first? | `./nexustrace traces rank session.pb --trace-id "$TRACE_ID" --explain` |
| Did failures, retries or p95 change? | `./nexustrace traces compare session.pb --baseline earlier.pb` |

Use the actual file paths, such as `"$WORK/session.pb"` for a timed capture. Ranking needs a failed trace and other requests for the same root operation. Check the supporting requests before accepting a ranking. Compare uses two trace exports. The learned baseline JSON from live monitoring serves a different purpose.

**Offline viewer on macOS and Linux.** Use a fresh output directory. If you skipped capture, replace the input path with your existing export. Open `diagnosis.html` inside the new viewer folder and select `request.json`. On Windows, use `traces show` with `--json` to read a machine-readable report on stdout.

```sh
REPORTS=$(mktemp -d)
./nexustrace traces show "$WORK/session.pb" --trace-id "$TRACE_ID" --output "$REPORTS/request.json"
./nexustrace viewer "$REPORTS/viewer"
printf 'Report folder: %s\n' "$REPORTS"
```

**Already using Jaeger or Tempo?** For one read-only lookup, use the query base URL and a known trace ID. Here is an example for a local Jaeger instance.

```sh
NEXUSTRACE_JAEGER_URL=http://127.0.0.1:16686 ./nexustrace traces show --from jaeger --trace-id "$TRACE_ID"
```

For Tempo, set `NEXUSTRACE_TEMPO_URL` and use `--from tempo`. Use HTTPS outside loopback. Keep authentication values out of URLs, commands and reports. See `./nexustrace traces show --help` for the supported authentication variables.

## Mark real retries

When you control the retry loop, create a separate `CLIENT` span for each attempt. On each actual retry, set the string attribute `nexustrace.retry_of` to the **immediately preceding client span ID**. Use 16 lowercase hexadecimal characters. In the Harbor example, attempt `5420000000000004` carries `nexustrace.retry_of = "5420000000000002"`.

Keep both attempts and their shared parent in one trace, with the same service, instance and operation. The earlier attempt must finish before the next one starts or at the same instant. Preserve both spans when sampling. Leave redirects, independent repeated calls and parallel work unmarked. NexusTrace distinguishes suspected retries from explicitly linked ones. Live retry alerts use declared retries.

## Read live incidents

When using `watch`, allow about six quiet seconds after the last new span. In a second terminal, open the same NexusTrace folder.

```sh
./nexustrace traces incidents --history incidents.json --limit 10
./nexustrace traces baselines --baseline baseline.json
./nexustrace traces anomalies --baseline baseline.json
```

If no incident appears, send the bundled sample to the **watch** URL from this folder. This also checks the receiver independently of your application. Use separate test files if you want to keep sample traffic out of your own baseline.

```sh
printf 'Paste the watch URL and press Return\n'
read -r ENDPOINT
```

```sh
curl --noproxy '*' --fail --silent --show-error -H 'Content-Type: application/x-protobuf' --data-binary @harbor.pb "$ENDPOINT"
```

```powershell
$endpoint = Read-Host 'Paste the watch URL'
curl.exe --noproxy '*' --fail --silent --show-error -H 'Content-Type: application/x-protobuf' --data-binary '@harbor.pb' $endpoint
```

An empty successful response means the receiver accepted the batch in memory. Wait for the update, then list incidents again. Look for the recovered retry. Replace `ID` below with the full **incident UUID** from the list. This is a different identifier from the trace ID.

```sh
./nexustrace traces incidents --history incidents.json --id ID
./nexustrace traces correlate --history incidents.json --id ID
```

Use correlation to compare likely initiating faults, services that amplified retries and contributors to latency. Each baseline metric needs eight usable windows per service to warm up. A warning takes at least two further windows. A quiet monitor alone cannot establish that the service is healthy.

Stop the app and let its exporter flush. If the monitor reports `RETRYING`, check disk space and permissions and wait for `CURRENT`. Then press Ctrl+C in terminal A and check the final save status. Close the test shells to discard the temporary exporter settings.

## Troubleshooting

| Symptom | Check first |
| --- | --- |
| No spans arrive | Verify that the instrumented process inherited the settings, sampling kept the trace and the exporter flushed before the timer expired. |
| Connection refused in Docker or a VM | `127.0.0.1` refers to that network namespace. Run the receiver beside the app in the same namespace or inspect a saved export. Keep the receiver private. |
| HTTP 404 or a stale URL | Copy the new full URL into the trace-specific endpoint variable and restart the app. Check for a doubled `/v1/traces`. |
| HTTP 415 | Send OTLP/HTTP binary protobuf with `Content-Type: application/x-protobuf`, uncompressed or gzip. The live receiver does not accept gRPC or JSON. |
| HTTP 503 or a rejected capture | Slow the test traffic, inspect receiver errors and retry with a smaller batch and a fresh file. Check for missing evidence before interpreting results. |
| Only one service appears | Check instrumentation on both sides, the outbound `traceparent` header, gateway forwarding and the server's context extraction. |
| Outcome stays `UNKNOWN` | Check for a missing root, incomplete export or dropped spans. Preserve the uncertainty if evidence is missing. |
| History cannot be saved | Use a private local directory with write access and filesystem support for locking, hard links and atomic replacement. Use local NTFS on Windows. |

The package includes `watch.md`, `correlate.md` and `baselines.md` for tuning and rollback. [Report a problem](https://github.com/arkarjinz/NexusTrace-Releases/issues) with your platform, version and sanitized steps. Keep private URLs, raw captures and reports out of public issues.
