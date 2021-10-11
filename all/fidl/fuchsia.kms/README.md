<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.kms



## **PROTOCOLS**

## AsymmetricPrivateKey {#AsymmetricPrivateKey}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=150)*



### GetKeyAlgorithm {#AsymmetricPrivateKey.GetKeyAlgorithm}

<p>Get the key algorithm.</p>


#### Request {#AsymmetricPrivateKey.GetKeyAlgorithm_Request}
&lt;EMPTY&gt;


#### Response {#AsymmetricPrivateKey.GetKeyAlgorithm_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AsymmetricPrivateKey_GetKeyAlgorithm_Result'>AsymmetricPrivateKey_GetKeyAlgorithm_Result</a></code>
            </td>
        </tr></table>

### GetKeyOrigin {#AsymmetricPrivateKey.GetKeyOrigin}

<p>Get the key origin (generated/imported).</p>


#### Request {#AsymmetricPrivateKey.GetKeyOrigin_Request}
&lt;EMPTY&gt;


#### Response {#AsymmetricPrivateKey.GetKeyOrigin_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Key_GetKeyOrigin_Result'>Key_GetKeyOrigin_Result</a></code>
            </td>
        </tr></table>

### GetKeyProvider {#AsymmetricPrivateKey.GetKeyProvider}

<p>Get the name for the crypto provider backing up the key.</p>


#### Request {#AsymmetricPrivateKey.GetKeyProvider_Request}
&lt;EMPTY&gt;


#### Response {#AsymmetricPrivateKey.GetKeyProvider_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Key_GetKeyProvider_Result'>Key_GetKeyProvider_Result</a></code>
            </td>
        </tr></table>

### GetPublicKey {#AsymmetricPrivateKey.GetPublicKey}

<p>Get the DER format public key for the current private key.</p>


#### Request {#AsymmetricPrivateKey.GetPublicKey_Request}
&lt;EMPTY&gt;


#### Response {#AsymmetricPrivateKey.GetPublicKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AsymmetricPrivateKey_GetPublicKey_Result'>AsymmetricPrivateKey_GetPublicKey_Result</a></code>
            </td>
        </tr></table>

### Sign {#AsymmetricPrivateKey.Sign}

<p>Sign <code>data</code> using the current key. <code>data</code> needs to be less than <code>MAX_DATA_SIZE</code> bytes.</p>


#### Request {#AsymmetricPrivateKey.Sign_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#AsymmetricPrivateKey.Sign_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AsymmetricPrivateKey_Sign_Result'>AsymmetricPrivateKey_Sign_Result</a></code>
            </td>
        </tr></table>

## Key {#Key}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=138)*



### GetKeyOrigin {#Key.GetKeyOrigin}

<p>Get the key origin (generated/imported).</p>


#### Request {#Key.GetKeyOrigin_Request}
&lt;EMPTY&gt;


#### Response {#Key.GetKeyOrigin_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Key_GetKeyOrigin_Result'>Key_GetKeyOrigin_Result</a></code>
            </td>
        </tr></table>

### GetKeyProvider {#Key.GetKeyProvider}

<p>Get the name for the crypto provider backing up the key.</p>


#### Request {#Key.GetKeyProvider_Request}
&lt;EMPTY&gt;


#### Response {#Key.GetKeyProvider_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Key_GetKeyProvider_Result'>Key_GetKeyProvider_Result</a></code>
            </td>
        </tr></table>

## KeyManager {#KeyManager}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=64)*



### DeleteKey {#KeyManager.DeleteKey}

<p>Delete a key.</p>
<p>Delete a key for <code>key_name</code>.  For all the current handle to the deleted key, they would
become invalid and all following requests on those handles would return <code>KEY_NOT_FOUND</code>, user
should close the invalid handles once get <code>KEY_NOT_FOUND</code> error.</p>


