<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.testing



## **PROTOCOLS**

## FakeClock {#FakeClock}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=10)*

<p>Allows access to fake clocks managed by <code>FakeClockControl</code>.</p>


### CancelEvent {#FakeClock.CancelEvent}

<p>Cancels a previously registered event.
<code>event</code> is a duplicate of the client-side of the event pair, and it's used to retrieve the
originally registered event through its kernel object identifier.</p>


#### Request {#FakeClock.CancelEvent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>


#### Response {#FakeClock.CancelEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### CreateNamedDeadline {#FakeClock.CreateNamedDeadline}

<p>Calculate and set a deadline associated with an id.
The returned <code>deadline</code> is calculated as <code>duration</code> after the current fake time.
FakeClock emits two events: A <code>SET</code> event immediately, and an <code>EXPIRED</code> event when the
deadline expires. A test using <code>FakeClockControl</code> may reference events related to the
deadline using a matching <code>id</code>. See <code>FakeClockControl.SetStopPoint</code> for information on how a
test can wait for a deadline event.</p>


#### Request {#FakeClock.CreateNamedDeadline_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.testing.deadline/'>fuchsia.testing.deadline</a>/<a class='link' href='../fuchsia.testing.deadline/#DeadlineId'>DeadlineId</a></code>
            </td>
        </tr><tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>


#### Response {#FakeClock.CreateNamedDeadline_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>deadline</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### Get {#FakeClock.Get}

<p>Gets the current time.</p>


#### Request {#FakeClock.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#FakeClock.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### RegisterEvent {#FakeClock.RegisterEvent}

