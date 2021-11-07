<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.tracing.kernel



## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.tracing.kernel/ktrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.kernel/ktrace.fidl;l=11)*



### Rewind {#Controller.Rewind}

<p>Rewind the trace buffer.</p>


#### Request {#Controller.Rewind_Request}
&lt;EMPTY&gt;


#### Response {#Controller.Rewind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Start {#Controller.Start}

<p>Start tracing.</p>


#### Request {#Controller.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group_mask</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>buffering_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tracing.provider/'>fuchsia.tracing.provider</a>/<a class='link' href='../fuchsia.tracing.provider/#BufferingMode'>BufferingMode</a></code>
            </td>
        </tr></table>


#### Response {#Controller.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Stop {#Controller.Stop}

<p>Stop tracing.</p>


#### Request {#Controller.Stop_Request}
&lt;EMPTY&gt;


#### Response {#Controller.Stop_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Reader {#Reader}
*Defined in [fuchsia.tracing.kernel/ktrace.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.kernel/ktrace.fidl;l=34)*



### GetBytesWritten {#Reader.GetBytesWritten}

<p>Get the number of bytes written to the trace buffer.
<code>size</code> is valid if, and only if, <code>status</code> is <code>ZX_OK</code>.</p>


#### Request {#Reader.GetBytesWritten_Request}
&lt;EMPTY&gt;


#### Response {#Reader.GetBytesWritten_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### ReadAt {#Reader.ReadAt}

<p>Read <code>count</code> bytes from ktrace buffer at <code>offset</code>
and return <code>data</code> read upon success</p>


#### Request {#Reader.ReadAt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Reader.ReadAt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_BUF">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.kernel/ktrace.fidl;l=31">MAX_BUF</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



