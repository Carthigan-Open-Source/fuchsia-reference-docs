<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.component



## **PROTOCOLS**

## Binder {#Binder}
*Defined in [fuchsia.component/binder.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/binder.fidl;l=20)*

<p>A framework-provided protocol that allows components that use it to bind to
the component that exposes it. The act of connecting to this protocol will
trigger the bind. Thus, this protocol contains no methods. For more details
on binding, see
https://fuchsia.dev/fuchsia-src/concepts/components/v2/lifecycle#binding.</p>
<p>When a component connects to protocol, the component exposing this capability
will be started if it's not already running. Upon a failure to start, the
component framework will close the server end of the channel with a
zx.status epitaph.</p>
<p>Note: The component doesn't need to serve this protocol, it is implemented
by the framework.</p>






## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.component/error.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/error.fidl;l=7)*

<p>Standard error codes for component framework protocols.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td><p>Component manager encountered an otherwise unspecified error while
performing the operation.</p>

</td>
        </tr><tr id="Error.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>2</code></td>
            <td><p>At least one argument had an invalid format.</p>

</td>
        </tr><tr id="Error.UNSUPPORTED">
            <td><code>UNSUPPORTED</code></td>
            <td><code>3</code></td>
            <td><p>The feature is not yet supported.</p>

</td>
        </tr><tr id="Error.ACCESS_DENIED">
            <td><code>ACCESS_DENIED</code></td>
            <td><code>4</code></td>
            <td><p>The caller did not have permission to perform the specified operation,
or one of the handles provided to the call had insufficient rights.</p>

</td>
        </tr><tr id="Error.INSTANCE_NOT_FOUND">
            <td><code>INSTANCE_NOT_FOUND</code></td>
            <td><code>5</code></td>
            <td><p>The component instance was not found.</p>

</td>
        </tr><tr id="Error.INSTANCE_ALREADY_EXISTS">
            <td><code>INSTANCE_ALREADY_EXISTS</code></td>
            <td><code>6</code></td>
            <td><p>The component instance already exists.</p>

</td>
        </tr><tr id="Error.INSTANCE_CANNOT_START">
            <td><code>INSTANCE_CANNOT_START</code></td>
            <td><code>7</code></td>
            <td><p>The component instance could not be started.</p>

</td>
        </tr><tr id="Error.INSTANCE_CANNOT_RESOLVE">
            <td><code>INSTANCE_CANNOT_RESOLVE</code></td>
            <td><code>8</code></td>
            <td><p>Failed to resolve the component's declaration.</p>

</td>
        </tr><tr id="Error.COLLECTION_NOT_FOUND">
            <td><code>COLLECTION_NOT_FOUND</code></td>
            <td><code>9</code></td>
            <td><p>The component collection was not found.</p>

</td>
        </tr><tr id="Error.RESOURCE_UNAVAILABLE">
            <td><code>RESOURCE_UNAVAILABLE</code></td>
            <td><code>10</code></td>
            <td><p>There were insufficient resources to perform the operation.</p>

</td>
        </tr><tr id="Error.INSTANCE_DIED">
            <td><code>INSTANCE_DIED</code></td>
            <td><code>11</code></td>
            <td><p>The component instance died unexpectedly.</p>

</td>
        </tr><tr id="Error.RESOURCE_NOT_FOUND">
            <td><code>RESOURCE_NOT_FOUND</code></td>
            <td><code>12</code></td>
            <td><p>The requested resource does not exist.</p>

</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_MONIKER_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=8">MAX_MONIKER_LENGTH</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=6">MAX_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NUM_EVENTS_RECEIVED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=15">MAX_NUM_EVENTS_RECEIVED</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of events that a receiver can listen to.</p>

</td>
        </tr>
    <tr id="MAX_PATH_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=7">MAX_PATH_LENGTH</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_SUBSCRIPTION_REQUESTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=12">MAX_SUBSCRIPTION_REQUESTS</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of requests per event subscription.</p>

</td>
        </tr>
    <tr id="MAX_URL_SCHEME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/constants.fidl;l=9">MAX_URL_SCHEME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="name">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/types.fidl;l=5">name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NAME_LENGTH'>MAX_NAME_LENGTH</a></code>]</td>
            <td>
</td>
        </tr><tr id="url_scheme">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.component/types.fidl;l=6">url_scheme</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_URL_SCHEME_LENGTH'>MAX_URL_SCHEME_LENGTH</a></code>]</td>
            <td>
</td>
        </tr></table>

