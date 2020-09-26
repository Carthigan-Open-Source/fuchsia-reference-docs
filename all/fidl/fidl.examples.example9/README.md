[TOC]

# fidl.examples.example9


## **PROTOCOLS**

## Echo {#Echo}
*Defined in [fidl.examples.example9/example-9.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-9.test.fidl#19)*


### Echo32 {#fidl.examples.example9/Echo.Echo32}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>uint32</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Echo64 {#fidl.examples.example9/Echo.Echo64}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>uint64</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### EchoChannel {#fidl.examples.example9/Echo.EchoChannel}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### EchoEnum {#fidl.examples.example9/Echo.EchoEnum}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#EchoMe'>EchoMe</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EchoMe'>EchoMe</a></code>
            </td>
        </tr></table>

### EchoHandle {#fidl.examples.example9/Echo.EchoHandle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr></table>

### EchoStruct {#fidl.examples.example9/Echo.EchoStruct}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#EchoMore'>EchoMore</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EchoMore'>EchoMore</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### EchoMore {#EchoMore}
*Defined in [fidl.examples.example9/example-9.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-9.test.fidl#14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EchoMore.first">
            <td><code>first</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EchoMore.second">
            <td><code>second</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EchoMe {#EchoMe}
Type: <code>uint32</code>

*Defined in [fidl.examples.example9/example-9.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/tools/fidl/examples/example-9.test.fidl#9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EchoMe.zero">
            <td><code>zero</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="EchoMe.one">
            <td><code>one</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>











