[TOC]

# fuchsia.exception.internal


## **PROTOCOLS**

## CrashReporter {#CrashReporter}
*Defined in [fuchsia.exception.internal/crash_reporter.internal.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/developer/forensics/exceptions/fidl/crash_reporter.internal.fidl#11)*

<p>Internal protocol that allows exceptions.cmx to build crash reports and send them to the system
crash reporter in an isolated process.</p>

### Send {#fuchsia.exception.internal/CrashReporter.Send}

<p>A CrashReporter needs at minimum the name of the crashed process and the koid of the crashed
thread to build a valid crash report. If the exception from the crashed process is provided,
it will be used as well.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>crashed_process_name</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr><tr>
            <td><code>crashed_thread_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr><tr>
            <td><code>exception</code></td>
            <td>
                <code>handle&lt;exception&gt;?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













