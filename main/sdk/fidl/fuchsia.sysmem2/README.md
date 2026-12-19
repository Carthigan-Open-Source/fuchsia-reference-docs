<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.sysmem2

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 12</span></div>


## **PROTOCOLS**

## Allocator {#Allocator}
*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=13)*
<p>Allocates system memory buffers.</p>
<p>Epitaphs are not used in this protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>


### AllocateNonSharedCollection {#Allocator.AllocateNonSharedCollection}

<p>Allocates a buffer collection on behalf of a single client (aka
initiator) who is also the only participant (from the point of view of
sysmem).</p>
<p>This call exists mainly for temp/testing purposes.  This call skips the
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> stage, so there's no way to
allow another participant to specify its constraints.</p>
<p>Real clients are encouraged to use
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.AllocateSharedCollection'>Allocator.AllocateSharedCollection</a> instead, and to
let relevant participants directly convey their own constraints to
sysmem by sending <code>BufferCollectionToken</code>s to those participants.</p>
<ul>
<li>request <code>collection_request</code> The server end of the
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</li>
</ul>



#### Request {#Allocator.AllocateNonSharedCollection_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AllocatorAllocateNonSharedCollectionRequest'>AllocatorAllocateNonSharedCollectionRequest</a></code>
            </td>
        </tr>
</table>


### AllocateSharedCollection {#Allocator.AllocateSharedCollection}

<p>Creates a root <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>.</p>
<p>The <code>BufferCollectionToken</code> can be "duplicated" for distribution to
participants by using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a>. Each
<code>BufferCollectionToken</code> can be converted into a
<a class='link' href='#fuchsia.sysmem2.BufferCollection'>fuchsia.sysmem2.BufferCollection</a> using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a>.</p>
<p>Buffer constraints can be set via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</p>
<p>Success/failure to populate the buffer collection with buffers can be
determined from
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a>.</p>
<p>Closing the client end of a <code>BufferCollectionToken</code> or
<code>BufferCollection</code> (without <code>Release</code> first) will fail all client ends
in the same failure domain, which by default is all client ends of the
buffer collection. See
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetDispensable'>BufferCollection.SetDispensable</a> and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a> for ways to create
separate failure domains within a buffer collection.</p>



#### Request {#Allocator.AllocateSharedCollection_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AllocatorAllocateSharedCollectionRequest'>AllocatorAllocateSharedCollectionRequest</a></code>
            </td>
        </tr>
</table>


### BindSharedCollection {#Allocator.BindSharedCollection}

<p>Convert a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</p>
<p>At the time of sending this message, the buffer collection hasn't yet
been populated with buffers - the participant must first also send
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> via the
<code>BufferCollection</code> client end.</p>
<p>All <code>BufferCollectionToken</code>(s) duplicated from a root
<code>BufferCollectionToken</code> (created via <code>AllocateSharedCollection</code>) must be
"turned in" via <code>BindSharedCollection</code> (or <code>Release</code>ed), and all
existing <code>BufferCollection</code> client ends must have sent <code>SetConstraints</code>
before the logical BufferCollection will be populated with buffers (or
will fail if the overall set of constraints can't be satisfied).</p>
<ul>
<li>request <code>token</code> The client endpoint of a channel whose server end was
sent to sysmem using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.AllocateSharedCollection'>Allocator.AllocateSharedCollection</a> or whose server
end was sent to sysmem using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a>.  The token is
being "turned in" in exchange for a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</li>
<li>request <code>buffer_collection_request</code> The server end of a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel.  The sender retains the
client end. The <code>BufferCollection</code> channel is a single participant's
connection to the logical buffer collection. Typically there will be
other participants with their own <code>BufferCollection</code> channel to the
logical buffer collection.</li>
</ul>



#### Request {#Allocator.BindSharedCollection_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AllocatorBindSharedCollectionRequest'>AllocatorBindSharedCollectionRequest</a></code>
            </td>
        </tr>
</table>


### GetVmoInfo {#Allocator.GetVmoInfo}

<p>Given a handle to a sysmem-provided VMO, this returns additional info
about the corresponding sysmem logical buffer.</p>
<p>Most callers will duplicate a VMO handle first and send the duplicate to
this call.</p>
<p>If the client has created a child VMO of a sysmem-provided VMO, that
child VMO isn't considered a "sysmem VMO" for purposes of this call.</p>
<ul>
<li>request <code>vmo</code> A handle to a sysmem-provided VMO (or see errors).</li>
<li>request <code>need_weak</code> Iff set to true, the response will have weak_vmo
set to a weak VMO for the buffer, regardless of whether <code>vmo</code> in the
request was weak or strong.</li>
</ul>
<ul>
<li>response <code>buffer_collection_id</code> The buffer collection ID, which is
unique per logical buffer collection per boot.</li>
<li>response <code>buffer_index</code> The buffer index of the buffer within the
buffer collection. This is the same as the index of the buffer within
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionInfo.buffers'>BufferCollectionInfo.buffers</a>. The <code>buffer_index</code>
is the same for all sysmem-delivered VMOs corresponding to the same
logical buffer, even if the VMO koids differ. The <code>buffer_index</code> is
only unique across buffers of a buffer collection. For a given buffer,
the combination of <code>buffer_collection_id</code> and <code>buffer_index</code> is unique
per boot.</li>
<li>response <code>close_weak_asap</code> Iff <code>vmo</code> is a handle to a weak sysmem VMO
OR need_weak is set to true, the <code>close_weak_asap</code> field will be set
in the response. This handle will signal <code>ZX_EVENTPAIR_PEER_CLOSED</code>
when all weak VMO handles to the buffer should be closed as soon as
possible. This is signalled shortly after all strong sysmem VMOs to
the buffer are closed (including any held indirectly via strong
<code>BufferCollectionToken</code> or strong <code>BufferCollection</code>). Failure to
close all weak sysmem VMO handles to the buffer quickly upon
<code>ZX_EVENTPAIR_PEER_CLOSED</code> is considered a VMO leak caused by the
client still holding a weak sysmem VMO handle and results in loud
complaints to the log by sysmem (after a delay). The buffers of a
collection can be freed independently of each other. The
<code>ZX_EVENTPAIR_PEER_CLOSED</code> may already be signalled before the
response arrives at the client. A client that isn't prepared to
directly handle weak sysmem VMOs and waiting on close_weak_asap, on
seeing this field set in response to a request that had need_weak
un-set, typically should ignore the fact that the vmo handle was a
weak vmo handle; typically another participant that's also a client of
this participant via some other protocol has taken responsibility for
ensuring that this participant will close all handles to the buffer,
typically by shutting down this participant's context holding a vmo
handle in some other way. That said, it is not harmful for both
participants to directly handle close_weak_asap, even if one
participant can take responsibility for handling close_weak_asap. See
also <code>[fuchsia.sysmem2/Node.SetWeakOk]</code> for_child_nodes_also.</li>
<li>response <code>weak_vmo</code> This field is set in the response iff the request
had <code>need_weak</code> set to true. When set, this is a weak VMO handle to
the same buffer as <code>vmo</code> in the request, but may not have the same
koid as <code>vmo</code> had (this applies regardless of whether <code>vmo</code> was strong
or weak).</li>
</ul>
<ul>
<li>error <code>[fuchsia.sysmem2/Error.NOT_FOUND]</code> - the vmo isn't a sysmem
VMO. Both strong and weak sysmem VMOs can be passed to this call, and
the VMO handle passed in to this call itself keeps the VMO's info
alive for purposes of responding to this call. Because of this,
ZX_ERR_NOT_FOUND errors are unambiguous (even if there are no other
handles to the VMO when calling; even if other handles are closed
before the GetVmoInfo response arrives at the client).</li>
<li>error <code>[fuchsia.sysmem2/Error.UNSPECIFIED]</code> The request failed for an
unspecified reason. See the log for more info.</li>
<li>error <code>[fuchsia.sysmem2/Error.PROTOCOL_DEVIATION]</code> The vmo field
wasn't set, or there was some other problem with the request field(s).
See the log.</li>
</ul>



#### Request {#Allocator.GetVmoInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AllocatorGetVmoInfoRequest'>AllocatorGetVmoInfoRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Allocator.GetVmoInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Allocator_GetVmoInfo_Result'>Allocator_GetVmoInfo_Result</a></code>
            </td>
        </tr>
</table>

### SetDebugClientInfo {#Allocator.SetDebugClientInfo}

<p>Set information about the current client that can be used by sysmem to
help diagnose leaking memory and allocation stalls waiting for a
participant to send <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</p>
<p>This sets the debug client info on all <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>(s)
subsequently created by this this <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator'>Allocator</a>
including any <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>(s) created via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> (in the absence of
any prior call to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a>,
these <code>BufferCollection</code>(s) have the same initial debug client info as
the token turned in to create the <code>BufferCollection</code>).</p>
<p>This info can be subsequently overridden on a per-<code>Node</code> basis by
sending <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a>.</p>
<p>Sending <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> once per
<code>Allocator</code> is the most efficient way to ensure that all
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>(s) will have at least some debug client info
set, and is also more efficient than separately sending the same debug
client info via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> for each
created <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>.</p>
<ul>
<li>request <code>name</code> This can be an arbitrary string, but the current
process name (see <code>fsl::GetCurrentProcessName</code>) is a good default.</li>
<li>request <code>id</code> This can be an arbitrary id, but the current process ID
(see <code>fsl::GetCurrentProcessKoid</code>) is a good default.</li>
</ul>



#### Request {#Allocator.SetDebugClientInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AllocatorSetDebugClientInfoRequest'>AllocatorSetDebugClientInfoRequest</a></code>
            </td>
        </tr>
</table>


### ValidateBufferCollectionToken {#Allocator.ValidateBufferCollectionToken}

<p>Checks whether a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> is known to
the sysmem server.</p>
<p>With this call, the client can determine whether an incoming token is a
real sysmem token that is known to the sysmem server, without any risk
of getting stuck waiting forever on a potentially fake token to complete
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Sync'>BufferCollectionToken.Sync</a> (or any other two-way
FIDL message). In cases where the client trusts the source of the token
to provide a real token, this call is not typically needed outside of
debugging.</p>
<p>If the validate fails sometimes but succeeds other times, the source of
the token may itself not be calling
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Sync'>BufferCollectionToken.Sync</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> after creating/duplicating the
token but before sending the token to the current client. It may be more
convenient for the source to use
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> to duplicate
token(s), since that call has the sync step built in. Or, the buffer
collection may be failing before this call is processed by the sysmem
server, as buffer collection failure cleans up sysmem's tracking of
associated tokens.</p>
<p>This call has no effect on any token.</p>
<ul>
<li>request <code>token_server_koid</code> The koid of the server end of a channel
that might be a BufferCollectionToken channel.  This can be obtained
via <code>zx_object_get_info</code> <code>ZX_INFO_HANDLE_BASIC</code> <code>related_koid</code>.</li>
</ul>
<ul>
<li>response <code>is_known</code> true means sysmem knew of the token at the time
sysmem processed the request, but doesn't guarantee that the token is
still valid by the time the client receives the reply. What it does
guarantee is that the token at least was a real token, so a two-way
call to the token won't stall forever (will fail or succeed fairly
quickly, not stall). This can already be known implicitly if the
source of the token can be trusted to provide a real token. A false
value means the token wasn't known to sysmem at the time sysmem
processed this call, but the token may have previously been valid, or
may yet become valid. Or if the sender of the token isn't trusted to
provide a real token, the token may be fake. It's the responsibility
of the sender to sync with sysmem to ensure that previously
created/duplicated token(s) are known to sysmem, before sending the
token(s) to other participants.</li>
</ul>



#### Request {#Allocator.ValidateBufferCollectionToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#AllocatorValidateBufferCollectionTokenRequest'>AllocatorValidateBufferCollectionTokenRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Allocator.ValidateBufferCollectionToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Allocator_ValidateBufferCollectionToken_Result'>Allocator_ValidateBufferCollectionToken_Result</a></code>
            </td>
        </tr>
</table>

## BufferCollection {#BufferCollection}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=886)*
<p><a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> is a connection directly from a
participant to sysmem re. a buffer collection; often the buffer collection
is shared with other participants which have their own <code>BufferCollection</code>
client end(s) associated with the same buffer collection.  In other words,
an instance of the <code>BufferCollection</code> interface is a view of a buffer
collection, not the buffer collection itself.</p>
<p>The <code>BufferCollection</code> connection exists to facilitate async indication of
when the buffer collection has been populated with buffers.</p>
<p>Also, the channel's closure by the sysmem server is an indication to the
client that the client should close all VMO handles that were obtained from
the <code>BufferCollection</code> ASAP.</p>
<p>Some buffer collections can use enough memory that it can be worth avoiding
allocation overlap (in time) using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachLifetimeTracking'>BufferCollection.AttachLifetimeTracking</a> so that the
initiator can tell when enough buffers of the buffer collection have been
fully deallocated prior to the initiator allocating a new buffer collection.</p>
<p>Epitaphs are not used in this protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>


### AttachCachedSubtree {#BufferCollection.AttachCachedSubtree}

<p>Attaches a previously established cached constraints subtree to this
<code>BufferCollection</code> in place of duplicating and sending a live
<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a> downstream.</p>
<p>Must be called before <code>SetConstraints()</code> and <code>Release()</code> on this
<code>BufferCollection</code>, before initial allocation starts, and is not
permitted on subtrees created via <code>AttachToken()</code>. Callable multiple
times across a logical buffer collection up to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#MAX_COUNT_DUPLICATES'>MAX_COUNT_DUPLICATES</a> total attached subtrees and
freely composable with live <code>Duplicate()</code> tokens on the same collection;
attached subtrees are appended in call order after existing live
children. Violating these preconditions or exceeding the cap fails the
node's failure domain and closes its channel.</p>
<p>Cached subtree nodes contribute constraints only (for constraints
aggregation and late <code>AttachToken</code>/<code>GetVmoInfo</code> checks); VMO handles,
rights attenuation, and strong/weak lifetime tracking apply only to
live nodes on this collection.</p>
<p>If any attached oplock was revoked, evicted, not found, not yet
established, or learned on a different collection kind (raw buffer vs.
image collection; this check inspects all branches of any
<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>), <code>WaitForAllBuffersAllocated()</code> and
<code>CheckAllBuffersAllocated()</code> fail with <code>Error.OPLOCK_INVALIDATED</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#BufferCollection.AttachCachedSubtree_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionAttachCachedSubtreeRequest'>BufferCollectionAttachCachedSubtreeRequest</a></code>
            </td>
        </tr>
</table>


### AttachLifetimeTracking {#BufferCollection.AttachLifetimeTracking}

<p>Set up an eventpair to be signalled (<code>ZX_EVENTPAIR_PEER_CLOSED</code>) when
buffers have been allocated and only the specified number of buffers (or
fewer) remain in the buffer collection.</p>
<p><a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachLifetimeTracking'>BufferCollection.AttachLifetimeTracking</a> allows a
client to wait until an old buffer collection is fully or mostly
deallocated before attempting allocation of a new buffer collection. The
eventpair is only signalled when the buffers of this collection have
been fully deallocated (not just un-referenced by clients, but all the
memory consumed by those buffers has been fully reclaimed/recycled), or
when allocation or logical allocation fails for the tree or subtree
including this <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</p>
<p>The eventpair won't be signalled until allocation or logical allocation
has completed; until then, the collection's current buffer count is
ignored.</p>
<p>If logical allocation fails for an attached subtree (using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>), the server end of the
eventpair will close during that failure regardless of the number of
buffers potenitally allocated in the overall buffer collection. This is
for logical allocation consistency with normal allocation.</p>
<p>The lifetime signalled by this event includes asynchronous cleanup of
allocated buffers, and this asynchronous cleanup cannot occur until all
holders of VMO handles to the buffers have closed those VMO handles.
Therefore, clients should take care not to become blocked forever
waiting for <code>ZX_EVENTPAIR_PEER_CLOSED</code> to be signalled if any of the
participants using the logical buffer collection (including the waiter
itself) are less trusted, less reliable, or potentially blocked by the
wait itself. Waiting asynchronously is recommended. Setting a deadline
for the client wait may be prudent, depending on details of how the
collection and/or its VMOs are used or shared. Failure to allocate a
new/replacement buffer collection is better than getting stuck forever.</p>
<p>The sysmem server itself intentionally does not perform any waiting on
already-failed collections' VMOs to finish cleaning up before attempting
a new allocation, and the sysmem server intentionally doesn't retry
allocation if a new allocation fails due to out of memory, even if that
failure is potentially due to continued existence of an old collection's
VMOs. This <code>AttachLifetimeTracking</code> message is how an initiator can
mitigate too much overlap of old VMO lifetimes with new VMO lifetimes,
as long as the waiting client is careful to not create a deadlock.</p>
<p>Continued existence of old collections that are still cleaning up is not
the only reason that a new allocation may fail due to insufficient
memory, even if the new allocation is allocating physically contiguous
buffers. Overall system memory pressure can also be the cause of failure
to allocate a new collection. See also
<a class='link' href='../fuchsia.memorypressure/'>fuchsia.memorypressure</a>/<a class='link' href='../fuchsia.memorypressure/#Provider'>Provider</a>.</p>
<p><code>AttachLifetimeTracking</code> is meant to be compatible with other protocols
with a similar <code>AttachLifetimeTracking</code> message; duplicates of the same
<code>eventpair</code> handle (server end) can be sent via more than one
<code>AttachLifetimeTracking</code> message to different protocols, and the
<code>ZX_EVENTPAIR_PEER_CLOSED</code> will be signalled for the client end when all
the conditions are met (all holders of duplicates have closed their
server end handle(s)). Also, thanks to how eventpair endponts work, the
client end can (also) be duplicated without preventing the
<code>ZX_EVENTPAIR_PEER_CLOSED</code> signal.</p>
<p>The server intentionally doesn't "trust" any signals set on the
<code>server_end</code>. This mechanism intentionally uses only
<code>ZX_EVENTPAIR_PEER_CLOSED</code> set on the client end, which can't be set
"early", and is only set when all handles to the server end eventpair
are closed. No meaning is associated with any of the other signals, and
clients should ignore any other signal bits on either end of the
<code>eventpair</code>.</p>
<p>The <code>server_end</code> may lack <code>ZX_RIGHT_SIGNAL</code> or <code>ZX_RIGHT_SIGNAL_PEER</code>,
but must have <code>ZX_RIGHT_DUPLICATE</code> (and must have <code>ZX_RIGHT_TRANSFER</code> to
transfer without causing <code>BufferCollection</code> channel failure).</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>server_end</code> This eventpair handle will be closed by the
sysmem server when buffers have been allocated initially and the
number of buffers is then less than or equal to <code>buffers_remaining</code>.</li>
<li>request <code>buffers_remaining</code> Wait for all but <code>buffers_remaining</code> (or
fewer) buffers to be fully deallocated. A number greater than zero can
be useful in situations where a known number of buffers are
intentionally not closed so that the data can continue to be used,
such as for keeping the last available video frame displayed in the UI
even if the video stream was using protected output buffers. It's
outside the scope of the <code>BufferCollection</code> interface (at least for
now) to determine how many buffers may be held without closing, but
it'll typically be in the range 0-2.</li>
</ul>



#### Request {#BufferCollection.AttachLifetimeTracking_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionAttachLifetimeTrackingRequest'>BufferCollectionAttachLifetimeTrackingRequest</a></code>
            </td>
        </tr>
</table>


### AttachNodeTracking {#BufferCollection.AttachNodeTracking}

<p>The server_end will be closed after this <code>Node</code> and any child nodes have
have released their buffer counts, making those counts available for
reservation by a different <code>Node</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>.</p>
<p>The <code>Node</code> buffer counts may not be released until the entire tree of
<code>Node</code>(s) is closed or failed, because
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'>BufferCollection.Release</a> followed by channel close
does not immediately un-reserve the <code>Node</code> buffer counts. Instead, the
<code>Node</code> buffer counts remain reserved until the orphaned node is later
cleaned up.</p>
<p>If the <code>Node</code> exceeds a fairly large number of attached eventpair server
ends, a log message will indicate this and the <code>Node</code> (and the
appropriate) sub-tree will fail.</p>
<p>The <code>server_end</code> will remain open when
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> converts a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</p>
<p>This message can also be used with a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#BufferCollection.AttachNodeTracking_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeAttachNodeTrackingRequest'>NodeAttachNodeTrackingRequest</a></code>
            </td>
        </tr>
</table>


### AttachToken {#BufferCollection.AttachToken}

<p>Create a new token to add a new participant to an existing logical
buffer collection, if the existing collection's buffer counts,
constraints, and participants allow.</p>
<p>This can be useful in replacing a failed participant, and/or in
adding/re-adding a participant after buffers have already been
allocated.</p>
<p>When <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a> is used, the sub
tree rooted at the attached <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>
goes through the normal procedure of setting constraints or closing
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>(s), and then appearing to allocate buffers from
clients' point of view, despite the possibility that all the buffers
were actually allocated previously. This process is called "logical
allocation". Most instances of "allocation" in docs for other messages
can also be read as "allocation or logical allocation" while remaining
valid, but we just say "allocation" in most places for brevity/clarity
of explanation, with the details of "logical allocation" left for the
docs here on <code>AttachToken</code>.</p>
<p>Failure of an attached <code>Node</code> does not propagate to the parent of the
attached <code>Node</code>. More generally, failure of a child <code>Node</code> is blocked
from reaching its parent <code>Node</code> if the child is attached, or if the
child is dispensable and the failure occurred after logical allocation
(see <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a>).</p>
<p>A participant may in some scenarios choose to initially use a
dispensable token for a given instance of a delegate participant, and
then later if the first instance of that delegate participant fails, a
new second instance of that delegate participant my be given a token
created with <code>AttachToken</code>.</p>
<p>From the point of view of the <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>
client end, the token acts like any other token. The client can
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a> the token as needed,
and can send the token to a different process/participant. The
<code>BufferCollectionToken</code> <code>Node</code> should be converted to a
<code>BufferCollection</code> <code>Node</code> as normal by sending
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a>, or can be closed
without causing subtree failure by sending
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Release'>BufferCollectionToken.Release</a>. Assuming the former,
the <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> message or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'>BufferCollection.Release</a> message should be sent to
the <code>BufferCollection</code>.</p>
<p>Within the subtree, a success result from
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a> means
the subtree participants' constraints were satisfiable using the
already-existing buffer collection, the already-established
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionInfo'>BufferCollectionInfo</a> including image format
constraints, and the already-existing other participants (already added
via successful logical allocation) and their specified buffer counts in
their constraints. A failure result means the new participants'
constraints cannot be satisfied using the existing buffer collection and
its already-added participants. Creating a new collection instead may
allow all participants' constraints to be satisfied, assuming
<code>SetDispensable</code> is used in place of <code>AttachToken</code>, or a normal token is
used.</p>
<p>A token created with <code>AttachToken</code> performs constraints aggregation with
all constraints currently in effect on the buffer collection, plus the
attached token under consideration plus child tokens under the attached
token which are not themselves an attached token or under such a token.
Further subtrees under this subtree are considered for logical
allocation only after this subtree has completed logical allocation.</p>
<p>Assignment of existing buffers to participants'
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionConstraints.min_buffer_count_for_camping'>BufferCollectionConstraints.min_buffer_count_for_camping</a>
etc is first-come first-served, but a child can't logically allocate
before all its parents have sent <code>SetConstraints</code>.</p>
<p>See also <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a>, which
in contrast to <code>AttachToken</code>, has the created token <code>Node</code> + child
<code>Node</code>(s) (in the created subtree but not in any subtree under this
subtree) participate in constraints aggregation along with its parent
during the parent's allocation or logical allocation.</p>
<p>Similar to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a>, the
newly created token needs to be <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a>ed to
sysmem before the new token can be passed to <code>BindSharedCollection</code>. The
<code>Sync</code> of the new token can be accomplished with
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> after converting the created
<code>BufferCollectionToken</code> to a <code>BufferCollection</code>. Alternately,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Sync'>BufferCollectionToken.Sync</a> on the new token also
works. Or using <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a>
works. As usual, a <code>BufferCollectionToken.Sync</code> can be started after any
<code>BufferCollectionToken.Duplicate</code> messages have been sent via the newly
created token, to also sync those additional tokens to sysmem using a
single round-trip.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>rights_attentuation_mask</code> This allows attenuating the VMO
rights of the subtree. These values for <code>rights_attenuation_mask</code>
result in no attenuation (note that 0 is not on this list):
<ul>
<li>ZX_RIGHT_SAME_RIGHTS (preferred)</li>
<li>0xFFFFFFFF (this is reasonable when an attenuation mask is computed)</li>
</ul>
</li>
<li>request <code>token_request</code> The server end of the <code>BufferCollectionToken</code>
channel. The client retains the client end.</li>
</ul>



#### Request {#BufferCollection.AttachToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionAttachTokenRequest'>BufferCollectionAttachTokenRequest</a></code>
            </td>
        </tr>
</table>


### CheckAllBuffersAllocated {#BufferCollection.CheckAllBuffersAllocated}

<p>Checks whether all the buffers have been allocated, in a polling
fashion.</p>
<ul>
<li>If the buffer collection has been allocated, returns success.</li>
<li>If the buffer collection failed allocation, returns the same
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Error'>Error</a> as
<a class='link' href='../fuchsia.sysmem2/BufferCollection/'>fuchsia.sysmem2/BufferCollection</a>/<a class='link' href='../fuchsia.sysmem2/BufferCollection/#WaitForAllBuffersAllocated'>WaitForAllBuffersAllocated</a> would
return.</li>
<li>error <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Error.PENDING'>Error.PENDING</a> The buffer collection hasn't
attempted allocation yet. This means that WaitForAllBuffersAllocated
would not respond quickly.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#BufferCollection.CheckAllBuffersAllocated_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollection.CheckAllBuffersAllocated_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollection_CheckAllBuffersAllocated_Result'>BufferCollection_CheckAllBuffersAllocated_Result</a></code>
            </td>
        </tr>
</table>

### GetBufferCollectionId {#BufferCollection.GetBufferCollectionId}

<p>Get the buffer collection ID. This ID is also available from
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.GetVmoInfo'>Allocator.GetVmoInfo</a> (along with the <code>buffer_index</code>
within the collection).</p>
<p>This call is mainly useful in situations where we can't convey a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> directly, but can only convey a VMO
handle, which can be joined back up with a <code>BufferCollection</code> client end
that was created via a different path. Prefer to convey a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> directly when feasible.</p>
<p>Trusting a <code>buffer_collection_id</code> value from a source other than sysmem
is analogous to trusting a koid value from a source other than zircon.
Both should be avoided unless really necessary, and both require
caution. In some situations it may be reasonable to refer to a
pre-established <code>BufferCollection</code> by <code>buffer_collection_id</code> via a
protocol for efficiency reasons, but an incoming value purporting to be
a <code>buffer_collection_id</code> is not sufficient alone to justify granting the
sender of the <code>buffer_collection_id</code> any capability. The sender must
first prove to a receiver that the sender has/had a VMO or has/had a
<code>BufferCollectionToken</code> to the same collection by sending a handle that
sysmem confirms is a valid sysmem handle and which sysmem maps to the
<code>buffer_collection_id</code> value. The receiver should take care to avoid
assuming that a sender had a <code>BufferCollectionToken</code> in cases where the
sender has only proven that the sender had a VMO.</p>
<ul>
<li>response <code>buffer_collection_id</code> This ID is unique per buffer
collection per boot. Each buffer is uniquely identified by the
<code>buffer_collection_id</code> and <code>buffer_index</code> together.</li>
</ul>



#### Request {#BufferCollection.GetBufferCollectionId_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollection.GetBufferCollectionId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetBufferCollectionId_Result'>Node_GetBufferCollectionId_Result</a></code>
            </td>
        </tr>
</table>

### GetNodeRef {#BufferCollection.GetNodeRef}

<p>This gets a handle that can be used as a parameter to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a> called on any
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>. This handle is only for use as proof that the
client obtained this handle from this <code>Node</code>.</p>
<p>Because this is a get not a set, no <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> is
needed between the <code>GetNodeRef</code> and the call to <code>IsAlternateFor</code>,
despite the two calls typically being on different channels.</p>
<p>See also <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>node_ref</code> This handle can be sent via <code>IsAlternateFor</code> on a
different <code>Node</code> channel, to prove that the client obtained the handle
from this <code>Node</code>.</li>
</ul>



#### Request {#BufferCollection.GetNodeRef_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollection.GetNodeRef_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetNodeRef_Result'>Node_GetNodeRef_Result</a></code>
            </td>
        </tr>
</table>

### IsAlternateFor {#BufferCollection.IsAlternateFor}

<p>Check whether the calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> is in a subtree
rooted at a different child token of a common parent
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>, in relation to the
passed-in <code>node_ref</code>.</p>
<p>This call is for assisting with admission control de-duplication, and
with debugging.</p>
<p>The <code>node_ref</code> must be obtained using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.GetNodeRef'>Node.GetNodeRef</a>.</p>
<p>The <code>node_ref</code> can be a duplicated handle; it's not necessary to call
<code>GetNodeRef</code> for every call to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>If a calling token may not actually be a valid token at all due to a
potentially hostile/untrusted provider of the token, call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> first
instead of potentially getting stuck indefinitely if <code>IsAlternateFor</code>
never responds due to a calling token not being a real token (not really
talking to sysmem).  Another option is to call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> with this token first
which also validates the token along with converting it to a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, then call <code>IsAlternateFor</code>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>is_alternate</code>
<ul>
<li>true: The first parent node in common between the calling node and
the <code>node_ref</code> <code>Node</code> is a <code>BufferCollectionTokenGroup</code>.  This means
that the calling <code>Node</code> and the <code>node_ref</code> <code>Node</code> will not have both
their constraints apply - rather sysmem will choose one or the other
of the constraints - never both.  This is because only one child of
a <code>BufferCollectionTokenGroup</code> is selected during logical
allocation, with only that one child's subtree contributing to
constraints aggregation.</li>
<li>false: The first parent node in common between the calling <code>Node</code>
and the <code>node_ref</code> <code>Node</code> is not a <code>BufferCollectionTokenGroup</code>.
Currently, this means the first parent node in common is a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> (regardless of not
<code>Release</code>ed).  This means that the calling <code>Node</code> and the <code>node_ref</code>
<code>Node</code> may have both their constraints apply during constraints
aggregation of the logical allocation, if both <code>Node</code>(s) are
selected by any parent <code>BufferCollectionTokenGroup</code>(s) involved. In
this case, there is no <code>BufferCollectionTokenGroup</code> that will
directly prevent the two <code>Node</code>(s) from both being selected and
their constraints both aggregated, but even when false, one or both
<code>Node</code>(s) may still be eliminated from consideration if one or both
<code>Node</code>(s) has a direct or indirect parent
<code>BufferCollectionTokenGroup</code> which selects a child subtree other
than the subtree containing the calling <code>Node</code> or <code>node_ref</code> <code>Node</code>.</li>
</ul>
</li>
</ul>
<ul>
<li>error <code>[fuchsia.sysmem2/Error.NOT_FOUND]</code> The node_ref wasn't
associated with the same buffer collection as the calling <code>Node</code>.
Another reason for this error is if the <code>node_ref</code> is an
<a class='link' href='#zx.Handle.EVENT'>zx.Handle.EVENT</a> handle with sufficient rights, but isn't actually
a real <code>node_ref</code> obtained from <code>GetNodeRef</code>.</li>
<li>error <code>[fuchsia.sysmem2/Error.PROTOCOL_DEVIATION]</code> The caller passed a
<code>node_ref</code> that isn't a <a class='link' href='#zx.Handle:EVENT'>zx.Handle:EVENT</a> handle , or doesn't have
the needed rights expected on a real <code>node_ref</code>.</li>
<li>No other failing status codes are returned by this call.  However,
sysmem may add additional codes in future, so the client should have
sensible default handling for any failing status code.</li>
</ul>



#### Request {#BufferCollection.IsAlternateFor_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeIsAlternateForRequest'>NodeIsAlternateForRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#BufferCollection.IsAlternateFor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_IsAlternateFor_Result'>Node_IsAlternateFor_Result</a></code>
            </td>
        </tr>
</table>

### OptInToConstraintsOplock {#BufferCollection.OptInToConstraintsOplock}

<p>Opts this node into any speculative constraints oplock active on this
node (self-opt-in) or an ancestor <a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a>. Must be
sent prior to <code>SetConstraints()</code> (for a <code>BufferCollection</code>), prior to
<code>AllChildrenPresent()</code> (for a <a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>), or prior
to <code>Release()</code> (for any node type); calling after <code>Release()</code> or after
the node is ready for allocation fails the node's failure domain and
closes its channel.</p>
<p>Every node in the speculative subtree (including
<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes and unconstrained fallback
children) must opt in for the oplock to activate. Repeated calls on the
same node are accepted as a harmless no-op (closing the extra
<code>server_end</code>) once the node has already opted in to the active
speculative oplocks; if no speculative oplock is active on this node or
its ancestors, sysmem harmlessly closes <code>server_end</code>.</p>
<p>Closing all handles to the client peer of <code>server_end</code> revokes every
oplock that accepted it (consistent with participant crash/<code>abort()</code>).
Because <code>EVENTPAIR</code> handles are duplicable, a participant may hold a
single revocation eventpair and send duplicated <code>server_end</code> peers
across multiple collections; sysmem deduplicates participant koids per
oplock.</p>
<p>Requirements on opting-in participants:</p>
<ul>
<li>Must not set the <code>must_match_vmo</code> field of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</li>
<li>Must not drive overall bulk buffer size in extent-dependent ways
within the oplock's valid range. Specifically, sysmem rejects opt-in
activation when:
<ul>
<li><code>BufferMemoryConstraints.min_size_bytes &gt; 1</code> on an image collection
(even if this node omits local <code>image_format_constraints</code>) or when
this node sets non-empty <code>image_format_constraints</code>, or</li>
<li>any <code>ImageFormatConstraints</code> entry sets <code>min_size</code> with width or
height &gt; 1, <code>min_bytes_per_row &gt; 0</code>, <code>required_min_size</code> other than
<code>{UINT32_MAX, UINT32_MAX}</code>, <code>required_max_size</code> with width or
height &gt; 1, or a non-empty <code>required_max_size_list</code>.
Express hardware alignment/padding via size-independent fields such
as <code>size_alignment</code>, <code>bytes_per_row_divisor</code>, or <code>pad_for_block_size</code>.</li>
</ul>
</li>
<li>Typically only appropriate when the participant would otherwise call
<code>SetConstraints()</code> followed by <code>Release()</code> (since on cache hits,
cached subtrees do not receive live VMOs or lifetime tracking unless
paired with a separate late-attach mechanism).</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#BufferCollection.OptInToConstraintsOplock_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeOptInToConstraintsOplockRequest'>NodeOptInToConstraintsOplockRequest</a></code>
            </td>
        </tr>
</table>


### Release {#BufferCollection.Release}

<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> channel:</h6>
<p>Normally a participant will convert a <code>BufferCollectionToken</code> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, but a participant can instead send
<code>Release</code> via the token (and then close the channel immediately or
shortly later in response to server closing the server end), which
avoids causing buffer collection failure. Without a prior <code>Release</code>,
closing the <code>BufferCollectionToken</code> client end will cause buffer
collection failure.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel:</h6>
<p>By default the server handles unexpected closure of a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> client end (without <code>Release</code>
first) by failing the buffer collection. Partly this is to expedite
closing VMO handles to reclaim memory when any participant fails. If a
participant would like to cleanly close a <code>BufferCollection</code> without
causing buffer collection failure, the participant can send <code>Release</code>
before closing the <code>BufferCollection</code> client end. The <code>Release</code> can
occur before or after <code>SetConstraints</code>. If before <code>SetConstraints</code>, the
buffer collection won't require constraints from this node in order to
allocate. If after <code>SetConstraints</code>, the constraints are retained and
aggregated, despite the lack of <code>BufferCollection</code> connection at the
time of constraints aggregation.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> channel:</h6>
<p>By default, unexpected closure of a <code>BufferCollectionTokenGroup</code> client
end (without <code>Release</code> first) will trigger failure of the buffer
collection. To close a <code>BufferCollectionTokenGroup</code> channel without
failing the buffer collection, ensure that AllChildrenPresent() has been
sent, and send <code>Release</code> before closing the <code>BufferCollectionTokenGroup</code>
client end.</p>
<p>If <code>Release</code> occurs before
[<code>fuchsia.sysmem2/BufferCollectionTokenGroup.AllChildrenPresent], the  buffer collection will fail (triggered by reception of </code>Release<code>without  prior</code>AllChildrenPresent<code>). This is intentionally not analogous to how  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'&gt;BufferCollection.Release&lt;/a&gt; without  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'&gt;BufferCollection.SetConstraints&lt;/a&gt; first doesn't cause  buffer collection failure. For a </code>BufferCollectionTokenGroup<code>, clean  close requires </code>AllChildrenPresent<code>(if not already sent), then </code>Release`, then close client end.</p>
<p>If <code>Release</code> occurs after <code>AllChildrenPresent</code>, the children and all
their constraints remain intact (just as they would if the
<code>BufferCollectionTokenGroup</code> channel had remained open), and the client
end close doesn't trigger buffer collection failure.</p>
<h6>On all <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> channels (any of the above):</h6>
<p>For brevity, the per-channel-protocol paragraphs above ignore the
separate failure domain created by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>. When a client end
unexpectedly closes (without <code>Release</code> first) and that client end is
under a failure domain, instead of failing the whole buffer collection,
the failure domain is failed, but the buffer collection itself is
isolated from failure of the failure domain. Such failure domains can be
nested, in which case only the inner-most failure domain in which the
<code>Node</code> resides fails.</p>



