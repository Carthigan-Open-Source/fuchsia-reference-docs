[TOC]

# fuchsia.device.schedule.work.test


## **PROTOCOLS**

## OwnedChannelDevice {#OwnedChannelDevice}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#45)*


### ScheduleWork {#fuchsia.device.schedule.work.test/OwnedChannelDevice.ScheduleWork}

<p>Schedules work and blocks until it completes. |batch_size| refers to how
many work_items to keep outstanding at any given time, while
|num_work_items| refers to total number of work items.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>batch_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_work_items</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#OwnedChannelDevice_ScheduleWork_Result'>OwnedChannelDevice_ScheduleWork_Result</a></code>
            </td>
        </tr></table>

## TestDevice {#TestDevice}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#24)*


### GetChannel {#fuchsia.device.schedule.work.test/TestDevice.GetChannel}

<p>Spawns an thread with a dedicated async loop.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test</code></td>
            <td>
                <code>request&lt;<a class='link' href='#OwnedChannelDevice'>OwnedChannelDevice</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetChannel_Result'>TestDevice_GetChannel_Result</a></code>
            </td>
        </tr></table>

### GetDoneEvent {#fuchsia.device.schedule.work.test/TestDevice.GetDoneEvent}

<p>Triggers once all outstanding work is complete.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetDoneEvent_Result'>TestDevice_GetDoneEvent_Result</a></code>
            </td>
        </tr></table>

### ScheduleWork {#fuchsia.device.schedule.work.test/TestDevice.ScheduleWork}

<p>Schedules work. |batch_size| refers to how many work_items to keep
outstanding at any given time, while |num_work_items| refers to total
number of work items.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>batch_size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>num_work_items</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_ScheduleWork_Result'>TestDevice_ScheduleWork_Result</a></code>
            </td>
        </tr></table>

### ScheduleWorkDifferentThread {#fuchsia.device.schedule.work.test/TestDevice.ScheduleWorkDifferentThread}

<p>Spawns a thread which schedules work.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestDevice_ScheduleWorkDifferentThread_Result'>TestDevice_ScheduleWorkDifferentThread_Result</a></code>
            </td>
        </tr></table>

### ScheduledWorkRan {#fuchsia.device.schedule.work.test/TestDevice.ScheduledWorkRan}

<p>Returns whether how many work items ran since last time it was invoked.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>work_items_run</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>histogram</code></td>
            <td>
                <code><a class='link' href='#LatencyHistogram'>LatencyHistogram</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### LatencyHistogram {#LatencyHistogram}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#20)*

<p>Buckets are arranged as following:
[0] =&gt; [0ns, 100ns]
[1] =&gt; [100ns, 250ns]
[2] =&gt; [250ns, 500ns]
[3] =&gt; [500ns, 1us]
[4] =&gt; [1us, 2us]
[5] =&gt; [2us, 4us]
[6] =&gt; [4us, 7us]
[7] =&gt; [7us, 15us]
[8] =&gt; [15us, 30us]
[9] =&gt; [30us, infinity]</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LatencyHistogram.buckets">
            <td><code>buckets</code></td>
            <td>
                <code>uint64[10]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OwnedChannelDevice_ScheduleWork_Response {#OwnedChannelDevice_ScheduleWork_Response}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OwnedChannelDevice_ScheduleWork_Response.histogram">
            <td><code>histogram</code></td>
            <td>
                <code><a class='link' href='#LatencyHistogram'>LatencyHistogram</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_GetChannel_Response {#TestDevice_GetChannel_Response}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_GetDoneEvent_Response {#TestDevice_GetDoneEvent_Response}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TestDevice_GetDoneEvent_Response.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestDevice_ScheduleWorkDifferentThread_Response {#TestDevice_ScheduleWorkDifferentThread_Response}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TestDevice_ScheduleWork_Response {#TestDevice_ScheduleWork_Response}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### OwnedChannelDevice_ScheduleWork_Result {#OwnedChannelDevice_ScheduleWork_Result}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#50)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="OwnedChannelDevice_ScheduleWork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#OwnedChannelDevice_ScheduleWork_Response'>OwnedChannelDevice_ScheduleWork_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="OwnedChannelDevice_ScheduleWork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_GetChannel_Result {#TestDevice_GetChannel_Result}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#40)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetChannel_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetChannel_Response'>TestDevice_GetChannel_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_GetChannel_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_GetDoneEvent_Result {#TestDevice_GetDoneEvent_Result}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#34)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_GetDoneEvent_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_GetDoneEvent_Response'>TestDevice_GetDoneEvent_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_GetDoneEvent_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_ScheduleWorkDifferentThread_Result {#TestDevice_ScheduleWorkDifferentThread_Result}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#31)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_ScheduleWorkDifferentThread_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_ScheduleWorkDifferentThread_Response'>TestDevice_ScheduleWorkDifferentThread_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_ScheduleWorkDifferentThread_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### TestDevice_ScheduleWork_Result {#TestDevice_ScheduleWork_Result}
*Defined in [fuchsia.device.schedule.work.test/schedule-work.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/devices/tests/ddk-schedule-work/schedule-work.test.fidl#28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestDevice_ScheduleWork_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TestDevice_ScheduleWork_Response'>TestDevice_ScheduleWork_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TestDevice_ScheduleWork_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







