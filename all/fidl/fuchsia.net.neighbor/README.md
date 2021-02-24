[TOC]

# fuchsia.net.neighbor

<p>The neighbor table helps decide where to send IP packets. It allows for the
translation between IP addresses and MAC addresses.</p>
<p>With current implementations, the neighbor table uses the ARP or NDP
protocol to dynamically discover new neighbor entries for IPv4 or IPv6
addresses, respectively.</p>
<p>This library enables inspection and manipulation of the neighbor table.</p>
<ul>
<li>See <a class='link' href='#View'>View</a> for viewing neighbor table entries and
interface configuration.</li>
<li>See <a class='link' href='#Controller'>Controller</a> for adding static neighbor table
entries, removing entries, and updating interface configuration.</li>
</ul>
<h1>Important Concepts</h1>
<p><a class='link' href='#Entry'>Entry</a> represents a neighboring device and is stored in the neighbor
table, which is also managed by the networking stack.</p>
<p><a class='link' href='#UnreachabilityConfig'>UnreachabilityConfig</a> holds the various parameters used for tweaking the
behavior of Neighbor Unreachability Detection (NUD). This allows
implementations to operate over links with widely varying performance
characteristics.</p>
<h1>Privacy Considerations</h1>
<p>The Neighbor API deals with MAC addresses, which are device identifiers and
should not be exposed to most applications. There are separate protocols for
inspecting and modifying the neighbor table; this is done to protect
sensitive data.</p>
<h1>Security Considerations</h1>
<p>The Neighbor API enables clients to view and manipulate the neighbor table,
which should both be privileged actions and granted only to trusted
applications. Additionally, not all clients will need both read and write
access. This has been addressed by splitting methods into two protocols:
Viewer for read methods and Controller for write methods.</p>
<p>This API is not concerned with throttling consumption of ARP or NDP
messages. If a DoS of ARP/NDP packets reaches this API, the damage had
already been done. Once the packets reach the control plane, they are
processed by the networking stack where the DoS would first manifest.</p>

## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=78)*

<p>Modify the neighbor table and related interface configuration.</p>

### AddEntry {#fuchsia.net.neighbor/Controller.AddEntry}

<p>Create a static entry. If a conflict is found, overwrite the existing
entry. Conflicts occur when two entries have the same interface
identifier and IP address.</p>
<ul>
<li>request <code>interface</code> identifier for the interface used for
communicating with the neighbor.</li>
<li>request <code>neighbor</code> IP address of the neighbor.</li>
<li>request <code>mac</code> MAC address of the neighbor.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <code>interface</code> does not exist.</li>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> if <code>interface</code> does not keep a neighbor
table (e.g. point-to-point links).</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>neighbor</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
        </tr><tr>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_AddEntry_Result'>Controller_AddEntry_Result</a></code>
            </td>
        </tr></table>

### ClearEntries {#fuchsia.net.neighbor/Controller.ClearEntries}

<p>Delete all dynamic and static entries belonging to an interface.</p>
<ul>
<li>request <code>interface</code> identifier for the interface associated with the
entries to be deleted.</li>
<li>request <code>ip_version</code> the IP version to clear entries from.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <code>interface</code> does not exist.</li>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> if <code>interface</code> does not keep a neighbor
table (e.g. point-to-point links).</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>ip_version</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpVersion'>IpVersion</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_ClearEntries_Result'>Controller_ClearEntries_Result</a></code>
            </td>
        </tr></table>

### RemoveEntry {#fuchsia.net.neighbor/Controller.RemoveEntry}

<p>Delete a dynamic or static entry.</p>
<ul>
<li>request <code>interface</code> identifier for the interface associated with the
entry to be deleted.</li>
<li>request <code>neighbor</code> IP address of the entry to be deleted.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if no entries match <code>interface</code> and
<code>neighbor</code>.</li>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> if <code>interface</code> does not keep a neighbor
table (e.g. point-to-point links).</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>neighbor</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_RemoveEntry_Result'>Controller_RemoveEntry_Result</a></code>
            </td>
        </tr></table>

