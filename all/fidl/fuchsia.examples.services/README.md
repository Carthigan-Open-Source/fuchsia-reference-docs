<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.examples.services



## **PROTOCOLS**

## ReadOnlyAccount {#ReadOnlyAccount}
*Defined in [fuchsia.examples.services/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/components/services/test.fidl;l=13)*

<p>Provides read-only access to a bank account.</p>


### GetBalance {#ReadOnlyAccount.GetBalance}

<p>Returns the bank account's current balance in cents.</p>


#### Request {#ReadOnlyAccount.GetBalance_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReadOnlyAccount.GetBalance_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>balance</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>

### GetOwner {#ReadOnlyAccount.GetOwner}

<p>Returns the bank account owner's name.</p>


#### Request {#ReadOnlyAccount.GetOwner_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReadOnlyAccount.GetOwner_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>owner</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## ReadWriteAccount {#ReadWriteAccount}
*Defined in [fuchsia.examples.services/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/components/services/test.fidl;l=26)*

<p>Provides read-write access to a bank account.</p>


### Credit {#ReadWriteAccount.Credit}

<p>Deposits <code>amount</code> cents to the bank account.</p>


#### Request {#ReadWriteAccount.Credit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>amount</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#ReadWriteAccount.Credit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Debit {#ReadWriteAccount.Debit}

<p>Withdraws <code>amount</code> cents from the bank account.
Returns false if the account had insufficient funds.</p>


#### Request {#ReadWriteAccount.Debit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>amount</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#ReadWriteAccount.Debit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>succeeded</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetBalance {#ReadWriteAccount.GetBalance}

<p>Returns the bank account's current balance in cents.</p>


#### Request {#ReadWriteAccount.GetBalance_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReadWriteAccount.GetBalance_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>balance</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>

### GetOwner {#ReadWriteAccount.GetOwner}

<p>Returns the bank account owner's name.</p>


#### Request {#ReadWriteAccount.GetOwner_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReadWriteAccount.GetOwner_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>owner</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**