#### Request {#BufferCollection.Release_Request}

&lt;EMPTY&gt;


### SetConstraints {#BufferCollection.SetConstraints}

<p>Provide <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionConstraints'>BufferCollectionConstraints</a> to the buffer
collection.</p>
<p>A participant may only call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> up to once per
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</p>
<p>For buffer allocation to be attempted, all holders of a
<code>BufferCollection</code> client end need to call <code>SetConstraints</code> before
sysmem will attempt to allocate buffers.</p>



#### Request {#BufferCollection.SetConstraints_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionSetConstraintsRequest'>BufferCollectionSetConstraintsRequest</a></code>
            </td>
        </tr>
</table>


### SetDebugClientInfo {#BufferCollection.SetDebugClientInfo}

<p>Set information about the current client that can be used by sysmem to
help diagnose leaking memory and allocation stalls waiting for a
participant to send <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</p>
<p>This sets the debug client info on this <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all
<code>Node</code>(s) derived from this <code>Node</code>, unless overriden by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> or a later
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a>.</p>
<p>Sending <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> once per
<code>Allocator</code> is the most efficient way to ensure that all
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>(s) will have at least some debug client info
set, and is also more efficient than separately sending the same debug
client info via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> for each
created <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>.</p>
<p>Also used when verbose logging is enabled (see <code>SetVerboseLogging</code>) to
indicate which client is closing their channel first, leading to subtree
failure (which can be normal if the purpose of the subtree is over, but
if happening earlier than expected, the client-channel-specific name can
help diagnose where the failure is first coming from, from sysmem's
point of view).</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>name</code> This can be an arbitrary string, but the current
process name (see <code>fsl::GetCurrentProcessName</code>) is a good default.</li>
<li>request <code>id</code> This can be an arbitrary id, but the current process ID
(see <code>fsl::GetCurrentProcessKoid</code>) is a good default.</li>
</ul>



#### Request {#BufferCollection.SetDebugClientInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugClientInfoRequest'>NodeSetDebugClientInfoRequest</a></code>
            </td>
        </tr>
</table>


### SetDebugTimeoutLogDeadline {#BufferCollection.SetDebugTimeoutLogDeadline}

<p>Sysmem logs a warning if sysmem hasn't seen
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from all clients
within 5 seconds after creation of a new collection.</p>
<p>Clients can call this method to change when the log is printed. If
multiple client set the deadline, it's unspecified which deadline will
take effect.</p>
<p>In most cases the default works well.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>deadline</code> The time at which sysmem will start trying to log
the warning, unless all constraints are with sysmem by then.</li>
</ul>



#### Request {#BufferCollection.SetDebugTimeoutLogDeadline_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugTimeoutLogDeadlineRequest'>NodeSetDebugTimeoutLogDeadlineRequest</a></code>
            </td>
        </tr>
</table>


### SetName {#BufferCollection.SetName}

<p>Set a name for VMOs in this buffer collection.</p>
<p>If the name doesn't fit in ZX_MAX_NAME_LEN, the name of the vmo itself
will be truncated to fit. The name of the vmo will be suffixed with the
buffer index within the collection (if the suffix fits within
ZX_MAX_NAME_LEN). The name specified here (without truncation) will be
listed in the inspect data.</p>
<p>The name only affects VMOs allocated after the name is set; this call
does not rename existing VMOs. If multiple clients set different names
then the larger priority value will win. Setting a new name with the
same priority as a prior name doesn't change the name.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>priority</code> The name is only set if this is the first <code>SetName</code>
or if <code>priority</code> is greater than any previous <code>priority</code> value in
prior <code>SetName</code> calls across all <code>Node</code>(s) of this buffer collection.</li>
<li>request <code>name</code> The name for VMOs created under this buffer collection.</li>
</ul>



#### Request {#BufferCollection.SetName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetNameRequest'>NodeSetNameRequest</a></code>
            </td>
        </tr>
</table>


### SetVerboseLogging {#BufferCollection.SetVerboseLogging}

<p>This enables verbose logging for the buffer collection.</p>
<p>Verbose logging includes constraints set via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from each client
along with info set via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> (or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a>) and the structure of
the tree of <code>Node</code>(s).</p>
<p>Normally sysmem prints only a single line complaint when aggregation
fails, with just the specific detailed reason that aggregation failed,
with little surrounding context.  While this is often enough to diagnose
a problem if only a small change was made and everything was working
before the small change, it's often not particularly helpful for getting
a new buffer collection to work for the first time.  Especially with
more complex trees of nodes, involving things like
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes, and associated
subtrees of nodes, verbose logging may help in diagnosing what the tree
looks like and why it's failing a logical allocation, or why a tree or
subtree is failing sooner than expected.</p>
<p>The intent of the extra logging is to be acceptable from a performance
point of view, under the assumption that verbose logging is only enabled
on a low number of buffer collections. If we're not tracking down a bug,
we shouldn't send this message.</p>



#### Request {#BufferCollection.SetVerboseLogging_Request}

&lt;EMPTY&gt;


### SetWeak {#BufferCollection.SetWeak}

<p>Sets the current <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all child <code>Node</code>(s)
created after this message to weak, which means that a client's <code>Node</code>
client end (or a child created after this message) is not alone
sufficient to keep allocated VMOs alive.</p>
<p>All VMOs obtained from weak <code>Node</code>(s) are weak sysmem VMOs. See also
<code>close_weak_asap</code>.</p>
<p>This message is only permitted before the <code>Node</code> becomes ready for
allocation (else the server closes the channel with <code>ZX_ERR_BAD_STATE</code>):
&#42; <code>BufferCollectionToken</code>: any time
&#42; <code>BufferCollection</code>: before <code>SetConstraints</code>
&#42; <code>BufferCollectionTokenGroup</code>: before <code>AllChildrenPresent</code></p>
<p>Currently, no conversion from strong <code>Node</code> to weak <code>Node</code> after ready
for allocation is provided, but a client can simulate that by creating
an additional <code>Node</code> before allocation and setting that additional
<code>Node</code> to weak, and then potentially at some point later sending
<code>Release</code> and closing the client end of the client's strong <code>Node</code>, but
keeping the client's weak <code>Node</code>.</p>
<p>Zero strong <code>Node</code>(s) and zero strong VMO handles will result in buffer
collection failure (all <code>Node</code> client end(s) will see
<code>ZX_CHANNEL_PEER_CLOSED</code> and all <code>close_weak_asap</code> <code>client_end</code>(s) will
see <code>ZX_EVENTPAIR_PEER_CLOSED</code>), but sysmem (intentionally) won't notice
this situation until all <code>Node</code>(s) are ready for allocation. For initial
allocation to succeed, at least one strong <code>Node</code> is required to exist
at allocation time, but after that client receives VMO handles, that
client can <code>BufferCollection.Release</code> and close the client end without
causing this type of failure.</p>
<p>This implies <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> as well, but does not
imply <code>SetWeakOk</code> with <code>for_children_also</code> true, which can be sent
separately as appropriate.</p>



#### Request {#BufferCollection.SetWeak_Request}

&lt;EMPTY&gt;


### SetWeakOk {#BufferCollection.SetWeakOk}

<p>This indicates to sysmem that the client is prepared to pay attention to
<code>close_weak_asap</code>.</p>
<p>If sent, this message must be before
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a>.</p>
<p>All participants using a weak <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> must
send this message before <code>WaitForAllBuffersAllocated</code>, or a parent
<code>Node</code> must have sent <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> with
<code>for_child_nodes_also</code> true, else the <code>WaitForAllBuffersAllocated</code> will
trigger buffer collection failure.</p>
<p>This message is necessary because weak sysmem VMOs have not always been
a thing, so older clients are not aware of the need to pay attention to
<code>close_weak_asap</code> <code>ZX_EVENTPAIR_PEER_CLOSED</code> and close all remaining
sysmem weak VMO handles asap. By having this message and requiring
participants to indicate their acceptance of this aspect of the overall
protocol, we avoid situations where an older client is delivered a weak
VMO without any way for sysmem to get that VMO to close quickly later
(and on a per-buffer basis).</p>
<p>A participant that doesn't handle <code>close_weak_asap</code> and also doesn't
retrieve any VMO handles via <code>WaitForAllBuffersAllocated</code> doesn't need
to send <code>SetWeakOk</code> (and doesn't need to have a parent <code>Node</code> send
<code>SetWeakOk</code> with <code>for_child_nodes_also</code> true either). However, if that
same participant has a child/delegate which does retrieve VMOs, that
child/delegate will need to send <code>SetWeakOk</code> before
<code>WaitForAllBuffersAllocated</code>.</p>
<ul>
<li>request <code>for_child_nodes_also</code> If present and true, this means direct
child nodes of this node created after this message plus all
descendants of those nodes will behave as if <code>SetWeakOk</code> was sent on
those nodes. Any child node of this node that was created before this
message is not included. This setting is "sticky" in the sense that a
subsequent <code>SetWeakOk</code> without this bool set to true does not reset
the server-side bool. If this creates a problem for a participant, a
workaround is to <code>SetWeakOk</code> with <code>for_child_nodes_also</code> true on child
tokens instead, as appropriate. A participant should only set
<code>for_child_nodes_also</code> true if the participant can really promise to
obey <code>close_weak_asap</code> both for its own weak VMO handles, and for all
weak VMO handles held by participants holding the corresponding child
<code>Node</code>(s). When <code>for_child_nodes_also</code> is set, descendent <code>Node</code>(s)
which are using sysmem(1) can be weak, despite the clients of those
sysmem1 <code>Node</code>(s) not having any direct way to <code>SetWeakOk</code> or any
direct way to find out about <code>close_weak_asap</code>. This only applies to
descendents of this <code>Node</code> which are using sysmem(1), not to this
<code>Node</code> when converted directly from a sysmem2 token to a sysmem(1)
token, which will fail allocation unless an ancestor of this <code>Node</code>
specified <code>for_child_nodes_also</code> true.</li>
</ul>



#### Request {#BufferCollection.SetWeakOk_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetWeakOkRequest'>NodeSetWeakOkRequest</a></code>
            </td>
        </tr>
</table>


### Sync {#BufferCollection.Sync}

<p>Ensure that previous messages have been received server side. This is
particularly useful after previous messages that created new tokens,
because a token must be known to the sysmem server before sending the
token to another participant.</p>
<p>Calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Sync'>BufferCollectionToken.Sync</a> on a token that
isn't/wasn't a valid token risks the <code>Sync</code> stalling forever. See
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> for one way
to mitigate the possibility of a hostile/fake
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> at the cost of one round trip.
Another way is to pass the token to
<a class='link' href='../fuchsia.sysmem2/Allocator/'>fuchsia.sysmem2/Allocator</a>/<a class='link' href='../fuchsia.sysmem2/Allocator/#BindSharedCollection'>BindSharedCollection</a>, which also validates
the token as part of exchanging it for a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel, and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> can then be used without risk
of stalling.</p>
<p>After creating one or more <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s)
and then starting and completing a <code>Sync</code>, it's then safe to send the
<code>BufferCollectionToken</code> client ends to other participants knowing the
server will recognize the tokens when they're sent by the other
participants to sysmem in a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> message. This is an
efficient way to create tokens while avoiding unnecessary round trips.</p>
<p>Other options include waiting for each
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a> to complete
individually (using separate call to <code>Sync</code> after each), or calling
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> after a token has been
converted to a <code>BufferCollection</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a>, or using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> which includes
the sync step and can create multiple tokens at once.</p>



#### Request {#BufferCollection.Sync_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollection.Sync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_Sync_Result'>Node_Sync_Result</a></code>
            </td>
        </tr>
</table>

### WaitForAllBuffersAllocated {#BufferCollection.WaitForAllBuffersAllocated}

<p>Wait until all buffers are allocated.</p>
<p>This FIDL call completes when buffers have been allocated, or completes
with some failure detail if allocation has been attempted but failed.</p>
<p>The following must occur before buffers will be allocated:</p>
<ul>
<li>All <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s) of the buffer
collection must be turned in via <code>BindSharedCollection</code> to get a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> (for brevity, this is assuming
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a> isn't being used),
or have had <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Release'>BufferCollectionToken.Release</a> sent
to them.
&#42; All <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>(s) of the buffer collection
must have had <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>
sent to them, or had <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'>BufferCollection.Release</a>
sent to them.</li>
</ul>
<ul>
<li>result <code>buffer_collection_info</code> The VMO handles and other related
info.
&#42; error <code>[fuchsia.sysmem2/Error.NO_MEMORY]</code> The request is valid but
cannot be fulfilled due to resource exhaustion.
&#42; error <code>[fuchsia.sysmem2/Error.PROTOCOL_DEVIATION</code>] The request is
malformed.
&#42; error <code>[fuchsia.sysmem2/Error.CONSTRAINTS_INTERSECTION_EMPTY</code>] The
request is valid but cannot be satisfied, perhaps due to hardware
limitations. This can happen if participants have incompatible
constraints (empty intersection, roughly speaking). See the log for
more info. In cases where a participant could potentially be treated
as optional, see <a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>. When using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>, this will be the
error code if there aren't enough buffers in the pre-existing
collection to satisfy the constraints set on the attached token and
any sub-tree of tokens derived from the attached token.</li>
</ul>
<ul>
<li>error <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Error.OPLOCK_INVALIDATED'>Error.OPLOCK_INVALIDATED</a> One or more
<a class='link' href='#ConstraintsOplock'>ConstraintsOplock</a> handles attached via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachCachedSubtree'>BufferCollection.AttachCachedSubtree</a> was revoked,
evicted, unknown, or not yet active. The caller should retry
allocation via normal <a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a> distribution. V2
<code>BufferCollection</code> channels remain open after this error (and may be
closed without <code>Release</code>) so callers can reliably observe it.</li>
</ul>



#### Request {#BufferCollection.WaitForAllBuffersAllocated_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollection.WaitForAllBuffersAllocated_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollection_WaitForAllBuffersAllocated_Result'>BufferCollection_WaitForAllBuffersAllocated_Result</a></code>
            </td>
        </tr>
</table>

## BufferCollectionToken {#BufferCollectionToken}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=608)*
<p>A <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> is not a buffer collection, but
rather is a way to identify a specific potential shared buffer collection,
and a way to distribute that potential shared buffer collection to
additional participants prior to the buffer collection allocating any
buffers.</p>
<p>Epitaphs are not used in this protocol.</p>
<p>We use a channel for the <code>BufferCollectionToken</code> instead of a single
<code>eventpair</code> (pair) because this way we can detect error conditions like a
participant failing mid-create.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>


### AttachNodeTracking {#BufferCollectionToken.AttachNodeTracking}

<p>The server_end will be closed after this <code>Node</code> and any child nodes have
have released their buffer counts, making those counts available for
reservation by a different <code>Node</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>.</p>
<p>The <code>Node</code> buffer counts may not be released until the entire tree of
<code>Node</code>(s) is closed or failed, because
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'>BufferCollection.Release</a> followed by channel close
does not immediately un-reserve the <code>Node</code> buffer counts. Instead, the
<code>Node</code> buffer counts remain reserved until the orphaned node is later
cleaned up.</p>
<p>If the <code>Node</code> exceeds a fairly large number of attached eventpair server
ends, a log message will indicate this and the <code>Node</code> (and the
appropriate) sub-tree will fail.</p>
<p>The <code>server_end</code> will remain open when
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> converts a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</p>
<p>This message can also be used with a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#BufferCollectionToken.AttachNodeTracking_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeAttachNodeTrackingRequest'>NodeAttachNodeTrackingRequest</a></code>
            </td>
        </tr>
</table>


### AttachSpeculativeOplock {#BufferCollectionToken.AttachSpeculativeOplock}

<p>Attaches a speculative constraints oplock to this token before sending
it downstream. Calling after <code>Release()</code> or omitting <code>oplock_request</code>
fails the token's failure domain. Otherwise <code>oplock_request</code> is
harmlessly closed if this token already has children or opted in via
<a class='link' href='#Node.OptInToConstraintsOplock'>Node.OptInToConstraintsOplock</a>, belongs to an <code>AttachToken()</code>
subtree, initial allocation has already started or completed, the
per-node speculative oplock cap is reached, or the subtree contains an
<code>AttachToken()</code> child or empty <a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>. All
descendant <code>Duplicate()</code>,
<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>, and <code>CreateChild()</code> nodes automatically
inherit membership in this speculative oplock.</p>
<p>If every node in the subtree (including this node and any
<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes) explicitly opts in via
<a class='link' href='#Node.OptInToConstraintsOplock'>Node.OptInToConstraintsOplock</a> and initial allocation succeeds with
this node included in the selected subtree, <code>oplock_request</code> remains
open and usable via <a class='link' href='#BufferCollection.AttachCachedSubtree'>BufferCollection.AttachCachedSubtree</a>. Otherwise
sysmem closes it and drops any associated participant eventpair handles.</p>
<p>Note: nested <a class='link' href='#BufferCollection.AttachCachedSubtree'>BufferCollection.AttachCachedSubtree</a> subtrees spliced
under a speculative oplock do not satisfy opt-in for an outer
speculative oplock (the outer speculative oplock will not activate).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#BufferCollectionToken.AttachSpeculativeOplock_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenAttachSpeculativeOplockRequest'>BufferCollectionTokenAttachSpeculativeOplockRequest</a></code>
            </td>
        </tr>
</table>


### CreateBufferCollectionTokenGroup {#BufferCollectionToken.CreateBufferCollectionTokenGroup}

<p>Create a logical OR among a set of tokens, called a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>.</p>
<p>Most sysmem clients and many participants don't need to care about this
message or about <code>BufferCollectionTokenGroup</code>(s). However, in some cases
a participant wants to attempt to include one set of delegate
participants, but if constraints don't combine successfully that way,
fall back to a different (possibly overlapping) set of delegate
participants, and/or fall back to a less demanding strategy (in terms of
how strict the <a class='link' href='../fuchisa.sysmem2/'>fuchisa.sysmem2</a>/<a class='link' href='../fuchisa.sysmem2/#BufferCollectionConstraints'>BufferCollectionConstraints</a> are,
across all involved delegate participants). In such cases, a
<code>BufferCollectionTokenGroup</code> is useful.</p>
<p>A <code>BufferCollectionTokenGroup</code> is used to create a 1 of N OR among N
child <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s).  The child tokens
which are not selected during aggregation will fail (close), which a
potential participant should notice when their <code>BufferCollection</code>
channel client endpoint sees PEER_CLOSED, allowing the participant to
clean up the speculative usage that didn't end up happening (this is
simimlar to a normal <code>BufferCollection</code> server end closing on failure to
allocate a logical buffer collection or later async failure of a buffer
collection).</p>
<p>See comments on protocol <code>BufferCollectionTokenGroup</code>.</p>
<p>Any <code>rights_attenuation_mask</code> or <code>AttachToken</code>/<code>SetDispensable</code> to be
applied to the whole group can be achieved with a
<code>BufferCollectionToken</code> for this purpose as a direct parent of the
<code>BufferCollectionTokenGroup</code>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>group_request</code> The server end of a
<code>BufferCollectionTokenGroup</code> channel to be served by sysmem.</li>
</ul>



#### Request {#BufferCollectionToken.CreateBufferCollectionTokenGroup_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenCreateBufferCollectionTokenGroupRequest'>BufferCollectionTokenCreateBufferCollectionTokenGroupRequest</a></code>
            </td>
        </tr>
</table>


### Duplicate {#BufferCollectionToken.Duplicate}

<p>Create an additional <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> from this
one, referring to the same buffer collection.</p>
<p>The created token is a child of this token in the
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> heirarchy.</p>
<p>This method can be used to add a participant, by transferring the newly
created token to another participant.</p>
<p>This one-way message can be used instead of the two-way
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> FIDL call in
performance sensitive cases where it would be undesireable to wait for
sysmem to respond to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> or when the
client code isn't structured to make it easy to duplicate all the needed
tokens at once.</p>
<p>After sending one or more <code>Duplicate</code> messages, and before sending the
newly created child tokens to other participants (or to other
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator'>Allocator</a> channels), the client must send a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> and wait for the <code>Sync</code> response. The
<code>Sync</code> call can be made on the token, or on the <code>BufferCollection</code>
obtained by passing this token to <code>BindSharedCollection</code>.  Either will
ensure that the server knows about the tokens created via <code>Duplicate</code>
before the other participant sends the token to the server via separate
<code>Allocator</code> channel.</p>
<p>All tokens must be turned in via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Release'>Node.Release</a> for a <code>BufferCollection</code> to
successfully allocate buffers.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>rights_attenuation_mask</code> The rights bits that are zero in
this mask will be absent in the buffer VMO rights obtainable via the
client end of <code>token_request</code>. This allows an initiator or
intermediary participant to attenuate the rights available to a
delegate participant. This does not allow a participant to gain rights
that the participant doesn't already have. The value
<code>ZX_RIGHT_SAME_RIGHTS</code> can be used to specify that no attenuation
should be applied.
<ul>
<li>These values for rights_attenuation_mask result in no attenuation:
<ul>
<li><code>ZX_RIGHT_SAME_RIGHTS</code> (preferred)</li>
<li>0xFFFFFFFF (this is reasonable when an attenuation mask is
computed)</li>
<li>0 (deprecated - do not use 0 - an ERROR will go to the log)</li>
</ul>
</li>
</ul>
</li>
<li>request <code>token_request</code> is the server end of a <code>BufferCollectionToken</code>
channel. The client end of this channel acts as another participant in
the shared buffer collection.</li>
</ul>



#### Request {#BufferCollectionToken.Duplicate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenDuplicateRequest'>BufferCollectionTokenDuplicateRequest</a></code>
            </td>
        </tr>
</table>


### DuplicateSync {#BufferCollectionToken.DuplicateSync}

<p>Create additional <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s) from this
one, referring to the same buffer collection.</p>
<p>The created tokens are children of this token in the
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> heirarchy.</p>
<p>This method can be used to add more participants, by transferring the
newly created tokens to additional participants.</p>
<p>A new token will be returned for each entry in the
<code>rights_attenuation_masks</code> array.</p>
<p>If the called token may not actually be a valid token due to a
potentially hostile/untrusted provider of the token, consider using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> first
instead of potentially getting stuck indefinitely if
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> never responds
due to the calling token not being a real token.</p>
<p>In contrast to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a>, no
separate <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> is needed after calling this
method, because the sync step is included in this call, at the cost of a
round trip during this call.</p>
<p>All tokens must be turned in to sysmem via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Release'>Node.Release</a> for a <code>BufferCollection</code> to
successfully allocate buffers (or to logically allocate buffers in the
case of subtrees involving
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.AttachToken'>BufferCollectionToken.AttachToken</a>).</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>rights_attenuation_mask</code> In each entry of
<code>rights_attenuation_masks</code>, rights bits that are zero will be absent
in the buffer VMO rights obtainable via the corresponding returned
token. This allows an initiator or intermediary participant to
attenuate the rights available to a participant. This does not allow a
participant to gain rights that the participant doesn't already have.
The value <code>ZX_RIGHT_SAME_RIGHTS</code> can be used to specify that no
attenuation should be applied.</li>
</ul>
<ul>
<li>response <code>tokens</code> The client ends of each newly created token.</li>
</ul>



#### Request {#BufferCollectionToken.DuplicateSync_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenDuplicateSyncRequest'>BufferCollectionTokenDuplicateSyncRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#BufferCollectionToken.DuplicateSync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionToken_DuplicateSync_Result'>BufferCollectionToken_DuplicateSync_Result</a></code>
            </td>
        </tr>
</table>

### GetBufferCollectionId {#BufferCollectionToken.GetBufferCollectionId}

<p>Get the buffer collection ID. This ID is also available from
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.GetVmoInfo'>Allocator.GetVmoInfo</a> (along with the <code>buffer_index</code>
within the collection).</p>
<p>This call is mainly useful in situations where we can't convey a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> directly, but can only convey a VMO
handle, which can be joined back up with a <code>BufferCollection</code> client end
that was created via a different path. Prefer to convey a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> directly when feasible.</p>
<p>Trusting a <code>buffer_collection_id</code> value from a source other than sysmem
is analogous to trusting a koid value from a source other than zircon.
Both should be avoided unless really necessary, and both require
caution. In some situations it may be reasonable to refer to a
pre-established <code>BufferCollection</code> by <code>buffer_collection_id</code> via a
protocol for efficiency reasons, but an incoming value purporting to be
a <code>buffer_collection_id</code> is not sufficient alone to justify granting the
sender of the <code>buffer_collection_id</code> any capability. The sender must
first prove to a receiver that the sender has/had a VMO or has/had a
<code>BufferCollectionToken</code> to the same collection by sending a handle that
sysmem confirms is a valid sysmem handle and which sysmem maps to the
<code>buffer_collection_id</code> value. The receiver should take care to avoid
assuming that a sender had a <code>BufferCollectionToken</code> in cases where the
sender has only proven that the sender had a VMO.</p>
<ul>
<li>response <code>buffer_collection_id</code> This ID is unique per buffer
collection per boot. Each buffer is uniquely identified by the
<code>buffer_collection_id</code> and <code>buffer_index</code> together.</li>
</ul>



#### Request {#BufferCollectionToken.GetBufferCollectionId_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollectionToken.GetBufferCollectionId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetBufferCollectionId_Result'>Node_GetBufferCollectionId_Result</a></code>
            </td>
        </tr>
</table>

### GetNodeRef {#BufferCollectionToken.GetNodeRef}

<p>This gets a handle that can be used as a parameter to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a> called on any
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>. This handle is only for use as proof that the
client obtained this handle from this <code>Node</code>.</p>
<p>Because this is a get not a set, no <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> is
needed between the <code>GetNodeRef</code> and the call to <code>IsAlternateFor</code>,
despite the two calls typically being on different channels.</p>
<p>See also <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>node_ref</code> This handle can be sent via <code>IsAlternateFor</code> on a
different <code>Node</code> channel, to prove that the client obtained the handle
from this <code>Node</code>.</li>
</ul>



#### Request {#BufferCollectionToken.GetNodeRef_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollectionToken.GetNodeRef_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetNodeRef_Result'>Node_GetNodeRef_Result</a></code>
            </td>
        </tr>
</table>

### IsAlternateFor {#BufferCollectionToken.IsAlternateFor}

<p>Check whether the calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> is in a subtree
rooted at a different child token of a common parent
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>, in relation to the
passed-in <code>node_ref</code>.</p>
<p>This call is for assisting with admission control de-duplication, and
with debugging.</p>
<p>The <code>node_ref</code> must be obtained using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.GetNodeRef'>Node.GetNodeRef</a>.</p>
<p>The <code>node_ref</code> can be a duplicated handle; it's not necessary to call
<code>GetNodeRef</code> for every call to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>If a calling token may not actually be a valid token at all due to a
potentially hostile/untrusted provider of the token, call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> first
instead of potentially getting stuck indefinitely if <code>IsAlternateFor</code>
never responds due to a calling token not being a real token (not really
talking to sysmem).  Another option is to call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> with this token first
which also validates the token along with converting it to a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, then call <code>IsAlternateFor</code>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>is_alternate</code>
<ul>
<li>true: The first parent node in common between the calling node and
the <code>node_ref</code> <code>Node</code> is a <code>BufferCollectionTokenGroup</code>.  This means
that the calling <code>Node</code> and the <code>node_ref</code> <code>Node</code> will not have both
their constraints apply - rather sysmem will choose one or the other
of the constraints - never both.  This is because only one child of
a <code>BufferCollectionTokenGroup</code> is selected during logical
allocation, with only that one child's subtree contributing to
constraints aggregation.</li>
<li>false: The first parent node in common between the calling <code>Node</code>
and the <code>node_ref</code> <code>Node</code> is not a <code>BufferCollectionTokenGroup</code>.
Currently, this means the first parent node in common is a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> (regardless of not
<code>Release</code>ed).  This means that the calling <code>Node</code> and the <code>node_ref</code>
<code>Node</code> may have both their constraints apply during constraints
aggregation of the logical allocation, if both <code>Node</code>(s) are
selected by any parent <code>BufferCollectionTokenGroup</code>(s) involved. In
this case, there is no <code>BufferCollectionTokenGroup</code> that will
directly prevent the two <code>Node</code>(s) from both being selected and
their constraints both aggregated, but even when false, one or both
<code>Node</code>(s) may still be eliminated from consideration if one or both
<code>Node</code>(s) has a direct or indirect parent
<code>BufferCollectionTokenGroup</code> which selects a child subtree other
than the subtree containing the calling <code>Node</code> or <code>node_ref</code> <code>Node</code>.</li>
</ul>
</li>
</ul>
<ul>
<li>error <code>[fuchsia.sysmem2/Error.NOT_FOUND]</code> The node_ref wasn't
associated with the same buffer collection as the calling <code>Node</code>.
Another reason for this error is if the <code>node_ref</code> is an
<a class='link' href='#zx.Handle.EVENT'>zx.Handle.EVENT</a> handle with sufficient rights, but isn't actually
a real <code>node_ref</code> obtained from <code>GetNodeRef</code>.</li>
<li>error <code>[fuchsia.sysmem2/Error.PROTOCOL_DEVIATION]</code> The caller passed a
<code>node_ref</code> that isn't a <a class='link' href='#zx.Handle:EVENT'>zx.Handle:EVENT</a> handle , or doesn't have
the needed rights expected on a real <code>node_ref</code>.</li>
<li>No other failing status codes are returned by this call.  However,
sysmem may add additional codes in future, so the client should have
sensible default handling for any failing status code.</li>
</ul>



#### Request {#BufferCollectionToken.IsAlternateFor_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeIsAlternateForRequest'>NodeIsAlternateForRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#BufferCollectionToken.IsAlternateFor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_IsAlternateFor_Result'>Node_IsAlternateFor_Result</a></code>
            </td>
        </tr>
</table>

### OptInToConstraintsOplock {#BufferCollectionToken.OptInToConstraintsOplock}

<p>Opts this node into any speculative constraints oplock active on this
node (self-opt-in) or an ancestor <a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a>. Must be
sent prior to <code>SetConstraints()</code> (for a <code>BufferCollection</code>), prior to
<code>AllChildrenPresent()</code> (for a <a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>), or prior
to <code>Release()</code> (for any node type); calling after <code>Release()</code> or after
the node is ready for allocation fails the node's failure domain and
closes its channel.</p>
<p>Every node in the speculative subtree (including
<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes and unconstrained fallback
children) must opt in for the oplock to activate. Repeated calls on the
same node are accepted as a harmless no-op (closing the extra
<code>server_end</code>) once the node has already opted in to the active
speculative oplocks; if no speculative oplock is active on this node or
its ancestors, sysmem harmlessly closes <code>server_end</code>.</p>
<p>Closing all handles to the client peer of <code>server_end</code> revokes every
oplock that accepted it (consistent with participant crash/<code>abort()</code>).
Because <code>EVENTPAIR</code> handles are duplicable, a participant may hold a
single revocation eventpair and send duplicated <code>server_end</code> peers
across multiple collections; sysmem deduplicates participant koids per
oplock.</p>
<p>Requirements on opting-in participants:</p>
<ul>
<li>Must not set the <code>must_match_vmo</code> field of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</li>
<li>Must not drive overall bulk buffer size in extent-dependent ways
within the oplock's valid range. Specifically, sysmem rejects opt-in
activation when:
<ul>
<li><code>BufferMemoryConstraints.min_size_bytes &gt; 1</code> on an image collection
(even if this node omits local <code>image_format_constraints</code>) or when
this node sets non-empty <code>image_format_constraints</code>, or</li>
<li>any <code>ImageFormatConstraints</code> entry sets <code>min_size</code> with width or
height &gt; 1, <code>min_bytes_per_row &gt; 0</code>, <code>required_min_size</code> other than
<code>{UINT32_MAX, UINT32_MAX}</code>, <code>required_max_size</code> with width or
height &gt; 1, or a non-empty <code>required_max_size_list</code>.
Express hardware alignment/padding via size-independent fields such
as <code>size_alignment</code>, <code>bytes_per_row_divisor</code>, or <code>pad_for_block_size</code>.</li>
</ul>
</li>
<li>Typically only appropriate when the participant would otherwise call
<code>SetConstraints()</code> followed by <code>Release()</code> (since on cache hits,
cached subtrees do not receive live VMOs or lifetime tracking unless
paired with a separate late-attach mechanism).</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#BufferCollectionToken.OptInToConstraintsOplock_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeOptInToConstraintsOplockRequest'>NodeOptInToConstraintsOplockRequest</a></code>
            </td>
        </tr>
</table>


### Release {#BufferCollectionToken.Release}

<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> channel:</h6>
<p>Normally a participant will convert a <code>BufferCollectionToken</code> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, but a participant can instead send
<code>Release</code> via the token (and then close the channel immediately or
shortly later in response to server closing the server end), which
avoids causing buffer collection failure. Without a prior <code>Release</code>,
closing the <code>BufferCollectionToken</code> client end will cause buffer
collection failure.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel:</h6>
<p>By default the server handles unexpected closure of a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> client end (without <code>Release</code>
first) by failing the buffer collection. Partly this is to expedite
closing VMO handles to reclaim memory when any participant fails. If a
participant would like to cleanly close a <code>BufferCollection</code> without
causing buffer collection failure, the participant can send <code>Release</code>
before closing the <code>BufferCollection</code> client end. The <code>Release</code> can
occur before or after <code>SetConstraints</code>. If before <code>SetConstraints</code>, the
buffer collection won't require constraints from this node in order to
allocate. If after <code>SetConstraints</code>, the constraints are retained and
aggregated, despite the lack of <code>BufferCollection</code> connection at the
time of constraints aggregation.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> channel:</h6>
<p>By default, unexpected closure of a <code>BufferCollectionTokenGroup</code> client
end (without <code>Release</code> first) will trigger failure of the buffer
collection. To close a <code>BufferCollectionTokenGroup</code> channel without
failing the buffer collection, ensure that AllChildrenPresent() has been
sent, and send <code>Release</code> before closing the <code>BufferCollectionTokenGroup</code>
client end.</p>
<p>If <code>Release</code> occurs before
[<code>fuchsia.sysmem2/BufferCollectionTokenGroup.AllChildrenPresent], the  buffer collection will fail (triggered by reception of </code>Release<code>without  prior</code>AllChildrenPresent<code>). This is intentionally not analogous to how  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'&gt;BufferCollection.Release&lt;/a&gt; without  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'&gt;BufferCollection.SetConstraints&lt;/a&gt; first doesn't cause  buffer collection failure. For a </code>BufferCollectionTokenGroup<code>, clean  close requires </code>AllChildrenPresent<code>(if not already sent), then </code>Release`, then close client end.</p>
<p>If <code>Release</code> occurs after <code>AllChildrenPresent</code>, the children and all
their constraints remain intact (just as they would if the
<code>BufferCollectionTokenGroup</code> channel had remained open), and the client
end close doesn't trigger buffer collection failure.</p>
<h6>On all <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> channels (any of the above):</h6>
<p>For brevity, the per-channel-protocol paragraphs above ignore the
separate failure domain created by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>. When a client end
unexpectedly closes (without <code>Release</code> first) and that client end is
under a failure domain, instead of failing the whole buffer collection,
the failure domain is failed, but the buffer collection itself is
isolated from failure of the failure domain. Such failure domains can be
nested, in which case only the inner-most failure domain in which the
<code>Node</code> resides fails.</p>



#### Request {#BufferCollectionToken.Release_Request}

&lt;EMPTY&gt;


### SetDebugClientInfo {#BufferCollectionToken.SetDebugClientInfo}

<p>Set information about the current client that can be used by sysmem to
help diagnose leaking memory and allocation stalls waiting for a
participant to send <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</p>
<p>This sets the debug client info on this <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all
<code>Node</code>(s) derived from this <code>Node</code>, unless overriden by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> or a later
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a>.</p>
<p>Sending <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> once per
<code>Allocator</code> is the most efficient way to ensure that all
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>(s) will have at least some debug client info
set, and is also more efficient than separately sending the same debug
client info via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> for each
created <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>.</p>
<p>Also used when verbose logging is enabled (see <code>SetVerboseLogging</code>) to
indicate which client is closing their channel first, leading to subtree
failure (which can be normal if the purpose of the subtree is over, but
if happening earlier than expected, the client-channel-specific name can
help diagnose where the failure is first coming from, from sysmem's
point of view).</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>name</code> This can be an arbitrary string, but the current
process name (see <code>fsl::GetCurrentProcessName</code>) is a good default.</li>
<li>request <code>id</code> This can be an arbitrary id, but the current process ID
(see <code>fsl::GetCurrentProcessKoid</code>) is a good default.</li>
</ul>



#### Request {#BufferCollectionToken.SetDebugClientInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugClientInfoRequest'>NodeSetDebugClientInfoRequest</a></code>
            </td>
        </tr>
</table>


### SetDebugTimeoutLogDeadline {#BufferCollectionToken.SetDebugTimeoutLogDeadline}

