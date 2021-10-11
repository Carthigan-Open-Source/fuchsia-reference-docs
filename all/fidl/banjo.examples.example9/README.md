<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.example9



## **PROTOCOLS**

## Echo {#Echo}
*Defined in [banjo.examples.example9/example9.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/example9.test.fidl;l=20)*



### Echo32 {#Echo.Echo32}



#### Request {#Echo.Echo32_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>uint32</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Echo.Echo32_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Echo64 {#Echo.Echo64}



#### Request {#Echo.Echo64_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>uint64</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Echo.Echo64_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### EchoChannel {#Echo.EchoChannel}



#### Request {#Echo.EchoChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Echo.EchoChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>

### EchoEnum {#Echo.EchoEnum}



#### Request {#Echo.EchoEnum_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#EchoMe'>EchoMe</a></code>
            </td>
        </tr></table>


#### Response {#Echo.EchoEnum_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EchoMe'>EchoMe</a></code>
            </td>
        </tr></table>

### EchoHandle {#Echo.EchoHandle}



#### Request {#Echo.EchoHandle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr></table>


#### Response {#Echo.EchoHandle_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
        </tr></table>

### EchoStruct {#Echo.EchoStruct}



#### Request {#Echo.EchoStruct_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>req</code></td>
            <td>
                <code><a class='link' href='#EchoMore'>EchoMore</a></code>
            </td>
        </tr></table>


#### Response {#Echo.EchoStruct_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EchoMore'>EchoMore</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### EchoMore  {#EchoMore data-text="EchoMore"}
*Defined in [banjo.examples.example9/example9.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/example9.test.fidl;l=13)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EchoMore.first">
            <td><code>first</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EchoMore.second">
            <td><code>second</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### EchoMe [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#EchoMe}
Type: <code>uint32</code>

*Defined in [banjo.examples.example9/example9.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/example9.test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EchoMe.zero">
            <td><code>zero</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="EchoMe.one">
            <td><code>one</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="favorite_echo">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/example9.test.fidl;l=53">favorite_echo</a></td>
            
            <td>
</td>
        </tr>
    
</table>



