<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.views.accessibility



## **PROTOCOLS**

## FocuserRegistry {#FocuserRegistry}
*Defined in [fuchsia.ui.views.accessibility/accessibility.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.views.accessibility/accessibility.fidl;l=22)*

<p>A protocol for registering a 'fuchsia.ui.views.Focuser' to be used by an
accessibility service.</p>
<p>Accessibility services can drastically alter the way an user interacts with
a system. For example, instead of changing the focus from one view to
another using the touch screen, this user may use voice. For this reason,
accessibility services need a way to be able to request focus to whatever
view on the system, as this request can come in any form of input, not
necessarily the one that normally drives focus in a particular device.</p>
<p>The request from the accessibility service assumes that whoever implements
this protocol associates this request with a view that sits high in the view
hierarchy.</p>


### RegisterFocuser {#FocuserRegistry.RegisterFocuser}



#### Request {#FocuserRegistry.RegisterFocuser_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_focuser</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#Focuser'>Focuser</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**