### UpdateUnreachabilityConfig {#fuchsia.net.neighbor/Controller.UpdateUnreachabilityConfig}

<p>Change the configuration of the neighbor discovery algorithm for an
interface.</p>
<ul>
<li>request <code>interface</code> the interface to be configured.</li>
<li>request <code>ip_version</code> the IP version to be configured.</li>
<li>request <code>config</code> used for updating the configuration for an interface.
Only the specified fields will be changed. All other fields will
remain the same as the original configuration.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <code>interface</code> references an interface that
does not exist.</li>
<li>error <code>ZX_ERR_NOT_SUPPORTED</code> if <code>interface</code> references an interface
that does not keep a neighbor table (e.g. point-to-point links).</li>
<li>error <code>ZX_ERR_INVALID_ARGS</code> if <code>config</code> contains an invalid value,
see <a class='link' href='#UnreachabilityConfig'>UnreachabilityConfig</a> for the list of
constraints.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>ip_version</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpVersion'>IpVersion</a></code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#UnreachabilityConfig'>UnreachabilityConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_UpdateUnreachabilityConfig_Result'>Controller_UpdateUnreachabilityConfig_Result</a></code>
            </td>
        </tr></table>

## EntryIterator {#EntryIterator}
*Defined in [fuchsia.net.neighbor/entry-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-iterator.fidl;l=19)*

<p>Returns entries and events from the neighbor table. Clients can open an
iterator using the <a class='link' href='#View.EntryIterator'>View.EntryIterator</a> method.</p>
<p>An atomic snapshot of the neighbor table is queued for clients upon opening
an EntryIterator. This snapshot consists of <code>existing</code> entries followed by
an <a class='link' href='#IdleEvent'>IdleEvent</a>. No other types of events will be sent before an
<a class='link' href='#IdleEvent'>IdleEvent</a>.</p>

### GetNext {#fuchsia.net.neighbor/EntryIterator.GetNext}

<p>Take items from the iterator. If no items are available, block until one
is; otherwise, return immediately with items queued since the last
invocation.</p>
<p>This does not guarantee that, when blocking, only one item will be
returned; implementations may debounce or batch events.</p>
<p>Attempt to maintain one in-flight <code>GetNext</code> call as much as possible.
If <code>GetNext</code> is not constantly polled, the networking stack might hit an
upper limit on the number of buffered events, resulting in dropping.
Should this happen, this connection will be closed with a
<code>ZX_ERR_IO_OVERRUN</code> epitaph.</p>
<p>If there is more than one in-flight <code>GetNext</code> call, callers are put into
a queue and will receive responses in FIFO order.</p>
<ul>
<li>response <code>events</code> a list of events that occurred since the last
invocation of this method.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EntryIteratorItem'>EntryIteratorItem</a>&gt;[256]</code>
            </td>
        </tr></table>

## View {#View}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=55)*

<p>Inspect the neighbor table and related interface configuration.</p>

### GetUnreachabilityConfig {#fuchsia.net.neighbor/View.GetUnreachabilityConfig}

<p>View the current configurations of an interface.</p>
<ul>
<li>request <code>interface</code> interface to read configurations from.</li>
<li>request <code>ip_version</code> the IP version to read configurations from.</li>
</ul>
<ul>
<li>response <code>config</code> a snapshot of the interface's configuration.</li>
</ul>
<ul>
<li>error <code>ZX_ERR_NOT_FOUND</code> if <code>interface</code> does not exist.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
        </tr><tr>
            <td><code>ip_version</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpVersion'>IpVersion</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#View_GetUnreachabilityConfig_Result'>View_GetUnreachabilityConfig_Result</a></code>
            </td>
        </tr></table>

