[TOC]

# fidl.test.dartbindingstest


## **PROTOCOLS**

## SimpleServer {#SimpleServer}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=155)*


### Ping {#fidl.test.dartbindingstest/SimpleServer.Ping}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## TestServer {#TestServer}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=65)*


### CloseConnection {#fidl.test.dartbindingstest/TestServer.CloseConnection}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>delaySeconds</code></td>
            <td>
                <code>float64</code>
            </td>
        </tr></table>



### CloseConnectionWithEpitaph {#fidl.test.dartbindingstest/TestServer.CloseConnectionWithEpitaph}


#### Request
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



### EmptyEvent {#fidl.test.dartbindingstest/TestServer.EmptyEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### MultipleEvent {#fidl.test.dartbindingstest/TestServer.MultipleEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### NeverEvent {#fidl.test.dartbindingstest/TestServer.NeverEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OneWayExampleBits {#fidl.test.dartbindingstest/TestServer.OneWayExampleBits}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExampleBits'>ExampleBits</a></code>
            </td>
        </tr></table>



### OneWayExampleTable {#fidl.test.dartbindingstest/TestServer.OneWayExampleTable}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExampleTable'>ExampleTable</a></code>
            </td>
        </tr></table>



### OneWayExampleXunion {#fidl.test.dartbindingstest/TestServer.OneWayExampleXunion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExampleXunion'>ExampleXunion</a></code>
            </td>
        </tr></table>



### OneWayNoArgs {#fidl.test.dartbindingstest/TestServer.OneWayNoArgs}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OneWayStringArg {#fidl.test.dartbindingstest/TestServer.OneWayStringArg}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### OneWayThreeArgs {#fidl.test.dartbindingstest/TestServer.OneWayThreeArgs}


#### Request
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



### ReceivedOneWayExampleBits {#fidl.test.dartbindingstest/TestServer.ReceivedOneWayExampleBits}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code><a class='link' href='#ExampleBits'>ExampleBits</a></code>
            </td>
        </tr></table>

### ReceivedOneWayExampleTable {#fidl.test.dartbindingstest/TestServer.ReceivedOneWayExampleTable}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code><a class='link' href='#ExampleTable'>ExampleTable</a></code>
            </td>
        </tr></table>

### ReceivedOneWayExampleXunion {#fidl.test.dartbindingstest/TestServer.ReceivedOneWayExampleXunion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code><a class='link' href='#ExampleXunion'>ExampleXunion</a></code>
            </td>
        </tr></table>

### ReceivedOneWayNoArgs {#fidl.test.dartbindingstest/TestServer.ReceivedOneWayNoArgs}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>received</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReceivedOneWayString {#fidl.test.dartbindingstest/TestServer.ReceivedOneWayString}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### ReceivedOneWayThreeArgs {#fidl.test.dartbindingstest/TestServer.ReceivedOneWayThreeArgs}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### ReplySlowly {#fidl.test.dartbindingstest/TestServer.ReplySlowly}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### ReplyWithErrorEnumMore {#fidl.test.dartbindingstest/TestServer.ReplyWithErrorEnumMore}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumMore_Result'>TestServer_ReplyWithErrorEnumMore_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorEnumOne {#fidl.test.dartbindingstest/TestServer.ReplyWithErrorEnumOne}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumOne_Result'>TestServer_ReplyWithErrorEnumOne_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorEnumZero {#fidl.test.dartbindingstest/TestServer.ReplyWithErrorEnumZero}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumZero_Result'>TestServer_ReplyWithErrorEnumZero_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorMore {#fidl.test.dartbindingstest/TestServer.ReplyWithErrorMore}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorMore_Result'>TestServer_ReplyWithErrorMore_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorOne {#fidl.test.dartbindingstest/TestServer.ReplyWithErrorOne}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorOne_Result'>TestServer_ReplyWithErrorOne_Result</a></code>
            </td>
        </tr></table>

### ReplyWithErrorZero {#fidl.test.dartbindingstest/TestServer.ReplyWithErrorZero}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>with_error</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorZero_Result'>TestServer_ReplyWithErrorZero_Result</a></code>
            </td>
        </tr></table>

### SendEmptyEvent {#fidl.test.dartbindingstest/TestServer.SendEmptyEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SendMultipleEvents {#fidl.test.dartbindingstest/TestServer.SendMultipleEvents}


#### Request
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



### SendStringEvent {#fidl.test.dartbindingstest/TestServer.SendStringEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SendThreeArgEvent {#fidl.test.dartbindingstest/TestServer.SendThreeArgEvent}


#### Request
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



### StringEvent {#fidl.test.dartbindingstest/TestServer.StringEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### ThreeArgEvent {#fidl.test.dartbindingstest/TestServer.ThreeArgEvent}




#### Response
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

### TwoWayNoArgs {#fidl.test.dartbindingstest/TestServer.TwoWayNoArgs}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### TwoWayOneHandleArg {#fidl.test.dartbindingstest/TestServer.TwoWayOneHandleArg}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h1</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h1</code></td>
            <td>
                <code><a class='link' href='#HandleStruct'>HandleStruct</a></code>
            </td>
        </tr></table>

