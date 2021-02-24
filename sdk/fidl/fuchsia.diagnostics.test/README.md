[TOC]

# fuchsia.diagnostics.test


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.diagnostics.test/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/archivist/fidl/controller.fidl;l=10)*

<p>Controller for an embedded Archivist.
This is only to be used from tests.</p>

### Stop {#fuchsia.diagnostics.test/Controller.Stop}

<p>Consume/Drain all the pending messages and connection requests and clean exit.
Clients should check for observer to die as this connection would be closed as
soon as stop is processed by observer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

