<p>Sysmem logs a warning if sysmem hasn't seen
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from all clients
within 5 seconds after creation of a new collection.</p>
<p>Clients can call this method to change when the log is printed. If
multiple client set the deadline, it's unspecified which deadline will
take effect.</p>
<p>In most cases the default works well.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>deadline</code> The time at which sysmem will start trying to log
the warning, unless all constraints are with sysmem by then.</li>
</ul>



#### Request {#BufferCollectionToken.SetDebugTimeoutLogDeadline_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugTimeoutLogDeadlineRequest'>NodeSetDebugTimeoutLogDeadlineRequest</a></code>
            </td>
        </tr>
</table>


### SetDispensable {#BufferCollectionToken.SetDispensable}

<p>Set this <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> to dispensable.</p>
<p>When the <code>BufferCollectionToken</code> is converted to a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, the dispensable status applies to
the <code>BufferCollection</code> also.</p>
<p>Normally, if a client closes a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>
client end without having sent
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'>BufferCollection.Release</a> first, the
<code>BufferCollection</code> <a class='link' href='../fuchisa.sysmem2/'>fuchisa.sysmem2</a>/<a class='link' href='../fuchisa.sysmem2/#Node'>Node</a> will fail, which also
propagates failure to the parent <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and so on up
to the root <code>Node</code>, which fails the whole buffer collection. In
contrast, a dispensable <code>Node</code> can fail after buffers are allocated
without causing failure of its parent in the <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>
heirarchy.</p>
<p>The dispensable <code>Node</code> participates in constraints aggregation along
with its parent before buffer allocation. If the dispensable <code>Node</code>
fails before buffers are allocated, the failure propagates to the
dispensable <code>Node</code>'s parent.</p>
<p>After buffers are allocated, failure of the dispensable <code>Node</code> (or any
child of the dispensable <code>Node</code>) does not propagate to the dispensable
<code>Node</code>'s parent. Failure does propagate from a normal child of a
dispensable <code>Node</code> to the dispensable <code>Node</code>.  Failure of a child is
blocked from reaching its parent if the child is attached using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>, or if the child is
dispensable and the failure occurred after allocation.</p>
<p>A dispensable <code>Node</code> can be used in cases where a participant needs to
provide constraints, but after buffers are allocated, the participant
can fail without causing buffer collection failure from the parent
<code>Node</code>'s point of view.</p>
<p>In contrast, <code>BufferCollection.AttachToken</code> can be used to create a
<code>BufferCollectionToken</code> which does not participate in constraints
aggregation with its parent <code>Node</code>, and whose failure at any time does
not propagate to its parent <code>Node</code>, and whose potential delay providing
constraints does not prevent the parent <code>Node</code> from completing its
buffer allocation.</p>
<p>An initiator (creator of the root <code>Node</code> using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.AllocateSharedCollection'>Allocator.AllocateSharedCollection</a>) may in some
scenarios choose to initially use a dispensable <code>Node</code> for a first
instance of a participant, and then later if the first instance of that
participant fails, a new second instance of that participant my be given
a <code>BufferCollectionToken</code> created with <code>AttachToken</code>.</p>
<p>Normally a client will <code>SetDispensable</code> on a <code>BufferCollectionToken</code>
shortly before sending the dispensable <code>BufferCollectionToken</code> to a
delegate participant. Because <code>SetDispensable</code> prevents propagation of
child <code>Node</code> failure to parent <code>Node</code>(s), if the client was relying on
noticing child failure via failure of the parent <code>Node</code> retained by the
client, the client may instead need to notice failure via other means.
If other means aren't available/convenient, the client can instead
retain the dispensable <code>Node</code> and create a child <code>Node</code> under that to
send to the delegate participant, retaining this <code>Node</code> in order to
notice failure of the subtree rooted at this <code>Node</code> via this <code>Node</code>'s
ZX_CHANNEL_PEER_CLOSED signal, and take whatever action is appropriate
(e.g. starting a new instance of the delegate participant and handing it
a <code>BufferCollectionToken</code> created using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>, or propagate failure
and clean up in a client-specific way).</p>
<p>While it is possible (and potentially useful) to <code>SetDispensable</code> on a
direct child of a <code>BufferCollectionTokenGroup</code> <code>Node</code>, it isn't possible
to later replace a failed dispensable <code>Node</code> that was a direct child of
a <code>BufferCollectionTokenGroup</code> with a new token using <code>AttachToken</code>
(since there's no <code>AttachToken</code> on a group). Instead, to enable
<code>AttachToken</code> replacement in this case, create an additional
non-dispensable token that's a direct child of the group and make the
existing dispensable token a child of the additional token.  This way,
the additional token that is a direct child of the group has
<code>BufferCollection.AttachToken</code> which can be used to replace the failed
dispensable token.</p>
<p><code>SetDispensable</code> on an already-dispensable token is idempotent.</p>



#### Request {#BufferCollectionToken.SetDispensable_Request}

&lt;EMPTY&gt;


### SetName {#BufferCollectionToken.SetName}

<p>Set a name for VMOs in this buffer collection.</p>
<p>If the name doesn't fit in ZX_MAX_NAME_LEN, the name of the vmo itself
will be truncated to fit. The name of the vmo will be suffixed with the
buffer index within the collection (if the suffix fits within
ZX_MAX_NAME_LEN). The name specified here (without truncation) will be
listed in the inspect data.</p>
<p>The name only affects VMOs allocated after the name is set; this call
does not rename existing VMOs. If multiple clients set different names
then the larger priority value will win. Setting a new name with the
same priority as a prior name doesn't change the name.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>priority</code> The name is only set if this is the first <code>SetName</code>
or if <code>priority</code> is greater than any previous <code>priority</code> value in
prior <code>SetName</code> calls across all <code>Node</code>(s) of this buffer collection.</li>
<li>request <code>name</code> The name for VMOs created under this buffer collection.</li>
</ul>



#### Request {#BufferCollectionToken.SetName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetNameRequest'>NodeSetNameRequest</a></code>
            </td>
        </tr>
</table>


### SetVerboseLogging {#BufferCollectionToken.SetVerboseLogging}

<p>This enables verbose logging for the buffer collection.</p>
<p>Verbose logging includes constraints set via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from each client
along with info set via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> (or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a>) and the structure of
the tree of <code>Node</code>(s).</p>
<p>Normally sysmem prints only a single line complaint when aggregation
fails, with just the specific detailed reason that aggregation failed,
with little surrounding context.  While this is often enough to diagnose
a problem if only a small change was made and everything was working
before the small change, it's often not particularly helpful for getting
a new buffer collection to work for the first time.  Especially with
more complex trees of nodes, involving things like
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes, and associated
subtrees of nodes, verbose logging may help in diagnosing what the tree
looks like and why it's failing a logical allocation, or why a tree or
subtree is failing sooner than expected.</p>
<p>The intent of the extra logging is to be acceptable from a performance
point of view, under the assumption that verbose logging is only enabled
on a low number of buffer collections. If we're not tracking down a bug,
we shouldn't send this message.</p>



#### Request {#BufferCollectionToken.SetVerboseLogging_Request}

&lt;EMPTY&gt;


### SetWeak {#BufferCollectionToken.SetWeak}

<p>Sets the current <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all child <code>Node</code>(s)
created after this message to weak, which means that a client's <code>Node</code>
client end (or a child created after this message) is not alone
sufficient to keep allocated VMOs alive.</p>
<p>All VMOs obtained from weak <code>Node</code>(s) are weak sysmem VMOs. See also
<code>close_weak_asap</code>.</p>
<p>This message is only permitted before the <code>Node</code> becomes ready for
allocation (else the server closes the channel with <code>ZX_ERR_BAD_STATE</code>):
&#42; <code>BufferCollectionToken</code>: any time
&#42; <code>BufferCollection</code>: before <code>SetConstraints</code>
&#42; <code>BufferCollectionTokenGroup</code>: before <code>AllChildrenPresent</code></p>
<p>Currently, no conversion from strong <code>Node</code> to weak <code>Node</code> after ready
for allocation is provided, but a client can simulate that by creating
an additional <code>Node</code> before allocation and setting that additional
<code>Node</code> to weak, and then potentially at some point later sending
<code>Release</code> and closing the client end of the client's strong <code>Node</code>, but
keeping the client's weak <code>Node</code>.</p>
<p>Zero strong <code>Node</code>(s) and zero strong VMO handles will result in buffer
collection failure (all <code>Node</code> client end(s) will see
<code>ZX_CHANNEL_PEER_CLOSED</code> and all <code>close_weak_asap</code> <code>client_end</code>(s) will
see <code>ZX_EVENTPAIR_PEER_CLOSED</code>), but sysmem (intentionally) won't notice
this situation until all <code>Node</code>(s) are ready for allocation. For initial
allocation to succeed, at least one strong <code>Node</code> is required to exist
at allocation time, but after that client receives VMO handles, that
client can <code>BufferCollection.Release</code> and close the client end without
causing this type of failure.</p>
<p>This implies <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> as well, but does not
imply <code>SetWeakOk</code> with <code>for_children_also</code> true, which can be sent
separately as appropriate.</p>



#### Request {#BufferCollectionToken.SetWeak_Request}

&lt;EMPTY&gt;


### SetWeakOk {#BufferCollectionToken.SetWeakOk}

<p>This indicates to sysmem that the client is prepared to pay attention to
<code>close_weak_asap</code>.</p>
<p>If sent, this message must be before
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a>.</p>
<p>All participants using a weak <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> must
send this message before <code>WaitForAllBuffersAllocated</code>, or a parent
<code>Node</code> must have sent <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> with
<code>for_child_nodes_also</code> true, else the <code>WaitForAllBuffersAllocated</code> will
trigger buffer collection failure.</p>
<p>This message is necessary because weak sysmem VMOs have not always been
a thing, so older clients are not aware of the need to pay attention to
<code>close_weak_asap</code> <code>ZX_EVENTPAIR_PEER_CLOSED</code> and close all remaining
sysmem weak VMO handles asap. By having this message and requiring
participants to indicate their acceptance of this aspect of the overall
protocol, we avoid situations where an older client is delivered a weak
VMO without any way for sysmem to get that VMO to close quickly later
(and on a per-buffer basis).</p>
<p>A participant that doesn't handle <code>close_weak_asap</code> and also doesn't
retrieve any VMO handles via <code>WaitForAllBuffersAllocated</code> doesn't need
to send <code>SetWeakOk</code> (and doesn't need to have a parent <code>Node</code> send
<code>SetWeakOk</code> with <code>for_child_nodes_also</code> true either). However, if that
same participant has a child/delegate which does retrieve VMOs, that
child/delegate will need to send <code>SetWeakOk</code> before
<code>WaitForAllBuffersAllocated</code>.</p>
<ul>
<li>request <code>for_child_nodes_also</code> If present and true, this means direct
child nodes of this node created after this message plus all
descendants of those nodes will behave as if <code>SetWeakOk</code> was sent on
those nodes. Any child node of this node that was created before this
message is not included. This setting is "sticky" in the sense that a
subsequent <code>SetWeakOk</code> without this bool set to true does not reset
the server-side bool. If this creates a problem for a participant, a
workaround is to <code>SetWeakOk</code> with <code>for_child_nodes_also</code> true on child
tokens instead, as appropriate. A participant should only set
<code>for_child_nodes_also</code> true if the participant can really promise to
obey <code>close_weak_asap</code> both for its own weak VMO handles, and for all
weak VMO handles held by participants holding the corresponding child
<code>Node</code>(s). When <code>for_child_nodes_also</code> is set, descendent <code>Node</code>(s)
which are using sysmem(1) can be weak, despite the clients of those
sysmem1 <code>Node</code>(s) not having any direct way to <code>SetWeakOk</code> or any
direct way to find out about <code>close_weak_asap</code>. This only applies to
descendents of this <code>Node</code> which are using sysmem(1), not to this
<code>Node</code> when converted directly from a sysmem2 token to a sysmem(1)
token, which will fail allocation unless an ancestor of this <code>Node</code>
specified <code>for_child_nodes_also</code> true.</li>
</ul>



#### Request {#BufferCollectionToken.SetWeakOk_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetWeakOkRequest'>NodeSetWeakOkRequest</a></code>
            </td>
        </tr>
</table>


### Sync {#BufferCollectionToken.Sync}

<p>Ensure that previous messages have been received server side. This is
particularly useful after previous messages that created new tokens,
because a token must be known to the sysmem server before sending the
token to another participant.</p>
<p>Calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Sync'>BufferCollectionToken.Sync</a> on a token that
isn't/wasn't a valid token risks the <code>Sync</code> stalling forever. See
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> for one way
to mitigate the possibility of a hostile/fake
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> at the cost of one round trip.
Another way is to pass the token to
<a class='link' href='../fuchsia.sysmem2/Allocator/'>fuchsia.sysmem2/Allocator</a>/<a class='link' href='../fuchsia.sysmem2/Allocator/#BindSharedCollection'>BindSharedCollection</a>, which also validates
the token as part of exchanging it for a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel, and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> can then be used without risk
of stalling.</p>
<p>After creating one or more <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s)
and then starting and completing a <code>Sync</code>, it's then safe to send the
<code>BufferCollectionToken</code> client ends to other participants knowing the
server will recognize the tokens when they're sent by the other
participants to sysmem in a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> message. This is an
efficient way to create tokens while avoiding unnecessary round trips.</p>
<p>Other options include waiting for each
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a> to complete
individually (using separate call to <code>Sync</code> after each), or calling
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> after a token has been
converted to a <code>BufferCollection</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a>, or using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> which includes
the sync step and can create multiple tokens at once.</p>



#### Request {#BufferCollectionToken.Sync_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollectionToken.Sync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_Sync_Result'>Node_Sync_Result</a></code>
            </td>
        </tr>
</table>

## BufferCollectionTokenGroup {#BufferCollectionTokenGroup}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1336)*
<p>The sysmem implementation is consistent with a logical / conceptual model of
allocation / logical allocation as follows:</p>
<p>As usual, a logical allocation considers either the root and all nodes with
connectivity to the root that don't transit a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>
created with <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>, or a subtree
rooted at an <code>AttachToken</code> <code>Node</code> and all <code>Node</code>(s) with connectivity to
that subtree that don't transit another <code>AttachToken</code>.  This is called the
logical allocation pruned subtree, or pruned subtree for short.</p>
<p>During constraints aggregation, each
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> will select a single child
<code>Node</code> among its direct children. The rest of the children will appear to
fail the logical allocation, while the selected child may succeed.</p>
<p>When more than one <code>BufferCollectionTokenGroup</code> exists in the overall
logical allocation pruned subtree, the relative priority between two groups
is equivalent to their ordering in a DFS pre-order iteration of the tree,
with parents higher priority than children, and left children higher
priority than right children.</p>
<p>When a particular child of a group is selected (whether provisionally during
a constraints aggregation attempt, or as a final selection), the
non-selection of other children of the group will "hide" any other groups
under those non-selected children.</p>
<p>Within a logical allocation, aggregation is attempted first by provisionally
selecting child 0 of the highest-priority group, and child 0 of the next
highest-priority group that isn't hidden by the provisional selections so
far, etc.</p>
<p>If that aggregation attempt fails, aggregation will be attempted with the
ordinal 0 child of all the same groups except the lowest priority non-hidden
group which will provisionally select its ordinal 1 child (and then child 2
and so on). If a new lowest-priority group is un-hidden as provisional
selections are updated, that newly un-hidden lowest-priority group has all
its children considered in order, before changing the provisional selection
in the former lowest-priority group. In terms of result, this is equivalent
to systematic enumeration of all possible combinations of choices in a
counting-like order updating the lowest-priority group the most often and
the highest-priority group the least often. Rather than actually attempting
aggregation with all the combinations, we can skip over combinations which
are redundant/equivalent due to hiding without any change to the result.</p>
<p>Attempted constraint aggregations of enumerated non-equivalent combinations
of choices continue in this manner until either (a) all aggregation attempts
fail in which case the overall logical allocation fails, or (b) until an
attempted aggregation succeeds, in which case buffer allocation (if needed;
if this is the pruned subtree rooted at the overall root <code>Node</code>) is
attempted once. If buffer allocation based on the first successful
constraints aggregation fails, the overall logical allocation fails (there
is no buffer allocation retry / re-attempt). If buffer allocation succeeds
(or is not needed due to being a pruned subtree that doesn't include the
root), the logical allocation succeeds.</p>
<p>If this prioritization scheme cannot reasonably work for your usage of
sysmem, please don't hesitate to contact sysmem folks to discuss potentially
adding a way to achieve what you need.</p>
<p>Please avoid creating a large number of <code>BufferCollectionTokenGroup</code>(s) per
logical allocation, especially with large number of children overall, and
especially in cases where aggregation may reasonably be expected to often
fail using ordinal 0 children and possibly with later children as well.
Sysmem mitigates potentially high time complexity of evaluating too many
child combinations/selections across too many groups by simply failing
logical allocation beyond a certain (fairly high, but not huge) max number
of considered group child combinations/selections. More advanced (and more
complicated) mitigation is not anticipated to be practically necessary or
worth the added complexity. Please contact sysmem folks if the max limit is
getting hit or if you anticipate it getting hit, to discuss potential
options.</p>
<p>Prefer to use multiple <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints'>ImageFormatConstraints</a> in a
single <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionConstraints'>BufferCollectionConstraints</a> when feasible (when a
participant just needs to express the ability to work with more than a
single <a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat'>PixelFormat</a>, with sysmem choosing which
<code>PixelFormat</code> to use among those supported by all participants).</p>
<p>Similar to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, closure of the
<code>BufferCollectionTokenGroup</code> channel without sending
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Release'>Node.Release</a> first will cause buffer collection failure
(or subtree failure if using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a> and the
<code>BufferCollectionTokenGroup</code> is part of a subtree under such a node that
doesn't propagate failure to its parent).</p>
<p>Epitaphs are not used in this protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>


### AllChildrenPresent {#BufferCollectionTokenGroup.AllChildrenPresent}

<p>Indicate that no more children will be created.</p>
<p>After creating all children, the client should send
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup.AllChildrenPresent'>BufferCollectionTokenGroup.AllChildrenPresent</a> to
inform sysmem that no more children will be created, so that sysmem can
know when it's ok to start aggregating constraints.</p>
<p>Sending CreateChild after AllChildrenPresent is not permitted; this will
fail the group's subtree and close the connection.</p>
<p>If <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Release'>Node.Release</a> is to be sent, it should be sent
after <code>AllChildrenPresent</code>, else failure of the group's subtree will be
triggered. This is intentionally not analogous to how <code>Release</code> without
prior <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> doesn't cause
subtree failure.</p>



#### Request {#BufferCollectionTokenGroup.AllChildrenPresent_Request}

&lt;EMPTY&gt;


### AttachNodeTracking {#BufferCollectionTokenGroup.AttachNodeTracking}

<p>The server_end will be closed after this <code>Node</code> and any child nodes have
have released their buffer counts, making those counts available for
reservation by a different <code>Node</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>.</p>
<p>The <code>Node</code> buffer counts may not be released until the entire tree of
<code>Node</code>(s) is closed or failed, because
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'>BufferCollection.Release</a> followed by channel close
does not immediately un-reserve the <code>Node</code> buffer counts. Instead, the
<code>Node</code> buffer counts remain reserved until the orphaned node is later
cleaned up.</p>
<p>If the <code>Node</code> exceeds a fairly large number of attached eventpair server
ends, a log message will indicate this and the <code>Node</code> (and the
appropriate) sub-tree will fail.</p>
<p>The <code>server_end</code> will remain open when
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> converts a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</p>
<p>This message can also be used with a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#BufferCollectionTokenGroup.AttachNodeTracking_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeAttachNodeTrackingRequest'>NodeAttachNodeTrackingRequest</a></code>
            </td>
        </tr>
</table>


### CreateChild {#BufferCollectionTokenGroup.CreateChild}

<p>Create a child <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>. Only one child
(including its children) will be selected during allocation (or logical
allocation).</p>
<p>Before passing the client end of this token to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a>, completion of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> after
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup.CreateChild'>BufferCollectionTokenGroup.CreateChild</a> is required.
Or the client can use
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup.CreateChildrenSync'>BufferCollectionTokenGroup.CreateChildrenSync</a> which
essentially includes the <code>Sync</code>.</p>
<p>Sending CreateChild after AllChildrenPresent is not permitted; this will
fail the group's subtree and close the connection.</p>
<p>After all children have been created, send AllChildrenPresent.</p>
<ul>
<li>request <code>token_request</code> The server end of the new token channel.</li>
<li>request <code>rights_attenuation_mask</code> If ZX_RIGHT_SAME_RIGHTS, the created
token allows the holder to get the same rights to buffers as the
parent token (of the group) had. When the value isn't
ZX_RIGHT_SAME_RIGHTS, the value is interpretted as a bitmask with 0
bits ensuring those rights are attentuated, so 0xFFFFFFFF is a synonym
for ZX_RIGHT_SAME_RIGHTS. The value 0 is not allowed and intentionally
causes subtree failure.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.CreateChild_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenGroupCreateChildRequest'>BufferCollectionTokenGroupCreateChildRequest</a></code>
            </td>
        </tr>
</table>


### CreateChildrenSync {#BufferCollectionTokenGroup.CreateChildrenSync}

<p>Create 1 or more child tokens at once, synchronously.  In contrast to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup.CreateChild'>BufferCollectionTokenGroup.CreateChild</a>, no
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> is required before passing the client end
of a returned token to
<a class='link' href='../fuchsia.sysmem2/Allocator/'>fuchsia.sysmem2/Allocator</a>/<a class='link' href='../fuchsia.sysmem2/Allocator/#BindSharedCollection'>BindSharedCollection</a>.</p>
<p>The lower-index child tokens are higher priority (attempted sooner) than
higher-index child tokens.</p>
<p>As per all child tokens, successful aggregation will choose exactly one
child among all created children (across all children created across
potentially multiple calls to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup.CreateChild'>BufferCollectionTokenGroup.CreateChild</a> and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup.CreateChildrenSync'>BufferCollectionTokenGroup.CreateChildrenSync</a>).</p>
<p>The maximum permissible total number of children per group, and total
number of nodes in an overall tree (from the root) are capped to limits
which are not configurable via these protocols.</p>
<p>Sending CreateChildrenSync after AllChildrenPresent is not permitted;
this will fail the group's subtree and close the connection.</p>
<p>After all children have been created, send AllChildrenPresent.</p>
<ul>
<li>request <code>rights_attentuation_masks</code> The size of the
<code>rights_attentuation_masks</code> determines the number of created child
tokens. The value ZX_RIGHT_SAME_RIGHTS doesn't attenuate any rights.
The value 0xFFFFFFFF is a synonym for ZX_RIGHT_SAME_RIGHTS. For any
other value, each 0 bit in the mask attenuates that right.</li>
</ul>
<ul>
<li>response <code>tokens</code> The created child tokens.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.CreateChildrenSync_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenGroupCreateChildrenSyncRequest'>BufferCollectionTokenGroupCreateChildrenSyncRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#BufferCollectionTokenGroup.CreateChildrenSync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenGroup_CreateChildrenSync_Result'>BufferCollectionTokenGroup_CreateChildrenSync_Result</a></code>
            </td>
        </tr>
</table>

### GetBufferCollectionId {#BufferCollectionTokenGroup.GetBufferCollectionId}

<p>Get the buffer collection ID. This ID is also available from
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.GetVmoInfo'>Allocator.GetVmoInfo</a> (along with the <code>buffer_index</code>
within the collection).</p>
<p>This call is mainly useful in situations where we can't convey a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> directly, but can only convey a VMO
handle, which can be joined back up with a <code>BufferCollection</code> client end
that was created via a different path. Prefer to convey a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> directly when feasible.</p>
<p>Trusting a <code>buffer_collection_id</code> value from a source other than sysmem
is analogous to trusting a koid value from a source other than zircon.
Both should be avoided unless really necessary, and both require
caution. In some situations it may be reasonable to refer to a
pre-established <code>BufferCollection</code> by <code>buffer_collection_id</code> via a
protocol for efficiency reasons, but an incoming value purporting to be
a <code>buffer_collection_id</code> is not sufficient alone to justify granting the
sender of the <code>buffer_collection_id</code> any capability. The sender must
first prove to a receiver that the sender has/had a VMO or has/had a
<code>BufferCollectionToken</code> to the same collection by sending a handle that
sysmem confirms is a valid sysmem handle and which sysmem maps to the
<code>buffer_collection_id</code> value. The receiver should take care to avoid
assuming that a sender had a <code>BufferCollectionToken</code> in cases where the
sender has only proven that the sender had a VMO.</p>
<ul>
<li>response <code>buffer_collection_id</code> This ID is unique per buffer
collection per boot. Each buffer is uniquely identified by the
<code>buffer_collection_id</code> and <code>buffer_index</code> together.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.GetBufferCollectionId_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollectionTokenGroup.GetBufferCollectionId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetBufferCollectionId_Result'>Node_GetBufferCollectionId_Result</a></code>
            </td>
        </tr>
</table>

### GetNodeRef {#BufferCollectionTokenGroup.GetNodeRef}

<p>This gets a handle that can be used as a parameter to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a> called on any
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>. This handle is only for use as proof that the
client obtained this handle from this <code>Node</code>.</p>
<p>Because this is a get not a set, no <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> is
needed between the <code>GetNodeRef</code> and the call to <code>IsAlternateFor</code>,
despite the two calls typically being on different channels.</p>
<p>See also <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>node_ref</code> This handle can be sent via <code>IsAlternateFor</code> on a
different <code>Node</code> channel, to prove that the client obtained the handle
from this <code>Node</code>.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.GetNodeRef_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollectionTokenGroup.GetNodeRef_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetNodeRef_Result'>Node_GetNodeRef_Result</a></code>
            </td>
        </tr>
</table>

### IsAlternateFor {#BufferCollectionTokenGroup.IsAlternateFor}

<p>Check whether the calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> is in a subtree
rooted at a different child token of a common parent
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>, in relation to the
passed-in <code>node_ref</code>.</p>
<p>This call is for assisting with admission control de-duplication, and
with debugging.</p>
<p>The <code>node_ref</code> must be obtained using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.GetNodeRef'>Node.GetNodeRef</a>.</p>
<p>The <code>node_ref</code> can be a duplicated handle; it's not necessary to call
<code>GetNodeRef</code> for every call to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>If a calling token may not actually be a valid token at all due to a
potentially hostile/untrusted provider of the token, call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> first
instead of potentially getting stuck indefinitely if <code>IsAlternateFor</code>
never responds due to a calling token not being a real token (not really
talking to sysmem).  Another option is to call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> with this token first
which also validates the token along with converting it to a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, then call <code>IsAlternateFor</code>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>is_alternate</code>
<ul>
<li>true: The first parent node in common between the calling node and
the <code>node_ref</code> <code>Node</code> is a <code>BufferCollectionTokenGroup</code>.  This means
that the calling <code>Node</code> and the <code>node_ref</code> <code>Node</code> will not have both
their constraints apply - rather sysmem will choose one or the other
of the constraints - never both.  This is because only one child of
a <code>BufferCollectionTokenGroup</code> is selected during logical
allocation, with only that one child's subtree contributing to
constraints aggregation.</li>
<li>false: The first parent node in common between the calling <code>Node</code>
and the <code>node_ref</code> <code>Node</code> is not a <code>BufferCollectionTokenGroup</code>.
Currently, this means the first parent node in common is a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> (regardless of not
<code>Release</code>ed).  This means that the calling <code>Node</code> and the <code>node_ref</code>
<code>Node</code> may have both their constraints apply during constraints
aggregation of the logical allocation, if both <code>Node</code>(s) are
selected by any parent <code>BufferCollectionTokenGroup</code>(s) involved. In
this case, there is no <code>BufferCollectionTokenGroup</code> that will
directly prevent the two <code>Node</code>(s) from both being selected and
their constraints both aggregated, but even when false, one or both
<code>Node</code>(s) may still be eliminated from consideration if one or both
<code>Node</code>(s) has a direct or indirect parent
<code>BufferCollectionTokenGroup</code> which selects a child subtree other
than the subtree containing the calling <code>Node</code> or <code>node_ref</code> <code>Node</code>.</li>
</ul>
</li>
</ul>
<ul>
<li>error <code>[fuchsia.sysmem2/Error.NOT_FOUND]</code> The node_ref wasn't
associated with the same buffer collection as the calling <code>Node</code>.
Another reason for this error is if the <code>node_ref</code> is an
<a class='link' href='#zx.Handle.EVENT'>zx.Handle.EVENT</a> handle with sufficient rights, but isn't actually
a real <code>node_ref</code> obtained from <code>GetNodeRef</code>.</li>
<li>error <code>[fuchsia.sysmem2/Error.PROTOCOL_DEVIATION]</code> The caller passed a
<code>node_ref</code> that isn't a <a class='link' href='#zx.Handle:EVENT'>zx.Handle:EVENT</a> handle , or doesn't have
the needed rights expected on a real <code>node_ref</code>.</li>
<li>No other failing status codes are returned by this call.  However,
sysmem may add additional codes in future, so the client should have
sensible default handling for any failing status code.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.IsAlternateFor_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeIsAlternateForRequest'>NodeIsAlternateForRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#BufferCollectionTokenGroup.IsAlternateFor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_IsAlternateFor_Result'>Node_IsAlternateFor_Result</a></code>
            </td>
        </tr>
</table>

### OptInToConstraintsOplock {#BufferCollectionTokenGroup.OptInToConstraintsOplock}

<p>Opts this node into any speculative constraints oplock active on this
node (self-opt-in) or an ancestor <a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a>. Must be
sent prior to <code>SetConstraints()</code> (for a <code>BufferCollection</code>), prior to
<code>AllChildrenPresent()</code> (for a <a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>), or prior
to <code>Release()</code> (for any node type); calling after <code>Release()</code> or after
the node is ready for allocation fails the node's failure domain and
closes its channel.</p>
<p>Every node in the speculative subtree (including
<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes and unconstrained fallback
children) must opt in for the oplock to activate. Repeated calls on the
same node are accepted as a harmless no-op (closing the extra
<code>server_end</code>) once the node has already opted in to the active
speculative oplocks; if no speculative oplock is active on this node or
its ancestors, sysmem harmlessly closes <code>server_end</code>.</p>
<p>Closing all handles to the client peer of <code>server_end</code> revokes every
oplock that accepted it (consistent with participant crash/<code>abort()</code>).
Because <code>EVENTPAIR</code> handles are duplicable, a participant may hold a
single revocation eventpair and send duplicated <code>server_end</code> peers
across multiple collections; sysmem deduplicates participant koids per
oplock.</p>
<p>Requirements on opting-in participants:</p>
<ul>
<li>Must not set the <code>must_match_vmo</code> field of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</li>
<li>Must not drive overall bulk buffer size in extent-dependent ways
within the oplock's valid range. Specifically, sysmem rejects opt-in
activation when:
<ul>
<li><code>BufferMemoryConstraints.min_size_bytes &gt; 1</code> on an image collection
(even if this node omits local <code>image_format_constraints</code>) or when
this node sets non-empty <code>image_format_constraints</code>, or</li>
<li>any <code>ImageFormatConstraints</code> entry sets <code>min_size</code> with width or
height &gt; 1, <code>min_bytes_per_row &gt; 0</code>, <code>required_min_size</code> other than
<code>{UINT32_MAX, UINT32_MAX}</code>, <code>required_max_size</code> with width or
height &gt; 1, or a non-empty <code>required_max_size_list</code>.
Express hardware alignment/padding via size-independent fields such
as <code>size_alignment</code>, <code>bytes_per_row_divisor</code>, or <code>pad_for_block_size</code>.</li>
</ul>
</li>
<li>Typically only appropriate when the participant would otherwise call
<code>SetConstraints()</code> followed by <code>Release()</code> (since on cache hits,
cached subtrees do not receive live VMOs or lifetime tracking unless
paired with a separate late-attach mechanism).</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#BufferCollectionTokenGroup.OptInToConstraintsOplock_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeOptInToConstraintsOplockRequest'>NodeOptInToConstraintsOplockRequest</a></code>
            </td>
        </tr>
</table>


### Release {#BufferCollectionTokenGroup.Release}

<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> channel:</h6>
<p>Normally a participant will convert a <code>BufferCollectionToken</code> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, but a participant can instead send
<code>Release</code> via the token (and then close the channel immediately or
shortly later in response to server closing the server end), which
avoids causing buffer collection failure. Without a prior <code>Release</code>,
closing the <code>BufferCollectionToken</code> client end will cause buffer
collection failure.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel:</h6>
<p>By default the server handles unexpected closure of a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> client end (without <code>Release</code>
first) by failing the buffer collection. Partly this is to expedite
closing VMO handles to reclaim memory when any participant fails. If a
participant would like to cleanly close a <code>BufferCollection</code> without
causing buffer collection failure, the participant can send <code>Release</code>
before closing the <code>BufferCollection</code> client end. The <code>Release</code> can
occur before or after <code>SetConstraints</code>. If before <code>SetConstraints</code>, the
buffer collection won't require constraints from this node in order to
allocate. If after <code>SetConstraints</code>, the constraints are retained and
aggregated, despite the lack of <code>BufferCollection</code> connection at the
time of constraints aggregation.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> channel:</h6>
<p>By default, unexpected closure of a <code>BufferCollectionTokenGroup</code> client
end (without <code>Release</code> first) will trigger failure of the buffer
collection. To close a <code>BufferCollectionTokenGroup</code> channel without
failing the buffer collection, ensure that AllChildrenPresent() has been
sent, and send <code>Release</code> before closing the <code>BufferCollectionTokenGroup</code>
client end.</p>
<p>If <code>Release</code> occurs before
[<code>fuchsia.sysmem2/BufferCollectionTokenGroup.AllChildrenPresent], the  buffer collection will fail (triggered by reception of </code>Release<code>without  prior</code>AllChildrenPresent<code>). This is intentionally not analogous to how  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'&gt;BufferCollection.Release&lt;/a&gt; without  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'&gt;BufferCollection.SetConstraints&lt;/a&gt; first doesn't cause  buffer collection failure. For a </code>BufferCollectionTokenGroup<code>, clean  close requires </code>AllChildrenPresent<code>(if not already sent), then </code>Release`, then close client end.</p>
<p>If <code>Release</code> occurs after <code>AllChildrenPresent</code>, the children and all
their constraints remain intact (just as they would if the
<code>BufferCollectionTokenGroup</code> channel had remained open), and the client
end close doesn't trigger buffer collection failure.</p>
<h6>On all <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> channels (any of the above):</h6>
<p>For brevity, the per-channel-protocol paragraphs above ignore the
separate failure domain created by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>. When a client end
unexpectedly closes (without <code>Release</code> first) and that client end is
under a failure domain, instead of failing the whole buffer collection,
the failure domain is failed, but the buffer collection itself is
isolated from failure of the failure domain. Such failure domains can be
nested, in which case only the inner-most failure domain in which the
<code>Node</code> resides fails.</p>



#### Request {#BufferCollectionTokenGroup.Release_Request}

&lt;EMPTY&gt;


### SetDebugClientInfo {#BufferCollectionTokenGroup.SetDebugClientInfo}

<p>Set information about the current client that can be used by sysmem to
help diagnose leaking memory and allocation stalls waiting for a
participant to send <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</p>
<p>This sets the debug client info on this <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all
<code>Node</code>(s) derived from this <code>Node</code>, unless overriden by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> or a later
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a>.</p>
<p>Sending <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> once per
<code>Allocator</code> is the most efficient way to ensure that all
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>(s) will have at least some debug client info
set, and is also more efficient than separately sending the same debug
client info via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> for each
created <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>.</p>
<p>Also used when verbose logging is enabled (see <code>SetVerboseLogging</code>) to
indicate which client is closing their channel first, leading to subtree
failure (which can be normal if the purpose of the subtree is over, but
if happening earlier than expected, the client-channel-specific name can
help diagnose where the failure is first coming from, from sysmem's
point of view).</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>name</code> This can be an arbitrary string, but the current
process name (see <code>fsl::GetCurrentProcessName</code>) is a good default.</li>
<li>request <code>id</code> This can be an arbitrary id, but the current process ID
(see <code>fsl::GetCurrentProcessKoid</code>) is a good default.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.SetDebugClientInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugClientInfoRequest'>NodeSetDebugClientInfoRequest</a></code>
            </td>
        </tr>
</table>


### SetDebugTimeoutLogDeadline {#BufferCollectionTokenGroup.SetDebugTimeoutLogDeadline}

<p>Sysmem logs a warning if sysmem hasn't seen
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from all clients
within 5 seconds after creation of a new collection.</p>
<p>Clients can call this method to change when the log is printed. If
multiple client set the deadline, it's unspecified which deadline will
take effect.</p>
<p>In most cases the default works well.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>deadline</code> The time at which sysmem will start trying to log
the warning, unless all constraints are with sysmem by then.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.SetDebugTimeoutLogDeadline_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugTimeoutLogDeadlineRequest'>NodeSetDebugTimeoutLogDeadlineRequest</a></code>
            </td>
        </tr>
</table>


### SetName {#BufferCollectionTokenGroup.SetName}

