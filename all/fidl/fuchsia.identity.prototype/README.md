<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.identity.prototype



## **PROTOCOLS**

## PrototypeAccountTransferControl {#PrototypeAccountTransferControl}
*Defined in [fuchsia.identity.prototype/account_transfer_prototype.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_transfer_prototype.fidl;l=16)*

<p>A temporary control interface exposed by Account Manager for prototyping.
Once the functionality is ready to be brought out of prototype stage this
protocol will be removed and its methods will be moved to the
AccountManager interface.  This interface is intended only for use by
development tools to manually initiate an account transfer, and should
generally not be used.</p>


### TransferAccount {#PrototypeAccountTransferControl.TransferAccount}

<p>Provisions an account on the current device onto another device.</p>
<p><code>account_id</code> The local id of the account to transfer.
<code>target_device</code> The device on which the account should be provisioned,
identified using an Overnet NodeId.
<code>target_lifetime</code> The lifetime the account should have on the target
device</p>
<p>Returns successfully if the account is provisioned on the remote device
successfully.  Fails with an UNSUPPORTED_OPERATION error if the account
is already present on the remote device.</p>


#### Request {#PrototypeAccountTransferControl.TransferAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>account_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#LocalAccountId'>LocalAccountId</a></code>
            </td>
        </tr><tr>
            <td><code>target_device</code></td>
            <td>
                <code><a class='link' href='../fuchsia.overnet.protocol/'>fuchsia.overnet.protocol</a>/<a class='link' href='../fuchsia.overnet.protocol/#NodeId'>NodeId</a></code>
            </td>
        </tr><tr>
            <td><code>target_lifetime</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Lifetime'>Lifetime</a></code>
            </td>
        </tr></table>


#### Response {#PrototypeAccountTransferControl.TransferAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PrototypeAccountTransferControl_TransferAccount_Result'>PrototypeAccountTransferControl_TransferAccount_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### PrototypeAccountTransferControl_TransferAccount_Response  {#PrototypeAccountTransferControl_TransferAccount_Response data-text="PrototypeAccountTransferControl_TransferAccount_Response"}
*Defined in [fuchsia.identity.prototype/account_transfer_prototype.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_transfer_prototype.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### PrototypeAccountTransferControl_TransferAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PrototypeAccountTransferControl_TransferAccount_Result data-text="PrototypeAccountTransferControl_TransferAccount_Result"}
*Defined in [fuchsia.identity.prototype/account_transfer_prototype.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_transfer_prototype.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PrototypeAccountTransferControl_TransferAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PrototypeAccountTransferControl_TransferAccount_Response'>PrototypeAccountTransferControl_TransferAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PrototypeAccountTransferControl_TransferAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