### TwoWayStringArg {#fidl.test.dartbindingstest/TestServer.TwoWayStringArg}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### TwoWayThreeArgs {#fidl.test.dartbindingstest/TestServer.TwoWayThreeArgs}


#### Request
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


#### Response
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

### TwoWayTwoHandleArgs {#fidl.test.dartbindingstest/TestServer.TwoWayTwoHandleArgs}


#### Request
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


#### Response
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

### EmptyStruct {#EmptyStruct}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### ExampleStruct {#ExampleStruct}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExampleStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ExampleStruct.baz">
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HandleStruct {#HandleStruct}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HandleStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HandleStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="HandleStruct.baz">
            <td><code>baz</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int64Struct {#Int64Struct}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Int64Struct.x">
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NoHandleStruct {#NoHandleStruct}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NoHandleStruct.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NoHandleStruct.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NoHandleStruct.baz">
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### NumberHandleNumber {#NumberHandleNumber}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NumberHandleNumber.n1">
            <td><code>n1</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NumberHandleNumber.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="NumberHandleNumber.n2">
            <td><code>n2</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestEmptyStructSandwich {#TestEmptyStructSandwich}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestEmptyStructSandwich.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestEmptyStructSandwich.es">
            <td><code>es</code></td>
            <td>
                <code><a class='link' href='#EmptyStruct'>EmptyStruct</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestEmptyStructSandwich.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestInlineXUnionInStruct {#TestInlineXUnionInStruct}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestInlineXUnionInStruct.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestInlineXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestInlineXUnionInStruct.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestOptionalXUnionInStruct {#TestOptionalXUnionInStruct}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=61)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestOptionalXUnionInStruct.before">
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestOptionalXUnionInStruct.xu">
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestOptionalXUnionInStruct.after">
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorEnumMore_Response {#TestServer_ReplyWithErrorEnumMore_Response}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=110)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorEnumMore_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestServer_ReplyWithErrorEnumMore_Response.other_value">
            <td><code>other_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorEnumOne_Response {#TestServer_ReplyWithErrorEnumOne_Response}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorEnumOne_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorEnumZero_Response {#TestServer_ReplyWithErrorEnumZero_Response}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=108)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestServer_ReplyWithErrorMore_Response {#TestServer_ReplyWithErrorMore_Response}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=106)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorMore_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestServer_ReplyWithErrorMore_Response.other_value">
            <td><code>other_value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorOne_Response {#TestServer_ReplyWithErrorOne_Response}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=105)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestServer_ReplyWithErrorOne_Response.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestServer_ReplyWithErrorZero_Response {#TestServer_ReplyWithErrorZero_Response}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=104)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestSimpleTable {#TestSimpleTable}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=24)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestSimpleTable.table">
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestString3 {#TestString3}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=77)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestString3.a">
            <td><code>a</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="TestString3.b">
            <td><code>b</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestStringWithBound {#TestStringWithBound}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=82)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestStringWithBound.a">
            <td><code>a</code></td>
            <td>
                <code>string[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestTableWithStringAndVector {#TestTableWithStringAndVector}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestTableWithStringAndVector.table">
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#TableWithStringAndVector'>TableWithStringAndVector</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestXUnionInTable {#TestXUnionInTable}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=73)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestXUnionInTable.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#XUnionInTable'>XUnionInTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EnumOne {#EnumOne}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=118)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EnumOne.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="EnumOne.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="EnumOne.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### EnumTwo {#EnumTwo}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=124)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EnumTwo.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="EnumTwo.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="EnumTwo.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumFour {#FlexibleEnumFour}
Type: <code>int32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=136)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleEnumFour.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="FlexibleEnumFour.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="FlexibleEnumFour.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="FlexibleEnumFour.CUSTOM_UNKNOWN">
            <td><code>CUSTOM_UNKNOWN</code></td>
            <td><code>-123</code></td>
            <td></td>
        </tr></table>

### FlexibleEnumThree {#FlexibleEnumThree}
Type: <code>uint64</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=130)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleEnumThree.ONE">
            <td><code>ONE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="FlexibleEnumThree.TWO">
            <td><code>TWO</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="FlexibleEnumThree.THREE">
            <td><code>THREE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### ExampleTable {#ExampleTable}


*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=33)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ExampleTable.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="ExampleTable.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="ExampleTable.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr></table>

### SimpleTable {#SimpleTable}


*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=16)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SimpleTable.x">
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.">
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.">
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="SimpleTable.y">
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr></table>

### TableWithStringAndVector {#TableWithStringAndVector}


*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=28)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TableWithStringAndVector.foo">
            <td>1</td>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="TableWithStringAndVector.bar">
            <td>2</td>
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="TableWithStringAndVector.baz">
            <td>3</td>
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr></table>

### XUnionInTable {#XUnionInTable}


*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=67)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="XUnionInTable.before">
            <td>1</td>
            <td><code>before</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="XUnionInTable.xu">
            <td>2</td>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#SampleXUnion'>SampleXUnion</a></code>
            </td>
            <td></td>
        </tr><tr id="XUnionInTable.after">
            <td>3</td>
            <td><code>after</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### ExampleStrictXunion {#ExampleStrictXunion}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=46)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExampleStrictXunion.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="ExampleStrictXunion.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="ExampleStrictXunion.baz">
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr><tr id="ExampleStrictXunion.with_handle">
            <td><code>with_handle</code></td>
            <td>
                <code><a class='link' href='#NumberHandleNumber'>NumberHandleNumber</a></code>
            </td>
            <td></td>
        </tr></table>

### ExampleXunion {#ExampleXunion}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=39)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExampleXunion.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="ExampleXunion.bar">
            <td><code>bar</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="ExampleXunion.baz">
            <td><code>baz</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr><tr id="ExampleXunion.with_handle">
            <td><code>with_handle</code></td>
            <td>
                <code><a class='link' href='#NumberHandleNumber'>NumberHandleNumber</a></code>
            </td>
            <td></td>
        </tr></table>

### SampleXUnion {#SampleXUnion}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=49)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SampleXUnion.u">
            <td><code>u</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="SampleXUnion.su">
            <td><code>su</code></td>
            <td>
                <code><a class='link' href='#SimpleUnion'>SimpleUnion</a></code>
            </td>
            <td></td>
        </tr><tr id="SampleXUnion.st">
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
        </tr></table>

### SimpleUnion {#SimpleUnion}
*Defined in [fidl.test.dartbindingstest/conformance.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/conformance.test.fidl;l=38)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SimpleUnion.i32">
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr id="SimpleUnion.i64">
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="SimpleUnion.s">
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a></code>
            </td>
            <td></td>
        </tr><tr id="SimpleUnion.str">
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### TestServer_ReplyWithErrorEnumMore_Result {#TestServer_ReplyWithErrorEnumMore_Result}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=110)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorEnumMore_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumMore_Response'>TestServer_ReplyWithErrorEnumMore_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestServer_ReplyWithErrorEnumMore_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EnumOne'>EnumOne</a></code>
            </td>
            <td></td>
        </tr></table>

### TestServer_ReplyWithErrorEnumOne_Result {#TestServer_ReplyWithErrorEnumOne_Result}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=109)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorEnumOne_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumOne_Response'>TestServer_ReplyWithErrorEnumOne_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestServer_ReplyWithErrorEnumOne_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EnumOne'>EnumOne</a></code>
            </td>
            <td></td>
        </tr></table>

### TestServer_ReplyWithErrorEnumZero_Result {#TestServer_ReplyWithErrorEnumZero_Result}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=108)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorEnumZero_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorEnumZero_Response'>TestServer_ReplyWithErrorEnumZero_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestServer_ReplyWithErrorEnumZero_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#EnumOne'>EnumOne</a></code>
            </td>
            <td></td>
        </tr></table>

### TestServer_ReplyWithErrorMore_Result {#TestServer_ReplyWithErrorMore_Result}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=106)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorMore_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorMore_Response'>TestServer_ReplyWithErrorMore_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestServer_ReplyWithErrorMore_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### TestServer_ReplyWithErrorOne_Result {#TestServer_ReplyWithErrorOne_Result}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=105)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorOne_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorOne_Response'>TestServer_ReplyWithErrorOne_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestServer_ReplyWithErrorOne_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### TestServer_ReplyWithErrorZero_Result {#TestServer_ReplyWithErrorZero_Result}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=104)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestServer_ReplyWithErrorZero_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestServer_ReplyWithErrorZero_Response'>TestServer_ReplyWithErrorZero_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestServer_ReplyWithErrorZero_Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### UnionOne {#UnionOne}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=143)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="UnionOne.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="UnionOne.bar">
            <td><code>bar</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="UnionOne.baz">
            <td><code>baz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### UnionTwo {#UnionTwo}
*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=149)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="UnionTwo.foo">
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="UnionTwo.bar">
            <td><code>bar</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="UnionTwo.baz">
            <td><code>baz</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### ExampleBits {#ExampleBits}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=53)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExampleBits.MEMBER_A">
            <td>MEMBER_A</td>
            <td>2</td>
            <td></td>
        </tr><tr id="ExampleBits.MEMBER_B">
            <td>MEMBER_B</td>
            <td>4</td>
            <td></td>
        </tr><tr id="ExampleBits.MEMBER_C">
            <td>MEMBER_C</td>
            <td>8</td>
            <td></td>
        </tr></table>

### FlexibleBits {#FlexibleBits}
Type: <code>uint32</code>

*Defined in [fidl.test.dartbindingstest/bindings_test.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/tests/fidl/dart_bindings_test/fidl/bindings_test.test.fidl;l=59)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FlexibleBits.ONE">
            <td>ONE</td>
            <td>1</td>
            <td></td>
        </tr><tr id="FlexibleBits.TWO">
            <td>TWO</td>
            <td>2</td>
            <td></td>
        </tr></table>





