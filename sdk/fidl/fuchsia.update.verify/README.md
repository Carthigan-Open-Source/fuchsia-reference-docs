<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.update.verify



## **PROTOCOLS**

## BlobfsVerifier {#BlobfsVerifier}
*Defined in [fuchsia.update.verify/verify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.verify/verify.fidl;l=28)*

<p>An update verifier to determine if Blobfs is working as expected.</p>


### Verify {#BlobfsVerifier.Verify}

<p>Verifies the update we just applied does not compromise an OTA dependency.
If the verification fails, the <a class='link' href='#Verifier'>Verifier</a> should log the reason why.</p>
<p>The caller is responsible for setting any timeouts.</p>
<ul>
<li>request <code>options</code> the configuration to use when verifying.</li>
</ul>
<ul>
<li>response a <a class='link' href='#VerifyError'>VerifyError</a> describing why the verification failed.</li>
</ul>


#### Request {#BlobfsVerifier.Verify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#VerifyOptions'>VerifyOptions</a></code>
            </td>
        </tr></table>


#### Response {#BlobfsVerifier.Verify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Verifier_Verify_Result'>Verifier_Verify_Result</a></code>
            </td>
        </tr></table>

## Verifier {#Verifier}
*Defined in [fuchsia.update.verify/verify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.verify/verify.fidl;l=13)*

<p>An abstract representation of an update verifier, to be used when
verifying if an update should be committed. This is abstracted into a
separate protocol because in the future, we may add more verifiers.</p>
<p>This is unrelated to the verification in verified execution.</p>
<p>TODO(fxbug.dev/55846) migrate to services design.</p>


### Verify {#Verifier.Verify}

<p>Verifies the update we just applied does not compromise an OTA dependency.
If the verification fails, the <a class='link' href='#Verifier'>Verifier</a> should log the reason why.</p>
<p>The caller is responsible for setting any timeouts.</p>
<ul>
<li>request <code>options</code> the configuration to use when verifying.</li>
</ul>
<ul>
<li>response a <a class='link' href='#VerifyError'>VerifyError</a> describing why the verification failed.</li>
</ul>


#### Request {#Verifier.Verify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#VerifyOptions'>VerifyOptions</a></code>
            </td>
        </tr></table>


#### Response {#Verifier.Verify_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Verifier_Verify_Result'>Verifier_Verify_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Verifier_Verify_Response  {#Verifier_Verify_Response data-text="Verifier_Verify_Response"}
*Defined in [fuchsia.update.verify/verify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.verify/verify.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### VerifyError [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#VerifyError}
Type: <code>uint32</code>

*Defined in [fuchsia.update.verify/verify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.verify/verify.fidl;l=36)*

<p>A problem occured when doing an update verification.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="VerifyError.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### VerifyOptions  {#VerifyOptions data-text="VerifyOptions"}


*Defined in [fuchsia.update.verify/verify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.verify/verify.fidl;l=33)*

<p>A configuration for an update verification.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>



## **UNIONS**

### Verifier_Verify_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Verifier_Verify_Result data-text="Verifier_Verify_Result"}
*Defined in [fuchsia.update.verify/verify.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.verify/verify.fidl;l=23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Verifier_Verify_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Verifier_Verify_Response'>Verifier_Verify_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Verifier_Verify_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#VerifyError'>VerifyError</a></code>
            </td>
            <td>
</td>
        </tr></table>