<p>Registers the event handle <code>event</code> to be signaled with <code>ZX_EVENTPAIR_SIGNALED</code> when the
provided <code>time</code> is reached by the fake clock.
The <code>FakeClock</code> instance will retain this event (even after it's fired) for as long as the
client-side of the provided event pair <code>event</code> is open.</p>


#### Request {#FakeClock.RegisterEvent_Request}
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



### RescheduleEvent {#FakeClock.RescheduleEvent}

<p>Reschedules an event to be signalled with <code>ZX_EVENTPAIR_SIGNALED</code> at the new deadline in
<code>time</code>.
<code>event</code> is a duplicate of the client-side of the event pair, and it's used to retrieve the
originally registered event through its kernel object identifier.</p>


#### Request {#FakeClock.RescheduleEvent_Request}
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


#### Response {#FakeClock.RescheduleEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## FakeClockControl {#FakeClockControl}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=87)*

<p>Provides control over fake clocks.</p>
<p><code>FakeClockControl</code> provides complete control of the fake clocks that it provides, and serves
over <code>FakeClock</code>.</p>
<p>Upon start up, all the clocks are set to free-running with increments set to 1ms:1ms (same as
calling <code>SetIncrements</code> with a <code>real</code> duration of 1ms and a <code>determined</code> <code>increment</code> of 1ms as
well).</p>
<p>The initial time value for every fake clock is read from the corresponding real clock at start
up.</p>


### AddStopPoint {#FakeClockControl.AddStopPoint}

<p>Registers interest in a deadline event.
<code>deadline_id</code> and <code>event_type</code> identify the named deadline and the event associated with
the deadline. When the event occurs, FakeClock will signal <code>EVENTPAIR_SIGNALED</code> on
<code>on_stop</code>. If time is free-running, the clock is stopped. Closing the eventpair cancels
interest in the deadline. If the eventpair is closed when a deadline is reached, time is
not stopped. Note that only events that occur after <code>AddStopPoint</code> is called are matched.
In addition, the <code>EXPIRED</code> event is always reported, even if the component that created the
deadline does not act on the deadline expiration.</p>
<p>The intended use is to set a stop point using <code>AddStopPoint</code>, resume running time with
<code>ResumeWithIncrements</code>, then wait for the stop point to occur using the <code>on_stop</code>
eventpair.
Setting a stop point is only allowed while time is stopped. If time is free running when
this method is invoked <code>ZX_ERR_ACCESS_DENIED</code> is returned. If a stop point is already
registered for the same event, <code>ZX_ALREADY_BOUND</code> is returned.</p>


#### Request {#FakeClockControl.AddStopPoint_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>deadline_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.testing.deadline/'>fuchsia.testing.deadline</a>/<a class='link' href='../fuchsia.testing.deadline/#DeadlineId'>DeadlineId</a></code>
            </td>
        </tr><tr>
            <td><code>event_type</code></td>
            <td>
                <code><a class='link' href='#DeadlineEventType'>DeadlineEventType</a></code>
            </td>
        </tr><tr>
            <td><code>on_stop</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>


#### Response {#FakeClockControl.AddStopPoint_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_AddStopPoint_Result'>FakeClockControl_AddStopPoint_Result</a></code>
            </td>
        </tr></table>

### Advance {#FakeClockControl.Advance}

<p>Advances the fake clock <code>increment</code> once.
Returns <code>ZX_ERR_INVALID_ARGS</code> if the provided <code>increment</code> is invalid (such as a badly formed
RandomRange). Returns <code>ZX_ERR_ACCESS_DENIED</code> if called while the FakeClock is free-running.</p>


#### Request {#FakeClockControl.Advance_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>increment</code></td>
            <td>
                <code><a class='link' href='#Increment'>Increment</a></code>
            </td>
        </tr></table>


#### Response {#FakeClockControl.Advance_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_Advance_Result'>FakeClockControl_Advance_Result</a></code>
            </td>
        </tr></table>

### Pause {#FakeClockControl.Pause}

<p>Pauses free-running increments on the fake clock.</p>


#### Request {#FakeClockControl.Pause_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#FakeClockControl.Pause_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ResumeWithIncrements {#FakeClockControl.ResumeWithIncrements}

<p>Resumes free-running increments on the fake clock.
<code>real</code> is the period based on the real monotonic clock over which <code>increment</code> is going to be
applied. Returns <code>ZX_ERR_INVALID_ARGS</code> if the provided <code>increment</code> is invalid (such as a
badly formed RandomRange).</p>


#### Request {#FakeClockControl.ResumeWithIncrements_Request}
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


#### Response {#FakeClockControl.ResumeWithIncrements_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_ResumeWithIncrements_Result'>FakeClockControl_ResumeWithIncrements_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### FakeClockControl_AddStopPoint_Response  {#FakeClockControl_AddStopPoint_Response data-text="FakeClockControl_AddStopPoint_Response"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=121)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FakeClockControl_Advance_Response  {#FakeClockControl_Advance_Response data-text="FakeClockControl_Advance_Response"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=93)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FakeClockControl_ResumeWithIncrements_Response  {#FakeClockControl_ResumeWithIncrements_Response data-text="FakeClockControl_ResumeWithIncrements_Response"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=101)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RandomRange  {#RandomRange data-text="RandomRange"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=60)*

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



## **ENUMS**

### DeadlineEventType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DeadlineEventType}
Type: <code>uint32</code>

*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=52)*

<p>The type of event related to a deadline.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DeadlineEventType.SET">
            <td><code>SET</code></td>
            <td><code>1</code></td>
            <td><p>The deadline was set.</p>

</td>
        </tr><tr id="DeadlineEventType.EXPIRED">
            <td><code>EXPIRED</code></td>
            <td><code>2</code></td>
            <td><p>The deadline has been reached.</p>

</td>
        </tr></table>





## **UNIONS**

### FakeClockControl_AddStopPoint_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FakeClockControl_AddStopPoint_Result data-text="FakeClockControl_AddStopPoint_Result"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=121)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FakeClockControl_AddStopPoint_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_AddStopPoint_Response'>FakeClockControl_AddStopPoint_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FakeClockControl_AddStopPoint_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FakeClockControl_Advance_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FakeClockControl_Advance_Result data-text="FakeClockControl_Advance_Result"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=93)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FakeClockControl_Advance_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_Advance_Response'>FakeClockControl_Advance_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FakeClockControl_Advance_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FakeClockControl_ResumeWithIncrements_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FakeClockControl_ResumeWithIncrements_Result data-text="FakeClockControl_ResumeWithIncrements_Result"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=101)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FakeClockControl_ResumeWithIncrements_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FakeClockControl_ResumeWithIncrements_Response'>FakeClockControl_ResumeWithIncrements_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FakeClockControl_ResumeWithIncrements_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Increment [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Increment data-text="Increment"}
*Defined in [fuchsia.testing/fake_clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/fidl/fake_clock.fidl;l=68)*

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







