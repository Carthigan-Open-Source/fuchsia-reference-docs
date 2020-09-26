[TOC]

# fidl.examples.example5


## **PROTOCOLS**

## Thing {#Thing}
*Defined in [fidl.examples.example5/example-5.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-5.test.fidl#34)*


### four_function {#fidl.examples.example5/Thing.four_function}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>r</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Thing'>Thing</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>r</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### one_function {#fidl.examples.example5/Thing.one_function}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### three_function {#fidl.examples.example5/Thing.three_function}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>r</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Thing'>Thing</a>&gt;</code>
            </td>
        </tr></table>



### two_function {#fidl.examples.example5/Thing.two_function}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>





## **STRUCTS**

### Point {#Point}
*Defined in [fidl.examples.example5/example-5.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-5.test.fidl#9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Point.x">
            <td><code>x</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Enum {#Enum}
Type: <code>uint32</code>

*Defined in [fidl.examples.example5/example-5.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-5.test.fidl#19)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Enum.x">
            <td><code>x</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr></table>

### Enum2 {#Enum2}
Type: <code>uint64</code>

*Defined in [fidl.examples.example5/example-5.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-5.test.fidl#23)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Enum2.enum_0">
            <td><code>enum_0</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Enum2.enum_1">
            <td><code>enum_1</code></td>
            <td><code>23</code></td>
            <td></td>
        </tr></table>

### Enum23 {#Enum23}
Type: <code>int32</code>

*Defined in [fidl.examples.example5/example-5.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-5.test.fidl#28)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Enum23.enum_3">
            <td><code>enum_3</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Enum23.enum_4">
            <td><code>enum_4</code></td>
            <td><code>-23</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### NotAPoint {#NotAPoint}
*Defined in [fidl.examples.example5/example-5.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-5.test.fidl#13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NotAPoint.x">
            <td><code>x</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="NotAPoint.y">
            <td><code>y</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr><tr id="NotAPoint.z">
            <td><code>z</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr></table>







