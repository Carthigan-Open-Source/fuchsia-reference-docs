[TOC]

# fuchsia.testing


## **PROTOCOLS**

## FakeClock {#FakeClock}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=10)*

<p>Allows access to fake clocks managed by <code>FakeClockControl</code>.</p>

### CancelEvent {#fuchsia.testing/FakeClock.CancelEvent}

<p>Cancels a previously registered event.
<code>event</code> is a duplicate of the client-side of the event pair, and it's used to retrieve the
originally registered event through its kernel object identifier.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Get {#fuchsia.testing/FakeClock.Get}

<p>Gets the current time.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### RegisterEvent {#fuchsia.testing/FakeClock.RegisterEvent}

<p>Registers the event handle <code>event</code> to be signaled with <code>ZX_EVENTPAIR_SIGNALED</code> when the
provided <code>time</code> is reached by the fake clock.
The <code>FakeClock</code> instance will retain this event (even after it's fired) for as long as the
client-side of the provided event pair <code>event</code> is open.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr><tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>



### RescheduleEvent {#fuchsia.testing/FakeClock.RescheduleEvent}

<p>Reschedules an event to be signalled with <code>ZX_EVENTPAIR_SIGNALED</code> at the new deadline in
<code>time</code>.
<code>event</code> is a duplicate of the client-side of the event pair, and it's used to retrieve the
originally registered event through its kernel object identifier.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr><tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## FakeClockControl {#FakeClockControl}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=57)*

<p>Provides control over fake clocks.</p>
<p><code>FakeClockControl</code> provides complete control of the fake clocks that it provides, and serves
over <code>FakeClock</code>.</p>
<p>Upon start up, all the clocks are set to free-running with increments set to 1ms:1ms (same as
calling <code>SetIncrements</code> with a <code>real</code> duration of 1ms and a <code>determined</code> <code>increment</code> of 1ms as
well).</p>
<p>The initial time value for every fake clock is read from the corresponding real clock at start
up.</p>

### Advance {#fuchsia.testing/FakeClockControl.Advance}

<p>Advances the fake clock <code>increment</code> once.
Returns <code>ZX_ERR_INVALID_ARGS</code> if the provided <code>increment</code> is invalid (such as a badly formed
RandomRange). Returns <code>ZX_ERR_ACCESS_DENIED</code> if called while the FakeClock is free-running.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>increment</code></td>
            <td>
                <code><a class='link' href='#Increment'>Increment</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_Advance_Result'>FakeClockControl_Advance_Result</a></code>
            </td>
        </tr></table>

### Pause {#fuchsia.testing/FakeClockControl.Pause}

<p>Pauses free-running increments on the fake clock.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ResumeWithIncrements {#fuchsia.testing/FakeClockControl.ResumeWithIncrements}

<p>Resumes free-running increments on the fake clock.
<code>real</code> is the period based on the real monotonic clock over which <code>increment</code> is going to be
applied. Returns <code>ZX_ERR_INVALID_ARGS</code> if the provided <code>increment</code> is invalid (such as a
badly formed RandomRange).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>real</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr><tr>
            <td><code>increment</code></td>
            <td>
                <code><a class='link' href='#Increment'>Increment</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_ResumeWithIncrements_Result'>FakeClockControl_ResumeWithIncrements_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### FakeClockControl_Advance_Response {#FakeClockControl_Advance_Response}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=61)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FakeClockControl_ResumeWithIncrements_Response {#FakeClockControl_ResumeWithIncrements_Response}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=66)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RandomRange {#RandomRange}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=30)*

<p>A fake clock increment in a uniform random range.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RandomRange.min_rand">
            <td><code>min_rand</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The lower bound (inclusive) for the random duration.</p>
</td>
            <td>No default</td>
        </tr><tr id="RandomRange.max_rand">
            <td><code>max_rand</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The upper bound (exclusive) for the random duration.</p>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### FakeClockControl_Advance_Result {#FakeClockControl_Advance_Result}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=61)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FakeClockControl_Advance_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_Advance_Response'>FakeClockControl_Advance_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="FakeClockControl_Advance_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### FakeClockControl_ResumeWithIncrements_Result {#FakeClockControl_ResumeWithIncrements_Result}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=66)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FakeClockControl_ResumeWithIncrements_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_ResumeWithIncrements_Response'>FakeClockControl_ResumeWithIncrements_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="FakeClockControl_ResumeWithIncrements_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Increment {#Increment}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fake-clock/fidl/fake_clock.fidl;l=38)*

<p>A fake clock increment step.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Increment.determined">
            <td><code>determined</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Increments the fake clock by the <code>determined</code> duration.</p>
</td>
        </tr><tr id="Increment.random">
            <td><code>random</code></td>
            <td>
                <code><a class='link' href='#RandomRange'>RandomRange</a></code>
            </td>
            <td><p>Increments the fake clock by a random duration chosen uniformly from the range in <code>random</code>.</p>
</td>
        </tr></table>







