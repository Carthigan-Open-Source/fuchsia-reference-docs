<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.dartbindingstest



## **PROTOCOLS**

## HandleRightsTestServer {#HandleRightsTestServer}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=232)*



### SendChannel {#HandleRightsTestServer.SendChannel}



#### Request {#HandleRightsTestServer.SendChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### SendEvent {#HandleRightsTestServer.SendEvent}



#### Request {#HandleRightsTestServer.SendEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



## SimpleServer {#SimpleServer}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=281)*



### Ping {#SimpleServer.Ping}



#### Request {#SimpleServer.Ping_Request}
&lt;EMPTY&gt;


#### Response {#SimpleServer.Ping_Response}
&lt;EMPTY&gt;

## TestServer {#TestServer}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=64)*



### CloseConnection {#TestServer.CloseConnection}



#### Request {#TestServer.CloseConnection_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>delaySeconds</code></td>
            <td>
                <code>float64</code>
            </td>
        </tr></table>



### CloseConnectionWithEpitaph {#TestServer.CloseConnectionWithEpitaph}



#### Request {#TestServer.CloseConnectionWithEpitaph_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>delaySeconds</code></td>
            <td>
                <code>float64</code>
            </td>
        </tr></table>



### EchoChannelAsEvent {#TestServer.EchoChannelAsEvent}



#### Request {#TestServer.EchoChannelAsEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#TestServer.EchoChannelAsEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>

### EmptyEvent {#TestServer.EmptyEvent}





#### Response {#TestServer.EmptyEvent_Response}
&lt;EMPTY&gt;

### EventEvent {#TestServer.EventEvent}



#### Request {#TestServer.EventEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### MultipleEvent {#TestServer.MultipleEvent}





#### Response {#TestServer.MultipleEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### NeverEvent {#TestServer.NeverEvent}





#### Response {#TestServer.NeverEvent_Response}
&lt;EMPTY&gt;

### OneWayExampleBits {#TestServer.OneWayExampleBits}



#### Request {#TestServer.OneWayExampleBits_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExampleBits'>ExampleBits</a></code>
            </td>
        </tr></table>



### OneWayExampleTable {#TestServer.OneWayExampleTable}



#### Request {#TestServer.OneWayExampleTable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExampleTable'>ExampleTable</a></code>
            </td>
        </tr></table>



### OneWayExampleXunion {#TestServer.OneWayExampleXunion}



#### Request {#TestServer.OneWayExampleXunion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExampleXunion'>ExampleXunion</a></code>
            </td>
        </tr></table>



### OneWayNoArgs {#TestServer.OneWayNoArgs}



#### Request {#TestServer.OneWayNoArgs_Request}
&lt;EMPTY&gt;



### OneWayStringArg {#TestServer.OneWayStringArg}



#### Request {#TestServer.OneWayStringArg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### OneWayThreeArgs {#TestServer.OneWayThreeArgs}



#### Request {#TestServer.OneWayThreeArgs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#NoHandleStruct'>NoHandleStruct</a></code>
            </td>
        </tr></table>



### ReceivedOneWayExampleBits {#TestServer.ReceivedOneWayExampleBits}



#### Request {#TestServer.ReceivedOneWayExampleBits_Request}
&lt;EMPTY&gt;


#### Response {#TestServer.ReceivedOneWayExampleBits_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code><a class='link' href='#ExampleBits'>ExampleBits</a></code>
            </td>
        </tr></table>

### ReceivedOneWayExampleTable {#TestServer.ReceivedOneWayExampleTable}



#### Request {#TestServer.ReceivedOneWayExampleTable_Request}
&lt;EMPTY&gt;


#### Response {#TestServer.ReceivedOneWayExampleTable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code><a class='link' href='#ExampleTable'>ExampleTable</a></code>
            </td>
        </tr></table>

### ReceivedOneWayExampleXunion {#TestServer.ReceivedOneWayExampleXunion}



