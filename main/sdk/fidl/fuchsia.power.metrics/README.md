<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power.metrics

<p>This library defines a protocol for test clients to communicate with the metrics recorder,
specifying:</p>
<ul>
<li>Metrics type: e.g., temperature, CPU, GPU, network, power.</li>
<li>Test duration.</li>
<li>Sampling rate.</li>
<li>Record processed statistics: minimum, maximum, and average values.</li>
<li>Statistic processing interval (if applicable).</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 17</span></div>


## **PROTOCOLS**

## Recorder {#Recorder}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=116)*
<p>A protocol for managing on-demand metrics logging.</p>


### StartLogging {#Recorder.StartLogging}

<p>Initiates logging of specified metrics for the provided duration.
Supports concurrent logging of different metrics. Logging may be
terminated early with a call to <code>StopLogging</code>.</p>
<p>This call will fail if logging of the specified metric is already
active. For this reason, a client may wish to precede a <code>StartLogging</code>
call with a <code>StopLogging</code> call, after which the only reason for The
logger to be active would be a conflict with another client.</p>
<ul>
<li>request <code>client_id</code> String format Id of the client. Client may choose
any Id with a maximum byte size of 8 (e.g., &quot;ffxTest&quot;).</li>
<li>request <code>metrics</code> Type of the metrics to be polled and logged.</li>
<li>request <code>duration_ms</code> Duration of logging in milliseconds. After this
duration, polling and logging will cease.</li>
<li>request <code>output_samples_to_syslog</code> Toggle for outputting raw data to
syslog.</li>
<li>request <code>output_stats_to_syslog</code> Toggle for outputting any available
statistics to syslog.</li>
<li>error a [fuchsia.metrics.test/MeticsLoggerError] value indicating why
the request failed.</li>
</ul>



#### Request {#Recorder.StartLogging_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code><a class='link' href='#ClientId'>ClientId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>metrics</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Metric'>Metric</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>duration_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>output_samples_to_syslog</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>output_stats_to_syslog</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Recorder.StartLogging_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Recorder_StartLogging_Result'>Recorder_StartLogging_Result</a></code>
            </td>
        </tr>
</table>

### StartLoggingForever {#Recorder.StartLoggingForever}

<p>Initiates logging of specified metrics. Supports concurrent logging of
different metrics. Logging will only end upon a <code>StopLogging</code> call.</p>
<p><code>StartLogging</code> should be preferred for usage in automated tests to
ensure that logging terminates even if the test crashes.</p>
<ul>
<li>request <code>client_id</code> String format Id of the client. Client may choose
any Id with a maximum byte size of 8 (e.g., &quot;ffxTest&quot;).</li>
<li>request <code>metrics</code> Type of the metrics to be polled and logged.</li>
<li>request <code>output_samples_to_syslog</code> Toggle for outputting raw data to
syslog.</li>
<li>request <code>output_stats_to_syslog</code> Toggle for outputting any available
statistics to syslog.</li>
<li>error a [fuchsia.metrics.test/RecorderError] value indicating why
the request failed.</li>
</ul>



#### Request {#Recorder.StartLoggingForever_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code><a class='link' href='#ClientId'>ClientId</a></code>
            </td>
        </tr>
        <tr>
            <td><code>metrics</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Metric'>Metric</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>output_samples_to_syslog</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
        <tr>
            <td><code>output_stats_to_syslog</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Recorder.StartLoggingForever_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Recorder_StartLoggingForever_Result'>Recorder_StartLoggingForever_Result</a></code>
            </td>
        </tr>
</table>

### StopLogging {#Recorder.StopLogging}

<p>Terminates all active logging tasks with the given client_id. It is
valid to call this method when logging is inactive.</p>
<ul>
<li>request <code>client_id</code> String format Id of the client.</li>
</ul>
<ul>
<li>response <code>status</code> A bool value indicating if existing logging was
stopped (true) or there'sno existing logging for the client.</li>
</ul>



#### Request {#Recorder.StopLogging_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_id</code></td>
            <td>
                <code><a class='link' href='#ClientId'>ClientId</a></code>
            </td>
        </tr>
</table>