#### Request {#KeyManager.DeleteKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response {#KeyManager.DeleteKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#KeyManager_DeleteKey_Result'>KeyManager_DeleteKey_Result</a></code>
            </td>
        </tr></table>

### GenerateAsymmetricKey {#KeyManager.GenerateAsymmetricKey}

<p>Generate an asymmetric key.</p>
<p>Generate an asymmetric key using <code>key_name</code> as the unique name. <code>key</code> is the generated
asymmetric key interface request. If the <code>key_name</code> is not unique, you would get
<code>KEY_ALREADY_EXISTS</code>. The generated key can be used to sign data. The algorithm used for
generating asymmetric key is <code>ECDSA_SHA512_P521</code>.</p>


#### Request {#KeyManager.GenerateAsymmetricKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>key</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AsymmetricPrivateKey'>AsymmetricPrivateKey</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#KeyManager.GenerateAsymmetricKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#KeyManager_GenerateAsymmetricKey_Result'>KeyManager_GenerateAsymmetricKey_Result</a></code>
            </td>
        </tr></table>

### GenerateAsymmetricKeyWithAlgorithm {#KeyManager.GenerateAsymmetricKeyWithAlgorithm}

<p>Generate an asymmetric key with a specific algorithm.</p>
<p>Generate an asymmetric key using <code>key_name</code> as the unique name and <code>key_algorithm</code> as
algorithm. <code>key</code> is the generated asymmetric key interface request. If the <code>key_name</code> is not
unique, you would get <code>KEY_ALREADY_EXISTS</code>.</p>


#### Request {#KeyManager.GenerateAsymmetricKeyWithAlgorithm_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>key_algorithm</code></td>
            <td>
                <code><a class='link' href='#AsymmetricKeyAlgorithm'>AsymmetricKeyAlgorithm</a></code>
            </td>
        </tr><tr>
            <td><code>key</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AsymmetricPrivateKey'>AsymmetricPrivateKey</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#KeyManager.GenerateAsymmetricKeyWithAlgorithm_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#KeyManager_GenerateAsymmetricKeyWithAlgorithm_Result'>KeyManager_GenerateAsymmetricKeyWithAlgorithm_Result</a></code>
            </td>
        </tr></table>

### GetAsymmetricPrivateKey {#KeyManager.GetAsymmetricPrivateKey}

<p>Get an asymmetric private key handle.</p>
<p>Get an asymmetric private key handle using the <code>key_name</code>. If such key is not found, would
return <code>KEY_NOT_FOUND</code>.</p>


#### Request {#KeyManager.GetAsymmetricPrivateKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>key</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AsymmetricPrivateKey'>AsymmetricPrivateKey</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#KeyManager.GetAsymmetricPrivateKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#KeyManager_GetAsymmetricPrivateKey_Result'>KeyManager_GetAsymmetricPrivateKey_Result</a></code>
            </td>
        </tr></table>

### ImportAsymmetricPrivateKey {#KeyManager.ImportAsymmetricPrivateKey}

<p>Import an asymmetric private key with a specific algorithm.</p>
<p>Import an asymmetric private key using <code>key_name</code> as the unique name, <code>key_algorithm</code> as
algorithm and <code>data</code> as key data. <code>key</code> is imported asymmetric key interface request. Key
data should be in asn.1 encoded DER format. If the <code>key_name</code> is not unique, you would get
<code>KEY_ALREADY_EXISTS</code>.</p>


#### Request {#KeyManager.ImportAsymmetricPrivateKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr><tr>
            <td><code>key_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>key_algorithm</code></td>
            <td>
                <code><a class='link' href='#AsymmetricKeyAlgorithm'>AsymmetricKeyAlgorithm</a></code>
            </td>
        </tr><tr>
            <td><code>key</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AsymmetricPrivateKey'>AsymmetricPrivateKey</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#KeyManager.ImportAsymmetricPrivateKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#KeyManager_ImportAsymmetricPrivateKey_Result'>KeyManager_ImportAsymmetricPrivateKey_Result</a></code>
            </td>
        </tr></table>