#### Request {#TestServer.ReceivedOneWayExampleXunion_Request}
&lt;EMPTY&gt;


#### Response {#TestServer.ReceivedOneWayExampleXunion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code><a class='link' href='#ExampleXunion'>ExampleXunion</a></code>
            </td>
        </tr></table>

### ReceivedOneWayNoArgs {#TestServer.ReceivedOneWayNoArgs}



#### Request {#TestServer.ReceivedOneWayNoArgs_Request}
&lt;EMPTY&gt;


#### Response {#TestServer.ReceivedOneWayNoArgs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReceivedOneWayString {#TestServer.ReceivedOneWayString}



#### Request {#TestServer.ReceivedOneWayString_Request}
&lt;EMPTY&gt;


#### Response {#TestServer.ReceivedOneWayString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### ReceivedOneWayThreeArgs {#TestServer.ReceivedOneWayThreeArgs}



#### Request {#TestServer.ReceivedOneWayThreeArgs_Request}
&lt;EMPTY&gt;


#### Response {#TestServer.ReceivedOneWayThreeArgs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#NoHandleStruct'>NoHandleStruct</a></code>
            </td>
        </tr></table>

### ReplySlowly {#TestServer.ReplySlowly}



#### Request {#TestServer.ReplySlowly_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>delaySeconds</code></td>
            <td>
                <code>float64</code>
            </td>
        </tr></table>


#### Response {#TestServer.ReplySlowly_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### ReplyWithErrorEnumMore {#TestServer.ReplyWithErrorEnumMore}



#### Request {#TestServer.ReplyWithErrorEnumMore_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>other_value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#TestServer.ReplyWithErrorEnumMore_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumMore_Result'>TestServer_ReplyWithErrorEnumMore_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorEnumOne {#TestServer.ReplyWithErrorEnumOne}



#### Request {#TestServer.ReplyWithErrorEnumOne_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#TestServer.ReplyWithErrorEnumOne_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumOne_Result'>TestServer_ReplyWithErrorEnumOne_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorEnumZero {#TestServer.ReplyWithErrorEnumZero}



#### Request {#TestServer.ReplyWithErrorEnumZero_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#TestServer.ReplyWithErrorEnumZero_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumZero_Result'>TestServer_ReplyWithErrorEnumZero_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorMore {#TestServer.ReplyWithErrorMore}



#### Request {#TestServer.ReplyWithErrorMore_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>other_value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#TestServer.ReplyWithErrorMore_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorMore_Result'>TestServer_ReplyWithErrorMore_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorOne {#TestServer.ReplyWithErrorOne}



#### Request {#TestServer.ReplyWithErrorOne_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#TestServer.ReplyWithErrorOne_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorOne_Result'>TestServer_ReplyWithErrorOne_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorZero {#TestServer.ReplyWithErrorZero}



#### Request {#TestServer.ReplyWithErrorZero_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#TestServer.ReplyWithErrorZero_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorZero_Result'>TestServer_ReplyWithErrorZero_Result</a></code>
            </td>
        </tr></table>

### SendEmptyEvent {#TestServer.SendEmptyEvent}



#### Request {#TestServer.SendEmptyEvent_Request}
&lt;EMPTY&gt;



### SendEvent {#TestServer.SendEvent}



#### Request {#TestServer.SendEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
        </tr></table>



### SendMultipleEvents {#TestServer.SendMultipleEvents}



#### Request {#TestServer.SendMultipleEvents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>intervalSeconds</code></td>
            <td>
                <code>float64</code>
            </td>
        </tr></table>



### SendStringEvent {#TestServer.SendStringEvent}



#### Request {#TestServer.SendStringEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SendThreeArgEvent {#TestServer.SendThreeArgEvent}



#### Request {#TestServer.SendThreeArgEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#NoHandleStruct'>NoHandleStruct</a></code>
            </td>
        </tr></table>



### StringEvent {#TestServer.StringEvent}





#### Response {#TestServer.StringEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### ThreeArgEvent {#TestServer.ThreeArgEvent}





