<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.exception



## **PROTOCOLS**

## Handler {#Handler}
*Defined in [fuchsia.exception/handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/handler.fidl;l=11)*

<p>Protocol meant for clients interested in handling exceptions for a
particular service.</p>


### OnException {#Handler.OnException}

<p>This exception mirrors closely the information provided by exception
channels. The design is to have clients of this API behave as closely as
possible to native exception handlers that are listening to an exception
channel.</p>
<p><code>exception</code> is an exception handle, which controls the exception's
lifetime. See exception zircon docs for more information.</p>
<p><code>info</code> represents basic exception information as provided by the
exception channel.</p>


#### Request {#Handler.OnException_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>exception</code></td>
            <td>
                <code>handle&lt;exception&gt;</code>
            </td>
        </tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ExceptionInfo'>ExceptionInfo</a></code>
            </td>
        </tr></table>


#### Response {#Handler.OnException_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## ProcessLimbo {#ProcessLimbo}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=25)*

<p>Protocol meant for clients interested in obtaining processes that are
suspended waiting for an exception handler (in limbo). This is the core
feature that enables Just In Time (JIT) debugging.</p>
<p>An example usage of this API would be having a debugger listen on limbo for
new processes. Then another component (eg. a CLI tool) could activate the
limbo, meaning that the system is now ready to capture crashing processes.
As the debugger got a notification that the limbo is now active, it can
correctly handle newly excepted processes and do its normal workflow.</p>


### AppendFilters {#ProcessLimbo.AppendFilters}

<p>Adds filters to the limbo. Filters determine what processes the limbo
will store when receiving an exception. Repeated filters will be
ignored. Filters work by &quot;filtering out&quot; processes. It means that if a
filter matches, that process won't get included.</p>
<p>Filters work by substring matching. This means that a process name has
to have the filter as a substring in order to match it. Example:</p>
<p>Filter = &quot;dev&quot;.
Process = &quot;process&quot; won't match.
Process = &quot;devcoordinator&quot; will match.</p>
<p>Adding filters is transactional: either all of them go in, or none at
all. The maximum amount of filters is determined by
<code>MAX_FILTERS_PER_CALL</code>. If the maximum is exceeded, ZX_ERR_NO_RESOURCES
is returned.</p>
<p>Changing filters have no effect on processes that are currently waiting
on an exception, but rather which future processes that will remain in
the limbo.</p>
<p>Returns ZX_ERR_UNAVAILABLE if limbo is not active.</p>


#### Request {#ProcessLimbo.AppendFilters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>filters</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>


#### Response {#ProcessLimbo.AppendFilters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_AppendFilters_Result'>ProcessLimbo_AppendFilters_Result</a></code>
            </td>
        </tr></table>

### GetFilters {#ProcessLimbo.GetFilters}

<p>Returns filters that are currently active within the limbo. If the limbo
is inactive, it will return an empty vector.</p>


#### Request {#ProcessLimbo.GetFilters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ProcessLimbo.GetFilters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>filters</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>

### ReleaseProcess {#ProcessLimbo.ReleaseProcess}

<p>Removes the process from limbo, releasing the exception. This will make
it &quot;bubble up&quot; beyond the scope of of this limbo, making it
unretrievable in the future from here.</p>


#### Request {#ProcessLimbo.ReleaseProcess_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>


#### Response {#ProcessLimbo.ReleaseProcess_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_ReleaseProcess_Result'>ProcessLimbo_ReleaseProcess_Result</a></code>
            </td>
        </tr></table>

### RemoveFilters {#ProcessLimbo.RemoveFilters}

<p>Removes filters to the limbo. Any filters that are not currently present
on the limbo will be ignored.</p>
<p>Returns ZX_ERR_UNAVAILABLE if limbo is not active.</p>


#### Request {#ProcessLimbo.RemoveFilters_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>filters</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>


#### Response {#ProcessLimbo.RemoveFilters_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_RemoveFilters_Result'>ProcessLimbo_RemoveFilters_Result</a></code>
            </td>
        </tr></table>

### RetrieveException {#ProcessLimbo.RetrieveException}

<p>Removes the process from limbo and retrieves the exception handle and
associated metadata from an exception.</p>
<p>Use <code>ListProcessesWaitingOnException</code> to choose a <code>process_koid</code> from the
list of available exceptions.</p>
<p>Returns ZX_ERR_NOT_FOUND if the process is not waiting on an exception.
Returns ZX_ERR_UNAVAILABLE if limbo is not active.</p>


#### Request {#ProcessLimbo.RetrieveException_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>


#### Response {#ProcessLimbo.RetrieveException_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_RetrieveException_Result'>ProcessLimbo_RetrieveException_Result</a></code>
            </td>
        </tr></table>