<p>Set a name for VMOs in this buffer collection.</p>
<p>If the name doesn't fit in ZX_MAX_NAME_LEN, the name of the vmo itself
will be truncated to fit. The name of the vmo will be suffixed with the
buffer index within the collection (if the suffix fits within
ZX_MAX_NAME_LEN). The name specified here (without truncation) will be
listed in the inspect data.</p>
<p>The name only affects VMOs allocated after the name is set; this call
does not rename existing VMOs. If multiple clients set different names
then the larger priority value will win. Setting a new name with the
same priority as a prior name doesn't change the name.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>priority</code> The name is only set if this is the first <code>SetName</code>
or if <code>priority</code> is greater than any previous <code>priority</code> value in
prior <code>SetName</code> calls across all <code>Node</code>(s) of this buffer collection.</li>
<li>request <code>name</code> The name for VMOs created under this buffer collection.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.SetName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetNameRequest'>NodeSetNameRequest</a></code>
            </td>
        </tr>
</table>


### SetVerboseLogging {#BufferCollectionTokenGroup.SetVerboseLogging}

<p>This enables verbose logging for the buffer collection.</p>
<p>Verbose logging includes constraints set via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from each client
along with info set via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> (or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a>) and the structure of
the tree of <code>Node</code>(s).</p>
<p>Normally sysmem prints only a single line complaint when aggregation
fails, with just the specific detailed reason that aggregation failed,
with little surrounding context.  While this is often enough to diagnose
a problem if only a small change was made and everything was working
before the small change, it's often not particularly helpful for getting
a new buffer collection to work for the first time.  Especially with
more complex trees of nodes, involving things like
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes, and associated
subtrees of nodes, verbose logging may help in diagnosing what the tree
looks like and why it's failing a logical allocation, or why a tree or
subtree is failing sooner than expected.</p>
<p>The intent of the extra logging is to be acceptable from a performance
point of view, under the assumption that verbose logging is only enabled
on a low number of buffer collections. If we're not tracking down a bug,
we shouldn't send this message.</p>



#### Request {#BufferCollectionTokenGroup.SetVerboseLogging_Request}

&lt;EMPTY&gt;


### SetWeak {#BufferCollectionTokenGroup.SetWeak}

<p>Sets the current <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all child <code>Node</code>(s)
created after this message to weak, which means that a client's <code>Node</code>
client end (or a child created after this message) is not alone
sufficient to keep allocated VMOs alive.</p>
<p>All VMOs obtained from weak <code>Node</code>(s) are weak sysmem VMOs. See also
<code>close_weak_asap</code>.</p>
<p>This message is only permitted before the <code>Node</code> becomes ready for
allocation (else the server closes the channel with <code>ZX_ERR_BAD_STATE</code>):
&#42; <code>BufferCollectionToken</code>: any time
&#42; <code>BufferCollection</code>: before <code>SetConstraints</code>
&#42; <code>BufferCollectionTokenGroup</code>: before <code>AllChildrenPresent</code></p>
<p>Currently, no conversion from strong <code>Node</code> to weak <code>Node</code> after ready
for allocation is provided, but a client can simulate that by creating
an additional <code>Node</code> before allocation and setting that additional
<code>Node</code> to weak, and then potentially at some point later sending
<code>Release</code> and closing the client end of the client's strong <code>Node</code>, but
keeping the client's weak <code>Node</code>.</p>
<p>Zero strong <code>Node</code>(s) and zero strong VMO handles will result in buffer
collection failure (all <code>Node</code> client end(s) will see
<code>ZX_CHANNEL_PEER_CLOSED</code> and all <code>close_weak_asap</code> <code>client_end</code>(s) will
see <code>ZX_EVENTPAIR_PEER_CLOSED</code>), but sysmem (intentionally) won't notice
this situation until all <code>Node</code>(s) are ready for allocation. For initial
allocation to succeed, at least one strong <code>Node</code> is required to exist
at allocation time, but after that client receives VMO handles, that
client can <code>BufferCollection.Release</code> and close the client end without
causing this type of failure.</p>
<p>This implies <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> as well, but does not
imply <code>SetWeakOk</code> with <code>for_children_also</code> true, which can be sent
separately as appropriate.</p>



#### Request {#BufferCollectionTokenGroup.SetWeak_Request}

&lt;EMPTY&gt;


### SetWeakOk {#BufferCollectionTokenGroup.SetWeakOk}

<p>This indicates to sysmem that the client is prepared to pay attention to
<code>close_weak_asap</code>.</p>
<p>If sent, this message must be before
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a>.</p>
<p>All participants using a weak <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> must
send this message before <code>WaitForAllBuffersAllocated</code>, or a parent
<code>Node</code> must have sent <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> with
<code>for_child_nodes_also</code> true, else the <code>WaitForAllBuffersAllocated</code> will
trigger buffer collection failure.</p>
<p>This message is necessary because weak sysmem VMOs have not always been
a thing, so older clients are not aware of the need to pay attention to
<code>close_weak_asap</code> <code>ZX_EVENTPAIR_PEER_CLOSED</code> and close all remaining
sysmem weak VMO handles asap. By having this message and requiring
participants to indicate their acceptance of this aspect of the overall
protocol, we avoid situations where an older client is delivered a weak
VMO without any way for sysmem to get that VMO to close quickly later
(and on a per-buffer basis).</p>
<p>A participant that doesn't handle <code>close_weak_asap</code> and also doesn't
retrieve any VMO handles via <code>WaitForAllBuffersAllocated</code> doesn't need
to send <code>SetWeakOk</code> (and doesn't need to have a parent <code>Node</code> send
<code>SetWeakOk</code> with <code>for_child_nodes_also</code> true either). However, if that
same participant has a child/delegate which does retrieve VMOs, that
child/delegate will need to send <code>SetWeakOk</code> before
<code>WaitForAllBuffersAllocated</code>.</p>
<ul>
<li>request <code>for_child_nodes_also</code> If present and true, this means direct
child nodes of this node created after this message plus all
descendants of those nodes will behave as if <code>SetWeakOk</code> was sent on
those nodes. Any child node of this node that was created before this
message is not included. This setting is "sticky" in the sense that a
subsequent <code>SetWeakOk</code> without this bool set to true does not reset
the server-side bool. If this creates a problem for a participant, a
workaround is to <code>SetWeakOk</code> with <code>for_child_nodes_also</code> true on child
tokens instead, as appropriate. A participant should only set
<code>for_child_nodes_also</code> true if the participant can really promise to
obey <code>close_weak_asap</code> both for its own weak VMO handles, and for all
weak VMO handles held by participants holding the corresponding child
<code>Node</code>(s). When <code>for_child_nodes_also</code> is set, descendent <code>Node</code>(s)
which are using sysmem(1) can be weak, despite the clients of those
sysmem1 <code>Node</code>(s) not having any direct way to <code>SetWeakOk</code> or any
direct way to find out about <code>close_weak_asap</code>. This only applies to
descendents of this <code>Node</code> which are using sysmem(1), not to this
<code>Node</code> when converted directly from a sysmem2 token to a sysmem(1)
token, which will fail allocation unless an ancestor of this <code>Node</code>
specified <code>for_child_nodes_also</code> true.</li>
</ul>



#### Request {#BufferCollectionTokenGroup.SetWeakOk_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetWeakOkRequest'>NodeSetWeakOkRequest</a></code>
            </td>
        </tr>
</table>


### Sync {#BufferCollectionTokenGroup.Sync}

<p>Ensure that previous messages have been received server side. This is
particularly useful after previous messages that created new tokens,
because a token must be known to the sysmem server before sending the
token to another participant.</p>
<p>Calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Sync'>BufferCollectionToken.Sync</a> on a token that
isn't/wasn't a valid token risks the <code>Sync</code> stalling forever. See
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> for one way
to mitigate the possibility of a hostile/fake
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> at the cost of one round trip.
Another way is to pass the token to
<a class='link' href='../fuchsia.sysmem2/Allocator/'>fuchsia.sysmem2/Allocator</a>/<a class='link' href='../fuchsia.sysmem2/Allocator/#BindSharedCollection'>BindSharedCollection</a>, which also validates
the token as part of exchanging it for a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel, and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> can then be used without risk
of stalling.</p>
<p>After creating one or more <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s)
and then starting and completing a <code>Sync</code>, it's then safe to send the
<code>BufferCollectionToken</code> client ends to other participants knowing the
server will recognize the tokens when they're sent by the other
participants to sysmem in a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> message. This is an
efficient way to create tokens while avoiding unnecessary round trips.</p>
<p>Other options include waiting for each
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a> to complete
individually (using separate call to <code>Sync</code> after each), or calling
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> after a token has been
converted to a <code>BufferCollection</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a>, or using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> which includes
the sync step and can create multiple tokens at once.</p>



#### Request {#BufferCollectionTokenGroup.Sync_Request}

&lt;EMPTY&gt;


#### Response {#BufferCollectionTokenGroup.Sync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_Sync_Result'>Node_Sync_Result</a></code>
            </td>
        </tr>
</table>

## ConstraintsOplock {#ConstraintsOplock}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=56)*
<p>A handle held by an upstream caller (initiator) to reference a cached
constraints subtree rooted at a previously negotiated
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>.</p>
<p>Epitaphs are not used in this protocol.</p>
<p>Closing all client ends for an oplock destroys the server-side cached
subtree and drops all associated participant eventpair handles.</p>
<p>Server-enforced limits &amp; eviction: sysmem enforces bounded per-<code>Allocator</code>
(billed to the <code>Allocator</code> connection that created the collection) and
global caps on both speculative and active oplocks (evicting oldest
speculative or least recently used active oplocks under cap pressure,
including an estimated retained byte cap on active subtrees), a global cap
on deduplicated participant revocation watchers, and per-oplock
initiator-channel and subtree depth/node-count caps. Callers must always be
prepared to handle <code>ZX_CHANNEL_PEER_CLOSED</code> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Error.OPLOCK_INVALIDATED'>Error.OPLOCK_INVALIDATED</a> by falling back to normal
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> distribution.</p>
<p>Causal ordering: before aggregating constraints for an allocation with
attached cached subtrees, sysmem synchronously polls all participant
revocation eventpairs for <code>ZX_EVENTPAIR_PEER_CLOSED</code>, guaranteeing that any
participant revocation causally preceding <code>AttachCachedSubtree()</code> is
observed before allocation can succeed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Duplicate {#ConstraintsOplock.Duplicate}

<p>Creates a duplicate handle referencing the same cached subtree.</p>
<p>Zero-<code>Sync()</code> reuse pattern for serialized callers:
Call one-way <code>O_0.Duplicate(S_1)</code>, pass the <em>original</em> <code>O_0</code> to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachCachedSubtree'>BufferCollection.AttachCachedSubtree</a>, and retain <code>O_1</code> for future
allocations. Because <code>AttachCachedSubtree(O_0)</code> drains <code>S_0</code>
(processing <code>Duplicate(S_1)</code> via Zircon channel FIFO) before
<code>WaitForAllBuffersAllocated()</code> replies, <code>S_1</code> is guaranteed to be
registered in sysmem before the next serialized allocation begins.</p>
<p>CAVEAT for concurrent async pipelining: if an async initiator pipelines
a second allocation (<code>AttachCachedSubtree(O_1)</code>) <em>before</em> the first
allocation's <code>WaitForAllBuffersAllocated()</code> returns,
<code>AttachCachedSubtree(O_1)</code> can race ahead of <code>S_0</code> draining
<code>Duplicate(S_1)</code>. Concurrent-pipelining callers must call <code>O_1.Sync()</code>
or wait for the prior allocation to complete before reusing <code>O_1</code>.</p>
<p>Exceeding the per-oplock initiator-channel cap closes only the new
<code>oplock_request</code> (leaving the calling channel valid). Omitting
<code>oplock_request</code> closes the calling channel and fails any pending
<code>AttachCachedSubtree</code> on it with <code>Error.OPLOCK_INVALIDATED</code>.</p>



#### Request {#ConstraintsOplock.Duplicate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConstraintsOplockDuplicateRequest'>ConstraintsOplockDuplicateRequest</a></code>
            </td>
        </tr>
</table>


### Sync {#ConstraintsOplock.Sync}

<p>Ensures all prior <code>Duplicate()</code> calls on this channel have been
processed by sysmem.</p>



#### Request {#ConstraintsOplock.Sync_Request}

&lt;EMPTY&gt;


#### Response {#ConstraintsOplock.Sync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ConstraintsOplock_Sync_Result'>ConstraintsOplock_Sync_Result</a></code>
            </td>
        </tr>
</table>

## Node {#Node}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=98)*
<p>This protocol is the parent protocol for all nodes in the tree established
by <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> creation and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> creation, including
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s) which have since been converted
to a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel.</p>
<p>Epitaphs are not used in this protocol.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>


### AttachNodeTracking {#Node.AttachNodeTracking}

<p>The server_end will be closed after this <code>Node</code> and any child nodes have
have released their buffer counts, making those counts available for
reservation by a different <code>Node</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>.</p>
<p>The <code>Node</code> buffer counts may not be released until the entire tree of
<code>Node</code>(s) is closed or failed, because
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'>BufferCollection.Release</a> followed by channel close
does not immediately un-reserve the <code>Node</code> buffer counts. Instead, the
<code>Node</code> buffer counts remain reserved until the orphaned node is later
cleaned up.</p>
<p>If the <code>Node</code> exceeds a fairly large number of attached eventpair server
ends, a log message will indicate this and the <code>Node</code> (and the
appropriate) sub-tree will fail.</p>
<p>The <code>server_end</code> will remain open when
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> converts a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>.</p>
<p>This message can also be used with a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>



#### Request {#Node.AttachNodeTracking_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeAttachNodeTrackingRequest'>NodeAttachNodeTrackingRequest</a></code>
            </td>
        </tr>
</table>


### GetBufferCollectionId {#Node.GetBufferCollectionId}

<p>Get the buffer collection ID. This ID is also available from
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.GetVmoInfo'>Allocator.GetVmoInfo</a> (along with the <code>buffer_index</code>
within the collection).</p>
<p>This call is mainly useful in situations where we can't convey a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> directly, but can only convey a VMO
handle, which can be joined back up with a <code>BufferCollection</code> client end
that was created via a different path. Prefer to convey a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> directly when feasible.</p>
<p>Trusting a <code>buffer_collection_id</code> value from a source other than sysmem
is analogous to trusting a koid value from a source other than zircon.
Both should be avoided unless really necessary, and both require
caution. In some situations it may be reasonable to refer to a
pre-established <code>BufferCollection</code> by <code>buffer_collection_id</code> via a
protocol for efficiency reasons, but an incoming value purporting to be
a <code>buffer_collection_id</code> is not sufficient alone to justify granting the
sender of the <code>buffer_collection_id</code> any capability. The sender must
first prove to a receiver that the sender has/had a VMO or has/had a
<code>BufferCollectionToken</code> to the same collection by sending a handle that
sysmem confirms is a valid sysmem handle and which sysmem maps to the
<code>buffer_collection_id</code> value. The receiver should take care to avoid
assuming that a sender had a <code>BufferCollectionToken</code> in cases where the
sender has only proven that the sender had a VMO.</p>
<ul>
<li>response <code>buffer_collection_id</code> This ID is unique per buffer
collection per boot. Each buffer is uniquely identified by the
<code>buffer_collection_id</code> and <code>buffer_index</code> together.</li>
</ul>



#### Request {#Node.GetBufferCollectionId_Request}

&lt;EMPTY&gt;


#### Response {#Node.GetBufferCollectionId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetBufferCollectionId_Result'>Node_GetBufferCollectionId_Result</a></code>
            </td>
        </tr>
</table>

### GetNodeRef {#Node.GetNodeRef}

<p>This gets a handle that can be used as a parameter to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a> called on any
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>. This handle is only for use as proof that the
client obtained this handle from this <code>Node</code>.</p>
<p>Because this is a get not a set, no <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Sync'>Node.Sync</a> is
needed between the <code>GetNodeRef</code> and the call to <code>IsAlternateFor</code>,
despite the two calls typically being on different channels.</p>
<p>See also <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>node_ref</code> This handle can be sent via <code>IsAlternateFor</code> on a
different <code>Node</code> channel, to prove that the client obtained the handle
from this <code>Node</code>.</li>
</ul>



#### Request {#Node.GetNodeRef_Request}

&lt;EMPTY&gt;


#### Response {#Node.GetNodeRef_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_GetNodeRef_Result'>Node_GetNodeRef_Result</a></code>
            </td>
        </tr>
</table>

### IsAlternateFor {#Node.IsAlternateFor}

<p>Check whether the calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> is in a subtree
rooted at a different child token of a common parent
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>, in relation to the
passed-in <code>node_ref</code>.</p>
<p>This call is for assisting with admission control de-duplication, and
with debugging.</p>
<p>The <code>node_ref</code> must be obtained using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.GetNodeRef'>Node.GetNodeRef</a>.</p>
<p>The <code>node_ref</code> can be a duplicated handle; it's not necessary to call
<code>GetNodeRef</code> for every call to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.IsAlternateFor'>Node.IsAlternateFor</a>.</p>
<p>If a calling token may not actually be a valid token at all due to a
potentially hostile/untrusted provider of the token, call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> first
instead of potentially getting stuck indefinitely if <code>IsAlternateFor</code>
never responds due to a calling token not being a real token (not really
talking to sysmem).  Another option is to call
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> with this token first
which also validates the token along with converting it to a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, then call <code>IsAlternateFor</code>.</p>
<p>All table fields are currently required.</p>
<ul>
<li>response <code>is_alternate</code>
<ul>
<li>true: The first parent node in common between the calling node and
the <code>node_ref</code> <code>Node</code> is a <code>BufferCollectionTokenGroup</code>.  This means
that the calling <code>Node</code> and the <code>node_ref</code> <code>Node</code> will not have both
their constraints apply - rather sysmem will choose one or the other
of the constraints - never both.  This is because only one child of
a <code>BufferCollectionTokenGroup</code> is selected during logical
allocation, with only that one child's subtree contributing to
constraints aggregation.</li>
<li>false: The first parent node in common between the calling <code>Node</code>
and the <code>node_ref</code> <code>Node</code> is not a <code>BufferCollectionTokenGroup</code>.
Currently, this means the first parent node in common is a
<code>BufferCollectionToken</code> or <code>BufferCollection</code> (regardless of not
<code>Release</code>ed).  This means that the calling <code>Node</code> and the <code>node_ref</code>
<code>Node</code> may have both their constraints apply during constraints
aggregation of the logical allocation, if both <code>Node</code>(s) are
selected by any parent <code>BufferCollectionTokenGroup</code>(s) involved. In
this case, there is no <code>BufferCollectionTokenGroup</code> that will
directly prevent the two <code>Node</code>(s) from both being selected and
their constraints both aggregated, but even when false, one or both
<code>Node</code>(s) may still be eliminated from consideration if one or both
<code>Node</code>(s) has a direct or indirect parent
<code>BufferCollectionTokenGroup</code> which selects a child subtree other
than the subtree containing the calling <code>Node</code> or <code>node_ref</code> <code>Node</code>.</li>
</ul>
</li>
</ul>
<ul>
<li>error <code>[fuchsia.sysmem2/Error.NOT_FOUND]</code> The node_ref wasn't
associated with the same buffer collection as the calling <code>Node</code>.
Another reason for this error is if the <code>node_ref</code> is an
<a class='link' href='#zx.Handle.EVENT'>zx.Handle.EVENT</a> handle with sufficient rights, but isn't actually
a real <code>node_ref</code> obtained from <code>GetNodeRef</code>.</li>
<li>error <code>[fuchsia.sysmem2/Error.PROTOCOL_DEVIATION]</code> The caller passed a
<code>node_ref</code> that isn't a <a class='link' href='#zx.Handle:EVENT'>zx.Handle:EVENT</a> handle , or doesn't have
the needed rights expected on a real <code>node_ref</code>.</li>
<li>No other failing status codes are returned by this call.  However,
sysmem may add additional codes in future, so the client should have
sensible default handling for any failing status code.</li>
</ul>



#### Request {#Node.IsAlternateFor_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeIsAlternateForRequest'>NodeIsAlternateForRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Node.IsAlternateFor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_IsAlternateFor_Result'>Node_IsAlternateFor_Result</a></code>
            </td>
        </tr>
</table>

### OptInToConstraintsOplock {#Node.OptInToConstraintsOplock}

<p>Opts this node into any speculative constraints oplock active on this
node (self-opt-in) or an ancestor <a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a>. Must be
sent prior to <code>SetConstraints()</code> (for a <code>BufferCollection</code>), prior to
<code>AllChildrenPresent()</code> (for a <a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>), or prior
to <code>Release()</code> (for any node type); calling after <code>Release()</code> or after
the node is ready for allocation fails the node's failure domain and
closes its channel.</p>
<p>Every node in the speculative subtree (including
<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes and unconstrained fallback
children) must opt in for the oplock to activate. Repeated calls on the
same node are accepted as a harmless no-op (closing the extra
<code>server_end</code>) once the node has already opted in to the active
speculative oplocks; if no speculative oplock is active on this node or
its ancestors, sysmem harmlessly closes <code>server_end</code>.</p>
<p>Closing all handles to the client peer of <code>server_end</code> revokes every
oplock that accepted it (consistent with participant crash/<code>abort()</code>).
Because <code>EVENTPAIR</code> handles are duplicable, a participant may hold a
single revocation eventpair and send duplicated <code>server_end</code> peers
across multiple collections; sysmem deduplicates participant koids per
oplock.</p>
<p>Requirements on opting-in participants:</p>
<ul>
<li>Must not set the <code>must_match_vmo</code> field of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</li>
<li>Must not drive overall bulk buffer size in extent-dependent ways
within the oplock's valid range. Specifically, sysmem rejects opt-in
activation when:
<ul>
<li><code>BufferMemoryConstraints.min_size_bytes &gt; 1</code> on an image collection
(even if this node omits local <code>image_format_constraints</code>) or when
this node sets non-empty <code>image_format_constraints</code>, or</li>
<li>any <code>ImageFormatConstraints</code> entry sets <code>min_size</code> with width or
height &gt; 1, <code>min_bytes_per_row &gt; 0</code>, <code>required_min_size</code> other than
<code>{UINT32_MAX, UINT32_MAX}</code>, <code>required_max_size</code> with width or
height &gt; 1, or a non-empty <code>required_max_size_list</code>.
Express hardware alignment/padding via size-independent fields such
as <code>size_alignment</code>, <code>bytes_per_row_divisor</code>, or <code>pad_for_block_size</code>.</li>
</ul>
</li>
<li>Typically only appropriate when the participant would otherwise call
<code>SetConstraints()</code> followed by <code>Release()</code> (since on cache hits,
cached subtrees do not receive live VMOs or lifetime tracking unless
paired with a separate late-attach mechanism).</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Node.OptInToConstraintsOplock_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeOptInToConstraintsOplockRequest'>NodeOptInToConstraintsOplockRequest</a></code>
            </td>
        </tr>
</table>


### Release {#Node.Release}

<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> channel:</h6>
<p>Normally a participant will convert a <code>BufferCollectionToken</code> into a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a>, but a participant can instead send
<code>Release</code> via the token (and then close the channel immediately or
shortly later in response to server closing the server end), which
avoids causing buffer collection failure. Without a prior <code>Release</code>,
closing the <code>BufferCollectionToken</code> client end will cause buffer
collection failure.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel:</h6>
<p>By default the server handles unexpected closure of a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> client end (without <code>Release</code>
first) by failing the buffer collection. Partly this is to expedite
closing VMO handles to reclaim memory when any participant fails. If a
participant would like to cleanly close a <code>BufferCollection</code> without
causing buffer collection failure, the participant can send <code>Release</code>
before closing the <code>BufferCollection</code> client end. The <code>Release</code> can
occur before or after <code>SetConstraints</code>. If before <code>SetConstraints</code>, the
buffer collection won't require constraints from this node in order to
allocate. If after <code>SetConstraints</code>, the constraints are retained and
aggregated, despite the lack of <code>BufferCollection</code> connection at the
time of constraints aggregation.</p>
<h6>On a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> channel:</h6>
<p>By default, unexpected closure of a <code>BufferCollectionTokenGroup</code> client
end (without <code>Release</code> first) will trigger failure of the buffer
collection. To close a <code>BufferCollectionTokenGroup</code> channel without
failing the buffer collection, ensure that AllChildrenPresent() has been
sent, and send <code>Release</code> before closing the <code>BufferCollectionTokenGroup</code>
client end.</p>
<p>If <code>Release</code> occurs before
[<code>fuchsia.sysmem2/BufferCollectionTokenGroup.AllChildrenPresent], the  buffer collection will fail (triggered by reception of </code>Release<code>without  prior</code>AllChildrenPresent<code>). This is intentionally not analogous to how  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.Release'&gt;BufferCollection.Release&lt;/a&gt; without  &lt;a class='link' href='../fuchsia.sysmem2/'&gt;fuchsia.sysmem2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'&gt;BufferCollection.SetConstraints&lt;/a&gt; first doesn't cause  buffer collection failure. For a </code>BufferCollectionTokenGroup<code>, clean  close requires </code>AllChildrenPresent<code>(if not already sent), then </code>Release`, then close client end.</p>
<p>If <code>Release</code> occurs after <code>AllChildrenPresent</code>, the children and all
their constraints remain intact (just as they would if the
<code>BufferCollectionTokenGroup</code> channel had remained open), and the client
end close doesn't trigger buffer collection failure.</p>
<h6>On all <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> channels (any of the above):</h6>
<p>For brevity, the per-channel-protocol paragraphs above ignore the
separate failure domain created by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a> or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>. When a client end
unexpectedly closes (without <code>Release</code> first) and that client end is
under a failure domain, instead of failing the whole buffer collection,
the failure domain is failed, but the buffer collection itself is
isolated from failure of the failure domain. Such failure domains can be
nested, in which case only the inner-most failure domain in which the
<code>Node</code> resides fails.</p>



#### Request {#Node.Release_Request}

&lt;EMPTY&gt;


### SetDebugClientInfo {#Node.SetDebugClientInfo}

<p>Set information about the current client that can be used by sysmem to
help diagnose leaking memory and allocation stalls waiting for a
participant to send <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>.</p>
<p>This sets the debug client info on this <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all
<code>Node</code>(s) derived from this <code>Node</code>, unless overriden by
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> or a later
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a>.</p>
<p>Sending <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> once per
<code>Allocator</code> is the most efficient way to ensure that all
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>(s) will have at least some debug client info
set, and is also more efficient than separately sending the same debug
client info via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> for each
created <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a>.</p>
<p>Also used when verbose logging is enabled (see <code>SetVerboseLogging</code>) to
indicate which client is closing their channel first, leading to subtree
failure (which can be normal if the purpose of the subtree is over, but
if happening earlier than expected, the client-channel-specific name can
help diagnose where the failure is first coming from, from sysmem's
point of view).</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>name</code> This can be an arbitrary string, but the current
process name (see <code>fsl::GetCurrentProcessName</code>) is a good default.</li>
<li>request <code>id</code> This can be an arbitrary id, but the current process ID
(see <code>fsl::GetCurrentProcessKoid</code>) is a good default.</li>
</ul>



#### Request {#Node.SetDebugClientInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugClientInfoRequest'>NodeSetDebugClientInfoRequest</a></code>
            </td>
        </tr>
</table>


### SetDebugTimeoutLogDeadline {#Node.SetDebugTimeoutLogDeadline}

<p>Sysmem logs a warning if sysmem hasn't seen
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from all clients
within 5 seconds after creation of a new collection.</p>
<p>Clients can call this method to change when the log is printed. If
multiple client set the deadline, it's unspecified which deadline will
take effect.</p>
<p>In most cases the default works well.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>deadline</code> The time at which sysmem will start trying to log
the warning, unless all constraints are with sysmem by then.</li>
</ul>



#### Request {#Node.SetDebugTimeoutLogDeadline_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetDebugTimeoutLogDeadlineRequest'>NodeSetDebugTimeoutLogDeadlineRequest</a></code>
            </td>
        </tr>
</table>


### SetName {#Node.SetName}

<p>Set a name for VMOs in this buffer collection.</p>
<p>If the name doesn't fit in ZX_MAX_NAME_LEN, the name of the vmo itself
will be truncated to fit. The name of the vmo will be suffixed with the
buffer index within the collection (if the suffix fits within
ZX_MAX_NAME_LEN). The name specified here (without truncation) will be
listed in the inspect data.</p>
<p>The name only affects VMOs allocated after the name is set; this call
does not rename existing VMOs. If multiple clients set different names
then the larger priority value will win. Setting a new name with the
same priority as a prior name doesn't change the name.</p>
<p>All table fields are currently required.</p>
<ul>
<li>request <code>priority</code> The name is only set if this is the first <code>SetName</code>
or if <code>priority</code> is greater than any previous <code>priority</code> value in
prior <code>SetName</code> calls across all <code>Node</code>(s) of this buffer collection.</li>
<li>request <code>name</code> The name for VMOs created under this buffer collection.</li>
</ul>



#### Request {#Node.SetName_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetNameRequest'>NodeSetNameRequest</a></code>
            </td>
        </tr>
</table>


### SetVerboseLogging {#Node.SetVerboseLogging}

<p>This enables verbose logging for the buffer collection.</p>
<p>Verbose logging includes constraints set via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> from each client
along with info set via <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a> (or
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a>) and the structure of
the tree of <code>Node</code>(s).</p>
<p>Normally sysmem prints only a single line complaint when aggregation
fails, with just the specific detailed reason that aggregation failed,
with little surrounding context.  While this is often enough to diagnose
a problem if only a small change was made and everything was working
before the small change, it's often not particularly helpful for getting
a new buffer collection to work for the first time.  Especially with
more complex trees of nodes, involving things like
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.SetDispensable'>BufferCollectionToken.SetDispensable</a>,
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a> nodes, and associated
subtrees of nodes, verbose logging may help in diagnosing what the tree
looks like and why it's failing a logical allocation, or why a tree or
subtree is failing sooner than expected.</p>
<p>The intent of the extra logging is to be acceptable from a performance
point of view, under the assumption that verbose logging is only enabled
on a low number of buffer collections. If we're not tracking down a bug,
we shouldn't send this message.</p>



#### Request {#Node.SetVerboseLogging_Request}

&lt;EMPTY&gt;


### SetWeak {#Node.SetWeak}

<p>Sets the current <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node'>Node</a> and all child <code>Node</code>(s)
created after this message to weak, which means that a client's <code>Node</code>
client end (or a child created after this message) is not alone
sufficient to keep allocated VMOs alive.</p>
<p>All VMOs obtained from weak <code>Node</code>(s) are weak sysmem VMOs. See also
<code>close_weak_asap</code>.</p>
<p>This message is only permitted before the <code>Node</code> becomes ready for
allocation (else the server closes the channel with <code>ZX_ERR_BAD_STATE</code>):
&#42; <code>BufferCollectionToken</code>: any time
&#42; <code>BufferCollection</code>: before <code>SetConstraints</code>
&#42; <code>BufferCollectionTokenGroup</code>: before <code>AllChildrenPresent</code></p>
<p>Currently, no conversion from strong <code>Node</code> to weak <code>Node</code> after ready
for allocation is provided, but a client can simulate that by creating
an additional <code>Node</code> before allocation and setting that additional
<code>Node</code> to weak, and then potentially at some point later sending
<code>Release</code> and closing the client end of the client's strong <code>Node</code>, but
keeping the client's weak <code>Node</code>.</p>
<p>Zero strong <code>Node</code>(s) and zero strong VMO handles will result in buffer
collection failure (all <code>Node</code> client end(s) will see
<code>ZX_CHANNEL_PEER_CLOSED</code> and all <code>close_weak_asap</code> <code>client_end</code>(s) will
see <code>ZX_EVENTPAIR_PEER_CLOSED</code>), but sysmem (intentionally) won't notice
this situation until all <code>Node</code>(s) are ready for allocation. For initial
allocation to succeed, at least one strong <code>Node</code> is required to exist
at allocation time, but after that client receives VMO handles, that
client can <code>BufferCollection.Release</code> and close the client end without
causing this type of failure.</p>
<p>This implies <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> as well, but does not
imply <code>SetWeakOk</code> with <code>for_children_also</code> true, which can be sent
separately as appropriate.</p>



#### Request {#Node.SetWeak_Request}

&lt;EMPTY&gt;


### SetWeakOk {#Node.SetWeakOk}

<p>This indicates to sysmem that the client is prepared to pay attention to
<code>close_weak_asap</code>.</p>
<p>If sent, this message must be before
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a>.</p>
<p>All participants using a weak <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> must
send this message before <code>WaitForAllBuffersAllocated</code>, or a parent
<code>Node</code> must have sent <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetWeakOk'>Node.SetWeakOk</a> with
<code>for_child_nodes_also</code> true, else the <code>WaitForAllBuffersAllocated</code> will
trigger buffer collection failure.</p>
<p>This message is necessary because weak sysmem VMOs have not always been
a thing, so older clients are not aware of the need to pay attention to
<code>close_weak_asap</code> <code>ZX_EVENTPAIR_PEER_CLOSED</code> and close all remaining
sysmem weak VMO handles asap. By having this message and requiring
participants to indicate their acceptance of this aspect of the overall
protocol, we avoid situations where an older client is delivered a weak
VMO without any way for sysmem to get that VMO to close quickly later
(and on a per-buffer basis).</p>
<p>A participant that doesn't handle <code>close_weak_asap</code> and also doesn't
retrieve any VMO handles via <code>WaitForAllBuffersAllocated</code> doesn't need
to send <code>SetWeakOk</code> (and doesn't need to have a parent <code>Node</code> send
<code>SetWeakOk</code> with <code>for_child_nodes_also</code> true either). However, if that
same participant has a child/delegate which does retrieve VMOs, that
child/delegate will need to send <code>SetWeakOk</code> before
<code>WaitForAllBuffersAllocated</code>.</p>
<ul>
<li>request <code>for_child_nodes_also</code> If present and true, this means direct
child nodes of this node created after this message plus all
descendants of those nodes will behave as if <code>SetWeakOk</code> was sent on
those nodes. Any child node of this node that was created before this
message is not included. This setting is "sticky" in the sense that a
subsequent <code>SetWeakOk</code> without this bool set to true does not reset
the server-side bool. If this creates a problem for a participant, a
workaround is to <code>SetWeakOk</code> with <code>for_child_nodes_also</code> true on child
tokens instead, as appropriate. A participant should only set
<code>for_child_nodes_also</code> true if the participant can really promise to
obey <code>close_weak_asap</code> both for its own weak VMO handles, and for all
weak VMO handles held by participants holding the corresponding child
<code>Node</code>(s). When <code>for_child_nodes_also</code> is set, descendent <code>Node</code>(s)
which are using sysmem(1) can be weak, despite the clients of those
sysmem1 <code>Node</code>(s) not having any direct way to <code>SetWeakOk</code> or any
direct way to find out about <code>close_weak_asap</code>. This only applies to
descendents of this <code>Node</code> which are using sysmem(1), not to this
<code>Node</code> when converted directly from a sysmem2 token to a sysmem(1)
token, which will fail allocation unless an ancestor of this <code>Node</code>
specified <code>for_child_nodes_also</code> true.</li>
</ul>



#### Request {#Node.SetWeakOk_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#NodeSetWeakOkRequest'>NodeSetWeakOkRequest</a></code>
            </td>
        </tr>
</table>


### Sync {#Node.Sync}

<p>Ensure that previous messages have been received server side. This is
particularly useful after previous messages that created new tokens,
because a token must be known to the sysmem server before sending the
token to another participant.</p>
<p>Calling <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Sync'>BufferCollectionToken.Sync</a> on a token that
isn't/wasn't a valid token risks the <code>Sync</code> stalling forever. See
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.ValidateBufferCollectionToken'>Allocator.ValidateBufferCollectionToken</a> for one way
to mitigate the possibility of a hostile/fake
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a> at the cost of one round trip.
Another way is to pass the token to
<a class='link' href='../fuchsia.sysmem2/Allocator/'>fuchsia.sysmem2/Allocator</a>/<a class='link' href='../fuchsia.sysmem2/Allocator/#BindSharedCollection'>BindSharedCollection</a>, which also validates
the token as part of exchanging it for a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channel, and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> can then be used without risk
of stalling.</p>
<p>After creating one or more <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken'>BufferCollectionToken</a>(s)
and then starting and completing a <code>Sync</code>, it's then safe to send the
<code>BufferCollectionToken</code> client ends to other participants knowing the
server will recognize the tokens when they're sent by the other
participants to sysmem in a
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a> message. This is an
efficient way to create tokens while avoiding unnecessary round trips.</p>
<p>Other options include waiting for each
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.Duplicate'>BufferCollectionToken.Duplicate</a> to complete
individually (using separate call to <code>Sync</code> after each), or calling
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.Sync'>BufferCollection.Sync</a> after a token has been
converted to a <code>BufferCollection</code> via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.BindSharedCollection'>Allocator.BindSharedCollection</a>, or using
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionToken.DuplicateSync'>BufferCollectionToken.DuplicateSync</a> which includes
the sync step and can create multiple tokens at once.</p>



#### Request {#Node.Sync_Request}

&lt;EMPTY&gt;


#### Response {#Node.Sync_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Node_Sync_Result'>Node_Sync_Result</a></code>
            </td>
        </tr>
</table>