#### Response {#TestServer.ThreeArgEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#NoHandleStruct'>NoHandleStruct</a></code>
            </td>
        </tr></table>

### TwoWayNoArgs {#TestServer.TwoWayNoArgs}



#### Request {#TestServer.TwoWayNoArgs_Request}
&lt;EMPTY&gt;


#### Response {#TestServer.TwoWayNoArgs_Response}
&lt;EMPTY&gt;

### TwoWayOneHandleArg {#TestServer.TwoWayOneHandleArg}



#### Request {#TestServer.TwoWayOneHandleArg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h1</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>


#### Response {#TestServer.TwoWayOneHandleArg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h1</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>

### TwoWayStringArg {#TestServer.TwoWayStringArg}



#### Request {#TestServer.TwoWayStringArg_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#TestServer.TwoWayStringArg_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### TwoWayThreeArgs {#TestServer.TwoWayThreeArgs}



#### Request {#TestServer.TwoWayThreeArgs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#NoHandleStruct'>NoHandleStruct</a></code>
            </td>
        </tr></table>


#### Response {#TestServer.TwoWayThreeArgs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code><a class='link' href='#NoHandleStruct'>NoHandleStruct</a></code>
            </td>
        </tr></table>

### TwoWayTwoHandleArgs {#TestServer.TwoWayTwoHandleArgs}



#### Request {#TestServer.TwoWayTwoHandleArgs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h1</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr><tr>
            <td><code>h2</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>


#### Response {#TestServer.TwoWayTwoHandleArgs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h1</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr><tr>
            <td><code>h2</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ChannelWithDefaultRights [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ChannelWithDefaultRights data-text="ChannelWithDefaultRights"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=285)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChannelWithDefaultRights.c">
            <td><code>c</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ChannelWithReducedRights [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ChannelWithReducedRights data-text="ChannelWithReducedRights"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=289)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ChannelWithReducedRights.c">
            <td><code>c</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### EmptyStruct  {#EmptyStruct data-text="EmptyStruct"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=6)*




&lt;EMPTY&gt;