### OpenEntryIterator {#fuchsia.net.neighbor/View.OpenEntryIterator}

<p>Open a connection to an <a class='link' href='#EntryIterator'>EntryIterator</a> for listing existing entries
and optionally watching for state changes.</p>
<ul>
<li>request <code>it</code> request the server to bind an implementation of
<code>EntryIterator</code> to this channel.</li>
<li>request <code>options</code> modifies the behavior of the <a class='link' href='#EntryIterator'>EntryIterator</a>.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>it</code></td>
            <td>
                <code>request&lt;<a class='link' href='#EntryIterator'>EntryIterator</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#EntryIteratorOptions'>EntryIteratorOptions</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Controller_AddEntry_Response {#Controller_AddEntry_Response}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=91)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_ClearEntries_Response {#Controller_ClearEntries_Response}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=114)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_RemoveEntry_Response {#Controller_RemoveEntry_Response}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=103)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Controller_UpdateUnreachabilityConfig_Response {#Controller_UpdateUnreachabilityConfig_Response}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=134)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### IdleEvent {#IdleEvent}
*Defined in [fuchsia.net.neighbor/entry-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-iterator.fidl;l=62)*

<p>Empty event for indicating there are no more <a class='link' href='#EntryIteratorItem.existing'>EntryIteratorItem.existing</a>
items to yield.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### View_GetUnreachabilityConfig_Response {#View_GetUnreachabilityConfig_Response}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=73)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="View_GetUnreachabilityConfig_Response.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#UnreachabilityConfig'>UnreachabilityConfig</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### DelayState {#DelayState}


*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=78)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### Entry {#Entry}


*Defined in [fuchsia.net.neighbor/entry.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry.fidl;l=20)*

<p>Information on a neighboring device in the local network.</p>
<p>There are two types of entries available in the neighbor table.</p>
<ol>
<li>Dynamic entries are discovered automatically by neighbor discovery
protocols (e.g. ARP, NDP). These protocols will attempt to reconfirm
reachability with the device once its <code>state</code> becomes
<a class='link' href='#EntryState.stale'>EntryState.stale</a>.</li>
<li>Static entries are explicitly added by a user with
<a class='link' href='#Controller.AddStaticEntry'>Controller.AddStaticEntry</a> and have no expiration. Their <code>state</code> is
always <a class='link' href='#EntryState.static'>EntryState.static</a>.</li>
</ol>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Entry.interface">
            <td>1</td>
            <td><code>interface</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#interface_id'>interface_id</a></code>
            </td>
            <td><p>Identifier for the interface used for communicating with the neighbor.</p>
</td>
        </tr><tr id="Entry.neighbor">
            <td>2</td>
            <td><code>neighbor</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#IpAddress'>IpAddress</a></code>
            </td>
            <td><p>IP address of the neighbor.</p>
</td>
        </tr><tr id="Entry.state">
            <td>3</td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#EntryState'>EntryState</a></code>
            </td>
            <td><p>State of the entry within the Neighbor Unreachability Detection (NUD)
state machine defined by RFC 4861 section 7.3.</p>
</td>
        </tr><tr id="Entry.mac">
            <td>4</td>
            <td><code>mac</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#MacAddress'>MacAddress</a></code>
            </td>
            <td><p>MAC address of the neighboring device's network interface controller.
Absent for dynamic entries in <a class='link' href='#EntryState.incomplete'>EntryState.incomplete</a>.</p>
</td>
        </tr><tr id="Entry.updated_at">
            <td>5</td>
            <td><code>updated_at</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Timestamp when this entry has changed <code>state</code>.</p>
</td>
        </tr></table>

### EntryIteratorOptions {#EntryIteratorOptions}


*Defined in [fuchsia.net.neighbor/entry-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-iterator.fidl;l=8)*

<p>Options for modifying the behavior of an <a class='link' href='#EntryIterator'>EntryIterator</a>.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### IncompleteState {#IncompleteState}