## SecureMem {#SecureMem}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=25)*
<p>SecureMem</p>
<p>The client is sysmem.  The server is securemem driver.</p>
<p>TEE - Trusted Execution Environment.</p>
<p>REE - Rich Execution Environment.</p>
<p>Enables sysmem to call the securemem driver to get any secure heaps
configured via the TEE (or via the securemem driver), and set any physical
secure heaps configured via sysmem.</p>
<p>Presently, dynamically-allocated secure heaps are configured via sysmem, as
it starts quite early during boot and can successfully reserve contiguous
physical memory.  Presently, fixed-location secure heaps are configured via
TEE, as the plumbing goes from the bootloader to the TEE.  However, this
protocol intentionally doesn't care which heaps are dynamically-allocated
and which are fixed-location.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### AddSecureHeapPhysicalRange {#SecureMem.AddSecureHeapPhysicalRange}

<p>This request from sysmem to the securemem driver conveys a physical
range to add, for a heap whose physical range(s) are set up via
sysmem.</p>
<p>Only sysmem can call this because only sysmem is handed the client end
of a FIDL channel serving this protocol, via RegisterSecureMem().  The
securemem driver is the server end of this protocol.</p>
<p>The securemem driver must configure all the covered offsets as protected
before responding to this message with success.</p>
<p>On failure, the securemem driver must ensure the protected range was not
created.</p>
<p>Sysmem must only call this up to once if dynamic_protection_ranges
false.</p>
<p>If dynamic_protection_ranges is true, sysmem can call this multiple
times as long as the current number of ranges never exceeds
max_protected_range_count.</p>
<p>The caller must not attempt to add a range that matches an
already-existing range.  Added ranges can overlap each other as long as
no two ranges match exactly.</p>
<p>Errors:</p>
<ul>
<li>PROTOCOL_DEVIATION - called more than once when
!dynamic_protection_ranges.  Adding a heap that would cause overall
heap count to exceed max_protected_range_count. Unexpected heap, or
range that doesn't conform to protected_range_granularity. See log.
&#42; UNSPECIFIED - generic internal error (such as in communication
with TEE which doesn't generate zx_status_t errors).</li>
<li>other errors are possible, such as from communication failures or
server propagation of failures.</li>
</ul>



#### Request {#SecureMem.AddSecureHeapPhysicalRange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMemAddSecureHeapPhysicalRangeRequest'>SecureMemAddSecureHeapPhysicalRangeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#SecureMem.AddSecureHeapPhysicalRange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMem_AddSecureHeapPhysicalRange_Result'>SecureMem_AddSecureHeapPhysicalRange_Result</a></code>
            </td>
        </tr>
</table>

### DeleteSecureHeapPhysicalRange {#SecureMem.DeleteSecureHeapPhysicalRange}

<p>This request from sysmem to the securemem driver conveys a physical
range to delete, for a heap whose physical range(s) are set up via
sysmem.</p>
<p>Only sysmem can call this because only sysmem is handed the client end
of a FIDL channel serving this protocol, via RegisterSecureMem().  The
securemem driver is the server end of this protocol.</p>
<p>The securemem driver must configure all the covered offsets as not
protected before responding to this message with success.</p>
<p>On failure, the securemem driver must ensure the protected range was not
deleted.</p>
<p>Sysmem must not call this if dynamic_protection_ranges false.</p>
<p>If dynamic_protection_ranges is true, sysmem can call this repeatedly,
on various ranges that exist at the time of the call.</p>
<p>If any portion of the range being deleted is not also covered by another
protected range, then any ongoing DMA to any part of the entire range
may be interrupted / may fail, potentially in a way that's disruptive to
the entire system (bus lockup or similar, depending on device details).
Therefore, the caller must ensure that no ongoing DMA is occurring to
any portion of the range being deleted, unless the caller has other
active ranges covering every block of the range being deleted.  Ongoing
DMA to/from blocks outside the range being deleted is never impacted by
the deletion.</p>
<p>Errors:
&#42; PROTOCOL_DEVIATION - called when !dynamic_protection_ranges.
Unexpected heap, or range that doesn't conform to
protected_range_granularity.</p>
<ul>
<li>UNSPECIFIED - generic internal error (such as in communication
with TEE which doesn't generate zx_status_t errors).</li>
<li>NOT_FOUND - the specified range is not found.</li>
<li>other errors are possible, such as from communication failures or
server propagation of failures.</li>
</ul>



#### Request {#SecureMem.DeleteSecureHeapPhysicalRange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMemDeleteSecureHeapPhysicalRangeRequest'>SecureMemDeleteSecureHeapPhysicalRangeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#SecureMem.DeleteSecureHeapPhysicalRange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMem_DeleteSecureHeapPhysicalRange_Result'>SecureMem_DeleteSecureHeapPhysicalRange_Result</a></code>
            </td>
        </tr>
</table>

### GetDynamicSecureHeaps {#SecureMem.GetDynamicSecureHeaps}

<p>Gets information about any secure heaps whose physical pages are not
configured by the TEE, but by sysmem.</p>
<p>Sysmem should only call this once. Returning zero heaps is not a
failure.</p>
<p>Errors:</p>
<ul>
<li>PROTOCOL_DEVIATION - called more than once.</li>
<li>UNSPECIFIED - generic internal error (such as in communication
with TEE which doesn't generate zx_status_t errors).</li>
<li>other errors are allowed; any other errors should be treated the same
as UNSPECIFIED.</li>
</ul>



#### Request {#SecureMem.GetDynamicSecureHeaps_Request}

&lt;EMPTY&gt;


#### Response {#SecureMem.GetDynamicSecureHeaps_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMem_GetDynamicSecureHeaps_Result'>SecureMem_GetDynamicSecureHeaps_Result</a></code>
            </td>
        </tr>
</table>

### GetPhysicalSecureHeapProperties {#SecureMem.GetPhysicalSecureHeapProperties}

<p>This request from sysmem to the securemem driver gets the properties of
a protected/secure heap.</p>
<p>This only handles heaps with a single contiguous physical extent.</p>
<p>The heap's entire physical range is indicated in case this request needs
some physical space to auto-detect how many ranges are REE-usable.  Any
temporary HW protection ranges will be deleted before this request
completes.</p>
<p>Errors:
&#42; UNSPECIFIED - generic internal error (such as in communication
with TEE which doesn't generate zx_status_t errors).</p>
<ul>
<li>other errors are allowed; any other errors should be treated the same
as UNSPECIFIED.</li>
</ul>



#### Request {#SecureMem.GetPhysicalSecureHeapProperties_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMemGetPhysicalSecureHeapPropertiesRequest'>SecureMemGetPhysicalSecureHeapPropertiesRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#SecureMem.GetPhysicalSecureHeapProperties_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMem_GetPhysicalSecureHeapProperties_Result'>SecureMem_GetPhysicalSecureHeapProperties_Result</a></code>
            </td>
        </tr>
</table>

### GetPhysicalSecureHeaps {#SecureMem.GetPhysicalSecureHeaps}

<p>Gets the physical address and length of any secure heap whose physical
range is configured via the TEE.</p>
<p>Presently, these will be fixed physical addresses and lengths, with the
location plumbed via the TEE.</p>
<p>This is preferred over ['fuchsia.hardware.sysmem.Sysmem/RegisterHeap']
when there isn't any special heap-specific per-VMO setup or teardown
required.</p>
<p>The physical range must be secured/protected by the TEE before the
securemem driver responds to this request with success.</p>
<p>Sysmem should only call this once.  Returning zero heaps is not a
failure.</p>
<p>Errors:
&#42; PROTOCOL_DEVIATION - called more than once.
&#42; UNSPECIFIED - generic internal error (such as in communication
with TEE which doesn't generate zx_status_t errors).</p>
<ul>
<li>other errors are allowed; any other errors should be treated the same
as UNSPECIFIED.</li>
</ul>



#### Request {#SecureMem.GetPhysicalSecureHeaps_Request}

&lt;EMPTY&gt;


#### Response {#SecureMem.GetPhysicalSecureHeaps_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMem_GetPhysicalSecureHeaps_Result'>SecureMem_GetPhysicalSecureHeaps_Result</a></code>
            </td>
        </tr>
</table>

### ModifySecureHeapPhysicalRange {#SecureMem.ModifySecureHeapPhysicalRange}

<p>This request from sysmem to the securemem driver conveys a physical
range to modify and its new base and length, for a heap whose physical
range(s) are set up via sysmem.</p>
<p>Only sysmem can call this because only sysmem is handed the client end
of a FIDL channel serving this protocol, via RegisterSecureMem().  The
securemem driver is the server end of this protocol.</p>
<p>The securemem driver must configure the range to cover only the new
offsets before responding to this message with success.</p>
<p>On failure, the securemem driver must ensure the range was not changed.</p>
<p>Sysmem must not call this if dynamic_protection_ranges false.  Sysmem
must not call this if !is_mod_protected_range_available.</p>
<p>If dynamic_protection_ranges is true, sysmem can call this repeatedly,
on various ranges that exist at the time of the call.</p>
<p>The range must only be modified at one end or the other, but not both.
If the range is getting shorter, and the un-covered blocks are not
covered by other active ranges, any ongoing DMA to the entire range
that's geting shorter may fail in a way that disrupts the entire system
(bus lockup or similar), so the caller must ensure that no DMA is
ongoing to any portion of a range that is getting shorter, unless the
blocks being un-covered by the modification to this range are all
covered by other active ranges, in which case no disruption to ongoing
DMA will occur.</p>
<p>If a range is modified to become &lt;= zero length, the range is deleted.</p>
<p>Errors:
&#42; PROTOCOL_DEVIATION - called when !dynamic_protection_ranges.
Unexpected heap, or old_range or new_range that doesn't conform to
protected_range_granularity, or old_range and new_range differ in
both begin and end (disallowed).</p>
<ul>
<li>UNSPECIFIED - generic internal error (such as in communication
with TEE which doesn't generate zx_status_t errors).</li>
<li>NOT_FOUND - the specified range is not found.</li>
<li>other errors are possible, such as from communication failures or
server propagation of failures.</li>
</ul>



#### Request {#SecureMem.ModifySecureHeapPhysicalRange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMemModifySecureHeapPhysicalRangeRequest'>SecureMemModifySecureHeapPhysicalRangeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#SecureMem.ModifySecureHeapPhysicalRange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMem_ModifySecureHeapPhysicalRange_Result'>SecureMem_ModifySecureHeapPhysicalRange_Result</a></code>
            </td>
        </tr>
</table>

### ZeroSubRange {#SecureMem.ZeroSubRange}

<p>Zero a sub-range of a currently-existing physical range added via
AddSecureHeapPhysicalRange().  The sub-range must be fully covered by
exactly one physical range, and must not overlap with any other
physical range.</p>
<p>is_covering_range_explicit - When true, the covering range must be one
of the ranges explicitly created via AddSecureHeapPhysicalRange(),
possibly modified since.  When false, the covering range must not
be one of the ranges explicitly created via
AddSecureHeapPhysicalRange(), but the covering range must exist as
a covering range not created via AddSecureHeapPhysicalRange().  The
covering range is typically the entire physical range (or a range
which covers even more) of a heap configured by the TEE and whose
configuration is conveyed to sysmem via GetPhysicalSecureHeaps().</p>
<p>Ongoing DMA is not disrupted by this request.</p>
<p>Errors:</p>
<ul>
<li>PROTOCOL_DEVIATION - called when !dynamic_protection_ranges.
Unexpected heap.</li>
<li>UNSPECIFIED - generic internal error (such as in communication
with TEE which doesn't generate zx_status_t errors).</li>
<li>other errors are possible, such as from communication failures or
server propagation of failures.</li>
</ul>



#### Request {#SecureMem.ZeroSubRange_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMemZeroSubRangeRequest'>SecureMemZeroSubRangeRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#SecureMem.ZeroSubRange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#SecureMem_ZeroSubRange_Result'>SecureMem_ZeroSubRange_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### BufferCollection_CheckAllBuffersAllocated_Response  {#BufferCollection_CheckAllBuffersAllocated_Response data-text="BufferCollection_CheckAllBuffersAllocated_Response"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1013)*

&lt;EMPTY&gt;

### ConstraintsOplock_Sync_Response  {#ConstraintsOplock_Sync_Response data-text="ConstraintsOplock_Sync_Response"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=86)*

&lt;EMPTY&gt;

### Node_Sync_Response  {#Node_Sync_Response data-text="Node_Sync_Response"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=132)*

&lt;EMPTY&gt;

### PixelFormatAndModifier  {#PixelFormatAndModifier data-text="PixelFormatAndModifier"}
*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=335)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PixelFormatAndModifier.pixel_format">
            <td><code>pixel_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat'>PixelFormat</a></code>
            </td>
            <td><p>When specified by a participant in a message to sysmem, this can be any
<code>PixelFormat</code> value that's acceptable to the participant. Specifying
<code>kInvalid</code> is not permitted.</p>
<p>The participant can specify <a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat.DO_NOT_CARE'>PixelFormat.DO_NOT_CARE</a>
if the participant needs to specify <code>ImageFormatConstraints</code> without
constraining the <code>pixel_format</code>.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="PixelFormatAndModifier.pixel_format_modifier">
            <td><code>pixel_format_modifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier'>PixelFormatModifier</a></code>
            </td>
            <td><p>The participant can specify
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier.DO_NOT_CARE'>PixelFormatModifier.DO_NOT_CARE</a> if the participant
needs to specify <code>ImageFormatConstraints</code> without constraining the
<code>pixel_format_modifier</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SecureMem_AddSecureHeapPhysicalRange_Response  {#SecureMem_AddSecureHeapPhysicalRange_Response data-text="SecureMem_AddSecureHeapPhysicalRange_Response"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=125)*

&lt;EMPTY&gt;

### SecureMem_DeleteSecureHeapPhysicalRange_Response  {#SecureMem_DeleteSecureHeapPhysicalRange_Response data-text="SecureMem_DeleteSecureHeapPhysicalRange_Response"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=167)*

&lt;EMPTY&gt;

### SecureMem_ModifySecureHeapPhysicalRange_Response  {#SecureMem_ModifySecureHeapPhysicalRange_Response data-text="SecureMem_ModifySecureHeapPhysicalRange_Response"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=212)*

&lt;EMPTY&gt;

### SecureMem_ZeroSubRange_Response  {#SecureMem_ZeroSubRange_Response data-text="SecureMem_ZeroSubRange_Response"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=241)*

&lt;EMPTY&gt;


## **ENUMS**

### CoherencyDomain [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CoherencyDomain data-text="CoherencyDomain"}
Type: <code>uint32</code>

*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=329)*
<p><code>INACCESSIBLE</code> is only for cases where there is no CPU access to the
buffers.</p>
<p>Device-local memory that isn't reachable from the CPU is <code>CoherencyDomain</code>
<code>INACCESSIBLE</code>, even if it's possible to cause a device (physical or
virtual) to copy the data from the <code>INACCESSIBLE</code> buffers to buffers that
are visible to the CPU. In other words, INACCESSIBLE does not imply secure,
but secure implies INACCESSIBLE.</p>
<p><code>CPU</code> means producers must ensure that a consumer can read the produced data
with the CPU without the consumer needing to do additional cache ops not
already performed (as needed) by the producer.</p>
<p><code>RAM</code> means producers must ensure that the produced data is entirely present
in RAM, without any dirty CPU cache lines, and a consumer must invalidate
(or flush and invalidate, typically) the CPU cache before reading data with
the CPU. The <code>RAM</code> domain can be faster than the <code>CPU</code> domain when all
access is via HW DMA, since in that case no CPU cache ops are required,
since no participant is actually reading/writing using the CPU.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CoherencyDomain.CPU">
<td><h3 id="CoherencyDomain.CPU" class="add-link hide-from-toc">CPU</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="CoherencyDomain.RAM">
<td><h3 id="CoherencyDomain.RAM" class="add-link hide-from-toc">RAM</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="CoherencyDomain.INACCESSIBLE">
<td><h3 id="CoherencyDomain.INACCESSIBLE" class="add-link hide-from-toc">INACCESSIBLE</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.sysmem2/error.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/error.fidl;l=12)*
<p>Regardless of which error code, any client retries should be very limited in
number, if any.</p>
<p>A Error value should never be stored in a zx_status_t, since positive values
in zx_status_t are deprecated.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.INVALID">
<td><h3 id="Error.INVALID" class="add-link hide-from-toc">INVALID</h3></td>
            <td><code>0</code></td>
            <td><p>This is not a valid error value in this error enum. The server will
never send this value as a failure code. This value is not treated as
"success". In some languages, a locally default-initialized Error
instance will have this value until it is initialized with a valid
positive error code.</p>
</td>
        </tr>
        <tr id="Error.UNSPECIFIED">
<td><h3 id="Error.UNSPECIFIED" class="add-link hide-from-toc">UNSPECIFIED</h3></td>
            <td><code>1</code></td>
            <td><p>Unspecified error.</p>
<p>This error code is used when no other error code applies, and the error
is probably not due to problematic messages sent to the server via the
channel delivering this error.</p>
<p>This error should be handled by the client as a generic error.</p>
<p>As one example, this error is used when a different client channel has
closed from the client end unexpectedly (without sending
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.Release'>Node.Release</a> first), thereby causing failure of any
nodes in the same tree or sub-tree. In this usage, the main thing that's
relevant is it isn't the receiving client's "fault" - no reason to be
more specific since there's probably nothing the receiving client could
do about the error, at least not directly.</p>
<p>As another example, this error can be used if a syscall that is normally
expected to succeed fails unexpectedly, and there's no identified reason
to "blame" the client.</p>
<p>A client should never require / depend on a particular cause of error
continuing to result in UNSPECIFIED, as any particular error cause can
potentially start resulting in a more specific error code in future.</p>
</td>
        </tr>
        <tr id="Error.PROTOCOL_DEVIATION">
<td><h3 id="Error.PROTOCOL_DEVIATION" class="add-link hide-from-toc">PROTOCOL_DEVIATION</h3></td>
            <td><code>2</code></td>
            <td><p>A required field wasn't set or a specified value was invalid. See the
log for more info.</p>
<p>This is also used when a message is received from the client in the
wrong order or in some way inconsistent with protocol rules.</p>
</td>
        </tr>
        <tr id="Error.NOT_FOUND">
<td><h3 id="Error.NOT_FOUND" class="add-link hide-from-toc">NOT_FOUND</h3></td>
            <td><code>3</code></td>
            <td><p>A client-specified object or ID was not found.</p>
</td>
        </tr>
        <tr id="Error.HANDLE_ACCESS_DENIED">
<td><h3 id="Error.HANDLE_ACCESS_DENIED" class="add-link hide-from-toc">HANDLE_ACCESS_DENIED</h3></td>
            <td><code>4</code></td>
            <td><p>The object handle doesn't have sufficient rights to perform the request.</p>
</td>
        </tr>
        <tr id="Error.NO_MEMORY">
<td><h3 id="Error.NO_MEMORY" class="add-link hide-from-toc">NO_MEMORY</h3></td>
            <td><code>5</code></td>
            <td><p>The allocation could not be satisfied due to lack of available memory.</p>
<p>The memory exhaustion can be specific to the heap that was selected
during constraints aggregation, so in some cases, this error can happen
despite normal system RAM not being near exhaustion, depending on
configured and selected heap(s).</p>
</td>
        </tr>
        <tr id="Error.CONSTRAINTS_INTERSECTION_EMPTY">
<td><h3 id="Error.CONSTRAINTS_INTERSECTION_EMPTY" class="add-link hide-from-toc">CONSTRAINTS_INTERSECTION_EMPTY</h3></td>
            <td><code>6</code></td>
            <td><p>The request is valid but cannot be satisfied, perhaps due to hardware
limitations. This happens if participants involved in this allocation
have incompatible constraints (empty intersection, roughly speaking).
See the log for more info. In cases where a participant could
potentially be treated as optional, see <a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a>.</p>
<p>This can also happen if there aren't enough buffers in a pre-existing
collection to satisfy an additional token (including sub-tree of derived
tokens) created with <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachToken'>BufferCollection.AttachToken</a>.</p>
<p>This can also happen if a client's node is under a group and a different
group child is selected instead.</p>
</td>
        </tr>
        <tr id="Error.PENDING">
<td><h3 id="Error.PENDING" class="add-link hide-from-toc">PENDING</h3></td>
            <td><code>7</code></td>
            <td><p>Allocation hasn't been attempted yet. Calling
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a> would
(likely) block.</p>
</td>
        </tr>
        <tr id="Error.TOO_MANY_GROUP_CHILD_COMBINATIONS">
<td><h3 id="Error.TOO_MANY_GROUP_CHILD_COMBINATIONS" class="add-link hide-from-toc">TOO_MANY_GROUP_CHILD_COMBINATIONS</h3></td>
            <td><code>8</code></td>
            <td><p>Too many <code>BufferCollectionTokenGroup</code> child token selection combinations
exist and were considered, causing sysmem to give up on allocating
rather than enumerate the rest.</p>
</td>
        </tr>
        <tr id="Error.NO_MORE_STRONG_VMO_HANDLES">
<td><h3 id="Error.NO_MORE_STRONG_VMO_HANDLES" class="add-link hide-from-toc">NO_MORE_STRONG_VMO_HANDLES</h3></td>
            <td><code>9</code></td>
            <td><p><code>GetVmoInfo</code> can fail with this error if <code>need_weak</code> is set to true and
no more strong vmo handles remain to the logical buffer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="Error.OPLOCK_INVALIDATED">
<td><h3 id="Error.OPLOCK_INVALIDATED" class="add-link hide-from-toc">OPLOCK_INVALIDATED</h3></td>
            <td><code>10</code></td>
            <td><p>One or more <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ConstraintsOplock'>ConstraintsOplock</a> handles attached via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.AttachCachedSubtree'>BufferCollection.AttachCachedSubtree</a> was revoked,
evicted, not found, or not yet established. The caller should retry
allocation via normal <a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a> distribution.</p>
<p>Unlike other allocation failures, <code>OPLOCK_INVALIDATED</code> keeps V2
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection'>BufferCollection</a> channels open so callers can
reliably observe <code>OPLOCK_INVALIDATED</code> from
<code>WaitForAllBuffersAllocated</code> or <code>CheckAllBuffersAllocated</code>, and allows
closing those channels without calling <code>Release</code> without failing sibling
V2 collections. Calling <code>AttachToken</code> on an <code>OPLOCK_INVALIDATED</code>
collection fails the node's failure domain and closes the channel.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>


## **TABLES**

### AllocatorAllocateNonSharedCollectionRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AllocatorAllocateNonSharedCollectionRequest data-text="AllocatorAllocateNonSharedCollectionRequest"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=29)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AllocatorAllocateNonSharedCollectionRequest.collection_request">
<td><h3 id="AllocatorAllocateNonSharedCollectionRequest.collection_request" class="add-link hide-from-toc">1</h3></td>
            <td><code>collection_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#BufferCollection'>BufferCollection</a></code>
            </td>
            <td></td>
        </tr>
</table>

### AllocatorAllocateSharedCollectionRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AllocatorAllocateSharedCollectionRequest data-text="AllocatorAllocateSharedCollectionRequest"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=56)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AllocatorAllocateSharedCollectionRequest.token_request">
<td><h3 id="AllocatorAllocateSharedCollectionRequest.token_request" class="add-link hide-from-toc">1</h3></td>
            <td><code>token_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### AllocatorBindSharedCollectionRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AllocatorBindSharedCollectionRequest data-text="AllocatorBindSharedCollectionRequest"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=88)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AllocatorBindSharedCollectionRequest.token">
<td><h3 id="AllocatorBindSharedCollectionRequest.token" class="add-link hide-from-toc">1</h3></td>
            <td><code>token</code></td>
            <td>
                <code>client_end:<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="AllocatorBindSharedCollectionRequest.buffer_collection_request">
<td><h3 id="AllocatorBindSharedCollectionRequest.buffer_collection_request" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_collection_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#BufferCollection'>BufferCollection</a></code>
            </td>
            <td></td>
        </tr>
</table>

### AllocatorGetVmoInfoRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#AllocatorGetVmoInfoRequest data-text="AllocatorGetVmoInfoRequest"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=238)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AllocatorGetVmoInfoRequest.vmo">
<td><h3 id="AllocatorGetVmoInfoRequest.vmo" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p><code>vmo</code> is required to be set; ownership is transferred to the server
so in most cases a client will duplicate a handle and transfer the
duplicate via this field.</p>
<p>The GetVmoInfo call will fail with <code>NOT_FOUND</code> if this VMO isn't a
sysmem-provided VMO. Children of sysmem-provided VMOs don't count as
sysmem-provided VMOs.</p>
<p>Assuming this is a sysmem-provided VMO, the handle can be a sysmem
strong VMO handle or a sysmem weak VMO handle.</p>
<p>If this field is sysmem weak VMO handle, <code>close_weak_asap</code> will be
set in the response (not the only reason for close_weak_asap to be
set).</p>
<p>This field is required.</p>
</td>
        </tr>
        <tr id="AllocatorGetVmoInfoRequest.need_weak">
<td><h3 id="AllocatorGetVmoInfoRequest.need_weak" class="add-link hide-from-toc">2</h3></td>
            <td><code>need_weak</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Iff set to true, a successful response will have weak_vmo set to a
sysmem weak VMO handle for the buffer, regardless of whether the vmo
handle in the request was weak or not.</p>
<p>Also, when <code>weak_vmo</code> is set in the response, <code>close_weak_asap</code> will
also be set in the response, whether <code>vmo</code> was sysmem strong or
sysmem weak (not the only reason for close_weak_asap to be set).</p>
<p>If set to true and <code>vmo</code> is a weak vmo and there aren't any
remaining strong vmo handles for the logical buffer (and the sysmem
server has had a chance to notice that), the request will fail with
<code>Error.NO_MORE_STRONG_VMO_HANDLES</code>.</p>
<p>This field is optional. The default is false.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="AllocatorGetVmoInfoRequest.need_single_buffer_settings">
<td><h3 id="AllocatorGetVmoInfoRequest.need_single_buffer_settings" class="add-link hide-from-toc">3</h3></td>
            <td><code>need_single_buffer_settings</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Iff set to true, a successful response will have
single_buffer_settings set to the SingleBufferSettings for the
buffer's buffer collection.</p>
<p>The fields in SingleBufferSettings can be thought of as similar in
nature to the information available from zx_object_get_info with
topic ZX_INFO_VMO, which doesn't require any rights on the VMO
handle to succeed. This information can be needed by the caller to
know how to correctly handle / use the VMO. Similarly, this call
doesn't require any particular rights in order to get
single_buffer_settings - just ZX_RIGHT_TRANSFER for the client's
message to send successfully, and of course the <code>vmo</code> field must be
a handle to a sysmem-provided VMO.</p>
<p>Clients should avoid manually checking whether
<code>single_buffer_settings</code> is consistent with the client's
BufferCollectionConstraints (or at least, shouldn't only rely on
that checking in the client). To have sysmem check, see
<code>constraints_to_check</code>.</p>
<p>This field is optional. The default is false.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="AllocatorGetVmoInfoRequest.constraints_to_check">
<td><h3 id="AllocatorGetVmoInfoRequest.constraints_to_check" class="add-link hide-from-toc">4</h3></td>
            <td><code>constraints_to_check</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionConstraints'>BufferCollectionConstraints</a></code>
            </td>
            <td><p>Iff set, <code>constraints_ok</code> will be set in the response indicating
whether the sent constraints are compatible with the parent buffer
collection as allocated.</p>
<p>Buffer counts are not checked for consistency, as there's no way for
sysmem to know whether the passed-in <code>vmo</code> was originally handed out
to the same logical participant that's now checking the vmo against
its constraints, and we also want to avoid adding things that might
lock sysmem into a static number of buffers per collection.</p>
<p>This can be thought of as checking <code>constraints_to_check</code> against
the <code>single_buffer_settings</code> (if that is/were requested), but sysmem
is free to check against additional info as well (such as a
hypothetical future sysmem3's buffer collection info, or modified
semantics for sysmem2 fields that this client hasn't opted into, or
similar). In other words, clients should let sysmem do this check,
regardless of whether the client also does some checking of its own.</p>
<p>This field is optional. If un-set, no constraints checking occurs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="AllocatorGetVmoInfoRequest.vmo_settings_to_check">
<td><h3 id="AllocatorGetVmoInfoRequest.vmo_settings_to_check" class="add-link hide-from-toc">5</h3></td>
            <td><code>vmo_settings_to_check</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>If set, <code>vmo_settings_match</code> will be set to indicate whether the
parent collection of <code>vmo</code> and <code>vmo_settings_to_check</code> have the same
SingleBufferSettings. This will be true if both are the same VMO,
will be true if both VMOs are from the same collection, and can also
be true if two VMOs from different collections have the same
SingleBufferSettings.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="AllocatorGetVmoInfoRequest.vmo_settings_to_check_ignore_size">
<td><h3 id="AllocatorGetVmoInfoRequest.vmo_settings_to_check_ignore_size" class="add-link hide-from-toc">6</h3></td>
            <td><code>vmo_settings_to_check_ignore_size</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When vmo_settings_to_check is set to a VMO and
vmo_settings_to_check_ignore_size is set to true, the buffer size
is ignored when comparing the two buffer's settings. This can be
useful to set when checking video decoder input buffers.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
</table>

### AllocatorSetDebugClientInfoRequest  {#AllocatorSetDebugClientInfoRequest data-text="AllocatorSetDebugClientInfoRequest"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=168)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AllocatorSetDebugClientInfoRequest.name">
<td><h3 id="AllocatorSetDebugClientInfoRequest.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td></td>
        </tr>
        <tr id="AllocatorSetDebugClientInfoRequest.id">
<td><h3 id="AllocatorSetDebugClientInfoRequest.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### AllocatorValidateBufferCollectionTokenRequest  {#AllocatorValidateBufferCollectionTokenRequest data-text="AllocatorValidateBufferCollectionTokenRequest"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=136)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AllocatorValidateBufferCollectionTokenRequest.token_server_koid">
<td><h3 id="AllocatorValidateBufferCollectionTokenRequest.token_server_koid" class="add-link hide-from-toc">1</h3></td>
            <td><code>token_server_koid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Koid'>Koid</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Allocator_GetVmoInfo_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Allocator_GetVmoInfo_Response data-text="Allocator_GetVmoInfo_Response"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=331)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Allocator_GetVmoInfo_Response.buffer_collection_id">
<td><h3 id="Allocator_GetVmoInfo_Response.buffer_collection_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer_collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The buffer_collection_id and buffer_index together uniquely identify
a buffer per boot.</p>
</td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Response.buffer_index">
<td><h3 id="Allocator_GetVmoInfo_Response.buffer_index" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The buffer_collection_id and buffer_index together uniquely identify
a buffer per boot.</p>
<p>This buffer_index is in the same space as specified/implied by
<code>BufferCollectionInfo</code> from collection allocation.</p>
<p>Clients that don't have direct control over the provenance of <code>vmo</code>
should assume that buffer_index could be any uint64. Such clients
may wish to check the buffer_collection_id against client-known
buffer collections before looking at buffer_index, and/or ensure
that looking up a client-known buffer by buffer_collection_id and
buffer_index doesn't rely on buffer_index(s) being packed near 0, at
least until a client-known buffer is found that the client knows
will have buffer_index packed near 0.</p>
</td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Response.close_weak_asap">
<td><h3 id="Allocator_GetVmoInfo_Response.close_weak_asap" class="add-link hide-from-toc">3</h3></td>
            <td><code>close_weak_asap</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>If vmo was a sysmem weak VMO handle or need_weak was set to true (or
both), this field will be set. Later when ZX_EVENTPAIR_PEER_CLOSED
is signalled on this eventpair endpoint, all weak VMO handles to
this buffer should be closed asap (all strong VMO handles were
already closed by this point). In some cases, a client may be able
to rely on a different participant to notice and inform the client,
so this field being set is potentially ignore-able by some clients.</p>
<p>Client authors should ensure that when the buffer's close_weak_asap
server_end closes, the client will close all handles to the buffer
as soon as possible. This can be achieved directly or indirectly.
Client authors should not assume that this is achieved indirectly.</p>
</td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Response.weak_vmo">
<td><h3 id="Allocator_GetVmoInfo_Response.weak_vmo" class="add-link hide-from-toc">4</h3></td>
            <td><code>weak_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Iff <code>need_weak</code> was set to true, this field is set to a sysmem weak
VMO handle to the same sysmem buffer (assuming no Error). The koid
may be different than the koid of the <code>vmo</code> in the request,
regardless of whether <code>vmo</code> in the request was a strong or weak VMO
handle. The <code>weak_vmo</code> will have no more rights than the <code>vmo</code>
handle had. In most cases, the client should also retain
<code>close_weak_asap</code> and notice when ZX_EVENTPAIR_PEER_CLOSED is
signalled and close the <code>weak_vmo</code> (and any handles to child VMOs)
ASAP.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Response.single_buffer_settings">
<td><h3 id="Allocator_GetVmoInfo_Response.single_buffer_settings" class="add-link hide-from-toc">5</h3></td>
            <td><code>single_buffer_settings</code></td>
            <td>
                <code><a class='link' href='#SingleBufferSettings'>SingleBufferSettings</a></code>
            </td>
            <td><p>Iff <code>need_single_buffer_settings</code> is set, this field will be set to
the SingleBufferSettings of the vmo's collection. See also
<code>[fuchsia.sysmem2/Allocator.GetVmoInfo]</code>
<code>need_single_buffer_settings</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Response.constraints_ok">
<td><h3 id="Allocator_GetVmoInfo_Response.constraints_ok" class="add-link hide-from-toc">6</h3></td>
            <td><code>constraints_ok</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Iff <code>constraints_to_check</code> was set, this field will be set. If true,
the vmo conforms to <code>constraints_to_check</code>. If false, the vmo does
not conform to <code>constraints_to_check</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Response.vmo_settings_match">
<td><h3 id="Allocator_GetVmoInfo_Response.vmo_settings_match" class="add-link hide-from-toc">7</h3></td>
            <td><code>vmo_settings_match</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Iff <code>vmo_settings_to_check</code> was set, this field will be set. If
true, <code>vmo</code> and <code>vmo_settings_to_check</code> have the same
SingleBufferSettings. If false, <code>vmo</code> and <code>vmo_settings_to_check</code>
have different SingleBufferSettings. The reason for not matching may
not be visible to the client if SingleBufferSettings has a new field
or similar.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
</table>

### Allocator_ValidateBufferCollectionToken_Response  {#Allocator_ValidateBufferCollectionToken_Response data-text="Allocator_ValidateBufferCollectionToken_Response"}


*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=138)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Allocator_ValidateBufferCollectionToken_Response.is_known">
<td><h3 id="Allocator_ValidateBufferCollectionToken_Response.is_known" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_known</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionAttachCachedSubtreeRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionAttachCachedSubtreeRequest data-text="BufferCollectionAttachCachedSubtreeRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1236)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionAttachCachedSubtreeRequest.oplock">
<td><h3 id="BufferCollectionAttachCachedSubtreeRequest.oplock" class="add-link hide-from-toc">1</h3></td>
            <td><code>oplock</code></td>
            <td>
                <code>client_end:<a class='link' href='#ConstraintsOplock'>ConstraintsOplock</a></code>
            </td>
            <td><p>This field must be set. Client end of a previously established
<a class='link' href='#ConstraintsOplock'>ConstraintsOplock</a> handle (consumed by this call).</p>
</td>
        </tr>
</table>

### BufferCollectionAttachLifetimeTrackingRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionAttachLifetimeTrackingRequest data-text="BufferCollectionAttachLifetimeTrackingRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1206)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionAttachLifetimeTrackingRequest.server_end">
<td><h3 id="BufferCollectionAttachLifetimeTrackingRequest.server_end" class="add-link hide-from-toc">1</h3></td>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollectionAttachLifetimeTrackingRequest.buffers_remaining">
<td><h3 id="BufferCollectionAttachLifetimeTrackingRequest.buffers_remaining" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffers_remaining</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionAttachTokenRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionAttachTokenRequest data-text="BufferCollectionAttachTokenRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1114)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionAttachTokenRequest.rights_attenuation_mask">
<td><h3 id="BufferCollectionAttachTokenRequest.rights_attenuation_mask" class="add-link hide-from-toc">1</h3></td>
            <td><code>rights_attenuation_mask</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollectionAttachTokenRequest.token_request">
<td><h3 id="BufferCollectionAttachTokenRequest.token_request" class="add-link hide-from-toc">2</h3></td>
            <td><code>token_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionConstraints  {#BufferCollectionConstraints data-text="BufferCollectionConstraints"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=34)*
<p>Constraints on allocated buffers and, optionally, constraints on images
stored in the buffers. These constraints can be specified per-participant.
The sysmem service implements aggregation of constraints from multiple
participants.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionConstraints.usage">
<td><h3 id="BufferCollectionConstraints.usage" class="add-link hide-from-toc">1</h3></td>
            <td><code>usage</code></td>
            <td>
                <code><a class='link' href='#BufferUsage'>BufferUsage</a></code>
            </td>
            <td><p>The <code>usage</code> is a hint to sysmem to potentially help choose a more
optimal <a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat'>PixelFormat</a> and/or <code>pixel_format_modifier</code>
when multiple compatible options exist.</p>
<p>When aggregating <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionConstraints'>BufferCollectionConstraints</a>, these
values bitwise-OR.</p>
<p>At least one <code>usage</code> bit must be specified (however, it's permitted for
a <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a> request to have
the request <code>constraints</code> field not set, in which case <code>kNoneUsage</code> is
the default, along with no constraints from the participant).</p>
<p>When <code>kNoneUsage</code> is specified it must be the only set bit, and no VMOs
will be sent in response to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.WaitForAllBuffersAllocated'>BufferCollection.WaitForAllBuffersAllocated</a>.</p>
</td>
        </tr>
        <tr id="BufferCollectionConstraints.min_buffer_count_for_camping">
<td><h3 id="BufferCollectionConstraints.min_buffer_count_for_camping" class="add-link hide-from-toc">2</h3></td>
            <td><code>min_buffer_count_for_camping</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Per-participant number of buffers that the participant may concurrently
hold for its exclusive use for more than a transient duration (camp on).
In this context, a "transient" duration is the time it takes to finish
running a small amount of non-blocking code that finishes transfering
away ownership of the buffer. Things like reading from storage, waiting
on hardware that isn't already known to be done, or doing things like
frame encode or decode are not considered transient durations, even if
they might sometimes complete quickly.</p>
<p>For example, a video decoder would specify (at least) the maximum number
of reference frames + 1 frame currently being decoded into. But not 1
more for the code that runs async and quickly to deliver a previously
decoded frame, even though that frame can potentially be owned for a
transient duration concurrent with decode of the next frame.</p>
<p>A participant must not camp on more buffers than specified here (except
for a transient duration) else processing may get stuck.</p>
<p>When aggregating BufferCollectionConstraints, these values add.</p>
<p>In testing scenarios, camping on more buffers than this for any
significant duration (one screen refresh period is "significant" in this
context) may (ideally will) be flagged as a failure.  In testing
scenarios, the participant may not be provided with more buffers than
this concurrently.</p>
</td>
        </tr>
        <tr id="BufferCollectionConstraints.min_buffer_count_for_dedicated_slack">
<td><h3 id="BufferCollectionConstraints.min_buffer_count_for_dedicated_slack" class="add-link hide-from-toc">3</h3></td>
            <td><code>min_buffer_count_for_dedicated_slack</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Per-participant minimum number of buffers that are needed for slack
reasons, for better overlap of processing / better performance.</p>
<p>When aggregating <code>BufferCollectionConstraints</code>, these values add.</p>
<p>A participant should typically specify 0 or 1 here - typically 0 is
appropriate if <code>min_buffer_count_for_camping</code> is already enough to keep
the participant busy 100% of the time when the participant is slightly
behind, while 1 can be appropriate if 1 more buffer than strictly needed
for min-camping reasons gives enough slack to stay busy 100% of the time
(when slightly behind, vs. lower % without the extra buffer).</p>
<p>In testing scenarios, this field may be forced to 0, and all
participants are expected to continue to work without getting stuck. If
a buffer is needed for forward progress reasons, that buffer should be
accounted for in <code>min_buffer_count_for_camping</code>.</p>
</td>
        </tr>
        <tr id="BufferCollectionConstraints.min_buffer_count_for_shared_slack">
<td><h3 id="BufferCollectionConstraints.min_buffer_count_for_shared_slack" class="add-link hide-from-toc">4</h3></td>
            <td><code>min_buffer_count_for_shared_slack</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Similar to <code>min_buffer_count_for_dedicated_slack</code>, except when
aggregating these values max (instead of add). The value here is not
shared with any participant's <code>min_buffer_count_for_dedicated_slack</code>.</p>
<p>A participant can specify &gt; 0 here if a participant would like to ensure
there's some slack overall, but doesn't need that slack to be dedicated.</p>
<p>The choice whether to use <code>min_buffer_count_for_dedicated_slack</code> or
<code>min_buffer_count_for_shared_slack</code> (or both) will typically be about
the degree to which the extra slack improves performance.</p>
<p>In testing scenarios, this field may be forced to 0, and all
participants are expected to continue to work without getting stuck. If
a buffer is needed for forward progress reasons, that buffer should be
accounted for in <code>min_buffer_count_for_camping</code>.</p>
</td>
        </tr>
        <tr id="BufferCollectionConstraints.min_buffer_count">
<td><h3 id="BufferCollectionConstraints.min_buffer_count" class="add-link hide-from-toc">5</h3></td>
            <td><code>min_buffer_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A particularly-picky participant may unfortunately need to demand a
tight range of <code>buffer_count</code>, or even a specific <code>buffer_count</code>. This
field should remain 0 unless a participant really must set this field to
constrain the overall <code>BufferCollectionInfo.buffer_count</code>. Any such
participant should still fill out the min_buffer_count_for_&#42; fields as
appropriate.</p>
<p>If this field is un-set, the logical <code>min_buffer_count</code> is 0.</p>
</td>
        </tr>
        <tr id="BufferCollectionConstraints.max_buffer_count">
<td><h3 id="BufferCollectionConstraints.max_buffer_count" class="add-link hide-from-toc">6</h3></td>
            <td><code>max_buffer_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>A particularly-picky participant may unfortunately need to demand a
tight range of <code>buffer_count</code>, or even a specific <code>buffer_count</code>. This
field should remain 0 unless a participant really must set this field to
constrain the overall <code>BufferCollectionInfo.buffer_count</code>. Any such
participant should still fill out the min_buffer_count_for_&#42; fields.</p>
<p>If this field is un-set, the logical <code>max_buffer_count</code> is 0xFFFFFFFF.</p>
</td>
        </tr>
        <tr id="BufferCollectionConstraints.buffer_memory_constraints">
<td><h3 id="BufferCollectionConstraints.buffer_memory_constraints" class="add-link hide-from-toc">7</h3></td>
            <td><code>buffer_memory_constraints</code></td>
            <td>
                <code><a class='link' href='#BufferMemoryConstraints'>BufferMemoryConstraints</a></code>
            </td>
            <td><p>Optional constraints on <code>BufferCollectionSettings.buffer_settings</code>.</p>
<p>A participant that intends to set <code>image_format_constraints</code> will
typically specify the minimum buffer size implicitly via
<code>image_format_constraints</code>, and possibly specify only the max buffer
size via <code>buffer_memory_constraints</code>.</p>
<p>If un-set, the client is specifying "don't care" re. any buffer memory
constraints.</p>
</td>
        </tr>
        <tr id="BufferCollectionConstraints.image_format_constraints">
<td><h3 id="BufferCollectionConstraints.image_format_constraints" class="add-link hide-from-toc">8</h3></td>
            <td><code>image_format_constraints</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ImageFormatConstraints'>ImageFormatConstraints</a>&gt;:64</code>
            </td>
            <td><p>Optional constraints on the image format parameters of an image stored
in a buffer of the collection. This includes
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat'>PixelFormat</a> and <code>pixel_format_modifier</code> (for tiling
and the like). These constraints can be specified separately per
<code>pixel_format</code> <code>pixel_format_modifier</code> pair. Duplicated <code>pixel_format</code>
<code>pixel_format_modifier</code> pairs aren't permitted.</p>
<p>When aggregating, only <code>pixel_format</code> <code>pixel_format_modifier</code> pairs that
are specified by all participants with non-zero
<code>image_format_constraints</code> size (and non-null)
BufferCollectionConstraints) are retained.</p>
<p>A participant can specify <code>pixel_format</code>
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat.DO_NOT_CARE'>PixelFormat.DO_NOT_CARE</a> and/or
<code>pixel_format_modifier</code>
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier.DO_NOT_CARE'>PixelFormatModifier.DO_NOT_CARE</a> to permit any value
to be selected, but at least one participant must specify a specific
format for overall allocation to succeed.</p>
<p>In a SetConstraints message, un-set or zero length means no image format
constraints; a raw buffer can be allocated if no other participants
specify any <code>image_format_constraints</code> entries.</p>
</td>
        </tr>
