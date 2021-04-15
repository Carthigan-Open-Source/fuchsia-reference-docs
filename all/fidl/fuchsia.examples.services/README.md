[TOC]

# fuchsia.examples.services


## **PROTOCOLS**

## ReadOnlyAccount {#ReadOnlyAccount}
*Defined in [fuchsia.examples.services/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/components/services/test.fidl;l=14)*

<p>Provides read-only access to a bank account.</p>

### GetBalance {#fuchsia.examples.services/ReadOnlyAccount.GetBalance}

<p>Returns the bank account's current balance in cents.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>balance</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>

### GetOwner {#fuchsia.examples.services/ReadOnlyAccount.GetOwner}

<p>Returns the bank account owner's name.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>owner</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## ReadWriteAccount {#ReadWriteAccount}
*Defined in [fuchsia.examples.services/test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/components/services/test.fidl;l=23)*

<p>Provides read-write access to a bank account.</p>

### Credit {#fuchsia.examples.services/ReadWriteAccount.Credit}

<p>Deposits <code>amount</code> cents to the bank account.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>amount</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Debit {#fuchsia.examples.services/ReadWriteAccount.Debit}

<p>Withdraws <code>amount</code> cents from the bank account.
Returns false if the account had insufficient funds.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>amount</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>succeeded</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetBalance {#fuchsia.examples.services/ReadWriteAccount.GetBalance}

<p>Returns the bank account's current balance in cents.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>balance</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>

### GetOwner {#fuchsia.examples.services/ReadWriteAccount.GetOwner}

<p>Returns the bank account owner's name.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>owner</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**













