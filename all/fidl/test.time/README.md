<link rel="stylesheet" href="../style.css" />

[TOC]

# test.time



## **PROTOCOLS**

## TimeSourceControl {#TimeSourceControl}
*Defined in [test.time/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/time/timekeeper_integration/fidl/test.fidl;l=13)*

<p>A control protocol implemented by a test component. During an integration test, Timekeeper
launches and establishes a time source channel to the dev time source. This protocol allows
the dev time source to pass a channel to delegate the implementation of the connection to the
test component.</p>


### ConnectPushSource {#TimeSourceControl.ConnectPushSource}

<p>Forward a PushSource connection.
TODO(satsukiu): possibly add an enum signifying the role (primary, monitor) of the
connecting PushSource.</p>


#### Request {#TimeSourceControl.ConnectPushSource_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>push_source</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.time.external/'>fuchsia.time.external</a>/<a class='link' href='../fuchsia.time.external/#PushSource'>PushSource</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**













