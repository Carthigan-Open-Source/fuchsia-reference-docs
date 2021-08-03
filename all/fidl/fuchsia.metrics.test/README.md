<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.metrics.test



## **PROTOCOLS**

## MetricEventLoggerQuerier {#MetricEventLoggerQuerier}
*Defined in [fuchsia.metrics.test/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.metrics.test/query.test.fidl;l=23)*

<p>LoggerQuerier provides a way to query mock metrics services to check that
clients of metrics are logging events as expected.</p>


### ResetLogger {#MetricEventLoggerQuerier.ResetLogger}

<p>Clear all logged events by logging <code>method</code> for the logger with the
given <code>project_id</code>.</p>
<p>This is a no-op if a logger for the given <code>project_id</code> does not exist.
Notably, it does <em>not</em> create a new logger with <code>project_id</code> if one
does not already exist.</p>


#### Request {#MetricEventLoggerQuerier.ResetLogger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>method</code></td>
            <td>
                <code><a class='link' href='#LogMethod'>LogMethod</a></code>
            </td>
        </tr></table>



### WatchLogs {#MetricEventLoggerQuerier.WatchLogs}

<p>Returns the <em>first</em> N events that were logged for the logger with the
given <code>project_id</code> and a <code>more</code> flag indicating whether there were
more than N events logged. There is no way to retrieve events logged
after the first N events.</p>
<p>Will hang until at least one metrics metric is recorded for the given
<code>project_id</code> and <code>method</code>.</p>
<p>Repeated calls to WatchLogs for a given LogMethod will block until new
events are logged with that method, enabling tests to synchronize
without sleeps or timeouts.</p>


#### Request {#MetricEventLoggerQuerier.WatchLogs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>method</code></td>
            <td>
                <code><a class='link' href='#LogMethod'>LogMethod</a></code>
            </td>
        </tr></table>


#### Response {#MetricEventLoggerQuerier.WatchLogs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.metrics/'>fuchsia.metrics</a>/<a class='link' href='../fuchsia.metrics/#MetricEvent'>MetricEvent</a>&gt;[64]</code>
            </td>
        </tr><tr>
            <td><code>more</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### LogMethod [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LogMethod}
Type: <code>uint32</code>

*Defined in [fuchsia.metrics.test/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.metrics.test/query.test.fidl;l=12)*

<p>This is currently not exhaustive.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LogMethod.LOG_OCCURRENCE">
            <td><code>LOG_OCCURRENCE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_INTEGER">
            <td><code>LOG_INTEGER</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_INTEGER_HISTOGRAM">
            <td><code>LOG_INTEGER_HISTOGRAM</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_STRING">
            <td><code>LOG_STRING</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_METRIC_EVENTS">
            <td><code>LOG_METRIC_EVENTS</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_QUERY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.metrics.test/query.test.fidl;l=9">MAX_QUERY_LENGTH</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of events returned by a query.</p>

</td>
        </tr>
    
</table>



