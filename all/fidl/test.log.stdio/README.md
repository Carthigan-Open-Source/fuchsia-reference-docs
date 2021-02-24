[TOC]

# test.log.stdio


## **PROTOCOLS**

## StdioPuppet {#StdioPuppet}
*Defined in [test.log.stdio/stdio.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/archivist/tests/logs-basic-integration/fidl/stdio.test.fidl;l=11)*

<p><code>StdioPuppet</code> is a test interface through which a test controller commands
a puppet to write logs to stdio. This allows the controller to verify stdio
piping.</p>

### WritelnStderr {#test.log.stdio/StdioPuppet.WritelnStderr}

<p>Writes |line| to stderr, appending a newline character.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>line</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>



### WritelnStdout {#test.log.stdio/StdioPuppet.WritelnStdout}

<p>Writes |line| to stdout, appending a newline character.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>line</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>





## **STRUCTS**













