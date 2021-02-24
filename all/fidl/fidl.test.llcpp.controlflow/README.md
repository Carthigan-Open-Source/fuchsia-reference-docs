[TOC]

# fidl.test.llcpp.controlflow


## **PROTOCOLS**

## ControlFlow {#ControlFlow}
*Defined in [fidl.test.llcpp.controlflow/controlflow.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl/c/llcpp_interop_tests/controlflow.test.fidl;l=9)*

<p>Interface for testing shutdown/epitaphs etc.</p>

### MustSendAccessDeniedEpitaph {#fidl.test.llcpp.controlflow/ControlFlow.MustSendAccessDeniedEpitaph}

<p>Despite the fact that a reply was defined in the method signature,
Calling this method generates no reply and a epitaph with error set to
<code>ZX_ERR_ACCESS_DENIED</code>. The channel will then be closed.
This tests sending an epitaph from a normal (two-way) method call handler.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reply</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### NoReplyMustSendAccessDeniedEpitaph {#fidl.test.llcpp.controlflow/ControlFlow.NoReplyMustSendAccessDeniedEpitaph}

<p>Calling this method generates no reply and a epitaph with error set to
<code>ZX_ERR_ACCESS_DENIED</code>. The channel will then be closed.
This tests sending an epitaph from the one-way method call handler.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Shutdown {#fidl.test.llcpp.controlflow/ControlFlow.Shutdown}

<p>Shutdown the server without a reply.
The server should unbind the channel from the dispatch loop, closing it.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**