#### Response {#Recorder.StopLogging_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>stopped</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CpuLoad  {#CpuLoad data-text="CpuLoad"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=76)*
<p>CPU Load metric details.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CpuLoad.interval_ms">
            <td><code>interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Length of the polling interval in milliseconds.
Must be smaller than <code>duration_ms</code> of the logging request.
Must not be smaller than 500ms if <code>output_samples_to_syslog</code> is enabled
in the logging request.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### GpuUsage  {#GpuUsage data-text="GpuUsage"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=85)*
<p>GPU Usage metric details.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="GpuUsage.interval_ms">
            <td><code>interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Length of the polling interval in milliseconds.
Must be smaller than <code>duration_ms</code> of the logging request.
Must not be smaller than 500ms if <code>output_samples_to_syslog</code> is enabled
in the logging request.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NetworkActivity  {#NetworkActivity data-text="NetworkActivity"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=94)*
<p>Network Activity metric details.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NetworkActivity.interval_ms">
            <td><code>interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Length of the polling interval in milliseconds.
Must be smaller than <code>duration_ms</code> of the logging request.
Must not be smaller than 500ms if <code>output_samples_to_syslog</code> is enabled
in the logging request.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Power  {#Power data-text="Power"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=103)*
<p>Power metric details.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Power.sampling_interval_ms">
            <td><code>sampling_interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Length of the sampling interval in milliseconds.
Must not be smaller than 500ms if <code>output_samples_to_syslog</code> is enabled
in the logging request.
Must be smaller than <code>duration_ms</code> of the logging request.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Power.statistics_args">
            <td><code>statistics_args</code></td>
            <td>
                <code><a class='link' href='#StatisticsArgs'>StatisticsArgs</a>?</code>
            </td>
            <td><p>Boxed(optional) statistics arguments. If none, statistics is disabled.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Recorder_StartLoggingForever_Response  {#Recorder_StartLoggingForever_Response data-text="Recorder_StartLoggingForever_Response"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=165)*

&lt;EMPTY&gt;

### Recorder_StartLogging_Response  {#Recorder_StartLogging_Response data-text="Recorder_StartLogging_Response"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=143)*

&lt;EMPTY&gt;

### StatisticsArgs  {#StatisticsArgs data-text="StatisticsArgs"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=53)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="StatisticsArgs.statistics_interval_ms">
            <td><code>statistics_interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Length of the interval in milliseconds for summarizing statistics (e.g.,
min, max, avg).
Must be equal to or larger than <code>sampling_interval_ms</code> in the metrics.
Must be smaller than <code>duration_ms</code> of the logging request.
Must not be smaller than 500ms if <code>output_stats_to_syslog</code> is enabled in
the logging request.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Temperature  {#Temperature data-text="Temperature"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=64)*
<p>Temperature metric details.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Temperature.sampling_interval_ms">
            <td><code>sampling_interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Length of the sampling interval in milliseconds.
Must not be smaller than 500ms if <code>output_samples_to_syslog</code> is enabled
in the logging request.
Must be smaller than <code>duration_ms</code> of the logging request.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Temperature.statistics_args">
            <td><code>statistics_args</code></td>
            <td>
                <code><a class='link' href='#StatisticsArgs'>StatisticsArgs</a>?</code>
            </td>
            <td><p>Boxed(optional) statistics arguments. If none, statistics is disabled.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### RecorderError [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RecorderError data-text="RecorderError"}
Type: <code>uint32</code>

*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=22)*
<p>Errors associated with Recorder methods.
If the request contains any of the following errors, it will fail without
affecting the existing logging tasks.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RecorderError.NO_DRIVERS">
<td><h3 id="RecorderError.NO_DRIVERS" class="add-link hide-from-toc">NO_DRIVERS</h3></td>
            <td><code>1</code></td>
            <td><p>Indicates that no driver is found for requested metric logging.</p>
</td>
        </tr>
        <tr id="RecorderError.INVALID_SAMPLING_INTERVAL">
<td><h3 id="RecorderError.INVALID_SAMPLING_INTERVAL" class="add-link hide-from-toc">INVALID_SAMPLING_INTERVAL</h3></td>
            <td><code>2</code></td>
            <td><p>Indicates that an invalid sampling interval was provided.</p>
</td>
        </tr>
        <tr id="RecorderError.ALREADY_LOGGING">
<td><h3 id="RecorderError.ALREADY_LOGGING" class="add-link hide-from-toc">ALREADY_LOGGING</h3></td>
            <td><code>3</code></td>
            <td><p>Requests to start logging will fail if logging is already active for a
given client.</p>
</td>
        </tr>
        <tr id="RecorderError.DUPLICATED_METRIC">
<td><h3 id="RecorderError.DUPLICATED_METRIC" class="add-link hide-from-toc">DUPLICATED_METRIC</h3></td>
            <td><code>4</code></td>
            <td><p>Indicates that the logging request contains duplicated metric type.</p>
</td>
        </tr>
        <tr id="RecorderError.TOO_MANY_ACTIVE_CLIENTS">
<td><h3 id="RecorderError.TOO_MANY_ACTIVE_CLIENTS" class="add-link hide-from-toc">TOO_MANY_ACTIVE_CLIENTS</h3></td>
            <td><code>5</code></td>
            <td><p>Indicates that the total number of active clients has reached the
allowed maxium (defined by <code>MAX_CONCURRENT_CLIENTS = 20</code> in
the Recorder to keep memory use bounded).</p>
</td>
        </tr>
        <tr id="RecorderError.INVALID_STATISTICS_INTERVAL">
<td><h3 id="RecorderError.INVALID_STATISTICS_INTERVAL" class="add-link hide-from-toc">INVALID_STATISTICS_INTERVAL</h3></td>
            <td><code>6</code></td>
            <td><p>Indicates that statistics is enabled and an invalid statistics interval
is provided.</p>
</td>
        </tr>
        <tr id="RecorderError.INTERNAL">
<td><h3 id="RecorderError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>7</code></td>
            <td><p>Indicates that the request failed due to an internal error.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Metric [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Metric data-text="Metric"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=45)*
<p>Metric type requested in Recorder methods.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Metric.temperature">
<td><h3 id="Metric.temperature" class="add-link hide-from-toc">1</h3></td>
            <td><code>temperature</code></td>
            <td>
                <code><a class='link' href='#Temperature'>Temperature</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Metric.cpu_load">
<td><h3 id="Metric.cpu_load" class="add-link hide-from-toc">2</h3></td>
            <td><code>cpu_load</code></td>
            <td>
                <code><a class='link' href='#CpuLoad'>CpuLoad</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Metric.power">
<td><h3 id="Metric.power" class="add-link hide-from-toc">3</h3></td>
            <td><code>power</code></td>
            <td>
                <code><a class='link' href='#Power'>Power</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Metric.gpu_usage">
<td><h3 id="Metric.gpu_usage" class="add-link hide-from-toc">4</h3></td>
            <td><code>gpu_usage</code></td>
            <td>
                <code><a class='link' href='#GpuUsage'>GpuUsage</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Metric.network_activity">
<td><h3 id="Metric.network_activity" class="add-link hide-from-toc">5</h3></td>
            <td><code>network_activity</code></td>
            <td>
                <code><a class='link' href='#NetworkActivity'>NetworkActivity</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Recorder_StartLoggingForever_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Recorder_StartLoggingForever_Result data-text="Recorder_StartLoggingForever_Result"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=165)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Recorder_StartLoggingForever_Result.response">
<td><h3 id="Recorder_StartLoggingForever_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Recorder_StartLoggingForever_Response'>Recorder_StartLoggingForever_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Recorder_StartLoggingForever_Result.err">
<td><h3 id="Recorder_StartLoggingForever_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecorderError'>RecorderError</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Recorder_StartLogging_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Recorder_StartLogging_Result data-text="Recorder_StartLogging_Result"}
*Defined in [fuchsia.power.metrics/recorder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=143)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Recorder_StartLogging_Result.response">
<td><h3 id="Recorder_StartLogging_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Recorder_StartLogging_Response'>Recorder_StartLogging_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Recorder_StartLogging_Result.err">
<td><h3 id="Recorder_StartLogging_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RecorderError'>RecorderError</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ClientId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.metrics/recorder.fidl;l=16">ClientId</a></td>
            <td>
                <code>string</code>[<code>16</code>]</td>
            <td></td>
        </tr>
</table>