### SetActive {#ProcessLimbo.SetActive}

<p>Set the active state of the limbo. Will trigger the <code>WatchActive</code> event
if there was a change, meaning that any listening components will receive
a notification. This includes the caller of <code>SetActive</code>.</p>
<p>When a limbo is inactive, there will not be any processes waiting on it,
meaning that any waiting processes will be freed upon deactivating the
limbo.</p>


#### Request {#ProcessLimbo.SetActive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>active</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#ProcessLimbo.SetActive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### WatchActive {#ProcessLimbo.WatchActive}

<p>Watchs for changes determining whether the limbo is currently active,
using a Hanging Get pattern. An active limbo could be empty (not have
any processes waiting on an exception).
When a limbo is inactive, there will not be any processes waiting on it.</p>


#### Request {#ProcessLimbo.WatchActive_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ProcessLimbo.WatchActive_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>is_active</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### WatchProcessesWaitingOnException {#ProcessLimbo.WatchProcessesWaitingOnException}

<p>Watch for processes that are waiting on exceptions, using a Hanging Get
Pattern.</p>
<p>Returns information on all the processes currently waiting on an exception.
The information provided is intended to correctly identify an exception
and determine whether the caller wants to actually handle it.
To retrieve an exception, use the <code>GetException</code> call.</p>
<p>Returns ZX_ERR_UNAVAILABLE if limbo is not active.
Returns ZX_ERR_CANCELED if there was an outstanding call and the limbo
becomes inactive.</p>
<p>NOTE: The <code>process</code> and <code>thread</code> handle will only have the ZX_RIGHT_READ
right, so no modification will be able to be done on them.</p>


#### Request {#ProcessLimbo.WatchProcessesWaitingOnException_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ProcessLimbo.WatchProcessesWaitingOnException_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_WatchProcessesWaitingOnException_Result'>ProcessLimbo_WatchProcessesWaitingOnException_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ExceptionInfo  {#ExceptionInfo data-text="ExceptionInfo"}
*Defined in [fuchsia.exception/handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/handler.fidl;l=33)*

<p>Basic exception information associated with a particular exception.
Maps to <code>zx_exception_info_t</code>.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExceptionInfo.process_koid">
            <td><code>process_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ExceptionInfo.thread_koid">
            <td><code>thread_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ExceptionInfo.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ExceptionType'>ExceptionType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ProcessLimbo_AppendFilters_Response  {#ProcessLimbo_AppendFilters_Response data-text="ProcessLimbo_AppendFilters_Response"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=108)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### ProcessLimbo_ReleaseProcess_Response  {#ProcessLimbo_ReleaseProcess_Response data-text="ProcessLimbo_ReleaseProcess_Response"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=82)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### ProcessLimbo_RemoveFilters_Response  {#ProcessLimbo_RemoveFilters_Response data-text="ProcessLimbo_RemoveFilters_Response"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=116)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### ProcessLimbo_RetrieveException_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProcessLimbo_RetrieveException_Response data-text="ProcessLimbo_RetrieveException_Response"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=73)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProcessLimbo_RetrieveException_Response.process_exception">
            <td><code>process_exception</code></td>
            <td>
                <code><a class='link' href='#ProcessException'>ProcessException</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ProcessLimbo_WatchProcessesWaitingOnException_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProcessLimbo_WatchProcessesWaitingOnException_Response data-text="ProcessLimbo_WatchProcessesWaitingOnException_Response"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=59)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProcessLimbo_WatchProcessesWaitingOnException_Response.exception_list">
            <td><code>exception_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProcessExceptionMetadata'>ProcessExceptionMetadata</a>&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ExceptionType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExceptionType}
Type: <code>uint32</code>

*Defined in [fuchsia.exception/handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/handler.fidl;l=65)*

<p>What type of exception was triggered.
Maps to the types defined in <code>zx_excp_type_t</code>.
If zircon/syscalls/exception.h changes, this needs to be updates as well to
reflect that.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExceptionType.GENERAL">
            <td><code>GENERAL</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.FATAL_PAGE_FAULT">
            <td><code>FATAL_PAGE_FAULT</code></td>
            <td><code>264</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.UNDEFINED_INSTRUCTION">
            <td><code>UNDEFINED_INSTRUCTION</code></td>
            <td><code>520</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.SW_BREAKPOINT">
            <td><code>SW_BREAKPOINT</code></td>
            <td><code>776</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.HW_BREAKPOINT">
            <td><code>HW_BREAKPOINT</code></td>
            <td><code>1032</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.UNALIGNED_ACCESS">
            <td><code>UNALIGNED_ACCESS</code></td>
            <td><code>1288</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.THREAD_STARTING">
            <td><code>THREAD_STARTING</code></td>
            <td><code>32776</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.THREAD_EXITING">
            <td><code>THREAD_EXITING</code></td>
            <td><code>33032</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.POLICY_ERROR">
            <td><code>POLICY_ERROR</code></td>
            <td><code>33288</code></td>
            <td>