*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=61)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ProbeState {#ProbeState}


*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=81)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ReachableState {#ReachableState}


*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=64)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ReachableState.expires_at">
            <td>1</td>
            <td><code>expires_at</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>When reachability expires and the entry should be considered stale; when
to transition from <code>reachable</code> to <code>stale</code> <a class='link' href='#EntryState'>EntryState</a>.</p>
<p>This is not the only way to transition into <a class='link' href='#EntryState.stale'>EntryState.stale</a>. The
entry will transition into <code>stale</code> before this time when an unsolicited
reachability confirmation is received with a different MAC address than
the one cached.</p>
</td>
        </tr></table>

### StaleState {#StaleState}


*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=75)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### StaticState {#StaticState}


*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=84)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### UnreachabilityConfig {#UnreachabilityConfig}


*Defined in [fuchsia.net.neighbor/unreachability-config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=22)*

<p>Configuration options related to the operation of Neighbor Unreachability
Detection (NUD), as defined by RFC 4861 section 7.3.</p>
<p>Field names loosely follow RFC 4861 sections 6.3.2 and 10, any deviations
are noted. Descriptions are kept implementation-independent by using a set
of generic terminology.</p>
<p>,-------------------------------------------------------------------.
| Generic Term              | ARP Protocol | NDP Protocol           |
|---------------------------+--------------+------------------------|
| Reachability Probe        | ARP Request  | Neighbor Solicitation  |
| Reachability Confirmation | ARP Reply    | Neighbor Advertisement |
`---------------------------+--------------+------------------------'</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="UnreachabilityConfig.base_reachable_time">
            <td>1</td>
            <td><code>base_reachable_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>A base duration for computing the random reachable time.</p>
<p>Reachable time is the duration for which a neighbor is considered
reachable after a positive reachability confirmation is received. It is
a function of a uniformly distributed random value between
<a class='link' href='#min_random_factor'>min_random_factor</a> and <a class='link' href='#max_random_factor'>max_random_factor</a> multiplied by
<a class='link' href='#base_reachable_time'>base_reachable_time</a>. Using a random component eliminates the
possibility that Neighbor Unreachability Detection messages will
synchronize with each other.</p>
<p>After this time, an entry will transition from REACHABLE to STALE state.</p>
<p>Referred to as &quot;BaseReachableTime&quot; by RFC 4861.</p>
<p>Must be greater than 0.</p>
</td>
        </tr><tr id="UnreachabilityConfig.learn_base_reachable_time">
            <td>2</td>
            <td><code>learn_base_reachable_time</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Learn <a class='link' href='#base_reachable_time'>base_reachable_time</a> during runtime from the neighbor discovery
protocol, if supported.</p>
</td>
        </tr><tr id="UnreachabilityConfig.min_random_factor">
            <td>3</td>
            <td><code>min_random_factor</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The minimum value of the random factor used for computing reachable
time.</p>
<p>See <a class='link' href='#base_reachable_time'>base_reachable_time</a> for more information on computing the
reachable time.</p>
<p>Must be greater than 0.</p>
</td>
        </tr><tr id="UnreachabilityConfig.max_random_factor">
            <td>4</td>
            <td><code>max_random_factor</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The maximum value of the random factor used for computing reachable
time.</p>
<p>See <a class='link' href='#base_reachable_time'>base_reachable_time</a> for more information on computing the
reachable time.</p>
<p>Must be greater than or equal to <a class='link' href='#min_random_factor'>min_random_factor</a>.</p>
</td>
        </tr><tr id="UnreachabilityConfig.retransmit_timer">
            <td>5</td>
            <td><code>retransmit_timer</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Duration between retransmissions of reachability probes in the PROBE
state.</p>
<p>Referred to as &quot;RetransTimer&quot; by RFC 4861.</p>
<p>Must be greater than 0.</p>
</td>
        </tr><tr id="UnreachabilityConfig.learn_retransmit_timer">
            <td>6</td>
            <td><code>learn_retransmit_timer</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Learn <a class='link' href='#retransmit_timer'>retransmit_timer</a> during runtime from the neighbor discovery
protocol, if supported.</p>
</td>
        </tr><tr id="UnreachabilityConfig.delay_first_probe_time">
            <td>7</td>
            <td><code>delay_first_probe_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Duration to wait for a non-Neighbor-Discovery related protocol to
reconfirm reachability after entering the DELAY state. After this time,
a reachability probe will be sent and the entry will transition to the
PROBE state.</p>
<p>Must be greater than 0.</p>
</td>
        </tr><tr id="UnreachabilityConfig.max_multicast_probes">
            <td>8</td>
            <td><code>max_multicast_probes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of reachability probes to send before concluding negative
reachability and deleting the entry from the INCOMPLETE state.</p>
<p>Referred to as &quot;MAX_MULTICAST_SOLICIT&quot; by RFC 4861.</p>
<p>Must be greater than 0.</p>
</td>
        </tr><tr id="UnreachabilityConfig.max_unicast_probes">
            <td>9</td>
            <td><code>max_unicast_probes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of reachability probes to send before concluding
retransmissions from within the PROBE state should cease and the entry
SHOULD be deleted.</p>
<p>Referred to as &quot;MAX_UNICAST_SOLICIT&quot; by RFC 4861.</p>
<p>Must be greater than 0.</p>
</td>
        </tr><tr id="UnreachabilityConfig.max_anycast_delay_time">
            <td>10</td>
            <td><code>max_anycast_delay_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>If the target address is an anycast address, the stack SHOULD delay
sending a response for a random time between 0 and this duration.</p>
</td>
        </tr><tr id="UnreachabilityConfig.max_reachability_confirmations">
            <td>11</td>
            <td><code>max_reachability_confirmations</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A node MAY send up to this amount of unsolicited reachability
confirmations messages to all-nodes multicast address when a node
determines its link-layer address has changed.</p>
<p>Referred to as &quot;MAX_NEIGHBOR_ADVERTISEMENT&quot; by RFC 4861.</p>
</td>
        </tr></table>

### UnreachableState {#UnreachableState}


*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=87)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>



## **UNIONS**

### Controller_AddEntry_Result {#Controller_AddEntry_Result}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=91)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_AddEntry_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_AddEntry_Response'>Controller_AddEntry_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Controller_AddEntry_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Controller_ClearEntries_Result {#Controller_ClearEntries_Result}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=114)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_ClearEntries_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_ClearEntries_Response'>Controller_ClearEntries_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Controller_ClearEntries_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Controller_RemoveEntry_Result {#Controller_RemoveEntry_Result}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=103)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_RemoveEntry_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_RemoveEntry_Response'>Controller_RemoveEntry_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Controller_RemoveEntry_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Controller_UpdateUnreachabilityConfig_Result {#Controller_UpdateUnreachabilityConfig_Result}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=134)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Controller_UpdateUnreachabilityConfig_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_UpdateUnreachabilityConfig_Response'>Controller_UpdateUnreachabilityConfig_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Controller_UpdateUnreachabilityConfig_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### EntryIteratorItem {#EntryIteratorItem}
*Defined in [fuchsia.net.neighbor/entry-iterator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-iterator.fidl;l=42)*

<p>Items returned from <a class='link' href='#EntryIterator.GetNext'>EntryIterator.GetNext</a>.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EntryIteratorItem.existing">
            <td><code>existing</code></td>
            <td>
                <code><a class='link' href='#Entry'>Entry</a></code>
            </td>
            <td><p>An existing entry in the neighbor table. Does not indicate that an event
occurred.</p>
</td>
        </tr><tr id="EntryIteratorItem.idle">
            <td><code>idle</code></td>
            <td>
                <code><a class='link' href='#IdleEvent'>IdleEvent</a></code>
            </td>
            <td><p>Event indicating the iterator will no longer return <code>existing</code> items.</p>
</td>
        </tr><tr id="EntryIteratorItem.added">
            <td><code>added</code></td>
            <td>
                <code><a class='link' href='#Entry'>Entry</a></code>
            </td>
            <td><p>Event indicating an entry has been added into the neighbor table.</p>
</td>
        </tr><tr id="EntryIteratorItem.changed">
            <td><code>changed</code></td>
            <td>
                <code><a class='link' href='#Entry'>Entry</a></code>
            </td>
            <td><p>Event indicating an entry has changed.</p>
</td>
        </tr><tr id="EntryIteratorItem.removed">
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='#Entry'>Entry</a></code>
            </td>
            <td><p>Event indicating an entry has been removed from the neighbor table.</p>
</td>
        </tr></table>

### EntryState {#EntryState}
*Defined in [fuchsia.net.neighbor/entry-state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-state.fidl;l=20)*

<p>Neighbor table entry state.</p>
<p>Modeled after RFC 4861 section 7.3.2. Descriptions are kept
implementation-independent by using a set of generic terminology.</p>
<p>,------------------------------------------------------------------.
| Generic Term              | ARP Term    | NDP Term               |
|---------------------------+-------------+------------------------|
| Reachability Probe        | ARP Request | Neighbor Solicitation  |
| Reachability Confirmation | ARP Reply   | Neighbor Advertisement |
`---------------------------+-------------+------------------------'</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EntryState.incomplete">
            <td><code>incomplete</code></td>
            <td>
                <code><a class='link' href='#IncompleteState'>IncompleteState</a></code>
            </td>
            <td><p>Reachability is in the process of being confirmed for a newly created,
