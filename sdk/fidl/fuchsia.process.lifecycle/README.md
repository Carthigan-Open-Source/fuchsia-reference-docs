<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.process.lifecycle



## **PROTOCOLS**

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.process.lifecycle/lifecycle.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.process.lifecycle/lifecycle.fidl;l=6)*



### Stop {#Lifecycle.Stop}

<p>The process must clean up its state in preparation for termination, and
must close the channel hosting the <code>Lifecycle</code> protocol when it is
ready to be terminated. The process should exit after it completes its
cleanup. At the discretion of the system the process may be terminated
before it closes the <code>Lifecycle</code> channel.</p>


#### Request {#Lifecycle.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

















