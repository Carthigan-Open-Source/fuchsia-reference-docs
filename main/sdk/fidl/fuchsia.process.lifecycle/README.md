<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.process.lifecycle

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.process.lifecycle/lifecycle.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.process.lifecycle/lifecycle.fidl;l=18)*
<p>A component can implement the Lifecycle protocol to be notified of lifecycle
events. It can also store some state in the framework, to be redelivered to
the component the next time it is started (a practice called "escrowing").</p>
<p>The ELF Runner uses this protocol to communicate lifecycle changes
to the component, for more details on how it uses this protocol see:
https://fuchsia.dev/fuchsia-src/concepts/components/v2/elf_runner#lifecycle</p>


### OnEscrow {#Lifecycle.OnEscrow}

<p>Escrow state shortly before the component exits.</p>
<p>When the ELF runner receives this event, it will arrange with the
framework to wait until the current execution of the component has
finished, then start the component again when the <code>ZX_CHANNEL_READABLE</code>
signal is observed on <code>outgoing_dir</code>.</p>
<p>Repeated calls will replace the old escrowed value. This is discouraged.</p>
<p>Handles escrowed via <code>OnEscrow</code> are always delivered to the next
execution of the component.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>




#### Response {#Lifecycle.OnEscrow_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#LifecycleOnEscrowRequest'>LifecycleOnEscrowRequest</a></code>
            </td>
        </tr>
</table>

### Stop {#Lifecycle.Stop}

<p>The process must clean up its state in preparation for termination, and
must close the channel hosting the <code>Lifecycle</code> protocol when it is
ready to be terminated. The process should exit after it completes its
cleanup. At the discretion of the system the process may be terminated
before it closes the <code>Lifecycle</code> channel.</p>



#### Request {#Lifecycle.Stop_Request}

&lt;EMPTY&gt;





## **TABLES**

### LifecycleOnEscrowRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LifecycleOnEscrowRequest data-text="LifecycleOnEscrowRequest"}


*Defined in [fuchsia.process.lifecycle/lifecycle.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.process.lifecycle/lifecycle.fidl;l=38)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LifecycleOnEscrowRequest.outgoing_dir">
<td><h3 id="LifecycleOnEscrowRequest.outgoing_dir" class="add-link hide-from-toc">1</h3></td>
            <td><code>outgoing_dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>Escrow the outgoing directory server endpoint. Whenever the
component is started again, this will be returned as the
<code>PA_DIRECTORY_REQUEST</code> processargs entry.</p>
</td>
        </tr>
        <tr id="LifecycleOnEscrowRequest.escrowed_dictionary">
<td><h3 id="LifecycleOnEscrowRequest.escrowed_dictionary" class="add-link hide-from-toc">2</h3></td>
            <td><code>escrowed_dictionary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.sandbox/'>fuchsia.component.sandbox</a>/<a class='link' href='../fuchsia.component.sandbox/#DictionaryRef'>DictionaryRef</a></code>
            </td>
            <td><p>Escrow some user defined state. Whenever the component is started
again, this will be returned as the <code>PA_ESCROWED_DICTIONARY</code>
processargs entry.</p>
<p>The framework will not wait for any signals on these objects.</p>
<h2>Example</h2>
<p>Let's say a component needs to escrow an event pair that represents
the result of some expensive calculation. It can create a
dictionary, put the event pair inside with an appropriate key
(e.g. <code>"my_event_pair"</code>), then check for that entry on startup.
Note that this is deprecated, please use
<code>escrowed_dictionary_handle</code> instead.</p>
</td>
        </tr>
        <tr id="LifecycleOnEscrowRequest.escrowed_dictionary_handle">
<td><h3 id="LifecycleOnEscrowRequest.escrowed_dictionary_handle" class="add-link hide-from-toc">3</h3></td>
            <td><code>escrowed_dictionary_handle</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Escrow some user defined state. Whenever the component is started
again, this will be returned as the <code>PA_ESCROWED_DICTIONARY</code>
processargs entry.</p>
<p>The framework will not wait for any signals on these objects.</p>
<h2>Example</h2>
<p>Let's say a component needs to escrow an event pair that represents
the result of some expensive calculation. It can create a
dictionary, put the event pair inside with an appropriate key
(e.g. <code>"my_event_pair"</code>), then check for that entry on startup.</p>
</td>
        </tr>
        <tr id="LifecycleOnEscrowRequest.recoverable_bytes">
<td><h3 id="LifecycleOnEscrowRequest.recoverable_bytes" class="add-link hide-from-toc">4</h3></td>
            <td><code>recoverable_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Recoverable bytes when this component stops running. Used to track
how much memory is saved when a component is escrowed, which is only
used for development purposes.</p>
</td>
        </tr>
</table>




