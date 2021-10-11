<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.tpmimpl



## **PROTOCOLS**

## TpmImpl {#TpmImpl}
*Defined in [fuchsia.hardware.tpmimpl/tpmimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=10)*



### ConnectServer {#TpmImpl.ConnectServer}

<p>Tells the TPM implementation driver to start listening for fuchsia.hardware.tpmimpl messages
on |server|.
See //sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl.</p>


#### Request {#TpmImpl.ConnectServer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#TpmImpl.ConnectServer_Response}
&lt;EMPTY&gt;

## TpmImpl {#TpmImpl}
*Defined in [fuchsia.hardware.tpmimpl/tpmimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=35)*

<p>Provides access to a TPM device.</p>


### Read {#TpmImpl.Read}

<p>Read |count| bytes from |address| in locality |locality|.</p>


#### Request {#TpmImpl.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>locality</code></td>
            <td>
                <code><a class='link' href='#Locality'>Locality</a></code>
            </td>
        </tr><tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#RegisterAddress'>RegisterAddress</a></code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#TpmImpl.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TpmImpl_Read_Result'>TpmImpl_Read_Result</a></code>
            </td>
        </tr></table>

### Write {#TpmImpl.Write}

<p>Write |data| to |address| in |locality|.</p>


#### Request {#TpmImpl.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>locality</code></td>
            <td>
                <code><a class='link' href='#Locality'>Locality</a></code>
            </td>
        </tr><tr>
            <td><code>address</code></td>
            <td>
                <code><a class='link' href='#RegisterAddress'>RegisterAddress</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
        </tr></table>


#### Response {#TpmImpl.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TpmImpl_Write_Result'>TpmImpl_Write_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### TpmImpl_Read_Response  {#TpmImpl_Read_Response data-text="TpmImpl_Read_Response"}
*Defined in [fuchsia.hardware.tpmimpl/tpmimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=41)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TpmImpl_Read_Response.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TpmImpl_Write_Response  {#TpmImpl_Write_Response data-text="TpmImpl_Write_Response"}
*Defined in [fuchsia.hardware.tpmimpl/tpmimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=50)*




&lt;EMPTY&gt;



## **ENUMS**

### RegisterAddress [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RegisterAddress}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.tpmimpl/tpmimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=14)*

<p>TPM registers. See &quot;TCG PC Client Platform TPM Profile (PTP) Specification&quot;,
section 7.3.5 (I2C-TPM Registers) and 5.5.2.1 (FIFO Register Space
Addresses).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegisterAddress.TPM_ACCESS">
            <td><code>TPM_ACCESS</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_INT_ENABLE">
            <td><code>TPM_INT_ENABLE</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_INT_STATUS">
            <td><code>TPM_INT_STATUS</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_INT_CAPABILITY">
            <td><code>TPM_INT_CAPABILITY</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_STS">
            <td><code>TPM_STS</code></td>
            <td><code>24</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_HASH_END">
            <td><code>TPM_HASH_END</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_DATA_FIFO">
            <td><code>TPM_DATA_FIFO</code></td>
            <td><code>36</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_HASH_START">
            <td><code>TPM_HASH_START</code></td>
            <td><code>40</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_INTERFACE_ID">
            <td><code>TPM_INTERFACE_ID</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_DID_VID">
            <td><code>TPM_DID_VID</code></td>
            <td><code>3840</code></td>
            <td>
</td>
        </tr><tr id="RegisterAddress.TPM_RID">
            <td><code>TPM_RID</code></td>
            <td><code>3844</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### TpmImpl_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TpmImpl_Read_Result data-text="TpmImpl_Read_Result"}
*Defined in [fuchsia.hardware.tpmimpl/tpmimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=41)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TpmImpl_Read_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TpmImpl_Read_Response'>TpmImpl_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TpmImpl_Read_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TpmImpl_Write_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TpmImpl_Write_Result data-text="TpmImpl_Write_Result"}
*Defined in [fuchsia.hardware.tpmimpl/tpmimpl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=50)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TpmImpl_Write_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TpmImpl_Write_Response'>TpmImpl_Write_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TpmImpl_Write_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="TPM_MAX_DATA_TRANSFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=32">TPM_MAX_DATA_TRANSFER</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum possible amount of data that could be transferred in a single
transaction. Note that not all TPMs will support this amount, and the
TPM_INT_CAPABILITY and TPM_STS registers should be queried to get the actual
maximum.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Locality">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tpmimpl/tpmimpl.fidl;l=9">Locality</a></td>
            <td>
                <code>uint8</code></td>
            <td><p>TPM supports up to 255 localities.</p>

</td>
        </tr></table>