### SealData {#KeyManager.SealData}

<p>Seal data to an encrypted form.</p>
<p>Seal data to an encrypted form. The sealed data can only be unsealed by the same KMS instance
by using UnsealData. <code>plain_text</code> needs to be less than <code>MAX_DATA_SIZE</code> bytes.</p>


#### Request {#KeyManager.SealData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plain_text</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#KeyManager.SealData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#KeyManager_SealData_Result'>KeyManager_SealData_Result</a></code>
            </td>
        </tr></table>

### UnsealData {#KeyManager.UnsealData}

<p>Unseal sealed data.</p>
<p>Unseal data previously sealed by this KMS instance.</p>


#### Request {#KeyManager.UnsealData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cipher_text</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr></table>


#### Response {#KeyManager.UnsealData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#KeyManager_UnsealData_Result'>KeyManager_UnsealData_Result</a></code>
            </td>
        </tr></table>

## StatelessKeyManager {#StatelessKeyManager}
*Defined in [fuchsia.kms/key_manager_stateless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager_stateless.fidl;l=10)*



### GetHardwareDerivedKey {#StatelessKeyManager.GetHardwareDerivedKey}

<p>Get a hardware key derived key.</p>
<p>Get a key derived from hardware root key using <code>key_info</code> as info and the trusted app ID
as salt. This call is deterministic and always returns the same result if given the same
<code>key_info</code> on the same device and would be different across different devices if they have
different hardware keys.</p>


#### Request {#StatelessKeyManager.GetHardwareDerivedKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key_info</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
        </tr></table>


