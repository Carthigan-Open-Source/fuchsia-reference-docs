[TOC]

# llcpptest.flexible.test


## **PROTOCOLS**

## ReceiveFlexibleEnvelope {#ReceiveFlexibleEnvelope}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=21)*

<p>The server will be implemented manually to purposefully return xunion/tables
with an unknown ordinal.</p>

### GetUnknownTableMoreBytes {#llcpptest.flexible.test/ReceiveFlexibleEnvelope.GetUnknownTableMoreBytes}

<p>Receive a table with an unknown ordinal (suppose coming from a newer
server) which contains more bytes than the current max message size.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#FlexibleTable'>FlexibleTable</a></code>
            </td>
        </tr></table>

### GetUnknownTableMoreHandles {#llcpptest.flexible.test/ReceiveFlexibleEnvelope.GetUnknownTableMoreHandles}

<p>Receive a table with an unknown ordinal (suppose coming from a newer
server) which contains more handles than the current max message handle
count.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>t</code></td>
            <td>
                <code><a class='link' href='#FlexibleTable'>FlexibleTable</a></code>
            </td>
        </tr></table>

### GetUnknownXUnionMoreBytes {#llcpptest.flexible.test/ReceiveFlexibleEnvelope.GetUnknownXUnionMoreBytes}

<p>Receive a xunion with an unknown ordinal (suppose coming from a newer
server) which contains more bytes than the current max message size.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#FlexibleXUnion'>FlexibleXUnion</a></code>
            </td>
        </tr></table>

### GetUnknownXUnionMoreHandles {#llcpptest.flexible.test/ReceiveFlexibleEnvelope.GetUnknownXUnionMoreHandles}

<p>Receive a xunion with an unknown ordinal (suppose coming from a newer
server) which contains more handles than the current max message handle
count.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#FlexibleXUnion'>FlexibleXUnion</a></code>
            </td>
        </tr></table>

## ReceiveStrictEnvelope {#ReceiveStrictEnvelope}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=54)*

<p>Test that the response to GetBoundedXUnion could be allocated on the stack,
while that to GetUnboundedXUnion is allocated on the heap, through
compile-time assertions.</p>

### GetBoundedXUnion {#llcpptest.flexible.test/ReceiveStrictEnvelope.GetBoundedXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#StrictBoundedXUnion'>StrictBoundedXUnion</a></code>
            </td>
        </tr></table>

### GetUnboundedXUnion {#llcpptest.flexible.test/ReceiveStrictEnvelope.GetUnboundedXUnion}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### FlexibleTable {#FlexibleTable}


*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=14)*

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
            <td></td>
        </tr><tr id="FlexibleTable.want_more_than_4_handles_at_ordinal_4">
            <td>2</td>
            <td><code>want_more_than_4_handles_at_ordinal_4</code></td>
            <td>
                <code>handle[4]</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### FlexibleXUnion {#FlexibleXUnion}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=7)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FlexibleXUnion.want_more_than_30_bytes">
            <td><code>want_more_than_30_bytes</code></td>
            <td>
                <code>uint8[30]</code>
            </td>
            <td></td>
        </tr><tr id="FlexibleXUnion.want_more_than_4_handles">
            <td><code>want_more_than_4_handles</code></td>
            <td>
                <code>handle[4]</code>
            </td>
            <td></td>
        </tr></table>

### StrictBoundedXUnion {#StrictBoundedXUnion}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=41)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StrictBoundedXUnion.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint8&gt;[200]</code>
            </td>
            <td></td>
        </tr></table>

### StrictUnboundedXUnion {#StrictUnboundedXUnion}
*Defined in [llcpptest.flexible.test/flexible.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/llcpp/tests/integration/flexible.test.fidl;l=45)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="StrictUnboundedXUnion.v">
            <td><code>v</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr></table>







