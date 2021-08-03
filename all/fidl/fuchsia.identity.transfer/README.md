<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.identity.transfer



## **PROTOCOLS**

## AccountManagerPeer {#AccountManagerPeer}
*Defined in [fuchsia.identity.transfer/account_transfer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_transfer.fidl;l=16)*

<p>The control protocol used by two AccountManager components on different
devices to exchange information.</p>
<p>Note: this is a sensitive interface and connections should only be created
between AccountManagers on remotely attested devices.  No components on
the same device should connect over this protocol.</p>


### ReceiveAccount {#AccountManagerPeer.ReceiveAccount}

<p>Requests an account transfer.
<code>lifetime</code> The lifetime that the transferred account should have
on the target device.
<code>account_transfer</code> The server end of an <code>AccountTransfer</code> channel.</p>


#### Request {#AccountManagerPeer.ReceiveAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lifetime</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Lifetime'>Lifetime</a></code>
            </td>
        </tr><tr>
            <td><code>account_transfer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#AccountTransfer'>AccountTransfer</a>&gt;</code>
            </td>
        </tr></table>



## AccountTransfer {#AccountTransfer}
*Defined in [fuchsia.identity.transfer/account_transfer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_transfer.fidl;l=38)*

<p>The control channel through which AccountManager components on different
devices communicate to execute an account transfer.</p>
<p>When an account needs to be transferred, the source device should request
an <code>AccountTransfer</code> connection using the <code>ReceiveAccount</code> method on the
<code>AccountManagerPeer</code> exposed by the target device.
Once the target device is ready, it sends an <code>OnTransferReady</code> containing
a <code>target_key</code>.
The source device should then encrypt the account using the <code>target_key</code>
and complete the transfer with <code>CompleteAccountTransfer</code>.
Once the account transfer is complete, the channel is closed.</p>


### CompleteAccountTransfer {#AccountTransfer.CompleteAccountTransfer}

<p>Completes the account transfer by sending the transfered data.
The data is opaque to the AccountManager binary, and should be
supplied and encrypted by the account handler on the source device
using the <code>target_key</code> received through <code>OnTransferReady</code>.</p>
<p>If the account is already present on the target device this fails
with UNSUPPORTED_OPERATION.</p>


#### Request {#AccountTransfer.CompleteAccountTransfer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>encrypted_account_data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr></table>


#### Response {#AccountTransfer.CompleteAccountTransfer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountTransfer_CompleteAccountTransfer_Result'>AccountTransfer_CompleteAccountTransfer_Result</a></code>
            </td>
        </tr></table>

### OnTransferReady {#AccountTransfer.OnTransferReady}

<p>This event is sent once by the target device when it has completed
preparing to receive an account.  The event contains a <code>target_key</code>
which should be used to encrypt the account data sent through
<code>CompleteAccountTransfer</code>.</p>




#### Response {#AccountTransfer.OnTransferReady_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.kms/'>fuchsia.kms</a>/<a class='link' href='../fuchsia.kms/#PublicKey'>PublicKey</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AccountTransfer_CompleteAccountTransfer_Response  {#AccountTransfer_CompleteAccountTransfer_Response data-text="AccountTransfer_CompleteAccountTransfer_Response"}
*Defined in [fuchsia.identity.transfer/account_transfer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_transfer.fidl;l=57)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### AccountTransfer_CompleteAccountTransfer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountTransfer_CompleteAccountTransfer_Result data-text="AccountTransfer_CompleteAccountTransfer_Result"}
*Defined in [fuchsia.identity.transfer/account_transfer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_transfer.fidl;l=57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountTransfer_CompleteAccountTransfer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountTransfer_CompleteAccountTransfer_Response'>AccountTransfer_CompleteAccountTransfer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountTransfer_CompleteAccountTransfer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