#### Response {#StatelessKeyManager.GetHardwareDerivedKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#StatelessKeyManager_GetHardwareDerivedKey_Result'>StatelessKeyManager_GetHardwareDerivedKey_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AsymmetricPrivateKey_GetKeyAlgorithm_Response  {#AsymmetricPrivateKey_GetKeyAlgorithm_Response data-text="AsymmetricPrivateKey_GetKeyAlgorithm_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=164)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AsymmetricPrivateKey_GetKeyAlgorithm_Response.key_algorithm">
            <td><code>key_algorithm</code></td>
            <td>
                <code><a class='link' href='#AsymmetricKeyAlgorithm'>AsymmetricKeyAlgorithm</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AsymmetricPrivateKey_GetPublicKey_Response  {#AsymmetricPrivateKey_GetPublicKey_Response data-text="AsymmetricPrivateKey_GetPublicKey_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=160)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AsymmetricPrivateKey_GetPublicKey_Response.public_key">
            <td><code>public_key</code></td>
            <td>
                <code><a class='link' href='#PublicKey'>PublicKey</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AsymmetricPrivateKey_Sign_Response  {#AsymmetricPrivateKey_Sign_Response data-text="AsymmetricPrivateKey_Sign_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=156)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AsymmetricPrivateKey_Sign_Response.signature">
            <td><code>signature</code></td>
            <td>
                <code><a class='link' href='#Signature'>Signature</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### KeyManager_DeleteKey_Response  {#KeyManager_DeleteKey_Response data-text="KeyManager_DeleteKey_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=135)*




&lt;EMPTY&gt;

### KeyManager_GenerateAsymmetricKeyWithAlgorithm_Response  {#KeyManager_GenerateAsymmetricKeyWithAlgorithm_Response data-text="KeyManager_GenerateAsymmetricKeyWithAlgorithm_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=104)*




&lt;EMPTY&gt;

### KeyManager_GenerateAsymmetricKey_Response  {#KeyManager_GenerateAsymmetricKey_Response data-text="KeyManager_GenerateAsymmetricKey_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=93)*




&lt;EMPTY&gt;

### KeyManager_GetAsymmetricPrivateKey_Response  {#KeyManager_GetAsymmetricPrivateKey_Response data-text="KeyManager_GetAsymmetricPrivateKey_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=126)*




&lt;EMPTY&gt;

### KeyManager_ImportAsymmetricPrivateKey_Response  {#KeyManager_ImportAsymmetricPrivateKey_Response data-text="KeyManager_ImportAsymmetricPrivateKey_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=117)*




&lt;EMPTY&gt;

### KeyManager_SealData_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#KeyManager_SealData_Response data-text="KeyManager_SealData_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=71)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="KeyManager_SealData_Response.cipher_text">
            <td><code>cipher_text</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### KeyManager_UnsealData_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#KeyManager_UnsealData_Response data-text="KeyManager_UnsealData_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=80)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="KeyManager_UnsealData_Response.plain_text">
            <td><code>plain_text</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Key_GetKeyOrigin_Response  {#Key_GetKeyOrigin_Response data-text="Key_GetKeyOrigin_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=140)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Key_GetKeyOrigin_Response.key_origin">
            <td><code>key_origin</code></td>
            <td>
                <code><a class='link' href='#KeyOrigin'>KeyOrigin</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Key_GetKeyProvider_Response  {#Key_GetKeyProvider_Response data-text="Key_GetKeyProvider_Response"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=145)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Key_GetKeyProvider_Response.key_provider">
            <td><code>key_provider</code></td>
            <td>
                <code><a class='link' href='#KeyProvider'>KeyProvider</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PublicKey  {#PublicKey data-text="PublicKey"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=59)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PublicKey.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Signature  {#Signature data-text="Signature"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=55)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Signature.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;[512]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StatelessKeyManager_GetHardwareDerivedKey_Response  {#StatelessKeyManager_GetHardwareDerivedKey_Response data-text="StatelessKeyManager_GetHardwareDerivedKey_Response"}
*Defined in [fuchsia.kms/key_manager_stateless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager_stateless.fidl;l=19)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StatelessKeyManager_GetHardwareDerivedKey_Response.derived_key">
            <td><code>derived_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AsymmetricKeyAlgorithm [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AsymmetricKeyAlgorithm}
Type: <code>uint32</code>

*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=24)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AsymmetricKeyAlgorithm.RSA_SSA_PSS_SHA256_2048">
            <td><code>RSA_SSA_PSS_SHA256_2048</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.RSA_SSA_PSS_SHA256_3072">
            <td><code>RSA_SSA_PSS_SHA256_3072</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.RSA_SSA_PSS_SHA512_4096">
            <td><code>RSA_SSA_PSS_SHA512_4096</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.RSA_SSA_PKCS1_SHA256_2048">
            <td><code>RSA_SSA_PKCS1_SHA256_2048</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.RSA_SSA_PKCS1_SHA256_3072">
            <td><code>RSA_SSA_PKCS1_SHA256_3072</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.RSA_SSA_PKCS1_SHA512_4096">
            <td><code>RSA_SSA_PKCS1_SHA512_4096</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.ECDSA_SHA256_P256">
            <td><code>ECDSA_SHA256_P256</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.ECDSA_SHA512_P384">
            <td><code>ECDSA_SHA512_P384</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="AsymmetricKeyAlgorithm.ECDSA_SHA512_P521">
            <td><code>ECDSA_SHA512_P521</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr></table>

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>1</code></td>
            <td><p>Internal unexpected error.</p>

</td>
        </tr><tr id="Error.KEY_ALREADY_EXISTS">
            <td><code>KEY_ALREADY_EXISTS</code></td>
            <td><code>2</code></td>
            <td><p>When trying to create/import a new key but a key with the same name already exists.</p>

</td>
        </tr><tr id="Error.KEY_NOT_FOUND">
            <td><code>KEY_NOT_FOUND</code></td>
            <td><code>3</code></td>
            <td><p>When the key you are trying to use is not found.</p>

</td>
        </tr><tr id="Error.PARSE_KEY_ERROR">
            <td><code>PARSE_KEY_ERROR</code></td>
            <td><code>4</code></td>
            <td><p>When the key material could not be parsed.</p>

</td>
        </tr><tr id="Error.INPUT_TOO_LARGE">
            <td><code>INPUT_TOO_LARGE</code></td>
            <td><code>5</code></td>
            <td><p>When the size for input data is larger than <code>MAX_DATA_SIZE</code>.</p>

</td>
        </tr></table>

### KeyOrigin [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#KeyOrigin}
Type: <code>uint32</code>

*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=36)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="KeyOrigin.GENERATED">
            <td><code>GENERATED</code></td>
            <td><code>1</code></td>
            <td><p>The key was generated in this KMS instance.</p>

</td>
        </tr><tr id="KeyOrigin.IMPORTED">
            <td><code>IMPORTED</code></td>
            <td><code>2</code></td>
            <td><p>The key was imported.</p>

</td>
        </tr></table>

### KeyProvider [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#KeyProvider}
Type: <code>uint32</code>

*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=43)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="KeyProvider.MOCK_PROVIDER">
            <td><code>MOCK_PROVIDER</code></td>
            <td><code>1</code></td>
            <td><p>A mock provider only used for unit testing.</p>

</td>
        </tr><tr id="KeyProvider.SOFTWARE_PROVIDER">
            <td><code>SOFTWARE_PROVIDER</code></td>
            <td><code>2</code></td>
            <td><p>A software provider that uses rust AesGcm trait for symmetric key operation and mundane for
asymmetric key operation.</p>

</td>
        </tr><tr id="KeyProvider.SOFTWARE_ASYMMETRIC_ONLY_PROVIDER">
            <td><code>SOFTWARE_ASYMMETRIC_ONLY_PROVIDER</code></td>
            <td><code>3</code></td>
            <td><p>A software provider that only supports mundane-based asymmetric key operation.</p>

</td>
        </tr><tr id="KeyProvider.OPTEE_PROVIDER">
            <td><code>OPTEE_PROVIDER</code></td>
            <td><code>4</code></td>
            <td><p>A crypto provider based on Keysafe Trusted App in OPTEE.</p>

</td>
        </tr></table>





## **UNIONS**

### AsymmetricPrivateKey_GetKeyAlgorithm_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AsymmetricPrivateKey_GetKeyAlgorithm_Result data-text="AsymmetricPrivateKey_GetKeyAlgorithm_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=164)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AsymmetricPrivateKey_GetKeyAlgorithm_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AsymmetricPrivateKey_GetKeyAlgorithm_Response'>AsymmetricPrivateKey_GetKeyAlgorithm_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AsymmetricPrivateKey_GetKeyAlgorithm_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AsymmetricPrivateKey_GetPublicKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AsymmetricPrivateKey_GetPublicKey_Result data-text="AsymmetricPrivateKey_GetPublicKey_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=160)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AsymmetricPrivateKey_GetPublicKey_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AsymmetricPrivateKey_GetPublicKey_Response'>AsymmetricPrivateKey_GetPublicKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AsymmetricPrivateKey_GetPublicKey_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AsymmetricPrivateKey_Sign_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AsymmetricPrivateKey_Sign_Result data-text="AsymmetricPrivateKey_Sign_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=156)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AsymmetricPrivateKey_Sign_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AsymmetricPrivateKey_Sign_Response'>AsymmetricPrivateKey_Sign_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AsymmetricPrivateKey_Sign_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### KeyManager_DeleteKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#KeyManager_DeleteKey_Result data-text="KeyManager_DeleteKey_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=135)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="KeyManager_DeleteKey_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#KeyManager_DeleteKey_Response'>KeyManager_DeleteKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="KeyManager_DeleteKey_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### KeyManager_GenerateAsymmetricKeyWithAlgorithm_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#KeyManager_GenerateAsymmetricKeyWithAlgorithm_Result data-text="KeyManager_GenerateAsymmetricKeyWithAlgorithm_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=104)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="KeyManager_GenerateAsymmetricKeyWithAlgorithm_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#KeyManager_GenerateAsymmetricKeyWithAlgorithm_Response'>KeyManager_GenerateAsymmetricKeyWithAlgorithm_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="KeyManager_GenerateAsymmetricKeyWithAlgorithm_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### KeyManager_GenerateAsymmetricKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#KeyManager_GenerateAsymmetricKey_Result data-text="KeyManager_GenerateAsymmetricKey_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=93)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="KeyManager_GenerateAsymmetricKey_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#KeyManager_GenerateAsymmetricKey_Response'>KeyManager_GenerateAsymmetricKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="KeyManager_GenerateAsymmetricKey_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### KeyManager_GetAsymmetricPrivateKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#KeyManager_GetAsymmetricPrivateKey_Result data-text="KeyManager_GetAsymmetricPrivateKey_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=126)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="KeyManager_GetAsymmetricPrivateKey_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#KeyManager_GetAsymmetricPrivateKey_Response'>KeyManager_GetAsymmetricPrivateKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="KeyManager_GetAsymmetricPrivateKey_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### KeyManager_ImportAsymmetricPrivateKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#KeyManager_ImportAsymmetricPrivateKey_Result data-text="KeyManager_ImportAsymmetricPrivateKey_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=117)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="KeyManager_ImportAsymmetricPrivateKey_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#KeyManager_ImportAsymmetricPrivateKey_Response'>KeyManager_ImportAsymmetricPrivateKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="KeyManager_ImportAsymmetricPrivateKey_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### KeyManager_SealData_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#KeyManager_SealData_Result data-text="KeyManager_SealData_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=71)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="KeyManager_SealData_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#KeyManager_SealData_Response'>KeyManager_SealData_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="KeyManager_SealData_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### KeyManager_UnsealData_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#KeyManager_UnsealData_Result data-text="KeyManager_UnsealData_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=80)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="KeyManager_UnsealData_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#KeyManager_UnsealData_Response'>KeyManager_UnsealData_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="KeyManager_UnsealData_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Key_GetKeyOrigin_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Key_GetKeyOrigin_Result data-text="Key_GetKeyOrigin_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=140)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Key_GetKeyOrigin_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Key_GetKeyOrigin_Response'>Key_GetKeyOrigin_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Key_GetKeyOrigin_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Key_GetKeyProvider_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Key_GetKeyProvider_Result data-text="Key_GetKeyProvider_Result"}
*Defined in [fuchsia.kms/key_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=145)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Key_GetKeyProvider_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Key_GetKeyProvider_Response'>Key_GetKeyProvider_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Key_GetKeyProvider_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StatelessKeyManager_GetHardwareDerivedKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#StatelessKeyManager_GetHardwareDerivedKey_Result data-text="StatelessKeyManager_GetHardwareDerivedKey_Result"}
*Defined in [fuchsia.kms/key_manager_stateless.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager_stateless.fidl;l=19)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="StatelessKeyManager_GetHardwareDerivedKey_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#StatelessKeyManager_GetHardwareDerivedKey_Response'>StatelessKeyManager_GetHardwareDerivedKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StatelessKeyManager_GetHardwareDerivedKey_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_DATA_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=9">MAX_DATA_SIZE</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_HARDWARE_DERIVED_KEY_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager_stateless.fidl;l=7">MAX_HARDWARE_DERIVED_KEY_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_HARDWARE_DERIVE_KEY_INFO_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager_stateless.fidl;l=6">MAX_HARDWARE_DERIVE_KEY_INFO_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_KEY_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.kms/key_manager.fidl;l=8">MAX_KEY_NAME_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



