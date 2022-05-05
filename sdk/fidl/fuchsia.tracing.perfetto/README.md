<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.tracing.perfetto

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 8</span></div>

## **PROTOCOLS**

## ConsumerConnector {#ConsumerConnector}
*Defined in [fuchsia.tracing.perfetto/consumer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.perfetto/consumer.fidl;l=14)*
<p>Interface for creating connections between Perfetto &quot;Consumers&quot; and
a shared Perfetto service.
To learn more about Perfetto, see: https://www.perfetto.dev/docs/
and https://perfetto.dev/docs/concepts/service-model .</p>

### ConnectConsumer {#ConsumerConnector.ConnectConsumer}

<p>Connects a Perfetto Consumer to the Perfetto backend. Both sides
will communicate over <code>producer_socket</code> using Perfetto's internal wire
format.
The lifetime of <code>consumer_socket</code> may outlive the connection lifetime
of ConsumerConnector.
Multiple producers may be connected simultaneously.</p>

#### Request {#ConsumerConnector.ConnectConsumer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>consumer_socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#ConsumerConnector.ConnectConsumer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ConsumerConnector_ConnectConsumer_Result'>ConsumerConnector_ConnectConsumer_Result</a></code>
            </td>
        </tr>
</table>

## ProducerConnector {#ProducerConnector}
*Defined in [fuchsia.tracing.perfetto/producer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.perfetto/producer.fidl;l=14)*
<p>Interface for creating connections between Perfetto &quot;Producers&quot; and
a shared Perfetto service.
To learn more about Perfetto, see: https://www.perfetto.dev/docs/
and https://perfetto.dev/docs/concepts/service-model .</p>

### ConnnectProducer {#ProducerConnector.ConnnectProducer}

<p>Connects a Perfetto Producer to the Perfetto backend. Both sides
will communicate over <code>producer_socket</code> using Perfetto's internal
wire format.
Passing a valid <code>trace_buffer</code> handle will result in trace data being
sent over shared memory, which is more efficient than sending data over
the socket.
The lifetime of <code>producer_socket</code> may outlive the connection lifetime
of ProducerConnector.
Multiple Producers may be connected simultaneously.</p>

#### Request {#ProducerConnector.ConnnectProducer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>producer_socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>trace_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr>
</table>


#### Response {#ProducerConnector.ConnnectProducer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProducerConnector_ConnnectProducer_Result'>ProducerConnector_ConnnectProducer_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ConsumerConnector_ConnectConsumer_Response  {#ConsumerConnector_ConnectConsumer_Response data-text="ConsumerConnector_ConnectConsumer_Response"}
*Defined in [fuchsia.tracing.perfetto/consumer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.perfetto/consumer.fidl;l=24)*

&lt;EMPTY&gt;

### ProducerConnector_ConnnectProducer_Response  {#ProducerConnector_ConnnectProducer_Response data-text="ProducerConnector_ConnnectProducer_Response"}
*Defined in [fuchsia.tracing.perfetto/producer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.perfetto/producer.fidl;l=28)*

&lt;EMPTY&gt;




## **UNIONS**

### ConsumerConnector_ConnectConsumer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConsumerConnector_ConnectConsumer_Result data-text="ConsumerConnector_ConnectConsumer_Result"}
*Defined in [fuchsia.tracing.perfetto/consumer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.perfetto/consumer.fidl;l=24)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConsumerConnector_ConnectConsumer_Result.response">
<td><h3 id="ConsumerConnector_ConnectConsumer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConsumerConnector_ConnectConsumer_Response'>ConsumerConnector_ConnectConsumer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConsumerConnector_ConnectConsumer_Result.err">
<td><h3 id="ConsumerConnector_ConnectConsumer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ProducerConnector_ConnnectProducer_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ProducerConnector_ConnnectProducer_Result data-text="ProducerConnector_ConnnectProducer_Result"}
*Defined in [fuchsia.tracing.perfetto/producer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.tracing.perfetto/producer.fidl;l=28)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ProducerConnector_ConnnectProducer_Result.response">
<td><h3 id="ProducerConnector_ConnnectProducer_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProducerConnector_ConnnectProducer_Response'>ProducerConnector_ConnnectProducer_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ProducerConnector_ConnnectProducer_Result.err">
<td><h3 id="ProducerConnector_ConnnectProducer_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr>
</table>