non-static entry.</p>
</td>
        </tr><tr id="EntryState.reachable">
            <td><code>reachable</code></td>
            <td>
                <code><a class='link' href='#ReachableState'>ReachableState</a></code>
            </td>
            <td><p>Positive reachability has been confirmed; the path to the neighbor is
functioning properly.</p>
</td>
        </tr><tr id="EntryState.stale">
            <td><code>stale</code></td>
            <td>
                <code><a class='link' href='#StaleState'>StaleState</a></code>
            </td>
            <td><p>Reachability is considered unknown.</p>
<p>Occurs in one of two ways:</p>
<ol>
<li>Too much time has elapsed since the last positive reachability
confirmation was received.</li>
<li>Received a reachability confirmation from a neighbor with a
different MAC address than the one cached.</li>
</ol>
</td>
        </tr><tr id="EntryState.delay">
            <td><code>delay</code></td>
            <td>
                <code><a class='link' href='#DelayState'>DelayState</a></code>
            </td>
            <td><p>A packet was recently sent while reachability was considered unknown.</p>
<p>This state is an optimization that gives non-Neighbor-Discovery related
protocols time to confirm reachability after the last confirmation of
reachability has expired due to lack of recent traffic.</p>
</td>
        </tr><tr id="EntryState.probe">
            <td><code>probe</code></td>
            <td>
                <code><a class='link' href='#ProbeState'>ProbeState</a></code>
            </td>
            <td><p>A reachability confirmation is actively sought by periodically
