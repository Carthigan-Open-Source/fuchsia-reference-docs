<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.references



## **PROTOCOLS**

## InOutProtocol {#InOutProtocol}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=29)*



### DoSomeDefaultThing {#InOutProtocol.DoSomeDefaultThing}



#### Request {#InOutProtocol.DoSomeDefaultThing_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>param</code></td>
            <td>
                <code><a class='link' href='#SomeType'>SomeType</a></code>
            </td>
        </tr></table>


#### Response {#InOutProtocol.DoSomeDefaultThing_Response}
&lt;EMPTY&gt;

### DoSomeOtherThing {#InOutProtocol.DoSomeOtherThing}



#### Request {#InOutProtocol.DoSomeOtherThing_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>param</code></td>
            <td>
                <code><a class='link' href='#SomeType'>SomeType</a>?</code>
            </td>
        </tr></table>


#### Response {#InOutProtocol.DoSomeOtherThing_Response}
&lt;EMPTY&gt;

### DoSomething {#InOutProtocol.DoSomething}



#### Request {#InOutProtocol.DoSomething_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>param</code></td>
            <td>
                <code><a class='link' href='#SomeType'>SomeType</a></code>
            </td>
        </tr></table>


#### Response {#InOutProtocol.DoSomething_Response}
&lt;EMPTY&gt;



## **STRUCTS**

### MutableField  {#MutableField data-text="MutableField"}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=21)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MutableField.some_string">
            <td><code>some_string</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MutableField.some_other_string">
            <td><code>some_other_string</code></td>
            <td>
                <code>string?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MutableField.some_default_string">
            <td><code>some_default_string</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SomeType  {#SomeType data-text="SomeType"}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=6)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SomeType.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### VectorFieldInStruct  {#VectorFieldInStruct data-text="VectorFieldInStruct"}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorFieldInStruct.the_vector">
            <td><code>the_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="VectorFieldInStruct.the_other_vector">
            <td><code>the_other_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="VectorFieldInStruct.the_mutable_vector">
            <td><code>the_mutable_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="VectorFieldInStruct.the_mutable_vector_of_boxes">
            <td><code>the_mutable_vector_of_boxes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="VectorFieldInStruct.the_default_vector">
            <td><code>the_default_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













