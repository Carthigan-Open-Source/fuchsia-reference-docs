[TOC]

# banjo.examples.references


## **PROTOCOLS**

## InOutProtocol {#InOutProtocol}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=24)*


### DoSomeDefaultThing {#banjo.examples.references/InOutProtocol.DoSomeDefaultThing}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>param</code></td>
            <td>
                <code><a class='link' href='#SomeType'>SomeType</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DoSomeOtherThing {#banjo.examples.references/InOutProtocol.DoSomeOtherThing}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>param</code></td>
            <td>
                <code><a class='link' href='#SomeType'>SomeType</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### DoSomething {#banjo.examples.references/InOutProtocol.DoSomething}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>param</code></td>
            <td>
                <code><a class='link' href='#SomeType'>SomeType</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### MutableField {#MutableField}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MutableField.some_string">
            <td><code>some_string</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MutableField.some_other_string">
            <td><code>some_other_string</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MutableField.some_default_string">
            <td><code>some_default_string</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeType {#SomeType}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SomeType.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VectorFieldInStruct {#VectorFieldInStruct}
*Defined in [banjo.examples.references/references.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/references.test.fidl;l=11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VectorFieldInStruct.the_vector">
            <td><code>the_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorFieldInStruct.the_other_vector">
            <td><code>the_other_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VectorFieldInStruct.the_default_vector">
            <td><code>the_default_vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SomeType'>SomeType</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













