<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.cobalt.test



## **PROTOCOLS**

## LoggerQuerier {#LoggerQuerier}
*Defined in [fuchsia.cobalt.test/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt.test/query.test.fidl;l=31)*

<p>LoggerQuerier provides a way to query mock cobalt services to check that
clients of cobalt are logging events as expected.</p>


### ResetLogger {#LoggerQuerier.ResetLogger}

<p>Clear all logged events by logging <code>method</code> for the logger with the
given <code>project_id</code>.</p>
<p>This is a no-op if a logger for the given <code>project_id</code> does not exist.
Notably, it does <em>not</em> create a new logger with <code>project_id</code> if one
does not already exist.</p>


#### Request {#LoggerQuerier.ResetLogger_Request}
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



### WatchLogs {#LoggerQuerier.WatchLogs}

<p>Returns the <em>first</em> N events that were logged for the logger with the
given <code>project_id</code> and a <code>more</code> flag indicating whether there were
more than N events logged. There is no way to retrieve events logged
after the first N events.</p>
<p>Returns an error if a Logger for the given <code>project_id</code> has not been
created through a request to the LoggerFactory protocol.</p>
<p>Repeated calls to WatchLogs for a given LogMethod will block until new
events are logged with that method, enabling tests to synchronize
without sleeps or timeouts.</p>
<p><b>DEPRECATED </b>- use WatchLogs2</p>

#### Request {#LoggerQuerier.WatchLogs_Request}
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


#### Response {#LoggerQuerier.WatchLogs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LoggerQuerier_WatchLogs_Result'>LoggerQuerier_WatchLogs_Result</a></code>
            </td>
        </tr></table>

### WatchLogs2 {#LoggerQuerier.WatchLogs2}

<p>Returns the <em>first</em> N events that were logged for the logger with the
given <code>project_id</code> and a <code>more</code> flag indicating whether there were
more than N events logged. There is no way to retrieve events logged
after the first N events.</p>
<p>Will hang until at least one cobalt metric is recorded for the given
<code>project_id</code> and <code>method</code>.</p>
<p>Repeated calls to WatchLogs for a given LogMethod will block until new
events are logged with that method, enabling tests to synchronize
without sleeps or timeouts.</p>


#### Request {#LoggerQuerier.WatchLogs2_Request}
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


#### Response {#LoggerQuerier.WatchLogs2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.cobalt/'>fuchsia.cobalt</a>/<a class='link' href='../fuchsia.cobalt/#CobaltEvent'>CobaltEvent</a>&gt;[64]</code>
            </td>
        </tr><tr>
            <td><code>more</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## **STRUCTS**

### LoggerQuerier_WatchLogs_Response  {#LoggerQuerier_WatchLogs_Response data-text="LoggerQuerier_WatchLogs_Response"}
*Defined in [fuchsia.cobalt.test/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt.test/query.test.fidl;l=67)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LoggerQuerier_WatchLogs_Response.events">
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.cobalt/'>fuchsia.cobalt</a>/<a class='link' href='../fuchsia.cobalt/#CobaltEvent'>CobaltEvent</a>&gt;[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LoggerQuerier_WatchLogs_Response.more">
            <td><code>more</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### LogMethod [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LogMethod}
Type: <code>uint32</code>

*Defined in [fuchsia.cobalt.test/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt.test/query.test.fidl;l=12)*

<p>This is currently not exhaustive.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LogMethod.LOG_EVENT">
            <td><code>LOG_EVENT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_EVENT_COUNT">
            <td><code>LOG_EVENT_COUNT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_ELAPSED_TIME">
            <td><code>LOG_ELAPSED_TIME</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_FRAME_RATE">
            <td><code>LOG_FRAME_RATE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_MEMORY_USAGE">
            <td><code>LOG_MEMORY_USAGE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_INT_HISTOGRAM">
            <td><code>LOG_INT_HISTOGRAM</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_COBALT_EVENT">
            <td><code>LOG_COBALT_EVENT</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="LogMethod.LOG_COBALT_EVENTS">
            <td><code>LOG_COBALT_EVENTS</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr></table>

### QueryError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#QueryError}
Type: <code>uint32</code>

*Defined in [fuchsia.cobalt.test/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt.test/query.test.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="QueryError.LOGGER_NOT_FOUND">
            <td><code>LOGGER_NOT_FOUND</code></td>
            <td><code>0</code></td>
            <td><p>The logger required to complete the current query could not be found.</p>

</td>
        </tr></table>





## **UNIONS**

### LoggerQuerier_WatchLogs_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LoggerQuerier_WatchLogs_Result data-text="LoggerQuerier_WatchLogs_Result"}
*Defined in [fuchsia.cobalt.test/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt.test/query.test.fidl;l=67)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="LoggerQuerier_WatchLogs_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LoggerQuerier_WatchLogs_Response'>LoggerQuerier_WatchLogs_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LoggerQuerier_WatchLogs_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#QueryError'>QueryError</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_QUERY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt.test/query.test.fidl;l=9">MAX_QUERY_LENGTH</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Maximum number of events returned by a query.</p>

</td>
        </tr>
    
</table>



