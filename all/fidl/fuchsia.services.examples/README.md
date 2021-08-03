<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.services.examples



## **PROTOCOLS**

## MindReader {#MindReader}
*Defined in [fuchsia.services.examples/mind_reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/dart/fuchsia_services/mind_reader/fidl/mind_reader.fidl;l=7)*



### ReadMind {#MindReader.ReadMind}

<p>When this method is called the service will attempt to guess
what the calling process is thinking.</p>


#### Request {#MindReader.ReadMind_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MindReader.ReadMind_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## ThoughtLeaker {#ThoughtLeaker}
*Defined in [fuchsia.services.examples/mind_reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/dart/fuchsia_services/mind_reader/fidl/mind_reader.fidl;l=16)*



### CurrentThought {#ThoughtLeaker.CurrentThought}

<p>This service is used to leak the current thought of the process.
If this service is exposed to the [MindReader] it will connect
to it to extract the current thought.</p>


#### Request {#ThoughtLeaker.CurrentThought_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ThoughtLeaker.CurrentThought_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**













