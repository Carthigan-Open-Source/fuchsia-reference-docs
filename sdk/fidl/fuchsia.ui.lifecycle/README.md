<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.lifecycle



## **PROTOCOLS**

## LifecycleController {#LifecycleController}
*Defined in [fuchsia.ui.lifecycle/lifecycle_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.lifecycle/lifecycle_controller.fidl;l=8)*

<p>An interface implemented by system UI components that wish to terminate gracefully.</p>


### Terminate {#LifecycleController.Terminate}

<p>The controller of this component has requested that this component terminate gracefully.
If the component does not terminate itself in a timely manner, the client may forcibly
terminate the component.</p>
<p>The connection to the controller will be broken shortly before the target terminates;
clients should listen for channel closure to learn the approximate moment that the target
terminates.</p>


#### Request {#LifecycleController.Terminate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

















