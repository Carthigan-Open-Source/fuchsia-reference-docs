[TOC]

# fuchsia.logger


## **PROTOCOLS**

## Log {#Log}
*Defined in [fuchsia.logger/logger.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#67)*

<p>Interface for LogListenerSafe to register to listen to logs.</p>

### Listen {#Listen}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListener'>LogListener</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



### DumpLogs {#DumpLogs}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListener'>LogListener</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



### ListenSafe {#ListenSafe}

<p>Listens to new log entries by calling Log() on <code>log_listener</code>. A null <code>options</code> indicates no
filtering is requested.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListenerSafe'>LogListenerSafe</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



### DumpLogsSafe {#DumpLogsSafe}

<p>Dumps all cached logs by calling LogMany() followed by Done() on <code>log_listener</code>.
A null <code>options</code> indicates no filtering is requested.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListenerSafe'>LogListenerSafe</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



## LogSink {#LogSink}
*Defined in [fuchsia.logger/logger.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#87)*

<p>Drains a program's logs.</p>

### Connect {#Connect}

<p>Send this socket to be drained.</p>
<p>See //zircon/system/ulib/syslog/include/syslog/wire_format.h for what is expected to be
received over the socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



### ConnectStructured {#ConnectStructured}

<p>Send this socket to be drained, using the structured logs format.</p>
<p>See //docs/development/logs/encodings.md for what is expected to be recieved over the
socket.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



## LogListener {#LogListener}
*Defined in [fuchsia.logger/logger.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#107)*

<p>Included temporarily for backwards compatiblity. Use <code>LogListenerSafe</code>.</p>

### Log {#Log}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code><a class='link' href='#LogMessage'>LogMessage</a></code>
            </td>
        </tr></table>



### LogMany {#LogMany}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LogMessage'>LogMessage</a>&gt;</code>
            </td>
        </tr></table>



### Done {#Done}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## LogListenerSafe {#LogListenerSafe}
*Defined in [fuchsia.logger/logger.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#114)*

<p>A listener who will notify the <code>Log</code> of the receipt of each message.</p>

### Log {#Log}

<p>Called for single messages.</p>
<p>The return value is used for flow control, and implementers should acknowledge receipt of
each message in order to continue receiving future messages.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code><a class='link' href='#LogMessage'>LogMessage</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### LogMany {#LogMany}

<p>Called when serving cached logs.</p>
<p>Max logs size per call is <code>MAX_LOG_MANY_SIZE_BYTES</code> bytes.</p>
<p>The return value is used for flow control, and implementers should acknowledge receipt of
each batch in order to continue receiving future messages.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LogMessage'>LogMessage</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Done {#Done}

<p>Called when this listener was passed to <code>DumpLogsSafe()</code> and all cached logs have been sent.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### LogFilterOptions {#LogFilterOptions}
*Defined in [fuchsia.logger/logger.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>filter_by_pid</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>pid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>filter_by_tid</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>tid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>verbosity</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>If more than zero, logs would be filtered based on verbosity and
<code>min_severity</code> would be ignored.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>min_severity</code></td>
            <td>
                <code><a class='link' href='#LogLevelFilter'>LogLevelFilter</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>tags</code></td>
            <td>
                <code>vector&lt;string&gt;[5]</code>
            </td>
            <td><p>If non-empty, return all messages which contain at least one specified
tag.  If empty, messages will not be filtered by tag.
Passed tags should not be more than <code>MAX_TAG_LEN_BYTES</code> bytes in length
and max tags can be <code>MAX_TAGS</code>.
Listener would be discarded if the limit is not followed.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### LogMessage {#LogMessage}
*Defined in [fuchsia.logger/logger.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>pid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>tid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>https://fuchsia.dev/fuchsia-src/reference/syscalls/clock_get_monotonic.md</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>severity</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>dropped_logs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>See //zircon/system/ulib/syslog/include/syslog/wire_format.h. As messages
can be served out of order, this should only be logged if more than last
count.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>tags</code></td>
            <td>
                <code>vector&lt;string&gt;[5]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>msg</code></td>
            <td>
                <code>string[2032]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### LogLevelFilter {#LogLevelFilter}
Type: <code>int8</code>

*Defined in [fuchsia.logger/logger.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NONE</code></td>
            <td><code>-1</code></td>
            <td></td>
        </tr><tr>
            <td><code>INFO</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>WARN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>FATAL</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_TAGS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#18">MAX_TAGS</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max number of tags that can be passed to filter by listener.</p>
</td>
        </tr>
    <tr id="MAX_TAG_LEN_BYTES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#21">MAX_TAG_LEN_BYTES</a></td>
            <td>
                    <code>63</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max tag length that can be passed to filter by listener.</p>
</td>
        </tr>
    <tr id="MAX_TAGS_PER_LOG_MESSAGE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#45">MAX_TAGS_PER_LOG_MESSAGE</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max tags that will be attached to a LogMessage.</p>
</td>
        </tr>
    <tr id="MAX_DATAGRAM_LEN_BYTES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#48">MAX_DATAGRAM_LEN_BYTES</a></td>
            <td>
                    <code>2032</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Max byte size for message payload.</p>
</td>
        </tr>
    <tr id="MAX_LOG_MANY_SIZE_BYTES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-logger/logger.fidl#103">MAX_LOG_MANY_SIZE_BYTES</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Max log bytes per call to a listener.</p>
</td>
        </tr>
    
</table>



