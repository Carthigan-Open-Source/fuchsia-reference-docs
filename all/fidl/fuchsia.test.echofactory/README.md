<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.test.echofactory



## **PROTOCOLS**

## EchoFactory {#EchoFactory}
*Defined in [fuchsia.test.echofactory/echo_factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/fidl/echo_factory.fidl;l=11)*

<p>Test-only protocol used to demo attaching interposers to channels sent over
a &quot;factory&quot; channel.</p>


### RequestEchoProtocol {#EchoFactory.RequestEchoProtocol}



#### Request {#EchoFactory.RequestEchoProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server_end</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fidl.examples.routing.echo/'>fidl.examples.routing.echo</a>/<a class='link' href='../fidl.examples.routing.echo/#Echo'>Echo</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#EchoFactory.RequestEchoProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