retransmitting reachability probes until a reachability confirmation is
received, or until the maximum number of probes has been sent.</p>
</td>
        </tr><tr id="EntryState.static">
            <td><code>static</code></td>
            <td>
                <code><a class='link' href='#StaticState'>StaticState</a></code>
            </td>
            <td><p>Static entries are explicitly added with <a class='link' href='#Controller.AddEntry'>Controller.AddEntry</a>. They
do not expire and are not deleted until explicitly removed with
<a class='link' href='#Controller.RemoveEntry'>Controller.RemoveEntry</a>.</p>
</td>
        </tr><tr id="EntryState.unreachable">
            <td><code>unreachable</code></td>
            <td>
                <code><a class='link' href='#UnreachableState'>UnreachableState</a></code>
            </td>
            <td><p>Negative reachability has been confirmed; the path to the neighbor may
not be functioning properly. A reachability confirmation was not received
after transmitting the maximum number of reachability probes.</p>
</td>
        </tr></table>

### View_GetUnreachabilityConfig_Result {#View_GetUnreachabilityConfig_Result}
*Defined in [fuchsia.net.neighbor/neighbor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/neighbor.fidl;l=73)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="View_GetUnreachabilityConfig_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#View_GetUnreachabilityConfig_Response'>View_GetUnreachabilityConfig_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="View_GetUnreachabilityConfig_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="DEFAULT_BASE_REACHABLE_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=113">DEFAULT_BASE_REACHABLE_TIME</a></td>
            <td>
                    <code>30000000000</code>
                </td>
                <td><code>int64</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.base_reachable_time'>UnreachabilityConfig.base_reachable_time</a> as
