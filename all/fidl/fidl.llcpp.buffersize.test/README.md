<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.llcpp.buffersize.test



## **PROTOCOLS**

## Protocol {#Protocol}
*Defined in [fidl.llcpp.buffersize.test/buffersize.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/message_container/buffersize.test.fidl;l=6)*



### EventOf256Bytes {#Protocol.EventOf256Bytes}





#### Response {#Protocol.EventOf256Bytes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[240]</code>
            </td>
        </tr></table>

### RequestOf512Bytes {#Protocol.RequestOf512Bytes}



#### Request {#Protocol.RequestOf512Bytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[496]</code>
            </td>
        </tr></table>



### RequestOf512BytesAndResponseOf256Bytes {#Protocol.RequestOf512BytesAndResponseOf256Bytes}



#### Request {#Protocol.RequestOf512BytesAndResponseOf256Bytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[496]</code>
            </td>
        </tr></table>


#### Response {#Protocol.RequestOf512BytesAndResponseOf256Bytes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[240]</code>
            </td>
        </tr></table>

### RequestOf513Bytes {#Protocol.RequestOf513Bytes}



#### Request {#Protocol.RequestOf513Bytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8[497]</code>
            </td>
        </tr></table>





## **STRUCTS**













