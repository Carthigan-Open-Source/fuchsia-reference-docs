<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.sessionmanager



## **PROTOCOLS**

## Startup {#Startup}
*Defined in [fuchsia.sessionmanager/startup.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/session/fidl/fuchsia.sessionmanager/startup.fidl;l=15)*

<p>A protocol that instructs session manager to launch.</p>
<p>This protocol is used to allow session manager to exist as a child
of core.cml, without breaking product configurations that do not include
session manager (i.e., allow a &quot;weak&quot; dependency on session manager in core).</p>
<p>See src/sys/startup/main.cc for how the protocol is used, and a more elaborate
explanation.</p>


### LaunchSessionManager {#Startup.LaunchSessionManager}



#### Request {#Startup.LaunchSessionManager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

