### ExampleStruct  {#ExampleStruct data-text="ExampleStruct"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=26)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.baz">
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HandleStruct [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#HandleStruct data-text="HandleStruct"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HandleStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="HandleStruct.baz">
            <td><code>baz</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Int64Struct  {#Int64Struct data-text="Int64Struct"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=43)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int64Struct.x">
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NoHandleStruct  {#NoHandleStruct data-text="NoHandleStruct"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=14)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NoHandleStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NoHandleStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NoHandleStruct.baz">
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NumberHandleNumber [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NumberHandleNumber data-text="NumberHandleNumber"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=20)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NumberHandleNumber.n1">
            <td><code>n1</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NumberHandleNumber.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NumberHandleNumber.n2">
            <td><code>n2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestEmptyStructSandwich  {#TestEmptyStructSandwich data-text="TestEmptyStructSandwich"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestEmptyStructSandwich.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestEmptyStructSandwich.es">
            <td><code>es</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestEmptyStructSandwich.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestInlineXUnionInStruct  {#TestInlineXUnionInStruct data-text="TestInlineXUnionInStruct"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=53)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestInlineXUnionInStruct.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestInlineXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestInlineXUnionInStruct.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestOptionalXUnionInStruct  {#TestOptionalXUnionInStruct data-text="TestOptionalXUnionInStruct"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=59)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestOptionalXUnionInStruct.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestOptionalXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestOptionalXUnionInStruct.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorEnumMore_Response  {#TestServer_ReplyWithErrorEnumMore_Response data-text="TestServer_ReplyWithErrorEnumMore_Response"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=204)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorEnumMore_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestServer_ReplyWithErrorEnumMore_Response.other_value">
            <td><code>other_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorEnumOne_Response  {#TestServer_ReplyWithErrorEnumOne_Response data-text="TestServer_ReplyWithErrorEnumOne_Response"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=197)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorEnumOne_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorEnumZero_Response  {#TestServer_ReplyWithErrorEnumZero_Response data-text="TestServer_ReplyWithErrorEnumZero_Response"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=193)*




&lt;EMPTY&gt;

### TestServer_ReplyWithErrorMore_Response  {#TestServer_ReplyWithErrorMore_Response data-text="TestServer_ReplyWithErrorMore_Response"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=186)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorMore_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestServer_ReplyWithErrorMore_Response.other_value">
            <td><code>other_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorOne_Response  {#TestServer_ReplyWithErrorOne_Response data-text="TestServer_ReplyWithErrorOne_Response"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=179)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorOne_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorZero_Response  {#TestServer_ReplyWithErrorZero_Response data-text="TestServer_ReplyWithErrorZero_Response"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=175)*




&lt;EMPTY&gt;

### TestSimpleTable  {#TestSimpleTable data-text="TestSimpleTable"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=22)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestSimpleTable.table">
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestString3  {#TestString3 data-text="TestString3"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=75)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestString3.a">
            <td><code>a</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TestString3.b">
            <td><code>b</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestStringWithBound  {#TestStringWithBound data-text="TestStringWithBound"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=80)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestStringWithBound.a">
            <td><code>a</code></td>
            <td>
                <code>string[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestTableWithStringAndVector  {#TestTableWithStringAndVector data-text="TestTableWithStringAndVector"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=32)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestTableWithStringAndVector.table">
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#TableWithStringAndVector'>TableWithStringAndVector</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TestXUnionInTable  {#TestXUnionInTable data-text="TestXUnionInTable"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=71)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestXUnionInTable.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#XUnionInTable'>XUnionInTable</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EmptyFlexibleEnum [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EmptyFlexibleEnum}
Type: <code>int32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=267)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr></table>

### EnumOne [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EnumOne}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=241)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EnumOne.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="EnumOne.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="EnumOne.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### EnumTwo [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EnumTwo}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=247)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EnumTwo.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="EnumTwo.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="EnumTwo.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### FlexibleEnumFour [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleEnumFour}
Type: <code>int32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=259)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleEnumFour.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnumFour.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnumFour.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnumFour.CUSTOM_UNKNOWN">
            <td><code>CUSTOM_UNKNOWN</code></td>
            <td><code>-123</code></td>
            <td>
</td>
        </tr></table>

### FlexibleEnumThree [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleEnumThree}
Type: <code>uint64</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=253)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleEnumThree.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnumThree.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="FlexibleEnumThree.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### ExampleTable  {#ExampleTable data-text="ExampleTable"}


*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=32)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ExampleTable.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleTable.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleTable.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### SimpleTable  {#SimpleTable data-text="SimpleTable"}


*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=14)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="SimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.">
            <td>2</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.">
            <td>3</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.">
            <td>4</td>
            <td><code>RESERVED</code></td>
            <td>
                <code></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleTable.y">
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr></table>

### TableWithStringAndVector  {#TableWithStringAndVector data-text="TableWithStringAndVector"}


*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=26)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TableWithStringAndVector.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="TableWithStringAndVector.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="TableWithStringAndVector.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### XUnionInTable  {#XUnionInTable data-text="XUnionInTable"}


*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=65)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="XUnionInTable.before">
            <td>1</td>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="XUnionInTable.xu">
            <td>2</td>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td>
</td>
        </tr><tr id="XUnionInTable.after">
            <td>3</td>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### ExampleStrictXunion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExampleStrictXunion data-text="ExampleStrictXunion"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=45)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ExampleStrictXunion.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleStrictXunion.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleStrictXunion.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleStrictXunion.with_handle">
            <td>4</td>
            <td><code>with_handle</code></td>
            <td>
                <code><a class='link' href='#NumberHandleNumber'>NumberHandleNumber</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ExampleXunion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ExampleXunion data-text="ExampleXunion"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=38)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ExampleXunion.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleXunion.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleXunion.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="ExampleXunion.with_handle">
            <td>4</td>
            <td><code>with_handle</code></td>
            <td>
                <code><a class='link' href='#NumberHandleNumber'>NumberHandleNumber</a></code>
            </td>
            <td>
</td>
        </tr></table>

### SampleXUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#SampleXUnion data-text="SampleXUnion"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=47)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="SampleXUnion.u">
            <td>1</td>
            <td><code>u</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="SampleXUnion.su">
            <td>2</td>
            <td><code>su</code></td>
            <td>
                <code><a class='link' href='#SimpleUnion'>SimpleUnion</a></code>
            </td>
            <td>
</td>
        </tr><tr id="SampleXUnion.st">
            <td>3</td>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td>
</td>
        </tr></table>

### SimpleUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#SimpleUnion data-text="SimpleUnion"}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=36)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="SimpleUnion.i32">
            <td>1</td>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleUnion.i64">
            <td>2</td>
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleUnion.s">
            <td>3</td>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a></code>
            </td>
            <td>
</td>
        </tr><tr id="SimpleUnion.str">
            <td>4</td>
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr></table>

### TestServer_ReplyWithErrorEnumMore_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestServer_ReplyWithErrorEnumMore_Result data-text="TestServer_ReplyWithErrorEnumMore_Result"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=204)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorEnumMore_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumMore_Response'>TestServer_ReplyWithErrorEnumMore_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestServer_ReplyWithErrorEnumMore_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EnumOne'>EnumOne</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestServer_ReplyWithErrorEnumOne_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestServer_ReplyWithErrorEnumOne_Result data-text="TestServer_ReplyWithErrorEnumOne_Result"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=197)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorEnumOne_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumOne_Response'>TestServer_ReplyWithErrorEnumOne_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestServer_ReplyWithErrorEnumOne_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EnumOne'>EnumOne</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestServer_ReplyWithErrorEnumZero_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestServer_ReplyWithErrorEnumZero_Result data-text="TestServer_ReplyWithErrorEnumZero_Result"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=193)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorEnumZero_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumZero_Response'>TestServer_ReplyWithErrorEnumZero_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestServer_ReplyWithErrorEnumZero_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EnumOne'>EnumOne</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TestServer_ReplyWithErrorMore_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestServer_ReplyWithErrorMore_Result data-text="TestServer_ReplyWithErrorMore_Result"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=186)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorMore_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorMore_Response'>TestServer_ReplyWithErrorMore_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestServer_ReplyWithErrorMore_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### TestServer_ReplyWithErrorOne_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestServer_ReplyWithErrorOne_Result data-text="TestServer_ReplyWithErrorOne_Result"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=179)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorOne_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorOne_Response'>TestServer_ReplyWithErrorOne_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestServer_ReplyWithErrorOne_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### TestServer_ReplyWithErrorZero_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TestServer_ReplyWithErrorZero_Result data-text="TestServer_ReplyWithErrorZero_Result"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=175)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorZero_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorZero_Response'>TestServer_ReplyWithErrorZero_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TestServer_ReplyWithErrorZero_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### UnionOne [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#UnionOne data-text="UnionOne"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=269)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="UnionOne.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="UnionOne.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="UnionOne.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### UnionTwo [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#UnionTwo data-text="UnionTwo"}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=275)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="UnionTwo.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="UnionTwo.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="UnionTwo.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### ExampleBits [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ExampleBits}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=52)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleBits.MEMBER_A">
            <td>MEMBER_A</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="ExampleBits.MEMBER_B">
            <td>MEMBER_B</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="ExampleBits.MEMBER_C">
            <td>MEMBER_C</td>
            <td>8</td>
            <td>
</td>
        </tr></table>

### FlexibleBits [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FlexibleBits}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=58)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleBits.ONE">
            <td>ONE</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="FlexibleBits.TWO">
            <td>TWO</td>
            <td>2</td>
            <td>
</td>
        </tr></table>