recommended by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_DELAY_FIRST_PROBE_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=122">DEFAULT_DELAY_FIRST_PROBE_TIME</a></td>
            <td>
                    <code>5000000000</code>
                </td>
                <td><code>int64</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.delay_first_probe_time'>UnreachabilityConfig.delay_first_probe_time</a> as
recommended by RFC
4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_MAX_ANYCAST_DELAY_TIME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=126">DEFAULT_MAX_ANYCAST_DELAY_TIME</a></td>
            <td>
                    <code>1000000000</code>
                </td>
                <td><code>int64</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.max_anycast_delay_time'>UnreachabilityConfig.max_anycast_delay_time</a> as
recommended by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_MAX_MULTICAST_PROBES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=138">DEFAULT_MAX_MULTICAST_PROBES</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.max_multicast_probes'>UnreachabilityConfig.max_multicast_probes</a> as
recommended by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_MAX_RANDOM_FACTOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=134">DEFAULT_MAX_RANDOM_FACTOR</a></td>
            <td>
                    <code>1.5</code>
                </td>
                <td><code>float32</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.max_random_factor'>UnreachabilityConfig.max_random_factor</a> as recommended
by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_MAX_REACHABILITY_CONFIRMATIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=146">DEFAULT_MAX_REACHABILITY_CONFIRMATIONS</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.max_reachability_confirmations'>UnreachabilityConfig.max_reachability_confirmations</a> as
recommended by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_MAX_UNICAST_PROBES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=142">DEFAULT_MAX_UNICAST_PROBES</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.max_unicast_probes'>UnreachabilityConfig.max_unicast_probes</a> as
recommended by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_MIN_RANDOM_FACTOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=130">DEFAULT_MIN_RANDOM_FACTOR</a></td>
            <td>
                    <code>0.5</code>
                </td>
                <td><code>float32</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.min_random_factor'>UnreachabilityConfig.min_random_factor</a> as recommended
by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="DEFAULT_RETRANSMIT_TIMER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/unreachability-config.fidl;l=117">DEFAULT_RETRANSMIT_TIMER</a></td>
            <td>
                    <code>1000000000</code>
                </td>
                <td><code>int64</code></td>
            <td><p>Default value for <a class='link' href='#UnreachabilityConfig.retransmit_timer'>UnreachabilityConfig.retransmit_timer</a> as recommended
by RFC 4861 section 10.</p>
</td>
        </tr>
    <tr id="MAX_ITEM_BATCH_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.net.neighbor/entry-iterator.fidl;l=80">MAX_ITEM_BATCH_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of <a class='link' href='#EntryIteratorItem'>EntryIteratorItem</a> returned in a
<a class='link' href='#EntryIterator.GetNext'>EntryIterator.GetNext</a> response.</p>
</td>
        </tr>
    
</table>