</table>

### BufferCollectionInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionInfo data-text="BufferCollectionInfo"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=72)*
<p>Information about a buffer collection and its buffers.</p>
<p>When adding fields to this table, see also
fuchsia.sysmem2/Allocator.GetVmoInfo, redacted_buffer_collection_info, and
RedactBufferCollectionInfo. Consider whether a client with only
ZX_RIGHT_TRANSFER right on a sysmem vmo handle, calling GetVmoInfo, should
be given the information in the new field, or whether it should be un-set
during redaction. GetVmoInfo is analogous to zx_object_get_info with topic
ZX_INFO_VMO, which doesn't require the VMO handle to have any rights - just
needs to be a handle to a VMO. Fields that are necessary to correctly use a
single sysmem VMO in isolation are generally ok (but still think about it
field by field). Fields that are not necessary to correctly use a single
sysmem VMO in isolation should probably be redacted for GetVmoInfo
redacted_buffer_collection_info.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionInfo.settings">
<td><h3 id="BufferCollectionInfo.settings" class="add-link hide-from-toc">1</h3></td>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SingleBufferSettings'>SingleBufferSettings</a></code>
            </td>
            <td><p>These settings apply to all the buffers in the initial buffer
allocation.</p>
<p>This field will always be set by sysmem.</p>
</td>
        </tr>
        <tr id="BufferCollectionInfo.buffers">
<td><h3 id="BufferCollectionInfo.buffers" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#VmoBuffer'>VmoBuffer</a>&gt;:128</code>
            </td>
            <td><p>VMO handles (and vmo_usable_start offset) for each buffer in the
collection.</p>
<p>The size of this vector is the buffer_count (buffer_count is not sent
separately).</p>
<p>All buffer VMO handles have identical size and access rights.  The size
is in settings.buffer_settings.size_bytes.</p>
<p>The VMO access rights are determined based on the usages which the
client specified when allocating the buffer collection.  For example, a
client which expressed a read-only usage will receive VMOs without write
rights.  In addition, the rights can be attenuated by the parameter to
BufferCollectionToken.Duplicate() calls.</p>
<p>This field will always have VmoBuffer(s) in it, even if the participant
specifies usage whieh does not require VMO handles.  This permits such a
participant to know the vmo_usable_start values, in case that's of any
use to the participant.</p>
<p>This field will always be set by sysmem, even if the participant doesn't
specify any buffer usage (but the <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#VmoBuffer.vmo'>VmoBuffer.vmo</a>
sub-field within this field won't be set in that case).</p>
<p>In the response from <code>[fuchsia.sysmem2/Allocator.GetVmoInfo]</code>, in the
redacted_buffer_collection_info, this field is un-set.</p>
</td>
        </tr>
        <tr id="BufferCollectionInfo.buffer_collection_id">
<td><h3 id="BufferCollectionInfo.buffer_collection_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>buffer_collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>This number is unique among all logical buffer collections per boot.</p>
<p>This ID number will be the same for all BufferCollectionToken(s),
BufferCollection(s), and BufferCollectionTokenGroup(s) associated with
the same logical buffer collection (derived from the same root token
created with fuchsia.sysmem2.Allocator.CreateSharedCollection, or with
CreateNonSharedCollection).</p>
<p>The same ID can be retrieved from a BufferCollectionToken,
BufferCollection, or BufferCollectionTokenGroup using
GetBufferCollectionId (at the cost of a round-trip to sysmem and back).</p>
<p>This field will always be set by sysmem.</p>
</td>
        </tr>
</table>

### BufferCollectionSetConstraintsRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionSetConstraintsRequest data-text="BufferCollectionSetConstraintsRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=899)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionSetConstraintsRequest.constraints">
<td><h3 id="BufferCollectionSetConstraintsRequest.constraints" class="add-link hide-from-toc">1</h3></td>
            <td><code>constraints</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionConstraints'>BufferCollectionConstraints</a></code>
            </td>
            <td><p>These are the constraints on the buffer collection imposed by the
sending client/participant.  The <code>constraints</code> field is not required
to be set. If not set, the client is not setting any actual
constraints, but is indicating that the client has no constraints to
set. A client that doesn't set the <code>constraints</code> field won't receive
any VMO handles, but can still find out how many buffers were
allocated and can still refer to buffers by their <code>buffer_index</code>.</p>
</td>
        </tr>
        <tr id="BufferCollectionSetConstraintsRequest.must_match_vmo">
<td><h3 id="BufferCollectionSetConstraintsRequest.must_match_vmo" class="add-link hide-from-toc">2</h3></td>
            <td><code>must_match_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>This field should only be set if a client must force the new buffer
collection to have exactly identical SingleBufferSettings as a
previously-allocated collection, else the allocation must fail.</p>
<p>Setting this field nails down all the constraints except the buffer
count, so clients shouldn't expect this to work unless the overall
set of participants on this logical buffer collection is the same as
for the previous allocation (though this isn't strictly required to
be true). Even then, if any participant indicates different
constraints than for this VMO's collection, the allocation is fairly
likely to fail. For these reasons, clients will want to avoid
setting this field unless it's really needed.</p>
<p>The <code>must_match_vmo</code> handle must be a handle to a sysmem-provided
VMO, else the logical buffer collection will fail. To check whether
a VMO handle refers to a sysmem-provided VMO before setting this
field (if not already known), see
<code>[fuchsia.sysmem2/Allocator.GetVmoInfo]</code>.</p>
<p>This still ensures that constraints of other participants are
satisfied as well, else the allocation will fail.</p>
<p>This field is a VMO rather than SingleBufferSettings so that adding
a new field to SingleBufferSettings remains compatible with this
mechanism without needing to update/rebuild all clients using this
mechanism to copy the new field.</p>
<p>This field is a VMO rather than a "handle to a SingleBufferSettings"
(or similar) to avoid this field causing allocation failure when
there are zero actual still-existing buffers to match (in which case
not setting this field is better than letting an already-gone buffer
dictate the settings for new buffers).</p>
<p>Clients should avoid keeping a buffer alive just to use it with this
field; instead drop the old buffer when appropriate, and allocate
new buffer(s) like it's the first allocation after boot again.</p>
<p>See also <code>[fuchsia.sysmem2/BufferCollection.AttachToken]</code> which is a
substantially different mechanism, but might be a workable
alternative to setting this feild in a few (but not all) situations
that would otherwise need to set this field.</p>
<p>In most cases the constraints field should specify all the necessary
constraints known to the client, and this field should not be set.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
</table>

### BufferCollectionTokenAttachSpeculativeOplockRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionTokenAttachSpeculativeOplockRequest data-text="BufferCollectionTokenAttachSpeculativeOplockRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=854)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenAttachSpeculativeOplockRequest.oplock_request">
<td><h3 id="BufferCollectionTokenAttachSpeculativeOplockRequest.oplock_request" class="add-link hide-from-toc">1</h3></td>
            <td><code>oplock_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#ConstraintsOplock'>ConstraintsOplock</a></code>
            </td>
            <td><p>This field must be set. Server end of the <a class='link' href='#ConstraintsOplock'>ConstraintsOplock</a>
channel to activate if learning succeeds.</p>
</td>
        </tr>
</table>

### BufferCollectionTokenCreateBufferCollectionTokenGroupRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionTokenCreateBufferCollectionTokenGroupRequest data-text="BufferCollectionTokenCreateBufferCollectionTokenGroupRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=827)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenCreateBufferCollectionTokenGroupRequest.group_request">
<td><h3 id="BufferCollectionTokenCreateBufferCollectionTokenGroupRequest.group_request" class="add-link hide-from-toc">1</h3></td>
            <td><code>group_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#BufferCollectionTokenGroup'>BufferCollectionTokenGroup</a></code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionTokenDuplicateRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionTokenDuplicateRequest data-text="BufferCollectionTokenDuplicateRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=709)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenDuplicateRequest.rights_attenuation_mask">
<td><h3 id="BufferCollectionTokenDuplicateRequest.rights_attenuation_mask" class="add-link hide-from-toc">1</h3></td>
            <td><code>rights_attenuation_mask</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollectionTokenDuplicateRequest.token_request">
<td><h3 id="BufferCollectionTokenDuplicateRequest.token_request" class="add-link hide-from-toc">2</h3></td>
            <td><code>token_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionTokenDuplicateSyncRequest  {#BufferCollectionTokenDuplicateSyncRequest data-text="BufferCollectionTokenDuplicateSyncRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=653)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenDuplicateSyncRequest.rights_attenuation_masks">
<td><h3 id="BufferCollectionTokenDuplicateSyncRequest.rights_attenuation_masks" class="add-link hide-from-toc">1</h3></td>
            <td><code>rights_attenuation_masks</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a>&gt;:64</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionTokenGroupCreateChildRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionTokenGroupCreateChildRequest data-text="BufferCollectionTokenGroupCreateChildRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1364)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenGroupCreateChildRequest.token_request">
<td><h3 id="BufferCollectionTokenGroupCreateChildRequest.token_request" class="add-link hide-from-toc">1</h3></td>
            <td><code>token_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td><p>Must be set.</p>
</td>
        </tr>
        <tr id="BufferCollectionTokenGroupCreateChildRequest.rights_attenuation_mask">
<td><h3 id="BufferCollectionTokenGroupCreateChildRequest.rights_attenuation_mask" class="add-link hide-from-toc">2</h3></td>
            <td><code>rights_attenuation_mask</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a></code>
            </td>
            <td><p>If not set, the default is <code>ZX_RIGHT_SAME_RIGHTS</code>.</p>
</td>
        </tr>
</table>

### BufferCollectionTokenGroupCreateChildrenSyncRequest  {#BufferCollectionTokenGroupCreateChildrenSyncRequest data-text="BufferCollectionTokenGroupCreateChildrenSyncRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1402)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenGroupCreateChildrenSyncRequest.rights_attenuation_masks">
<td><h3 id="BufferCollectionTokenGroupCreateChildrenSyncRequest.rights_attenuation_masks" class="add-link hide-from-toc">1</h3></td>
            <td><code>rights_attenuation_masks</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Rights'>Rights</a>&gt;:64</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionTokenGroup_CreateChildrenSync_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionTokenGroup_CreateChildrenSync_Response data-text="BufferCollectionTokenGroup_CreateChildrenSync_Response"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1404)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenGroup_CreateChildrenSync_Response.tokens">
<td><h3 id="BufferCollectionTokenGroup_CreateChildrenSync_Response.tokens" class="add-link hide-from-toc">1</h3></td>
            <td><code>tokens</code></td>
            <td>
                <code>vector&lt;client_end:<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a>&gt;:64</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionToken_DuplicateSync_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionToken_DuplicateSync_Response data-text="BufferCollectionToken_DuplicateSync_Response"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=655)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionToken_DuplicateSync_Response.tokens">
<td><h3 id="BufferCollectionToken_DuplicateSync_Response.tokens" class="add-link hide-from-toc">1</h3></td>
            <td><code>tokens</code></td>
            <td>
                <code>vector&lt;client_end:<a class='link' href='#BufferCollectionToken'>BufferCollectionToken</a>&gt;:64</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollection_WaitForAllBuffersAllocated_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollection_WaitForAllBuffersAllocated_Response data-text="BufferCollection_WaitForAllBuffersAllocated_Response"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=997)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollection_WaitForAllBuffersAllocated_Response.buffer_collection_info">
<td><h3 id="BufferCollection_WaitForAllBuffersAllocated_Response.buffer_collection_info" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer_collection_info</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionInfo'>BufferCollectionInfo</a></code>
            </td>
            <td></td>
        </tr>
</table>

### BufferMemoryConstraints  {#BufferMemoryConstraints data-text="BufferMemoryConstraints"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=209)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferMemoryConstraints.min_size_bytes">
<td><h3 id="BufferMemoryConstraints.min_size_bytes" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>un-set is treated as 1</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.max_size_bytes">
<td><h3 id="BufferMemoryConstraints.max_size_bytes" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>un-set is treated as 0xFFFFFFFFFFFFFFFF.</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.physically_contiguous_required">
<td><h3 id="BufferMemoryConstraints.physically_contiguous_required" class="add-link hide-from-toc">3</h3></td>
            <td><code>physically_contiguous_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When false, physical pages of a buffer VMO can be non-contiguous. When
true, physical pages of a buffer VMO must be sequentially contiguous. A
client that doesn't require physically contiguous VMOs must still accept
physically contiguous VMOs or "physical" VMOs.</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.secure_required">
<td><h3 id="BufferMemoryConstraints.secure_required" class="add-link hide-from-toc">4</h3></td>
            <td><code>secure_required</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the participant requires secure memory.</p>
<p>When aggregating <code>BufferCollectionConstraints</code>, these values boolean-OR.</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.cpu_domain_supported">
<td><h3 id="BufferMemoryConstraints.cpu_domain_supported" class="add-link hide-from-toc">5</h3></td>
            <td><code>cpu_domain_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When true (or when <code>BufferMemoryConstraints</code> is not present), the
participant is ok with sysmem selecting the CPU domain.</p>
<p>If the CPU domain is selected, participants must ensure the CPU can read
or write data to the buffer without cache operations outside of the
participant.</p>
<p>In other words, if a producer participant DMAs data directly to RAM on a
non-cache-coherent architecture such as arm, the producer must ensure
the CPU cache is clean wrt. the buffer before the DMA write, and
invalidate the CPU cache after the DMA write and before indicating that
the buffer is ready to any other participant. If a consumer participant
DMAs data directly from RAM on a non-cache-coherent architecture such as
arm, the consumer must flush the CPU cache wrt the buffer before the DMA
read.</p>
<p>CPU-only participants that don't do any DMA can just write and read the
buffers (when they should) without needing to do any CPU cache ops.</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.ram_domain_supported">
<td><h3 id="BufferMemoryConstraints.ram_domain_supported" class="add-link hide-from-toc">6</h3></td>
            <td><code>ram_domain_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When true, the participant is ok with sysmem selecting the RAM domain.</p>
