<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.exception.internal



## **PROTOCOLS**

## CrashReporter {#CrashReporter}
*Defined in [fuchsia.exception.internal/crash_reporter.internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/developer/forensics/exceptions/fidl/crash_reporter.internal.fidl;l=11)*

<p>Internal protocol that allows exceptions.cmx to build crash reports and send them to the system
crash reporter in an isolated process.</p>


### Send {#CrashReporter.Send}

<p>A CrashReporter needs an optional exception, process, and thread so it can attempt to create
a crash report with a minidump and annotations on the thread that crashed.</p>
<p>Returns the moniker of the component that crashed, if available.</p>


#### Request {#CrashReporter.Send_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>exception</code></td>
            <td>
                <code>handle&lt;exception&gt;?</code>
            </td>
        </tr><tr>
            <td><code>crashed_process</code></td>
            <td>
                <code>handle&lt;process&gt;?</code>
            </td>
        </tr><tr>
            <td><code>crashed_thread</code></td>
            <td>
                <code>handle&lt;thread&gt;?</code>
            </td>
        </tr></table>


#### Response {#CrashReporter.Send_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>moniker</code></td>
            <td>
                <code>string[4096]?</code>
            </td>
        </tr></table>



## **STRUCTS**