</td>
        </tr><tr id="ExceptionType.PROCESS_STARTING">
            <td><code>PROCESS_STARTING</code></td>
            <td><code>33544</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### ProcessException [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProcessException data-text="ProcessException"}


*Defined in [fuchsia.exception/handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/handler.fidl;l=46)*

<p>Generic wrapper over a thread exception. Mirrors closely the information
given by an exception channel.
Both |process| and |thread| will be valid if present.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ProcessException.exception">
            <td>1</td>
            <td><code>exception</code></td>
            <td>
                <code>handle&lt;exception&gt;</code>
            </td>
            <td><p><code>exception</code> is guaranteed to be valid.</p>

</td>
        </tr><tr id="ProcessException.info">
            <td>2</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ExceptionInfo'>ExceptionInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProcessException.process">
            <td>3</td>
            <td><code>process</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
            <td><p>Both <code>process</code> and <code>thread</code> will be valid if present.</p>

</td>
        </tr><tr id="ProcessException.thread">
            <td>4</td>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td><p>The thread that generated the exception.
The process may have other threads that are not reflected here.</p>

</td>
        </tr></table>

### ProcessExceptionMetadata [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProcessExceptionMetadata data-text="ProcessExceptionMetadata"}


*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=130)*

<p>Intended to be read only metadada associated with an exception waiting in
limbo. The handles provided will only have read-only access to the resource,
so no modification can be done to them.</p>
<p>NOTE: Both <code>process</code> and <code>thread</code> will be valid if present.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ProcessExceptionMetadata.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ExceptionInfo'>ExceptionInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProcessExceptionMetadata.process">
            <td>2</td>
            <td><code>process</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
            <td><p>Only has ZX_RIGHT_READ and ZX_RIGHT_GET_PROPERTY rights.</p>

</td>
        </tr><tr id="ProcessExceptionMetadata.thread">
            <td>3</td>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td><p>The thread that generated the exception.
The process may have other threads that are not reflected here.
Only has ZX_RIGHT_READ and ZX_RIGHT_GET_PROPERTY rights.</p>

</td>
        </tr></table>



## **UNIONS**

### ProcessLimbo_AppendFilters_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ProcessLimbo_AppendFilters_Result data-text="ProcessLimbo_AppendFilters_Result"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=108)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProcessLimbo_AppendFilters_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_AppendFilters_Response'>ProcessLimbo_AppendFilters_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProcessLimbo_AppendFilters_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ProcessLimbo_ReleaseProcess_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ProcessLimbo_ReleaseProcess_Result data-text="ProcessLimbo_ReleaseProcess_Result"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProcessLimbo_ReleaseProcess_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_ReleaseProcess_Response'>ProcessLimbo_ReleaseProcess_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProcessLimbo_ReleaseProcess_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ProcessLimbo_RemoveFilters_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ProcessLimbo_RemoveFilters_Result data-text="ProcessLimbo_RemoveFilters_Result"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=116)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProcessLimbo_RemoveFilters_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_RemoveFilters_Response'>ProcessLimbo_RemoveFilters_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProcessLimbo_RemoveFilters_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ProcessLimbo_RetrieveException_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProcessLimbo_RetrieveException_Result data-text="ProcessLimbo_RetrieveException_Result"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=73)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProcessLimbo_RetrieveException_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_RetrieveException_Response'>ProcessLimbo_RetrieveException_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProcessLimbo_RetrieveException_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ProcessLimbo_WatchProcessesWaitingOnException_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProcessLimbo_WatchProcessesWaitingOnException_Result data-text="ProcessLimbo_WatchProcessesWaitingOnException_Result"}
*Defined in [fuchsia.exception/process_limbo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProcessLimbo_WatchProcessesWaitingOnException_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProcessLimbo_WatchProcessesWaitingOnException_Response'>ProcessLimbo_WatchProcessesWaitingOnException_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProcessLimbo_WatchProcessesWaitingOnException_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_EXCEPTIONS_PER_CALL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=10">MAX_EXCEPTIONS_PER_CALL</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum amount of exceptions that will be listed at any given time by a
call to <code>ListProcessesWaitingOnException</code>.</p>

</td>
        </tr>
    <tr id="MAX_FILTERS_PER_CALL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=13">MAX_FILTERS_PER_CALL</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_FILTER_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.exception/process_limbo.fidl;l=12">MAX_FILTER_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    
</table>