<p>If the RAM domain is selected, producer data must be available in RAM
(with CPU cache state such that the RAM data won't get corrupted by a
dirty CPU cache line writing incorrect data to RAM), and a consumer
reading using the CPU must invalidate CPU cache before reading (the
producer doesn't guarantee zero stale "clean" cache lines).</p>
<p>In other words, if a producer participant uses the CPU to write data on
a non-cache-coherent architecture such as arm, the producer must flush
the data to RAM before indicating to another participant that the buffer
is ready. If a consumer participant uses the CPU to read data on a
non-cache-coherent architecture such as arm, the participant must
invalidate (typically flush+invalidate with knowledge that no cache
lines are dirty) the CPU cache before reading the buffer.</p>
<p>RAM-only participants that don't do any CPU accesses to a buffer can
just do DMA to/from the buffers (when they should) without needing to
do any CPU cache ops.</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.inaccessible_domain_supported">
<td><h3 id="BufferMemoryConstraints.inaccessible_domain_supported" class="add-link hide-from-toc">7</h3></td>
            <td><code>inaccessible_domain_supported</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When true, the participant is ok with sysmem selecting the INACCESSIBLE
domain.</p>
<p>If the INACCESSIBLE domain is selected, CPU reads and writes of the data
are prevented. Attempts to read/write the data with the CPU may result
in UB and/or process termination.</p>
<p>If the INACCESSIBLE domain is selected, participants must only operate
on the data using DMAs performed by HW, or platform-specific DMA-like
requests to a secure environment (which will do the needed CPU cache ops
similar to how a RAM domain participant would operate).</p>
<p>Secure heaps only support INACCESSIBLE domain, and will fail allocation
if any participant with <code>BufferUsage</code> other than <code>NONE_USAGE</code> does not
set inaccessible_domain_supported to true.</p>
<p>When the INACCESSIBLE domain is selected, participants (outside of
secure/DRM environments) should not attempt to map buffers, and should
not attempt to perform any CPU cache ops. In this respect, this domain
is similar to RAM domain with all participants only doing DMA and no
participant(s) doing CPU accesses.</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.permitted_heaps">
<td><h3 id="BufferMemoryConstraints.permitted_heaps" class="add-link hide-from-toc">8</h3></td>
            <td><code>permitted_heaps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Heap'>Heap</a>&gt;:64</code>
            </td>
            <td><p>Which heaps are acceptable to the participant. Participants that don't
care which heap memory is allocated on should leave this field un-set. A
secure heap is only selected if all participants explicitly indicate
that the secure heap is acceptable via <code>heap_permitted</code>, or specify
<code>NONE_USAGE</code>.</p>
</td>
        </tr>
        <tr id="BufferMemoryConstraints.min_physical_base_alignment">
<td><h3 id="BufferMemoryConstraints.min_physical_base_alignment" class="add-link hide-from-toc">9</h3></td>
            <td><code>min_physical_base_alignment</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If physically_contiguous_required is false or un-set, this field must
also be un-set.</p>
<p>When set, this field must be non-zero and must be a power of 2 (only 1
bit set to 1, rest all 0).</p>
<p>When set, this is the minimum alignment of the base physical address of
each buffer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
</table>

### BufferMemorySettings  {#BufferMemorySettings data-text="BufferMemorySettings"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=147)*
<p>These are memory-related settings for all buffers of a buffer collection.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferMemorySettings.size_bytes">
<td><h3 id="BufferMemorySettings.size_bytes" class="add-link hide-from-toc">1</h3></td>
            <td><code>size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>This field will always be set by sysmem.</p>
<p>Rule for producers: For <code>BufferCollectionInfo</code> with
<code>ImageFormatConstraints</code>, storing an image of a given <code>ImageFormat</code> in a
buffer of that <code>BufferCollection</code> is only allowed if the result of
calling <code>ImageFormatImageSize</code> or a strictly equivalent computation is
less than or equal to <code>size_bytes</code>.</p>
<p>Producer participants <em>must</em> stay within <code>size_bytes</code> when determining
whether an image will fit in a buffer, even if the VMO's size is larger
than this.</p>
<p>Failure of a producer to use <code>size_bytes</code> as the constraint (not VMO
size) when determining whether a given <code>ImageFormat</code> will fit in a
buffer will, in general, cause problems for any participant that has set
ImageFormatConstraints.pad_for_block_size to larger than {1, 1}, or
pad_beyond_image_size_bytes to greater than 0. Those participants rely
on the ability to access bytes in the VMO beyond the image size. Putting
an image in the VMO that exceeds <code>size_bytes</code> can potentially lead to
those participants trying to access an offset beyond the last page of
the VMO.</p>
<p>Similarly, any future padding-only constraint which is irrelevant to a
non-padding participant when locating each valid pixel's valid data will
also be accounted for by checking <code>ImageFormatImageSize()</code> against
<code>size_bytes</code> instead of the VMO size.</p>
<p>Following this rule allows producers to not need to worry about
arbitrary padding requirements of participants, including future-added
padding-only constraints.</p>
<p>The <code>bytes_per_row</code> and rounding up to a tile size boundary are included
in <code>ImageFormatImageSize</code> and accounted for in <code>size_bytes</code>, even though
these two aspects are partially about padding. These two aspects are
included in the <code>ImageFormatImageSize</code> calculation because these two
aspects are also relevant to all participants that need to locate pixel
data. The <code>fuchsia.images2.ImageFormat</code> intentionally doesn't contain
any padding-only fields.</p>
<p>Participants with a padding constraint (in addition to <code>bytes_per_row</code>
or tile size boundary), such as pad_for_block_size or
pad_beyond_image_size_bytes, are allowed to access, but not treat as
meaningful, bytes which are at offset <code>size_bytes</code> up to the max offset
implied by their own padding constraint, which will never exceed the VMO
size minus 1, as long as the <code>ImageFormatImageSize</code> is less than or
equal to <code>BufferMemorySettings.size_bytes</code> and other constraints under
<code>BufferCollectionInfo</code> aren't violated by the producer.</p>
<p>The same <code>size_bytes</code> value is sent to all participants.</p>
<p>This field is not page aligned. This value rounded up to
zx_system_page_size() boundary is guaranteed to be less than or equal
the buffer VMO size. In other words, the VMO can have more pages than
implied by this value, due to padding-only constraints from
participant(s).</p>
</td>
        </tr>
        <tr id="BufferMemorySettings.is_physically_contiguous">
<td><h3 id="BufferMemorySettings.is_physically_contiguous" class="add-link hide-from-toc">2</h3></td>
            <td><code>is_physically_contiguous</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This field will always be set by sysmem.</p>
</td>
        </tr>
        <tr id="BufferMemorySettings.is_secure">
<td><h3 id="BufferMemorySettings.is_secure" class="add-link hide-from-toc">3</h3></td>
            <td><code>is_secure</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>This field will always be set by sysmem.</p>
</td>
        </tr>
        <tr id="BufferMemorySettings.coherency_domain">
<td><h3 id="BufferMemorySettings.coherency_domain" class="add-link hide-from-toc">4</h3></td>
            <td><code>coherency_domain</code></td>
            <td>
                <code><a class='link' href='#CoherencyDomain'>CoherencyDomain</a></code>
            </td>
            <td><p>This field will always be set by sysmem.</p>
</td>
        </tr>
        <tr id="BufferMemorySettings.heap">
<td><h3 id="BufferMemorySettings.heap" class="add-link hide-from-toc">5</h3></td>
            <td><code>heap</code></td>
            <td>
                <code><a class='link' href='#Heap'>Heap</a></code>
            </td>
            <td><p>The specific heap from which buffers are allocated.</p>
<p>This field will always be set by sysmem.</p>
</td>
        </tr>
        <tr id="BufferMemorySettings.raw_vmo_size">
<td><h3 id="BufferMemorySettings.raw_vmo_size" class="add-link hide-from-toc">6</h3></td>
            <td><code>raw_vmo_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>This is guaranteed to be equal to the VMO size obtained via
<code>zx_vmo_get_size</code>. This field is here because <code>pad_&#42;</code> constraints can
result in the VMO size being larger than implied by <code>size_bytes</code>, and
for participants using <code>pad_&#42;</code> constraints, it can be convenient to have
this field available rather than having to query for the VMO size.</p>
<p>When checking with <code>ImageFormatImageSize</code> to see if an image will fit in
a buffer, use <code>size_bytes</code> as the threshold, not <code>raw_vmo_size</code>.</p>
<p>Producers using <code>pad_&#42;</code> constraints must still only put images in the
buffer which have <code>ImageFormatImageSize() &lt;= size_bytes</code>. Participants
using <code>pad_&#42;</code> constraints are allowed to access bytes beyond
<code>size_bytes</code> consistent with what the participant set for the pad_&#42;
constriant(s), which will always fit within <code>raw_vmo_size</code> assuming
correct operation of the participant and sysmem. This field can be
useful for double-checking that accesses will be within the VMO.</p>
<p>When setting up VMO mappings and VMO pins, a participant using <code>pad_&#42;</code>
constraint(s) should use <code>raw_vmo_size</code> for the size of the mapping. In
contrast, a participant not using any pad_&#42; constraint can use
<code>size_bytes</code> rounded up to a page size boundary or said participant can
use raw_vmo_size, but for that participant, using <code>size_bytes</code> rounded
up to the page size can avoid mapping a few pages.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
</table>

### BufferUsage  {#BufferUsage data-text="BufferUsage"}


*Defined in [fuchsia.sysmem2/usages.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=9)*
<p>Describes how a client will access the contents of a buffer.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferUsage.none">
<td><h3 id="BufferUsage.none" class="add-link hide-from-toc">1</h3></td>
            <td><code>none</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If the client sets this field, the client should not set any other
fields in the same table instance. The only valid bit in this field is
<code>NONE_USAGE</code> which must be set if this field is set. The point of this
field and the one bit set in this field is to essentially prove that the
client really means they aren't going to use the buffers, so don't need
any VMOs (didn't just fail to fill out the table).</p>
</td>
        </tr>
        <tr id="BufferUsage.cpu">
<td><h3 id="BufferUsage.cpu" class="add-link hide-from-toc">2</h3></td>
            <td><code>cpu</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If set, holds CPU usage bits. See <code>CPU_USAGE_&#42;</code> flags in usages.fidl.</p>
</td>
        </tr>
        <tr id="BufferUsage.vulkan">
<td><h3 id="BufferUsage.vulkan" class="add-link hide-from-toc">3</h3></td>
            <td><code>vulkan</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If set, holds vulkan usage bits. See <code>VULKAN_IMAGE_&#42;</code> and
<code>VULKAN_BUFFER_&#42;</code> bits in usages.fidl. The <code>VULKAN_USAGE_&#42;</code> bit
definitions/names are deprecated.</p>
</td>
        </tr>
        <tr id="BufferUsage.display">
<td><h3 id="BufferUsage.display" class="add-link hide-from-toc">4</h3></td>
            <td><code>display</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If set, holds display usage bits. See <code>DISPLAY_USAGE_&#42;</code> bits in
usages.fidl.</p>
</td>
        </tr>
        <tr id="BufferUsage.video">
<td><h3 id="BufferUsage.video" class="add-link hide-from-toc">5</h3></td>
            <td><code>video</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If set, holds video usage bits. See <code>VIDEO_USAGE_&#42;</code> bits in usages.fidl.</p>
</td>
        </tr>
</table>

### Config  {#Config data-text="Config"}


*Defined in [fuchsia.sysmem2/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/config.fidl;l=37)*
<p>This type is fidl::Persist()'ed in the sysmem_config.persistent_fidl file
within the sysmem domain config by the assembly tool, and read by the sysmem
driver.</p>
<p>Normally json[5] would be preferable for config, but we generate this config
in rust using FIDL types (to avoid repetition and to take advantage of FIDL
rust codegen), and there's no json schema for FIDL types.</p>
<p>Currently there is no mechanism to change anything in this config at runtime
or from boot to boot. This config is static per run of the assembly tool.</p>
<p>See src/lib/assembly/config_schema/src/platform_config/sysmem_config.rs for
aspects of sysmem config which are specified directly inline in board info
or assembly platform config. The two parts of sysmem config don't
(currently) overlap. The config here is for aspects of sysmem config which
would be too verbose for direct inclusion in board info or assembly platform
config. In addition, some/most of the pixel format cost entries are
programmatically generated (as of this comment).</p>
<p>Prior to aggregation by assembly tool, there are multiple .persistent_fidl
files each storing its own Config instance. The board info and assembly
platform config lists the input persistent_fidl files, with board info
logically before assembly platform config. The overall list of files is
processed, which allows later files to override/replace info in prior files.</p>
<p>Because this type is only intended for use with persistent fidl, where the
length of a serialized instance isn't bounded, we don't bound the internal
vector element counts.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Config.format_costs">
<td><h3 id="Config.format_costs" class="add-link hide-from-toc">1</h3></td>
            <td><code>format_costs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FormatCostEntry'>FormatCostEntry</a>&gt;</code>
            </td>
            <td><p>This is the ordered list of FormatCost entries which will be considered
by sysmem when breaking ties among formats supported by all participants
of a buffer collection.</p>
<p>During config aggregation, if a later entry has matching FormatCostKey,
the earlier entry is omitted/removed. This allows later files to
override entries in earlier files, and allows files specified in
assembly platform config to override entries in files specified in the
board info.</p>
<p>This vector will normally not have any two entries with matching
pixel_format, pixel_format_modifier, and buffer_usage_bits in the Config
instance loaded from sysmem_config.persistent_fidl by sysmem. If somehow
two entries do match in those fields, sysmem can ignore all but one of
the entries chosen arbitrarily.</p>
</td>
        </tr>
</table>

### ConstraintsOplockDuplicateRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ConstraintsOplockDuplicateRequest data-text="ConstraintsOplockDuplicateRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=78)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConstraintsOplockDuplicateRequest.oplock_request">
<td><h3 id="ConstraintsOplockDuplicateRequest.oplock_request" class="add-link hide-from-toc">1</h3></td>
            <td><code>oplock_request</code></td>
            <td>
                <code>server_end:<a class='link' href='#ConstraintsOplock'>ConstraintsOplock</a></code>
            </td>
            <td><p>This field must be set. Server end of the new duplicate
<a class='link' href='#ConstraintsOplock'>ConstraintsOplock</a> handle referencing the same cached subtree.</p>
</td>
        </tr>
</table>

### DynamicSecureHeap  {#DynamicSecureHeap data-text="DynamicSecureHeap"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=331)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DynamicSecureHeap.heap">
<td><h3 id="DynamicSecureHeap.heap" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap</code></td>
            <td>
                <code><a class='link' href='#Heap'>Heap</a></code>
            </td>
            <td></td>
        </tr>
</table>

### FormatCostEntry  {#FormatCostEntry data-text="FormatCostEntry"}


*Defined in [fuchsia.sysmem2/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/config.fidl;l=118)*
<p>A FormatCostEntry can be used to influence which PixelFormatAndModifier is
chosen for a buffer collection, optionally taking BufferUsage into account.</p>
<p>The default cost is f32::MAX, so any specified cost with a non-MAX value
will prefer the specified format over any formats that don't have any
FormatCost entry.</p>
<p>Entries which have the same pixel_format, pixel_format_modifier, and
required_usage_bits as a previous entry will override that previous entry.
For matching purposes, an absent pixel_format_modifier matches LINEAR, and
an absent required_buffer_usage_bits matches all-0 usage bits.</p>
<p>Board info sysmem_defaults entries are logically before platform sysmem
entries.</p>
<p>Sysmem uses the resulting aggregated list of FormatCostEntry(s) when
breaking ties among the set of formats which are supported by all
participants of a buffer collection. For each mutually-supported format,
entries with non-matching format are ignored, and entries with extra
buffer_usage_bits set are ignored. Among the remaining entries, the entry
with the most usage bits in common with the aggregated participant usages is
selected to determine the cost (if a tie, the later entry wins). Then the
format with the lowest cost is chosen. If it's still a tie (equal cost), the
tie is broken arbitrarily but not randomly.</p>
<p>This is not intended as a mechanism to disallow selection of a format that
is supported by all participants of a buffer collection. If a participant
claims support for a format but fails to handle that format correctly, it
should be fixed to handle that format correctly or changed to stop claiming
support for that format.</p>
<p>This mechanism is intended to influence format selection toward more
efficient formats with better performance, lower memory bandwidth usage,
etc, for a given set of usage bits, taking into account quirks that may be
unique to a given board or overall platform config.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FormatCostEntry.key">
<td><h3 id="FormatCostEntry.key" class="add-link hide-from-toc">1</h3></td>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#FormatCostKey'>FormatCostKey</a></code>
            </td>
            <td><p>Must be set. If two entries have logically equal key (after field
defaults are applied), the later entry will override the earlier entry.</p>
</td>
        </tr>
        <tr id="FormatCostEntry.cost">
<td><h3 id="FormatCostEntry.cost" class="add-link hide-from-toc">2</h3></td>
            <td><code>cost</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Must be set. Lower costs win, but see also FormatCostKey fields re.
filtering entries by format and usage bits first.</p>
<p>When two entries (each with format supported by all the participants of
a buffer collection) have different costs, the lower cost entry (and its
format) is chosen.</p>
<p>For non-test scenarios, only use cost values &gt; 0.0 (typically at least
1.0 as of this comment), with 0.0 and negative values reserved for
testing.</p>
</td>
        </tr>
</table>

### FormatCostKey  {#FormatCostKey data-text="FormatCostKey"}


*Defined in [fuchsia.sysmem2/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/config.fidl;l=141)*
<p>Entries which have the same pixel_format, pixel_format_modifier, and
required_usage_bits as a previous entry will override that previous entry.
For matching purposes, an absent pixel_format_modifier matches LINEAR, and
an absent required_buffer_usage_bits matches all-0 usage bits.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FormatCostKey.pixel_format">
<td><h3 id="FormatCostKey.pixel_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>pixel_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat'>PixelFormat</a></code>
            </td>
            <td><p>The pixel_format and pixel_format_modifier are the format to which this
FormatCost entry applies.</p>
<p>Must be set.</p>
</td>
        </tr>
        <tr id="FormatCostKey.pixel_format_modifier">
<td><h3 id="FormatCostKey.pixel_format_modifier" class="add-link hide-from-toc">2</h3></td>
            <td><code>pixel_format_modifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier'>PixelFormatModifier</a></code>
            </td>
            <td><p>The pixel_format and pixel_format_modifier are the format to which this
FormatCost entry applies.</p>
<p>Un-set is equivalent to LINEAR.</p>
</td>
        </tr>
        <tr id="FormatCostKey.buffer_usage_bits">
<td><h3 id="FormatCostKey.buffer_usage_bits" class="add-link hide-from-toc">3</h3></td>
            <td><code>buffer_usage_bits</code></td>
            <td>
                <code><a class='link' href='#BufferUsage'>BufferUsage</a></code>
            </td>
            <td><p>If set, this entry is only considered if the buffer collection has at
least these usage bits set.</p>
<p>The buffer collection has an aggregated BufferUsage which is the union
of per-participant BufferUsage bits. FormatCost entries with additional
set bits are ignored. Among the rest, the one with matching format and
the most usage bits set determines the cost of that format for that
buffer collection.</p>
<p>Then the lowest-cost format is chosen for that buffer collection among
the formats that are mutually suppored by all the participants of that
buffer collection.</p>
<p>The main intent of this field is to allow "waving off" a format that
works, but doesn't perform well, for a particular combination of usages.
In that case the cost can be set high when the problematic combination
of usage bits is set. The format will still be chosen if this format is
the only mutually-supported format among the participants of the buffer
collection.</p>
<p>Un-set is equivalent to zero usage bits set, meaning the entry applies
to the format unless another entry with more specific usage applies.</p>
<p>It can be reasonable in some cases for all entries to omit this field,
when/if format selection based on format cost alone, ignoring usage, is
sufficient.</p>
</td>
        </tr>
</table>

### FormatCosts  {#FormatCosts data-text="FormatCosts"}


*Defined in [fuchsia.sysmem2/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/config.fidl;l=74)*
<p>This is the root of the persistent fidl in a format costs file. The format
costs files are read by the assembly tool and merged into the single
sysmem_config.persistent_fidl file in the sysmem domain config (see Config
above).</p>
<p>Normally json[5] would be preferable for config, but we generate this config
in rust using FIDL types (to avoid repetition and to take advantage of FIDL
rust codegen), and there's no json schema for FIDL types.</p>
<p>While the resulting sysmem_config.persistent_fidl is a single file that can
contain multiple aspects of sysmem config, in contrast a format costs file
contains only format costs. We don't mind having more separate files during
the build, but it's nice to get sysmem's domain config down to a single file
on-device.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FormatCosts.format_costs">
<td><h3 id="FormatCosts.format_costs" class="add-link hide-from-toc">1</h3></td>
            <td><code>format_costs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#FormatCostEntry'>FormatCostEntry</a>&gt;</code>
            </td>
            <td><p>This is a chunk of entries that'll end up in
['fuchsia.sysmem2.Config.format_costs'] (see above) unless overriden by
later entries (either in this same vector or in later-processed files
during aggregation by the assembly tool).</p>
</td>
        </tr>
</table>

### Heap  {#Heap data-text="Heap"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=178)*
<p>A reference to a heap instance.</p>
<p>A given heap instance can have more than one <code>Heap</code> which can be used to
refer to the heap instance. Comparing <code>Heap</code> tables without knowledge of
these <code>Heap</code> aliases is not a reliable way to determine if two <code>Heap</code> tables
refer to the same heap (matching means yes, but not matching means maybe).
Allowing heap aliases makes renaming <code>Heap.type</code>(s) easier.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Heap.heap_type">
<td><h3 id="Heap.heap_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap_type</code></td>
            <td>
                <code>string:128</code>
            </td>
            <td><p>The type of the heap, specified using a bind string defined per the
schema and mechanism described in comments in the
fuchsia.sysmem.heap.bind file.</p>
<p>Examples:</p>
<ul>
<li>"fuchsia.sysmem.heap.HEAP_TYPE.SYSTEM_RAM"</li>
<li>"fuchsia.goldfish.platform.sysmem.heap.HEAP_TYPE.HOST_VISIBLE"</li>
</ul>
</td>
        </tr>
        <tr id="Heap.id">
<td><h3 id="Heap.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The uint64 id of the heap. This is only required to be unique per (type,
boot) tuple. In other words, a given heap id is only meaningful within
the current boot of the machine (not across boots), and only within the
<code>Heap.type</code>.</p>
<p>For <code>Heap.type</code>(s) that refer to a singleton heap, a participant
specifying the singleton heap in
<a class='link' href='#fuchsia.sysmem2.BufferMemoryConstraints.permitted_heaps'>fuchsia.sysmem2.BufferMemoryConstraints.permitted_heaps</a> can leave
this field un-set, or set it to zero. Sysmem will always fill out this
field for the heap indicated in
<a class='link' href='#fuchsia.sysmem2.BufferMemorySettings.heap'>fuchsia.sysmem2.BufferMemorySettings.heap</a> (for a singleton heap the
<code>id</code> field will be set to 0 by sysmem).</p>
</td>
        </tr>
</table>

### ImageFormatConstraints  {#ImageFormatConstraints data-text="ImageFormatConstraints"}


*Defined in [fuchsia.sysmem2/constraints.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=352)*
<p>Describes constraints on layout of image data in buffers.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ImageFormatConstraints.pixel_format">
<td><h3 id="ImageFormatConstraints.pixel_format" class="add-link hide-from-toc">1</h3></td>
            <td><code>pixel_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat'>PixelFormat</a></code>
            </td>
            <td><p>The <a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat'>PixelFormat</a> for which the following constraints
apply.</p>
<p>The <code>pixel_format</code> and <code>pixel_format_modifier</code> fields together are
treated by the server as one additional <code>pixel_format_and_modifiers</code>
entry.</p>
<p>A participant may have more than one
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#PixelFormatAndModifier'>PixelFormatAndModifier</a> that's supported.</p>
<p>&#42; If image constraints are the same for different
<code>PixelFormatAndModifier</code>s, the participant may list additional
<code>PixelFormatAndModifier</code>s for which the constraints apply in the
<code>pixel_format_and_modifiers</code> field. This reduces the overall number of
<code>ImageFormatConstraints</code> that need to be sent, without changing the
meaning (vs for example sending a bunch of separate
<code>ImageFormatConstraints</code> that only differ by the <code>pixel_format</code> and
<code>pixel_format_modifier</code> which overall specify the same list of
<code>PixelFormatAndModifier</code>s).
&#42; If image constraints differ for different <code>PixelFormatAndModifier</code>s,
the participant can convey this using a separate
<code>ImageFormatConstraints</code> entry in <code>image_format_constraints</code> for each
set of <code>PixelFormatAndModifier</code>s that have different image
constraints.
&#42; It's ok for a participant to have two <code>image_format_constraints</code>
entries that only differ in their pixel_format_and_modifiers, but this
is isn't the most compact way to represent that situation since the
two entries could be combined by specifying two
<code>PixelFormatAndModifier</code>s within a single <code>ImageFormatConstraints</code>.</p>
<p>It's not uncommon for the other fields of <code>ImageFormatConstraints</code> to
vary by <code>pixel_format</code> or by <code>pixel_format_modifier</code> - for example for a
linear format to support smaller max size than a tiled format.</p>
<p>See also
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints.pixel_format_and_modifiers'>ImageFormatConstraints.pixel_format_and_modifiers</a>.</p>
<p>Thie field must be set to a value other than
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat.INVALID'>PixelFormat.INVALID</a> unless
<code>pixel_format_and_modifiers</code> is non-empty. In other words, there must be
at least one <code>PixelFormatAndModifier</code> per <code>ImageFormatConstraints</code>. If
<code>pixel_format_modifier</code> is set, this field must also be set.</p>
<p>The participant can specify <a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat.DO_NOT_CARE'>PixelFormat.DO_NOT_CARE</a>
if the participant needs to specify <code>ImageFormatConstraints</code> without
constraining the <code>pixel_format</code>.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.pixel_format_modifier">
<td><h3 id="ImageFormatConstraints.pixel_format_modifier" class="add-link hide-from-toc">2</h3></td>
            <td><code>pixel_format_modifier</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier'>PixelFormatModifier</a></code>
            </td>
            <td><p>The pixel format modifier for which the following constraints apply.</p>
<p>The <code>pixel_format</code> and <code>pixel_format_modifier</code> fields together are
treated by the server as one additional <code>pixel_format_and_modifiers</code>
entry.</p>
<p>This is a <a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier'>PixelFormatModifier</a> that's acceptable to
the participant in combination with the <code>pixel_format</code>.</p>
<p>See also <code>pixel_format_and_modifiers</code>.</p>
<p>If <code>pixel_format</code> is set but <code>pixel_format_modifier</code> is un-set, the
default depends on other fields:</p>
<p>&#42; If <code>pixel_format</code> is <a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat.DO_NOT_CARE'>PixelFormat.DO_NOT_CARE</a>, the
pixel format modifier is implicitly
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier.DO_NOT_CARE'>PixelFormatModifier.DO_NOT_CARE</a>.
&#42; else if <code>BufferCollectionConstraints.usage</code> isn't <code>NONE</code>, the pixel
format modifier is implicitly
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier.LINEAR'>PixelFormatModifier.LINEAR</a>.</p>
<ul>
<li>else the pixel format modifier is implicitly
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier.DO_NOT_CARE'>PixelFormatModifier.DO_NOT_CARE</a>.</li>
</ul>
</td>
        </tr>
        <tr id="ImageFormatConstraints.color_spaces">
<td><h3 id="ImageFormatConstraints.color_spaces" class="add-link hide-from-toc">3</h3></td>
            <td><code>color_spaces</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#ColorSpace'>ColorSpace</a>&gt;:32</code>
            </td>
            <td><p>Empty is an error. Duplicate entries are an error. Arbitrary ordering is
not an error.</p>
<p>The client can specify a single entry
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ColorSpace.DO_NOT_CARE'>ColorSpace.DO_NOT_CARE</a> if the client doesn't want to
constrain which <code>ColorSpace</code> is chosen. At least one participant must
specify at least one <code>ColorSpace</code> value other than
<code>ColorSpace.DO_NOT_CARE</code>, or allocation will fail.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.min_size">
<td><h3 id="ImageFormatConstraints.min_size" class="add-link hide-from-toc">4</h3></td>
            <td><code>min_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Minimum permitted size in pixels.</p>
<p>For example a video decoder participant may set this field to the
minimum size that might potentially be specified by a stream. In
contrast, <code>required_min_size</code> would be set to the current size specified
by the stream. While <code>min_size</code> aggregates by taking the max,
<code>required_min_size</code> aggregates by taking the min.</p>
<p>When sending to sysmem, this field can be un-set if the participant is
prepared to deal with the smallest possible non-zero image layout
limited only by the constraints implicitly imposed by the <code>pixel_format</code>
and <code>pixel_format_modifier</code>. Or this field can be set to the actual
minimum size the participant can handle.</p>
<p>Producers should set <code>min_size</code> and set both width and height to the
actual non-zero smallest width and height that the producer might
generate. For example, a video decoder can set the size of a single
macroblock here.</p>
<p>When receiving from sysmem, this field will always be set, and neither
width nor height will be 0, because at least one participant must
specify a non-zero minimum size (where both width and height aren't
zero).</p>
<p>See also <code>required_min_size</code>.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.max_size">
<td><h3 id="ImageFormatConstraints.max_size" class="add-link hide-from-toc">5</h3></td>
            <td><code>max_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Maximum size in pixels. For example Scenic may set this field (directly
or via sub-participants) to the maximum size that can be composited.</p>
<p>Sending to sysmem, un-set is treated as 0xFFFFFFFF, 0xFFFFFFFF.</p>
<p>Receiving from sysmem, this field will always be set. For width and
height separately, if there is no enforced max, that sub-field will be
0xFFFFFFFF.</p>
<p>See also <code>required_max_size</code>.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.min_bytes_per_row">
<td><h3 id="ImageFormatConstraints.min_bytes_per_row" class="add-link hide-from-toc">6</h3></td>
            <td><code>min_bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The minimum number of bytes per row, including any padding beyond the
last image data in a row.</p>
<p>This is sometimes called the "stride in bytes" or the "line to line
offset". For single-plane formats, this is the number of bytes per row
of pixels. For multi-plane formats, this is the number of bytes per row
of samples in plane 0 (for example, the number of bytes per row of luma
samples in the case of a multi-plane YUV format). For multi-plane
formats, the bytes per row in planes other than plane 0 is format
specific, but always a specific relationship to the plane 0 bytes per
row.</p>
<p>When sending <code>ImageFormatConstraints</code> to sysmem, setting this field is
optional. Not setting this field is recommended unless the participant
needs to force the <code>bytes_per_row</code> to be larger than the minimum value
implied by <code>min_size.width</code>, <code>size_alignment.width</code>, the "stride bytes
per width pixel" of the <code>pixel_format</code> plus <code>pixel_format_modifier</code> (see
also <code>ImageFormatStrideBytesPerWidthPixel</code>), format/modifier
tile/block/header-tile row-byte alignment
(<code>ImageFormatRowBytesMinDivisor</code>), and <code>bytes_per_row_divisor</code>.</p>
<p>When this structure is received from sysmem, this field will always be
set (when the parent structure is present), and will always be at least
the value implied by <code>min_size.width</code>, <code>size_alignment.width</code>, the
"stride bytes per width pixel" of the <code>pixel_format</code> plus
<code>pixel_format_modifier</code>, format/modifier row-byte alignment
(<code>ImageFormatRowBytesMinDivisor</code>), and <code>bytes_per_row_divisor</code>.</p>
<p>Some producer participants may prefer to simply set
<code>ImageFormat.bytes_per_row</code> to
<code>ImageFormatConstraints.min_bytes_per_row</code> since sysmem is guaranteeing
that <code>min_bytes_per_row</code> is compatible with an image of width
<code>min_size.width</code>. However, producer participants that need to have
<code>size.width</code> &gt; <code>min_size.width</code> can get a corresponding
<code>min_bytes_per_row</code> from <code>ImageFormatMinimumRowBytes</code> (in C++) or
<code>minimum_row_bytes</code> (in Rust), or can calculate a valid <code>bytes_per_row</code>
directly.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.max_bytes_per_row">
<td><h3 id="ImageFormatConstraints.max_bytes_per_row" class="add-link hide-from-toc">7</h3></td>
            <td><code>max_bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum number of bytes per row, including any padding beyond the
last image data in a row.</p>
<p>When sent to sysmem, must be &gt;= the minimum row bytes implied by
<code>min_size.width</code> and any <code>required_max_size_list</code> / <code>required_max_size</code>
widths (accounting for <code>size_alignment.width</code>, format/modifier row-byte
alignment, and <code>bytes_per_row_divisor</code>), or that format candidate will
be rejected. Un-set means the participant doesn't need/want to set a
strict max.</p>
<p>Sending to sysmem, un-set is treated as 0xFFFFFFFF.</p>
<p>When received from sysmem in <code>BufferCollectionInfo</code>, this field will
always be set. Finite values are rounded down to a multiple of the
aggregated <code>bytes_per_row_divisor</code>. If the max is effectively infinite,
the value will be 0xFFFFFFFF (not zero, and not rounded down).</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.max_width_times_height">
<td><h3 id="ImageFormatConstraints.max_width_times_height" class="add-link hide-from-toc">8</h3></td>
            <td><code>max_width_times_height</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The maximum number of pixels.</p>
<p>The max image area in pixels is limited indirectly via
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferMemoryConstraints.max_size_bytes'>BufferMemoryConstraints.max_size_bytes</a> and the
resulting <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferMemorySettings.size_bytes'>BufferMemorySettings.size_bytes</a>, and can
also be enforced directly via this field.</p>
<p>In contrast to the <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints.max_size'>ImageFormatConstraints.max_size</a>
field which limits width and height separately, this field limits the
total number of pixels.</p>
<p>In contrast to
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferMemoryConstraints.max_size_bytes'>BufferMemoryConstraints.max_size_bytes</a>, this field
doesn't limit the number of non-pixel padding bytes after each row of
pixels, and doesn't limit the number of non-pixel bytes in the case of
tiled <code>pixel_format_modifier</code>.</p>
<p>Very narrow or very short image aspect ratios can have worse performance
per pixel in comparison to more typical aspect ratios. Padding and/or
memory bandwidth overheads tend to increase for extreme aspect ratios.
Participants can indicate lack of support for very narrow or very short
dimensions using <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints.min_size'>ImageFormatConstraints.min_size</a>.</p>
<p>Sending to sysmem, un-set is treated as 0xFFFFFFFF.</p>
<p>Receiving from sysmem, this field will always be set, and can be set to
0xFFFFFFFF.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.size_alignment">
<td><h3 id="ImageFormatConstraints.size_alignment" class="add-link hide-from-toc">9</h3></td>
            <td><code>size_alignment</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Alignment requirements on the image <code>size</code>.</p>
<ul>
<li><code>size.width % size_alignment.width</code> must be 0.</li>
<li><code>size.height % size_alignment.height</code> must be 0.</li>
</ul>
<p>Both <code>size_alignment.width</code> and <code>size_alignment.height</code> must be non-zero
and a power of 2.</p>
<p>Un-set is treated as 1, 1.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.display_rect_alignment">
<td><h3 id="ImageFormatConstraints.display_rect_alignment" class="add-link hide-from-toc">10</h3></td>
            <td><code>display_rect_alignment</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>Alignment requirements on <code>display_rect</code>.</p>
<ul>
<li><code>display_rect.x % display_rect_alignment.width</code> must be 0.</li>
<li><code>display_rect.y % display_rect_alignment.height</code> must be 0.</li>
<li><code>display_rect.width % display_rect_alignment.width</code> must be 0.</li>
<li><code>display_rect.height % display_rect_alignment.height</code> must be 0.</li>
</ul>
<p>Un-set is treated as 1, 1.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.required_min_size">
<td><h3 id="ImageFormatConstraints.required_min_size" class="add-link hide-from-toc">11</h3></td>
            <td><code>required_min_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>These fields can be used to ensure the aggregated constraints have
<code>min_size</code> and <code>max_size</code> such that both <code>required_min_size</code> and
<code>required_max_size</code> (and anything in between that satisfies alignment
requirements) are permitted values of <code>ImageFormat.size</code>.</p>
<p>For example, a producer video decoder doesn't want to constrain the
allowed <code>ImageFormat.size</code>, as a compressed stream can change dimensions
mid-stream, but the producer video decoder needs to ensure that the
aggregated constraints allow for at least the current dimensions of
uncompressed frames at the current position in the stream.</p>
<p>As another example, an initiator that's intending to decode video may
know what the maximum expected size of frames in the stream(s) can be,
so by setting <code>required_max_size</code>, can ensure that the allocated buffers
are large enough to support that max <code>size</code>. In addition on successful
allocation the initiator also knows that the consumer participants are
ok with receiving up to that max <code>size</code>.</p>
<p>It's much more common for a producer or initiator to set these fields
than for a consumer to set these fields.</p>
<p>While <code>min_size</code> and <code>max_size</code> aggregate by effectively taking the
intersection, the <code>required_min_size</code> and <code>required_max_size</code> aggregate
by effectively taking the union.</p>
<p>The <code>min_size</code> is the minimum size that a client is capable of handling.
If any participant sets <code>required_min_size</code> smaller than this,
allocation will fail.</p>
<p>The <code>max_size</code> is the maximum size that a client is capable of handling.
If any participant sets <code>required_max_size</code> larger than this, allocation
will fail.</p>
<p>This field aggregates by taking the min per component, and
required_max_size aggregates by taking the max per component. In
addition the aggregated required_max_size is included in the aggregated
required_max_size_list.</p>
<p>Un-set is treated as 0xFFFFFFFF, 0xFFFFFFFF.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.required_max_size">
<td><h3 id="ImageFormatConstraints.required_max_size" class="add-link hide-from-toc">12</h3></td>
            <td><code>required_max_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p>This field is deprecated. The replacement is required_max_size_list.</p>
<p>See also <code>required_min_size</code> and <code>required_max_size_list</code>. Un-set is
treated as 0, 0.</p>
<p>In the BufferCollectionInfo returned from sysmem, this field has the max
across all participants' required_max_size fields, for width and height
separately. In addition, the allocated buffer is large enough to store
an image that is this max-of-all-widths by max-of-all-heights. This has
the potential to allocate buffers that are larger than necessary, for
example if the participant is trying to make sure the buffer can store
both landscape and portrait images. In contrast, required_max_size_list
allows listing those separately so they can be handled better by the
server. See required_max_size_list and please switch to that field.</p>
<p>When this field is set, the provided size is aggregated by taking max of
across all participants' required_max_size fields, and that aggregated
result is put in this field in the BufferCollectionInfo from the server,
and is also treated as an additional item in the aggregated
required_max_size_list (even if that field is not set by any client).
See required_max_size_list. This behavior is for maintaining backward
compatibility for clients using required_max_size before it was
deprecated, and for overall compatibility with required_max_size_list,
but this behavior is itself deprecated as well. Please switch to only
using required_max_size_list.</p>
<p>Please don't add additional usages of this field.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: 29</span></div>
</td>
        </tr>
        <tr id="ImageFormatConstraints.bytes_per_row_divisor">
<td><h3 id="ImageFormatConstraints.bytes_per_row_divisor" class="add-link hide-from-toc">13</h3></td>
            <td><code>bytes_per_row_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>fuchsia_images2.ImageFormat.bytes_per_row % bytes_per_row_divisor</code> must
be 0. Un-set is treated as 1.</p>
<p>Prefer to use <code>require_bytes_per_row_at_pixel_boundary</code> when the intent
is to ensure that <code>bytes_per_row</code> will be a multiple of the pixel size
in bytes.</p>
<p>Prefer to use <code>size_alignment.width</code> when the intent is to ensure that
the width in pixels is aligned. In contrast, this field can specify that
the "stride in bytes" (byte offset from start of image to start of row n
minus byte offset from start of image to start of row n-1, with result
in bytes) needs to be aligned to the specified number of bytes. For
example, when <code>PixelFormat.BGR24</code> (24 bit color; 3 bytes per pixel) is
used, it's not uncommon for a participant to need each row of pixels to
start at a 4 byte aligned offset from the start of the image, which can
imply some padding bytes at the end of each row of pixels, before the
start of the next row of pixels.</p>
<p>In allocated <code>BufferCollectionInfo</code> settings, sysmem folds in any
format/modifier-required row-byte alignment (<code>ImageFormatSampleAlignment</code>
and <code>ImageFormatRowBytesMinDivisor</code>, as well as
<code>ImageFormatStrideBytesPerWidthPixel</code> when
<code>require_bytes_per_row_at_pixel_boundary</code> is <code>true</code>) via
least-common-multiple, so clients do not need to set
<code>bytes_per_row_divisor</code> solely to match a tiled or block-compressed
modifier's own tile width.</p>
<p>While any value of <code>bytes_per_row_divisor</code> could instead be enforced by
setting <code>size_alignment.width</code> to the least-common-multiple of the
"stride bytes per width pixel" and the stride alignment requirement,
enforcing the stride alignment requirement that way can lead to more
padding than necessary (implying larger buffer than necessary), and can
also result in a "fake" <code>size.width</code> values that other participants
would need to care about; this field exists to avoid that situation.
Instead, the stride alignment requirement in bytes is specified directly
here.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.start_offset_divisor">
<td><h3 id="ImageFormatConstraints.start_offset_divisor" class="add-link hide-from-toc">14</h3></td>
            <td><code>start_offset_divisor</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>vmo_usable_start % start_offset_divisor</code> must be 0. Un-set is treated
as 1.</p>
<p>Producer participants are discouraged from setting non-zero image start
offset (from the buffer base) unless actually required, as not all
participants correctly handle non-zero image start offset.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.pixel_format_and_modifiers">
<td><h3 id="ImageFormatConstraints.pixel_format_and_modifiers" class="add-link hide-from-toc">15</h3></td>
            <td><code>pixel_format_and_modifiers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PixelFormatAndModifier'>PixelFormatAndModifier</a>&gt;:64</code>
            </td>
            <td><p>The (additional) <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#PixelFormatAndModifier'>PixelFormatAndModifier</a>s for which
the following constraints apply.</p>
<p>As a non-limiting example, if a participant only wants to set a single
<code>PixelFormatAndModifier</code> for this
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints'>ImageFormatConstraints</a>, the participant can either
(a) use <code>pixel_format</code> and <code>pixel_format_modifier</code> fields to specify the
fields of the one <code>PixelFormatAndModifier</code> and leave
<code>pixel_format_and_modifiers</code> un-set, or (b) leave <code>pixel_format</code> and
<code>pixel_format_modifier</code> fields un-set and put the one
<code>PixelFormatAndModifier</code> in <code>pixel_format_and_modifiers</code>.</p>
<p>If <code>pixel_format</code> is set, the server will take pixel_format and
pixel_format_modifier fields (un-setting them in the process), pack them
into a <code>PixelFormatAndModifier</code>, and move it into this vector as one
additional entry, with an overall size limit of
<code>MAX_COUNT_PIXEL_FORMAT_AND_MODIFIERS + 1</code>.</p>
<p>After the server moves <code>pixel_format</code>, <code>pixel_format_modifier</code> into one
additional entry in this vector, this vector must not be empty. When the
resulting list has more than 1 item, the entries in this vector are
equivalent to (shorthand for) listing (size) separate
<code>ImageFormatConstraints</code> entries, one per <code>pixel_format_and_modifiers</code>
entry, each with one <code>PixelFormatAndModifier</code>, where all the separate
<code>ImageFormatConstraints</code> entries have the same constraints (compared
field by field, not including <code>pixel_format</code>, <code>pixel_format_modifier</code>,
or <code>pixel_format_and_modifiers</code> fields).</p>
<p>In <code>SetConstraints</code> message, each entry specifies a
<code>PixelFormatAndModifier</code> which is acceptable to the participant
(assuming the following constraints fields are also satisfied).</p>
<p>In the response to <code>WaitForAllBuffersAllocated</code>, this field will be
un-set and the one chosen <code>PixelFormatAndModifier</code> will be indicated
using the <code>pixel_format</code> and <code>pixel_format_modifier</code> fields.</p>
<p>All the <code>PixelFormatAndModifiers</code> in a <code>SetConstraints</code> message from a
participant must be unique across all the entries under
<code>image_format_constraints</code>. If
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat.DO_NOT_CARE'>PixelFormat.DO_NOT_CARE</a> is used in an entry, there
must not be any other entry (considering all the entries under
<code>image_format_constraints</code>) with matching <code>pixel_format_modifier</code>. If
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier.DO_NOT_CARE'>PixelFormatModifier.DO_NOT_CARE</a> is used, there must
not be any other entry (considering all the entries under
<code>image_format_constraints</code>) with matching <code>pixel_format</code>.</p>
<p>A <code>PixelFormatAndModifier</code> value with either
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormat.DO_NOT_CARE'>PixelFormat.DO_NOT_CARE</a> or
<a class='link' href='../fuchsia.images2/'>fuchsia.images2</a>/<a class='link' href='../fuchsia.images2/#PixelFormatModifier.DO_NOT_CARE'>PixelFormatModifier.DO_NOT_CARE</a> (but not both, for
purposes of this example) can be combined with a
<code>PixelFormatAndModifier</code> from a separate participant with the other
field indicating "do not care", resulting in a complete
<code>PixelFormatAndModifier</code> that can succeed allocation. However, at least
for now, it's not permitted for a single participant to specify two
separate <code>PixelFormatAndModifier</code> values which have "do not care" in
different fields. This does not prohibit a single
<code>PixelFormatAndModifier</code> with both <code>PixelFormat.DO_NOT_CARE</code> and
<code>PixelFormatModifier.DO_NOT_CARE</code> (which is only a single
<code>PixelFormatAndModifier</code> value). If a client really needs to specify
some constraints relevant to <code>pixel_format</code>(s) with
<code>pixel_format_modifier</code> <code>DO_NOT_CARE</code>, and other constraints relevant to
<code>pixel_format_modifier</code>(s) with <code>pixel_format</code> <code>DO_NOT_CARE</code>, the client
can do so by duplicating the token and using/driving two separate
participants.</p>
<p>See also <code>pixel_format</code> for more comments relevant to multiple
<code>PixelFormatAndModifier</code>s in a single <code>ImageFormatConstraints</code>.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.require_bytes_per_row_at_pixel_boundary">
<td><h3 id="ImageFormatConstraints.require_bytes_per_row_at_pixel_boundary" class="add-link hide-from-toc">16</h3></td>
            <td><code>require_bytes_per_row_at_pixel_boundary</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Iff set and true, bytes_per_row_divisor in the resulting
ImageFormatConstraints is guaranteed to be a value which requires
bytes_per_row to be an integral number of pixels. This can result in
more padding at the end of each row than when this field is not set to
true, but ensures that the stride can be expressed as an integral number
of pixels.</p>
<p>For example, if the chosen <code>PixelFormat</code> is <code>B8G8R8</code>, if this field is
set to true, the resulting bytes_per_row_divisor will be a multiple of
3. In this example, if another participant sets <code>bytes_per_row_divisor</code>
to 4, the resulting <code>bytes_per_row_divisor</code> will be a multiple of 12.</p>
</td>
        </tr>
        <tr id="ImageFormatConstraints.is_alpha_present">
<td><h3 id="ImageFormatConstraints.is_alpha_present" class="add-link hide-from-toc">17</h3></td>
            <td><code>is_alpha_present</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If unset, any A channel of any format in this ImageFormatConstraints is
is ignored or not ignored according to semantics conveyed out of band.</p>
<p>If set to false, the A channel of any format in this
ImageFormatConstraints is arbitrary values that don't mean anything.
Producers don't need to ensure any particular values in the A channel
and consumers should ignore the A channel. This is the same thing as
calling the 'A' channel 'X' instead.</p>
<p>If set to true, the A channel of any format in this
ImageFormatConstraints is set to meaningful values. A producer should
fill out the A values, and a consumer should pay attention to the A
values as appropriate.</p>
<p>If set values of this field don't match for the same pixel format and
modifier, that format and modifier will be eliminated from
consideration.</p>
<p>A participant that knows that the semantics of the A channel are
conveyed via out of band means can leave this field un-set, even if the
out of band means is already known to specify alpha present or not
present, but in this situation it's also ok to fill out this field for
informational / debugging purposes.</p>
<p>If no participant sets this field, the default is un-set.</p>
<p>If the format chosen for allocation doesn't have an A channel, this
field will be un-set in the allocation result.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="ImageFormatConstraints.required_max_size_list">
<td><h3 id="ImageFormatConstraints.required_max_size_list" class="add-link hide-from-toc">18</h3></td>
            <td><code>required_max_size_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a>&gt;:64</code>
            </td>
            <td><p>If an entry in this list has width or height greater than max_size width
