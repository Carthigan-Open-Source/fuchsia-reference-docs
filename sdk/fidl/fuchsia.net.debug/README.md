<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.net.debug



## **PROTOCOLS**

## Interfaces {#Interfaces}
*Defined in [fuchsia.net.debug/interfaces.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.debug/interfaces.fidl;l=15)*

<p>Network interface debugging functionality.</p>
<p>This protocol is intended for debugging and testing only; and not meant for
load-bearing code.</p>


### GetAdmin {#Interfaces.GetAdmin}

<p>Obtain administrative control over a network interface.</p>
<ul>
<li>request <code>id</code> identifies the interface to be controlled.</li>
<li>request <code>control</code> grants the client administrative control over
the interface. Closed without a terminal event if <code>id</code> does not
match an existing interface.</li>
</ul>


#### Request {#Interfaces.GetAdmin_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>control</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.net.interfaces.admin/'>fuchsia.net.interfaces.admin</a>/<a class='link' href='../fuchsia.net.interfaces.admin/#Control'>Control</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**













