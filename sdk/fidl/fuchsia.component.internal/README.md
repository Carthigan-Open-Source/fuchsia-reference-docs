[TOC]

# fuchsia.component.internal








## **TABLES**

### Config {#Config}


*Defined in [fuchsia.component.internal/config.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component.internal/config.fidl#7)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>debug</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, component manager will be in debug mode. In this mode, component manager
provides the <code>BlockingEventSource</code> protocol and exposes this protocol. Component
manager will not start until it is resumed by a call to
<code>BlockingEventSource.StartComponentTree</code>.</p>
<p>This is done so that an external component (say an integration test) can subscribe
to events before the root component has started.</p>
</td>
        </tr></table>