or height respectively (evaluated both before and again after
aggregation), allocation will fail.</p>
<p>This field aggregates by appending the entries to an overall list, or in
other words, this field does not aggregate; all entries from all
participants must be satisfied by the allocated buffer(s) or the
allocation will fail. This lack of aggregation is to avoid
larger-than-necessary buffers if one participant specifies a large width
and small height and another participant specifies a small width and
large height, or more likely, if a single participant specifies those
two entries (for example). In that case, the buffer's
<code>BufferMemorySettings.size_bytes</code> needs to be large enough to store the
larger (in bytes) of the specified sizes (given available ranges of
other ImageFormatConstraints), but not the max width and max height
across all specified sizes used as the width and height of a single
image.</p>
<p>Under the resulting <code>BufferCollectionInfo</code>, <code>max_size</code> is the max
allowed value for each dimension separately, but this does not imply
that an image of max_size can fit in the buffer (typically won't). In
contrast, any image that's no bigger than an entry in the returned
<code>required_max_size_list</code> will fit in the buffer. The returned list will
have redundant entries removed, so a client's entry may not be present
if another entry covers the client's entry; this also removes any
duplicates. The correct way to check if an image will fit is to check
that <code>ImageFormatImageSize()</code> is less than or equal to
<code>BufferMemorySettings.size_bytes</code>.</p>
<p>Until <code>required_max_size</code> is removed, the returned
<code>required_max_size_list</code> will, if any participants specified
<code>required_max_size</code>, ensure that the aggregated (using max width and max
height) <code>required_max_size</code> will fit in the allocated buffer. This does
not imply that there will necessarily be an entry that indicates this
specific aggregated <code>required_max_size</code>, as that entry can be removed if
it's covered by another entry.</p>
<p>In contrast to <code>max_size</code>, an entry can be added to
<code>required_max_size_list</code> to ensure the buffer actually has the capacity
to store an image that has both width and height less than or equal to
the entry's width and height respectively. See
<code>BufferMemorySettings.size_bytes</code> for more on what "capacity" means
here.</p>
<p>A typical usage of more than one entry in this list would be specifying
that each buffer needs to be able to store up to a given portrait size
and also up to a given landscape size. In general, more than one entry
makes sense if the participant needs to ensure that the buffer can be
used to store images of a few different aspect ratios at up to the
listed size per aspect ratio. In the response from the server, redundant
entries are removed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="ImageFormatConstraints.pad_for_block_size">
<td><h3 id="ImageFormatConstraints.pad_for_block_size" class="add-link hide-from-toc">19</h3></td>
            <td><code>pad_for_block_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#SizeU'>SizeU</a></code>
            </td>
            <td><p><code>pad_for_block_size</code> ensures that a participant will be able to access
pixel data in blocks of the specified size, even for the lower right
pixel whose access block can extend beyond that pixel, sometimes
requiring more page(s) in the VMO to avoid access fault or out-of-bounds
DMA. The extra "pixel" data of blocks on the right and bottom will not
overlap with any other pixel (or "pixel") data.</p>
<p>At least for now this field is only accepted for linear single-plane
formats. This corresponds to <code>PixelFormatModifier.Linear</code> and
<code>ImageFormatPlaneByteOffset</code> returning false when plane is 1.</p>
<p>This field being set is not accepted if the ImageFormatConstraints has
PixelFormat.DO_NOT_CARE or PixelFormatModifier.DO_NOT_CARE.</p>
<p>For linear single-plane formats, we don't need to force size_alignment
to be the access block size, as (a) there's no intent by any participant
to actually store more (valid) pixels in the buffer, and (b) no other
non-block-accessing participant needs to know about block access by a
different participant to correctly locate the data of any pixel. The
accesses by the block-accessing participant just need to remain within
the VMO, so that all accesses remain within the VMO's pages.</p>
<p>This field ensures the VMO size is sufficient to store the lower right
"pixel" of the lower right block, but by design, that "pixel" data is
not necessarily within <code>BufferMemorySettings.size_bytes</code>. Participants
specifying <code>pad_for_block_size</code> are allowed to access beyond
<code>BufferMemorySettings.size_bytes</code>. Block access per <code>pad_for_block_size</code>
will automatically be within the VMO sze (but participants may check as
well of course).</p>
<p>For a motivating example, see the top of pad_for_block_size_test.cc.</p>
<p>If setting <code>pad_for_block_size.height</code> to a value greater than 1, the
same participant must (enforced) set a <code>max_size.width</code> less than
0xFFFFFFFF (preferably no more than a small multiple of the expected
actual max width). This helps in controlling the space overhead incurred
by the participant's use of blocks. If not burdensome, any of the
following can also help:</p>
<ul>
<li><code>min_size.height</code> - any participant setting a value greater than 1</li>
<li><code>size_alignment.height</code> - any participant setting to a value greater
than 1</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
        <tr id="ImageFormatConstraints.pad_beyond_image_size_bytes">
<td><h3 id="ImageFormatConstraints.pad_beyond_image_size_bytes" class="add-link hide-from-toc">20</h3></td>
            <td><code>pad_beyond_image_size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>pad_beyond_image_size_bytes ensures that there will be at least this
many bytes in the VMO beyond the image size. Some SW video codecs need
this for performance reasons.</p>
<p>Some video decoders and encoders can require that a few more bytes be
safe to access beyond the image's size as calculated by
ImageFormatImageSize. This can sometimes require an additional page to
be allocated. The padding specified by this field starts at byte 0 of
the row beyond the last image row.</p>
<p>This semantic is chosen because (a) it makes some video decoders used in
ffmpeg happy (needs 16 bytes fully after the image as a run-out zone),
and (b) it can serve as a not-particularly-wastful way to avoid adding
pad_beyond_last_pixel_bytes as well, because this padding always starts
at or beyond where that padding would without wasting more than
bytes_per_row - pixel_stride_in_bytes &#42; width which is very unlikely to
result in wasting more than 1 page (and won't typically waste any
pages).</p>
<p>If the participant needs extra bytes beyond the image size to accomodate
performance optimization(s), the number of extra bytes needed goes here.
Do <em>not</em> store valid pixels or metadata in these bytes; some or all of
these bytes may be the same bytes requested via other participant's
pad_&#42; constraints.</p>
<p>Do not write to these bytes outside time intervals during which
writing to pixel data is permitted.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 30</span></div>
</td>
        </tr>
</table>

### NodeAttachNodeTrackingRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeAttachNodeTrackingRequest data-text="NodeAttachNodeTrackingRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=534)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeAttachNodeTrackingRequest.server_end">
<td><h3 id="NodeAttachNodeTrackingRequest.server_end" class="add-link hide-from-toc">1</h3></td>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>This field must be set. This evenpair end will be closed after the
<code>Node</code> is closed or failed and the node's buffer counts are no
longer in effect in the logical buffer collection.</p>
</td>
        </tr>
</table>

### NodeIsAlternateForRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeIsAlternateForRequest data-text="NodeIsAlternateForRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=382)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeIsAlternateForRequest.node_ref">
<td><h3 id="NodeIsAlternateForRequest.node_ref" class="add-link hide-from-toc">1</h3></td>
            <td><code>node_ref</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeOptInToConstraintsOplockRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeOptInToConstraintsOplockRequest data-text="NodeOptInToConstraintsOplockRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=584)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeOptInToConstraintsOplockRequest.server_end">
<td><h3 id="NodeOptInToConstraintsOplockRequest.server_end" class="add-link hide-from-toc">1</h3></td>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>This field must be set. An eventpair peer held by sysmem while the
associated oplock(s) remain valid; closing all handles to the
participant's peer signals <code>ZX_EVENTPAIR_PEER_CLOSED</code> to revoke
those oplocks. Must include <code>ZX_RIGHT_WAIT</code> (the sender also needs
<code>ZX_RIGHT_TRANSFER</code> to transmit the handle).</p>
</td>
        </tr>
</table>

### NodeSetDebugClientInfoRequest  {#NodeSetDebugClientInfoRequest data-text="NodeSetDebugClientInfoRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=250)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeSetDebugClientInfoRequest.name">
<td><h3 id="NodeSetDebugClientInfoRequest.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeSetDebugClientInfoRequest.id">
<td><h3 id="NodeSetDebugClientInfoRequest.id" class="add-link hide-from-toc">2</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeSetDebugTimeoutLogDeadlineRequest  {#NodeSetDebugTimeoutLogDeadlineRequest data-text="NodeSetDebugTimeoutLogDeadlineRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=269)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeSetDebugTimeoutLogDeadlineRequest.deadline">
<td><h3 id="NodeSetDebugTimeoutLogDeadlineRequest.deadline" class="add-link hide-from-toc">1</h3></td>
            <td><code>deadline</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td></td>
        </tr>
</table>

### NodeSetNameRequest  {#NodeSetNameRequest data-text="NodeSetNameRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=216)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeSetNameRequest.priority">
<td><h3 id="NodeSetNameRequest.priority" class="add-link hide-from-toc">1</h3></td>
            <td><code>priority</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="NodeSetNameRequest.name">
<td><h3 id="NodeSetNameRequest.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td></td>
        </tr>
</table>

### NodeSetWeakOkRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#NodeSetWeakOkRequest data-text="NodeSetWeakOkRequest"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=506)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="NodeSetWeakOkRequest.for_child_nodes_also">
<td><h3 id="NodeSetWeakOkRequest.for_child_nodes_also" class="add-link hide-from-toc">1</h3></td>
            <td><code>for_child_nodes_also</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_GetBufferCollectionId_Response  {#Node_GetBufferCollectionId_Response data-text="Node_GetBufferCollectionId_Response"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=417)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_GetBufferCollectionId_Response.buffer_collection_id">
<td><h3 id="Node_GetBufferCollectionId_Response.buffer_collection_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer_collection_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_GetNodeRef_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Node_GetNodeRef_Response data-text="Node_GetNodeRef_Response"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=317)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_GetNodeRef_Response.node_ref">
<td><h3 id="Node_GetNodeRef_Response.node_ref" class="add-link hide-from-toc">1</h3></td>
            <td><code>node_ref</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_IsAlternateFor_Response  {#Node_IsAlternateFor_Response data-text="Node_IsAlternateFor_Response"}


*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=384)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_IsAlternateFor_Response.is_alternate">
<td><h3 id="Node_IsAlternateFor_Response.is_alternate" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_alternate</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureHeapAndRange  {#SecureHeapAndRange data-text="SecureHeapAndRange"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=318)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureHeapAndRange.heap">
<td><h3 id="SecureHeapAndRange.heap" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap</code></td>
            <td>
                <code><a class='link' href='#Heap'>Heap</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureHeapAndRange.range">
<td><h3 id="SecureHeapAndRange.range" class="add-link hide-from-toc">2</h3></td>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#SecureHeapRange'>SecureHeapRange</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureHeapAndRangeModification  {#SecureHeapAndRangeModification data-text="SecureHeapAndRangeModification"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=324)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureHeapAndRangeModification.heap">
<td><h3 id="SecureHeapAndRangeModification.heap" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap</code></td>
            <td>
                <code><a class='link' href='#Heap'>Heap</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureHeapAndRangeModification.old_range">
<td><h3 id="SecureHeapAndRangeModification.old_range" class="add-link hide-from-toc">2</h3></td>
            <td><code>old_range</code></td>
            <td>
                <code><a class='link' href='#SecureHeapRange'>SecureHeapRange</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureHeapAndRangeModification.new_range">
<td><h3 id="SecureHeapAndRangeModification.new_range" class="add-link hide-from-toc">3</h3></td>
            <td><code>new_range</code></td>
            <td>
                <code><a class='link' href='#SecureHeapRange'>SecureHeapRange</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureHeapAndRanges  {#SecureHeapAndRanges data-text="SecureHeapAndRanges"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=306)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureHeapAndRanges.heap">
<td><h3 id="SecureHeapAndRanges.heap" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap</code></td>
            <td>
                <code><a class='link' href='#Heap'>Heap</a></code>
            </td>
            <td><p>This is which secure/protected heap.</p>
</td>
        </tr>
        <tr id="SecureHeapAndRanges.ranges">
<td><h3 id="SecureHeapAndRanges.ranges" class="add-link hide-from-toc">2</h3></td>
            <td><code>ranges</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SecureHeapRange'>SecureHeapRange</a>&gt;:128</code>
            </td>
            <td><p>The list of physical ranges.  This list must be sorted by
physical_address (lower first), and must not have any overlapping
ranges.  Ranges that are directly adjacent are allowed (not
overlapping).</p>
</td>
        </tr>
</table>

### SecureHeapProperties  {#SecureHeapProperties data-text="SecureHeapProperties"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=245)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureHeapProperties.heap">
<td><h3 id="SecureHeapProperties.heap" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap</code></td>
            <td>
                <code><a class='link' href='#Heap'>Heap</a></code>
            </td>
            <td><p>The Heap is repeated here for convenience.</p>
</td>
        </tr>
        <tr id="SecureHeapProperties.dynamic_protection_ranges">
<td><h3 id="SecureHeapProperties.dynamic_protection_ranges" class="add-link hide-from-toc">2</h3></td>
            <td><code>dynamic_protection_ranges</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, more than one call to SetPhysicalSecureHeap() for the same
heap is allowed.  If false, only one SetPhyscialSecureHeap() call is
allowed, and no calls to DeleteSecureHeapPhysicalRange() or
ModifySecureHeapPhysicalRange() are allowed.  Even when this is false,
the SecureMem server (driver) is still responsible for de-protecting
just before warm reboot if protected ranges would not otherwise be
cleaned up during a warm reboot.</p>
</td>
        </tr>
        <tr id="SecureHeapProperties.protected_range_granularity">
<td><h3 id="SecureHeapProperties.protected_range_granularity" class="add-link hide-from-toc">3</h3></td>
            <td><code>protected_range_granularity</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The granularity of protection ranges.  If the granularity of start is
different than granularity of end or length, then this is the max
granularity value among those values.</p>
<p>This must be a power of 2.  The client must not request ranges that
specify smaller granularity.</p>
<p>This must be at least zx_system_page_size() even if the HW can do
smaller granularity.</p>
</td>
        </tr>
        <tr id="SecureHeapProperties.max_protected_range_count">
<td><h3 id="SecureHeapProperties.max_protected_range_count" class="add-link hide-from-toc">4</h3></td>
            <td><code>max_protected_range_count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The SecureMem server should not count reserved ranges that the SecureMem
server uses internally to get from range set A to range set B, if the
SecureMem server needs to do any emulation of that sort.  Normally such
emulation by the SecureMem server is unnecessary.  If any ranges are
reserved by the SecureMem server, those reserved ranges are not
available for use by the SecureMem client.</p>
<p>If the number of ranges is limited only by available memory, it's ok for
the SecureMem server to report 0xFFFFFFFFFFFFFFFF for this value.  The
field must still be set.  As usual, the SecureMem server should ensure
that SetPhysicalSecureHeapRanges() succeeds or fails atomically (either
fully updates or rolls back before completing).</p>
</td>
        </tr>
        <tr id="SecureHeapProperties.is_mod_protected_range_available">
<td><h3 id="SecureHeapProperties.is_mod_protected_range_available" class="add-link hide-from-toc">5</h3></td>
            <td><code>is_mod_protected_range_available</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Iff true, ModifySecureHeapPhysicalRange() is implemented.  Calling
ModifySecureHeapPhysicalRange() when is_mod_protected_range_available
is false is prohibited.  Don't attempt to detect availability of
ModifySecureHeapPhysicalRange() by calling it to see if it fails; it
may ZX_PANIC().</p>
</td>
        </tr>
</table>

### SecureHeapRange  {#SecureHeapRange data-text="SecureHeapRange"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=297)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureHeapRange.physical_address">
<td><h3 id="SecureHeapRange.physical_address" class="add-link hide-from-toc">1</h3></td>
            <td><code>physical_address</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Must be aligned to at least heap_range_granularity.</p>
</td>
        </tr>
        <tr id="SecureHeapRange.size_bytes">
<td><h3 id="SecureHeapRange.size_bytes" class="add-link hide-from-toc">2</h3></td>
            <td><code>size_bytes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Must be aligned to at least heap_range_granularity.</p>
</td>
        </tr>
</table>

### SecureMemAddSecureHeapPhysicalRangeRequest  {#SecureMemAddSecureHeapPhysicalRangeRequest data-text="SecureMemAddSecureHeapPhysicalRangeRequest"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=123)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMemAddSecureHeapPhysicalRangeRequest.heap_range">
<td><h3 id="SecureMemAddSecureHeapPhysicalRangeRequest.heap_range" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap_range</code></td>
            <td>
                <code><a class='link' href='#SecureHeapAndRange'>SecureHeapAndRange</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMemDeleteSecureHeapPhysicalRangeRequest  {#SecureMemDeleteSecureHeapPhysicalRangeRequest data-text="SecureMemDeleteSecureHeapPhysicalRangeRequest"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=165)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMemDeleteSecureHeapPhysicalRangeRequest.heap_range">
<td><h3 id="SecureMemDeleteSecureHeapPhysicalRangeRequest.heap_range" class="add-link hide-from-toc">1</h3></td>
            <td><code>heap_range</code></td>
            <td>
                <code><a class='link' href='#SecureHeapAndRange'>SecureHeapAndRange</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMemGetPhysicalSecureHeapPropertiesRequest  {#SecureMemGetPhysicalSecureHeapPropertiesRequest data-text="SecureMemGetPhysicalSecureHeapPropertiesRequest"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=83)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMemGetPhysicalSecureHeapPropertiesRequest.entire_heap">
<td><h3 id="SecureMemGetPhysicalSecureHeapPropertiesRequest.entire_heap" class="add-link hide-from-toc">1</h3></td>
            <td><code>entire_heap</code></td>
            <td>
                <code><a class='link' href='#SecureHeapAndRange'>SecureHeapAndRange</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMemModifySecureHeapPhysicalRangeRequest  {#SecureMemModifySecureHeapPhysicalRangeRequest data-text="SecureMemModifySecureHeapPhysicalRangeRequest"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=210)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMemModifySecureHeapPhysicalRangeRequest.range_modification">
<td><h3 id="SecureMemModifySecureHeapPhysicalRangeRequest.range_modification" class="add-link hide-from-toc">1</h3></td>
            <td><code>range_modification</code></td>
            <td>
                <code><a class='link' href='#SecureHeapAndRangeModification'>SecureHeapAndRangeModification</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMemZeroSubRangeRequest  {#SecureMemZeroSubRangeRequest data-text="SecureMemZeroSubRangeRequest"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=238)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMemZeroSubRangeRequest.is_covering_range_explicit">
<td><h3 id="SecureMemZeroSubRangeRequest.is_covering_range_explicit" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_covering_range_explicit</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMemZeroSubRangeRequest.heap_range">
<td><h3 id="SecureMemZeroSubRangeRequest.heap_range" class="add-link hide-from-toc">2</h3></td>
            <td><code>heap_range</code></td>
            <td>
                <code><a class='link' href='#SecureHeapAndRange'>SecureHeapAndRange</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_GetDynamicSecureHeaps_Response  {#SecureMem_GetDynamicSecureHeaps_Response data-text="SecureMem_GetDynamicSecureHeaps_Response"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=64)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_GetDynamicSecureHeaps_Response.heaps">
<td><h3 id="SecureMem_GetDynamicSecureHeaps_Response.heaps" class="add-link hide-from-toc">1</h3></td>
            <td><code>heaps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DynamicSecureHeap'>DynamicSecureHeap</a>&gt;:32</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_GetPhysicalSecureHeapProperties_Response  {#SecureMem_GetPhysicalSecureHeapProperties_Response data-text="SecureMem_GetPhysicalSecureHeapProperties_Response"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=85)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_GetPhysicalSecureHeapProperties_Response.properties">
<td><h3 id="SecureMem_GetPhysicalSecureHeapProperties_Response.properties" class="add-link hide-from-toc">1</h3></td>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#SecureHeapProperties'>SecureHeapProperties</a></code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_GetPhysicalSecureHeaps_Response  {#SecureMem_GetPhysicalSecureHeaps_Response data-text="SecureMem_GetPhysicalSecureHeaps_Response"}


*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=48)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_GetPhysicalSecureHeaps_Response.heaps">
<td><h3 id="SecureMem_GetPhysicalSecureHeaps_Response.heaps" class="add-link hide-from-toc">1</h3></td>
            <td><code>heaps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SecureHeapAndRanges'>SecureHeapAndRanges</a>&gt;:32</code>
            </td>
            <td></td>
        </tr>
</table>

### SingleBufferSettings  {#SingleBufferSettings data-text="SingleBufferSettings"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=130)*
<p>These settings and constraints apply to all the buffers in the collection.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SingleBufferSettings.buffer_settings">
<td><h3 id="SingleBufferSettings.buffer_settings" class="add-link hide-from-toc">1</h3></td>
            <td><code>buffer_settings</code></td>
            <td>
                <code><a class='link' href='#BufferMemorySettings'>BufferMemorySettings</a></code>
            </td>
            <td><p>This field will always be set by sysmem.</p>
</td>
        </tr>
        <tr id="SingleBufferSettings.image_format_constraints">
<td><h3 id="SingleBufferSettings.image_format_constraints" class="add-link hide-from-toc">2</h3></td>
            <td><code>image_format_constraints</code></td>
            <td>
                <code><a class='link' href='#ImageFormatConstraints'>ImageFormatConstraints</a></code>
            </td>
            <td><p>Buffers holding data that is not uncompressed image data will not have
this field set.  Buffers holding data that is uncompressed image data
<em>may</em> have this field set.</p>
<p>At least for now, changing the PixelFormat requires re-allocating
buffers.</p>
<p>If un-set, there are no image format constraints.</p>
</td>
        </tr>
</table>

### VmoBuffer [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoBuffer data-text="VmoBuffer"}


*Defined in [fuchsia.sysmem2/results.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=9)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VmoBuffer.vmo">
<td><h3 id="VmoBuffer.vmo" class="add-link hide-from-toc">1</h3></td>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p><code>vmo</code> can be un-set if a participant has only
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferUsage.none'>BufferUsage.none</a> set to <code>NONE_USAGE</code> (explicitly or
implicitly by <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollection.SetConstraints'>BufferCollection.SetConstraints</a>
without <code>constraints</code> set).</p>
</td>
        </tr>
        <tr id="VmoBuffer.vmo_usable_start">
<td><h3 id="VmoBuffer.vmo_usable_start" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmo_usable_start</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset within the VMO of the first usable byte. Must be &lt; the VMO's size
in bytes, and leave sufficient room for BufferMemorySettings.size_bytes
before the end of the VMO.</p>
<p>Currently sysmem will always set this field to 0, and in future, sysmem
won't set this field to a non-zero value unless all participants have
explicitly indicated support for non-zero vmo_usable_start (this
mechanism does not exist as of this comment). A participant that hasn't
explicitly indicated support for non-zero vmo_usable_start (all current
clients) should implicitly assume this field is set to 0 without
actually checking this field.</p>
</td>
        </tr>
        <tr id="VmoBuffer.close_weak_asap">
<td><h3 id="VmoBuffer.close_weak_asap" class="add-link hide-from-toc">3</h3></td>
            <td><code>close_weak_asap</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>This field is set iff <code>vmo</code> is a sysmem weak VMO handle.</p>
<p>If the client sent <code>SetWeakOk</code>, the client must keep <code>close_weak_asap</code>
around for as long as <code>vmo</code>, and must notice <code>ZX_EVENTPAIR_PEER_CLOSED</code>.
If that signal occurs, the client must close <code>vmo</code> asap.</p>
<p>If the <code>vmo</code> is a sysmem weak VMO handle but the client didn't send
<code>SetWeakOk</code>, this means that a holder of a parent node sent <code>SetWeakOk</code>
with <code>for_child_nodes_also</code> true, and the owner of that parent node is
responsible for paying attention to <code>close_weak_asap</code> and informing
child token participants to close handles. In this case the participant
that never sent <code>SetWeakOk</code> is allowed to retain and/or pay attention to
<code>close_weak_asap</code> (to close the handle faster, or for other reasons such
as diagnosing overall buffer cleanup timing), but is not required to
retain or pay attention to <code>close_weak_asap</code>.</p>
<p>If sysmem closing the sysmem end of <code>close_weak_asap</code> does not result in
quick closure of all sysmem weak VMO handles to the buffer, that's
considered a VMO leak, and in that case sysmem will eventually complain
loudly via syslog (currently 5s later).</p>
</td>
        </tr>
</table>


## **UNIONS**

### Allocator_GetVmoInfo_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Allocator_GetVmoInfo_Result data-text="Allocator_GetVmoInfo_Result"}
*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=331)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Allocator_GetVmoInfo_Result.response">
<td><h3 id="Allocator_GetVmoInfo_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Allocator_GetVmoInfo_Response'>Allocator_GetVmoInfo_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Result.err">
<td><h3 id="Allocator_GetVmoInfo_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Allocator_GetVmoInfo_Result.framework_err">
<td><h3 id="Allocator_GetVmoInfo_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Allocator_ValidateBufferCollectionToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Allocator_ValidateBufferCollectionToken_Result data-text="Allocator_ValidateBufferCollectionToken_Result"}
*Defined in [fuchsia.sysmem2/allocator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/allocator.fidl;l=138)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Allocator_ValidateBufferCollectionToken_Result.response">
<td><h3 id="Allocator_ValidateBufferCollectionToken_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Allocator_ValidateBufferCollectionToken_Response'>Allocator_ValidateBufferCollectionToken_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Allocator_ValidateBufferCollectionToken_Result.framework_err">
<td><h3 id="Allocator_ValidateBufferCollectionToken_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionTokenGroup_CreateChildrenSync_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionTokenGroup_CreateChildrenSync_Result data-text="BufferCollectionTokenGroup_CreateChildrenSync_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1404)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionTokenGroup_CreateChildrenSync_Result.response">
<td><h3 id="BufferCollectionTokenGroup_CreateChildrenSync_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionTokenGroup_CreateChildrenSync_Response'>BufferCollectionTokenGroup_CreateChildrenSync_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollectionTokenGroup_CreateChildrenSync_Result.framework_err">
<td><h3 id="BufferCollectionTokenGroup_CreateChildrenSync_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollectionToken_DuplicateSync_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollectionToken_DuplicateSync_Result data-text="BufferCollectionToken_DuplicateSync_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=655)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollectionToken_DuplicateSync_Result.response">
<td><h3 id="BufferCollectionToken_DuplicateSync_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BufferCollectionToken_DuplicateSync_Response'>BufferCollectionToken_DuplicateSync_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollectionToken_DuplicateSync_Result.framework_err">
<td><h3 id="BufferCollectionToken_DuplicateSync_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollection_CheckAllBuffersAllocated_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#BufferCollection_CheckAllBuffersAllocated_Result data-text="BufferCollection_CheckAllBuffersAllocated_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=1013)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollection_CheckAllBuffersAllocated_Result.response">
<td><h3 id="BufferCollection_CheckAllBuffersAllocated_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BufferCollection_CheckAllBuffersAllocated_Response'>BufferCollection_CheckAllBuffersAllocated_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollection_CheckAllBuffersAllocated_Result.err">
<td><h3 id="BufferCollection_CheckAllBuffersAllocated_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollection_CheckAllBuffersAllocated_Result.framework_err">
<td><h3 id="BufferCollection_CheckAllBuffersAllocated_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### BufferCollection_WaitForAllBuffersAllocated_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#BufferCollection_WaitForAllBuffersAllocated_Result data-text="BufferCollection_WaitForAllBuffersAllocated_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=997)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="BufferCollection_WaitForAllBuffersAllocated_Result.response">
<td><h3 id="BufferCollection_WaitForAllBuffersAllocated_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#BufferCollection_WaitForAllBuffersAllocated_Response'>BufferCollection_WaitForAllBuffersAllocated_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollection_WaitForAllBuffersAllocated_Result.err">
<td><h3 id="BufferCollection_WaitForAllBuffersAllocated_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="BufferCollection_WaitForAllBuffersAllocated_Result.framework_err">
<td><h3 id="BufferCollection_WaitForAllBuffersAllocated_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ConstraintsOplock_Sync_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ConstraintsOplock_Sync_Result data-text="ConstraintsOplock_Sync_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=86)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ConstraintsOplock_Sync_Result.response">
<td><h3 id="ConstraintsOplock_Sync_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ConstraintsOplock_Sync_Response'>ConstraintsOplock_Sync_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConstraintsOplock_Sync_Result.framework_err">
<td><h3 id="ConstraintsOplock_Sync_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_GetBufferCollectionId_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node_GetBufferCollectionId_Result data-text="Node_GetBufferCollectionId_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=417)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_GetBufferCollectionId_Result.response">
<td><h3 id="Node_GetBufferCollectionId_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_GetBufferCollectionId_Response'>Node_GetBufferCollectionId_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_GetBufferCollectionId_Result.framework_err">
<td><h3 id="Node_GetBufferCollectionId_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_GetNodeRef_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Node_GetNodeRef_Result data-text="Node_GetNodeRef_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=317)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_GetNodeRef_Result.response">
<td><h3 id="Node_GetNodeRef_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_GetNodeRef_Response'>Node_GetNodeRef_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_GetNodeRef_Result.framework_err">
<td><h3 id="Node_GetNodeRef_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_IsAlternateFor_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node_IsAlternateFor_Result data-text="Node_IsAlternateFor_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=384)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_IsAlternateFor_Result.response">
<td><h3 id="Node_IsAlternateFor_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_IsAlternateFor_Response'>Node_IsAlternateFor_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_IsAlternateFor_Result.err">
<td><h3 id="Node_IsAlternateFor_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_IsAlternateFor_Result.framework_err">
<td><h3 id="Node_IsAlternateFor_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Node_Sync_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Node_Sync_Result data-text="Node_Sync_Result"}
*Defined in [fuchsia.sysmem2/collection.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=132)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Node_Sync_Result.response">
<td><h3 id="Node_Sync_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Node_Sync_Response'>Node_Sync_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Node_Sync_Result.framework_err">
<td><h3 id="Node_Sync_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_AddSecureHeapPhysicalRange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureMem_AddSecureHeapPhysicalRange_Result data-text="SecureMem_AddSecureHeapPhysicalRange_Result"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=125)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_AddSecureHeapPhysicalRange_Result.response">
<td><h3 id="SecureMem_AddSecureHeapPhysicalRange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureMem_AddSecureHeapPhysicalRange_Response'>SecureMem_AddSecureHeapPhysicalRange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_AddSecureHeapPhysicalRange_Result.err">
<td><h3 id="SecureMem_AddSecureHeapPhysicalRange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_AddSecureHeapPhysicalRange_Result.framework_err">
<td><h3 id="SecureMem_AddSecureHeapPhysicalRange_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_DeleteSecureHeapPhysicalRange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureMem_DeleteSecureHeapPhysicalRange_Result data-text="SecureMem_DeleteSecureHeapPhysicalRange_Result"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=167)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_DeleteSecureHeapPhysicalRange_Result.response">
<td><h3 id="SecureMem_DeleteSecureHeapPhysicalRange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureMem_DeleteSecureHeapPhysicalRange_Response'>SecureMem_DeleteSecureHeapPhysicalRange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_DeleteSecureHeapPhysicalRange_Result.err">
<td><h3 id="SecureMem_DeleteSecureHeapPhysicalRange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_DeleteSecureHeapPhysicalRange_Result.framework_err">
<td><h3 id="SecureMem_DeleteSecureHeapPhysicalRange_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_GetDynamicSecureHeaps_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureMem_GetDynamicSecureHeaps_Result data-text="SecureMem_GetDynamicSecureHeaps_Result"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=64)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_GetDynamicSecureHeaps_Result.response">
<td><h3 id="SecureMem_GetDynamicSecureHeaps_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureMem_GetDynamicSecureHeaps_Response'>SecureMem_GetDynamicSecureHeaps_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_GetDynamicSecureHeaps_Result.err">
<td><h3 id="SecureMem_GetDynamicSecureHeaps_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_GetDynamicSecureHeaps_Result.framework_err">
<td><h3 id="SecureMem_GetDynamicSecureHeaps_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_GetPhysicalSecureHeapProperties_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureMem_GetPhysicalSecureHeapProperties_Result data-text="SecureMem_GetPhysicalSecureHeapProperties_Result"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=85)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_GetPhysicalSecureHeapProperties_Result.response">
<td><h3 id="SecureMem_GetPhysicalSecureHeapProperties_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureMem_GetPhysicalSecureHeapProperties_Response'>SecureMem_GetPhysicalSecureHeapProperties_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_GetPhysicalSecureHeapProperties_Result.err">
<td><h3 id="SecureMem_GetPhysicalSecureHeapProperties_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_GetPhysicalSecureHeapProperties_Result.framework_err">
<td><h3 id="SecureMem_GetPhysicalSecureHeapProperties_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_GetPhysicalSecureHeaps_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureMem_GetPhysicalSecureHeaps_Result data-text="SecureMem_GetPhysicalSecureHeaps_Result"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=48)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_GetPhysicalSecureHeaps_Result.response">
<td><h3 id="SecureMem_GetPhysicalSecureHeaps_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureMem_GetPhysicalSecureHeaps_Response'>SecureMem_GetPhysicalSecureHeaps_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_GetPhysicalSecureHeaps_Result.err">
<td><h3 id="SecureMem_GetPhysicalSecureHeaps_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_GetPhysicalSecureHeaps_Result.framework_err">
<td><h3 id="SecureMem_GetPhysicalSecureHeaps_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_ModifySecureHeapPhysicalRange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureMem_ModifySecureHeapPhysicalRange_Result data-text="SecureMem_ModifySecureHeapPhysicalRange_Result"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=212)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_ModifySecureHeapPhysicalRange_Result.response">
<td><h3 id="SecureMem_ModifySecureHeapPhysicalRange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureMem_ModifySecureHeapPhysicalRange_Response'>SecureMem_ModifySecureHeapPhysicalRange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_ModifySecureHeapPhysicalRange_Result.err">
<td><h3 id="SecureMem_ModifySecureHeapPhysicalRange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_ModifySecureHeapPhysicalRange_Result.framework_err">
<td><h3 id="SecureMem_ModifySecureHeapPhysicalRange_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### SecureMem_ZeroSubRange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#SecureMem_ZeroSubRange_Result data-text="SecureMem_ZeroSubRange_Result"}
*Defined in [fuchsia.sysmem2/secure_mem.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=241)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="SecureMem_ZeroSubRange_Result.response">
<td><h3 id="SecureMem_ZeroSubRange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SecureMem_ZeroSubRange_Response'>SecureMem_ZeroSubRange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_ZeroSubRange_Result.err">
<td><h3 id="SecureMem_ZeroSubRange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="SecureMem_ZeroSubRange_Result.framework_err">
<td><h3 id="SecureMem_ZeroSubRange_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CPU_USAGE_READ">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=50">CPU_USAGE_READ</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="CPU_USAGE_READ_OFTEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=52">CPU_USAGE_READ_OFTEN</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="CPU_USAGE_WRITE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=54">CPU_USAGE_WRITE</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="CPU_USAGE_WRITE_OFTEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=56">CPU_USAGE_WRITE_OFTEN</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="DISPLAY_USAGE_CURSOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=102">DISPLAY_USAGE_CURSOR</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="DISPLAY_USAGE_LAYER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=100">DISPLAY_USAGE_LAYER</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_CLIENT_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=28">MAX_CLIENT_NAME_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>int32</code></td>
            <td><p>The max length in bytes of the <code>name</code> request field in
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Allocator.SetDebugClientInfo'>Allocator.SetDebugClientInfo</a> and
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#Node.SetDebugClientInfo'>Node.SetDebugClientInfo</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_BUFFER_COLLECTION_CONSTRAINTS_IMAGE_FORMAT_CONSTRAINTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=12">MAX_COUNT_BUFFER_COLLECTION_CONSTRAINTS_IMAGE_FORMAT_CONSTRAINTS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionConstraints.image_format_constraints'>BufferCollectionConstraints.image_format_constraints</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_BUFFER_COLLECTION_INFO_BUFFERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/results.fidl;l=55">MAX_COUNT_BUFFER_COLLECTION_INFO_BUFFERS</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum entries that can be in the
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionInfo.buffers'>BufferCollectionInfo.buffers</a> field.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_BUFFER_MEMORY_CONSTRAINTS_PERMITTED_HEAPS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=17">MAX_COUNT_BUFFER_MEMORY_CONSTRAINTS_PERMITTED_HEAPS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferMemoryConstraints.permitted_heaps'>BufferMemoryConstraints.permitted_heaps</a>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_CREATE_CHILDREN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=22">MAX_COUNT_CREATE_CHILDREN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>int32</code></td>
            <td><p>The maximum number of token children of an OR group that can be created per
call to <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#BufferCollectionTokenGroup.CreateChildrenSync'>BufferCollectionTokenGroup.CreateChildrenSync</a>.</p>
<p>Actually creating this many children isn't recommended in most typical
scenarios, but isn't prevented, for testing reasons, and just in case an
unusual scenario needs it. Mitigation of potentially high time complexity in
sysmem will limit the actual number of group child combinations considered
in aggregation attempts to a separate maximum that is not settable via
sysmem protocols. The maximum number of total nodes in a sysmem token tree
is limited to a separate maximum that is not settable via these protocols.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_DUPLICATES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/collection.fidl;l=9">MAX_COUNT_DUPLICATES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_IMAGE_FORMAT_CONSTRAINTS_COLOR_SPACES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=20">MAX_COUNT_IMAGE_FORMAT_CONSTRAINTS_COLOR_SPACES</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of <a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints.color_spaces'>ImageFormatConstraints.color_spaces</a>.</p>
</td>
        </tr>
        <tr id="MAX_COUNT_IMAGE_FORMAT_CONSTRAINTS_REQUIRED_MAX_SIZE_LIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=27">MAX_COUNT_IMAGE_FORMAT_CONSTRAINTS_REQUIRED_MAX_SIZE_LIST</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>
</td>
        </tr>
        <tr id="MAX_COUNT_PIXEL_FORMAT_AND_MODIFIERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/constraints.fidl;l=24">MAX_COUNT_PIXEL_FORMAT_AND_MODIFIERS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of
<a class='link' href='../fuchsia.sysmem2/'>fuchsia.sysmem2</a>/<a class='link' href='../fuchsia.sysmem2/#ImageFormatConstraints.pixel_format_and_modifiers'>ImageFormatConstraints.pixel_format_and_modifiers</a>.</p>
</td>
        </tr>
        <tr id="MAX_HEAPS_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=292">MAX_HEAPS_COUNT</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_RANGES_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/secure_mem.fidl;l=294">MAX_RANGES_COUNT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="NONE_USAGE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=36">NONE_USAGE</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="NONE_USAGE_PERMIT_ALLOCATION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=45">NONE_USAGE_PERMIT_ALLOCATION</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VIDEO_USAGE_CAPTURE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=111">VIDEO_USAGE_CAPTURE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VIDEO_USAGE_DECRYPTOR_OUTPUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=117">VIDEO_USAGE_DECRYPTOR_OUTPUT</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VIDEO_USAGE_HW_DECODER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=107">VIDEO_USAGE_HW_DECODER</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VIDEO_USAGE_HW_DECODER_INTERNAL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=121">VIDEO_USAGE_HW_DECODER_INTERNAL</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VIDEO_USAGE_HW_ENCODER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=109">VIDEO_USAGE_HW_ENCODER</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_INDEX_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=92">VULKAN_BUFFER_USAGE_INDEX_BUFFER</a></td>
                <td>
                    <code>4194304</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_INDIRECT_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=96">VULKAN_BUFFER_USAGE_INDIRECT_BUFFER</a></td>
                <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_STORAGE_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=90">VULKAN_BUFFER_USAGE_STORAGE_BUFFER</a></td>
                <td>
                    <code>2097152</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_STORAGE_TEXEL_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=86">VULKAN_BUFFER_USAGE_STORAGE_TEXEL_BUFFER</a></td>
                <td>
                    <code>524288</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_TRANSFER_DST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=82">VULKAN_BUFFER_USAGE_TRANSFER_DST</a></td>
                <td>
                    <code>131072</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_TRANSFER_SRC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=80">VULKAN_BUFFER_USAGE_TRANSFER_SRC</a></td>
                <td>
                    <code>65536</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_UNIFORM_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=88">VULKAN_BUFFER_USAGE_UNIFORM_BUFFER</a></td>
                <td>
                    <code>1048576</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_UNIFORM_TEXEL_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=84">VULKAN_BUFFER_USAGE_UNIFORM_TEXEL_BUFFER</a></td>
                <td>
                    <code>262144</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_BUFFER_USAGE_VERTEX_BUFFER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=94">VULKAN_BUFFER_USAGE_VERTEX_BUFFER</a></td>
                <td>
                    <code>8388608</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_COLOR_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=69">VULKAN_IMAGE_USAGE_COLOR_ATTACHMENT</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_INPUT_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=75">VULKAN_IMAGE_USAGE_INPUT_ATTACHMENT</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_SAMPLED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=65">VULKAN_IMAGE_USAGE_SAMPLED</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_STENCIL_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=71">VULKAN_IMAGE_USAGE_STENCIL_ATTACHMENT</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_STORAGE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=67">VULKAN_IMAGE_USAGE_STORAGE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_TRANSFER_DST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=63">VULKAN_IMAGE_USAGE_TRANSFER_DST</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_TRANSFER_SRC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=61">VULKAN_IMAGE_USAGE_TRANSFER_SRC</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
        <tr id="VULKAN_IMAGE_USAGE_TRANSIENT_ATTACHMENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sysmem2/usages.fidl;l=73">VULKAN_IMAGE_USAGE_TRANSIENT_ATTACHMENT</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 19</span></div>
</td>
        </tr>
</table>
