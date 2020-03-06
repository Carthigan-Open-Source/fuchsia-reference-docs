[TOC]

# fuchsia.legacymetrics


## **PROTOCOLS**

## MetricsRecorder {#MetricsRecorder}
*Defined in [fuchsia.legacymetrics/metrics_recorder.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.legacymetrics/metrics_recorder.fidl#12)*

<p>Accepts metrics events and uploads them to UMA servers for analysis. Metrics
events are batched and uploaded at a regular interval. For similar behavior,
see Chromium's MetricsService:
https://chromium.googlesource.com/chromium/src.git/+/refs/heads/master/components/metrics/metrics_service.cc</p>

### Record {#Record}

<p>Processes and enqueues a batch of events for upload.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Event'>Event</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### HistogramSample {#HistogramSample}
*Defined in [fuchsia.legacymetrics/event.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.legacymetrics/event.fidl#28)*

<p>A sample to add to a collected histogram. See
https://chromium.googlesource.com/chromium/src.git/+/HEAD/tools/metrics/histograms/README.md</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#HistogramInfo'>HistogramInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### HistogramType {#HistogramType}
Type: <code>uint32</code>

*Defined in [fuchsia.legacymetrics/event.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.legacymetrics/event.fidl#56)*

<p>See Chromium Histogram documentation for more info:
https://cs.chromium.org/chromium/src/base/metrics/histogram.h</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>EXPONENTIAL</code></td>
            <td><code>0</code></td>
            <td><p>Bucket ranges increase exponentially.</p>
</td>
        </tr><tr>
            <td><code>LINEAR</code></td>
            <td><code>1</code></td>
            <td><p>Bucket ranges are identical and evenly spaced.</p>
</td>
        </tr><tr>
            <td><code>ENUM</code></td>
            <td><code>2</code></td>
            <td><p>Counts enumerated values (e.g. connection error codes).</p>
</td>
        </tr></table>



## **TABLES**

### UserActionEvent {#UserActionEvent}


*Defined in [fuchsia.legacymetrics/event.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.legacymetrics/event.fidl#18)*

<p>Event that occurs in response to a user action. See
https://chromium.googlesource.com/chromium/src.git/+/HEAD/tools/metrics/actions/README.md</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Required timestamp of the event occurrence. See TimeTicks in
https://cs.chromium.org/chromium/src/base/time/time.h</p>
</td>
        </tr></table>

### HistogramInfo {#HistogramInfo}


*Defined in [fuchsia.legacymetrics/event.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.legacymetrics/event.fidl#34)*

<p>Descriptor that identifies a histogram.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Required histogram identifier. See these guidelines for more info:
https://chromium.googlesource.com/chromium/src.git/+/HEAD/tools/metrics/histograms/README.md#naming-your-histogram</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#HistogramType'>HistogramType</a></code>
            </td>
            <td><p>Describes the structure of the histogram. Defaults to EXPONENTIAL when
empty.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>min</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The (inclusive) minimum and maximum values for the entire histogram,
respectively. Required for all histogram types except ENUM, where
they can be inferred from <code>num_buckets</code>.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>max</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>num_buckets</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>num_buckets</code> describes the number of buckets in the entire histogram.
Required for all histogram types.</p>
</td>
        </tr></table>

### ImplementationDefinedEvent {#ImplementationDefinedEvent}


*Defined in [fuchsia.legacymetrics/event.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.legacymetrics/event.fidl#69)*

<p>A custom event defined by the MetricsRecorder service. Refer to your
MetricsRecorder implementation for more details on the payload structure.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Custom binary payload whose structure is defined by the MetricsRecorder
implementation. For example, it can represent a custom event protocol
buffer serialized to its wire format.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Event identifier required if it's not already included in binary <code>data</code>.
This field takes precedence over any equivalent name included in binary
<code>data</code>, if both are provided.</p>
</td>
        </tr></table>



## **UNIONS**

### Event {#Event}
*Defined in [fuchsia.legacymetrics/event.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.legacymetrics/event.fidl#10)*

<p>A single metric event to be recorded and sent to the UMA backend.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>user_action_event</code></td>
            <td>
                <code><a class='link' href='#UserActionEvent'>UserActionEvent</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>histogram_sample</code></td>
            <td>
                <code><a class='link' href='#HistogramSample'>HistogramSample</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>impl_defined_event</code></td>
            <td>
                <code><a class='link' href='#ImplementationDefinedEvent'>ImplementationDefinedEvent</a></code>
            </td>
            <td></td>
        </tr></table>









