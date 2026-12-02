# JMeter Performance Testing Demo

A small, beginner-friendly Apache JMeter project for practicing a basic performance test and learning how to read its results. It targets the public [k6 demo site](https://test.k6.io), not a production service.

The demo currently redirects to Grafana's QuickPizza demo. The test plan follows redirects and makes only lightweight GET requests to the home page and two static assets. Keep the included load profile as-is unless you have permission to use a different target.

## What this project does

- Runs 3 virtual users for 30 seconds, with a 3-second ramp-up.
- Sends GET requests to `/`, `/images/pizza.png`, and `/favicon.ico`.
- Waits 1 second between requests from each virtual user.
- Fails a sample if its final HTTP response code is not `200`.
- Creates a JMeter `.jtl` results file and an HTML dashboard in ignored output folders.

This is a gentle practice run, not a capacity benchmark. The demo is public and shared: do not increase the load or run tests repeatedly at high volume.

## Prerequisites

1. Install a Java runtime supported by your JMeter version. For Apache JMeter 5.6.x, Java 8 or later is required.
2. Download and unpack Apache JMeter 5.6.3 or later from the [official Apache JMeter download page](https://jmeter.apache.org/download_jmeter.cgi).
3. Add JMeter's `bin` directory to your `PATH`, or use the full path to `jmeter.bat`.

Check that both tools are available in PowerShell:

```powershell
java -version
jmeter --version
```

If `jmeter` is not recognized, add the directory containing `jmeter.bat` to the current PowerShell session's `PATH` (adjust the folder to match where you unpacked JMeter):

```powershell
$env:Path += ";C:\tools\apache-jmeter-5.6.3\bin"
jmeter --version
```

## Run the test and create an HTML dashboard

From the repository root in PowerShell, run:

```powershell
$run = Get-Date -Format "yyyyMMdd-HHmmss"
New-Item -ItemType Directory -Force .\results | Out-Null
jmeter -n -t .\jmeter\portfolio-smoke-test.jmx -l ".\results\smoke-$run.jtl" -e -o ".\reports\html-$run"
if ($LASTEXITCODE -ne 0) { throw "JMeter failed with exit code $LASTEXITCODE." }
```

The timestamp gives each run its own results and report paths. When JMeter finishes, open the generated report's `index.html` in a browser; for example:

```powershell
Invoke-Item ".\reports\html-$run\index.html"
```

JMeter's `-n` option runs without the GUI, `-l` writes the sample results, and `-e -o` generates the HTML dashboard. The report output directory must not already exist. The `/results/` and `/reports/` folders are ignored by Git so generated data is not committed.

To inspect or edit the test plan in JMeter's GUI, open `jmeter\portfolio-smoke-test.jmx`. Run the test from the command line for the most reliable report generation.

## Reading the main metrics

- **Response time:** Time taken for a request to receive a response, usually shown in milliseconds. Review the median and 90th/95th percentile as well as the average; a few slow requests can be hidden by an average.
- **Throughput:** How many requests completed per second (or another displayed time unit). It depends on the number of users, ramp-up, timer, and duration; compare runs only when those settings and the target are the same.
- **Error percentage:** The share of samples that failed, including non-200 response-code assertion failures. A low response time is not useful if requests are failing.

This small run is for learning the workflow, not for drawing capacity conclusions. Results can vary with network conditions and the shared demo service. Do not treat one run as a service-level guarantee.

## Record your actual results

After running the test, copy the dashboard values into your own notes or fill in this table. Keep it blank until you have run the test; no benchmark measurements are included in this repository.

| Run date/time | JMeter / Java version | Users / ramp-up / duration | Error % | Average response time | 90th / 95th percentile | Throughput | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

## Project files

```text
.
├── .gitignore
├── README.md
└── jmeter
    └── portfolio-smoke-test.jmx
```
