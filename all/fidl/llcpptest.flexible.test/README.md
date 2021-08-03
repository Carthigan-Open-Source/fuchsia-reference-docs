<link rel="stylesheet" href="../style.css" />

[TOC]

# llcpptest.flexible.test



## **PROTOCOLS**

## ReceiveFlexibleEnvelope {#ReceiveFlexibleEnvelope}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=22)*

<p>The server will be implemented manually to purposefully return xunion/tables
with an unknown ordinal.</p>


### GetUnknownTableMoreBytes {#ReceiveFlexibleEnvelope.GetUnknownTableMoreBytes}

<p>Receive a table with an unknown ordinal (suppose coming from a newer
server) which contains more bytes than the current max message size.</p>


#### Request {#ReceiveFlexibleEnvelope.GetUnknownTableMoreBytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReceiveFlexibleEnvelope.GetUnknownTableMoreBytes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#FlexibleTable'>FlexibleTable</a></code>
            </td>
        </tr></table>

### GetUnknownTableMoreHandles {#ReceiveFlexibleEnvelope.GetUnknownTableMoreHandles}

<p>Receive a table with an unknown ordinal (suppose coming from a newer
server) which contains more handles than the current max message handle
count.</p>


#### Request {#ReceiveFlexibleEnvelope.GetUnknownTableMoreHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReceiveFlexibleEnvelope.GetUnknownTableMoreHandles_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#FlexibleTable'>FlexibleTable</a></code>
            </td>
        </tr></table>

### GetUnknownXUnionMoreBytes {#ReceiveFlexibleEnvelope.GetUnknownXUnionMoreBytes}

<p>Receive a xunion with an unknown ordinal (suppose coming from a newer
server) which contains more bytes than the current max message size.</p>


#### Request {#ReceiveFlexibleEnvelope.GetUnknownXUnionMoreBytes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReceiveFlexibleEnvelope.GetUnknownXUnionMoreBytes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#FlexibleXUnion'>FlexibleXUnion</a></code>
            </td>
        </tr></table>

### GetUnknownXUnionMoreHandles {#ReceiveFlexibleEnvelope.GetUnknownXUnionMoreHandles}

<p>Receive a xunion with an unknown ordinal (suppose coming from a newer
server) which contains more handles than the current max message handle
count.</p>


#### Request {#ReceiveFlexibleEnvelope.GetUnknownXUnionMoreHandles_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReceiveFlexibleEnvelope.GetUnknownXUnionMoreHandles_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#FlexibleXUnion'>FlexibleXUnion</a></code>
            </td>
        </tr></table>

## ReceiveStrictEnvelope {#ReceiveStrictEnvelope}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=63)*

<p>Test that the response to GetBoundedXUnion could be allocated on the stack,
while that to GetUnboundedXUnion is allocated on the heap, through
compile-time assertions.</p>


### GetBoundedXUnion {#ReceiveStrictEnvelope.GetBoundedXUnion}



#### Request {#ReceiveStrictEnvelope.GetBoundedXUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReceiveStrictEnvelope.GetBoundedXUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#StrictBoundedXUnion'>StrictBoundedXUnion</a></code>
            </td>
        </tr></table>

### GetUnboundedXUnion {#ReceiveStrictEnvelope.GetUnboundedXUnion}



#### Request {#ReceiveStrictEnvelope.GetUnboundedXUnion_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReceiveStrictEnvelope.GetUnboundedXUnion_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#StrictUnboundedXUnion'>StrictUnboundedXUnion</a></code>
            </td>
        </tr></table>



## **STRUCTS**





## **TABLES**

### FlexibleTable [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FlexibleTable data-text="FlexibleTable"}


*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=15)*

<p>Only one of the fields will be set by the server. This allows
the transaction to infer which field is present. See flexible_test.cc.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="FlexibleTable.want_more_than_30_bytes_at_ordinal_3">
            <td>1</td>
            <td><code>want_more_than_30_bytes_at_ordinal_3</code></td>
            <td>
                <code>uint8[30]</code>
            </td>
            <td>
</td>
        </tr><tr id="FlexibleTable.want_more_than_4_handles_at_ordinal_4">
            <td>2</td>
            <td><code>want_more_than_4_handles_at_ordinal_4</code></td>
            <td>
                <code>handle[4]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### FlexibleXUnion [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FlexibleXUnion data-text="FlexibleXUnion"}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=8)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FlexibleXUnion.want_more_than_30_bytes">
            <td><code>want_more_than_30_bytes</code></td>
            <td>
                <code>uint8[30]</code>
            </td>
            <td>
</td>
        </tr><tr id="FlexibleXUnion.want_more_than_4_handles">
            <td><code>want_more_than_4_handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
            <td>
</td>
        </tr></table>

### StrictBoundedXUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StrictBoundedXUnion data-text="StrictBoundedXUnion"}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StrictBoundedXUnion.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint8&gt;[200]</code>
            </td>
            <td>
</td>
        </tr></table>

### StrictUnboundedXUnion [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StrictUnboundedXUnion data-text="StrictUnboundedXUnion"}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StrictUnboundedXUnion.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr></table>







