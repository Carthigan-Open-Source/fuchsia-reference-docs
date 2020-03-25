[TOC]

# fuchsia.weave


## **PROTOCOLS**

## Signer {#Signer}
*Defined in [fuchsia.weave/auth.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.weave/auth.fidl#18)*

<p>This protocol is used for signing operations with the factory-provisioned
Weave key.</p>

### SignHash {#SignHash}

<p>Sign the provided |hash| with the factory provisioned key. On success
the result is returned in |signature|. The signature must be of a type
that is supported by Weave, and must take the standard form of an ASN.1
DER SEQUENCE. This operation must support SHA1 and SHA256 hash values.</p>
<p>Currently, Weave only supports ECDSA signatures using the P224 curve,
however, to allow this protocol to support future changes to supported
Weave signatures the maximum size of the returned signature is set to
139 bytes which is the largest amount of space needed to return an
encoded ECDSA P521 signature.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hash</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Signer_SignHash_Result'>Signer_SignHash_Result</a></code>
            </td>
        </tr></table>

## FactoryDataManager {#FactoryDataManager}
*Defined in [fuchsia.weave/auth.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.weave/auth.fidl#35)*

<p>This protocol is used to retrieve factory data that may be encrypted at
rest.</p>

### GetPairingCode {#GetPairingCode}

<p>Return the device |pairing_code| on success.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FactoryDataManager_GetPairingCode_Result'>FactoryDataManager_GetPairingCode_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Signer_SignHash_Response {#Signer_SignHash_Response}
*Defined in [fuchsia.weave/auth.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.weave/auth.fidl#29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>signature</code></td>
            <td>
                <code>vector&lt;uint8&gt;[139]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FactoryDataManager_GetPairingCode_Response {#FactoryDataManager_GetPairingCode_Response}
*Defined in [fuchsia.weave/auth.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.weave/auth.fidl#37)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>pairing_code</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ErrorCode {#ErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.weave/auth.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.weave/auth.fidl#8)*

<p>Error codes for WeaveKeyStore operations.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FILE_NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td><p>Key/pairing code not found in storage.</p>
</td>
        </tr><tr>
            <td><code>CRYPTO_ERROR</code></td>
            <td><code>2</code></td>
            <td><p>Error occurred during cryptographic operations.</p>
</td>
        </tr></table>





## **UNIONS**

### Signer_SignHash_Result {#Signer_SignHash_Result}
*Defined in [fuchsia.weave/auth.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.weave/auth.fidl#29)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Signer_SignHash_Response'>Signer_SignHash_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
        </tr></table>

### FactoryDataManager_GetPairingCode_Result {#FactoryDataManager_GetPairingCode_Result}
*Defined in [fuchsia.weave/auth.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.weave/auth.fidl#37)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FactoryDataManager_GetPairingCode_Response'>FactoryDataManager_GetPairingCode_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
        </tr></table>







