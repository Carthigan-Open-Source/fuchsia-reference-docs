<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.clock



## **PROTOCOLS**

## Clock {#Clock}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.clock/clock.fidl;l=10)*



### Disable {#Clock.Disable}

<p>Disables (gates) this clock.
Drivers should call this method to indicate to the clock subsystem that
a particular clock signal is no longer necessary.</p>


#### Request {#Clock.Disable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.Disable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Enable {#Clock.Enable}

<p>Enables (ungates) this clock.
Drivers <em>must</em> call enable on all clocks they depend upon.</p>


#### Request {#Clock.Enable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetInput {#Clock.GetInput}

<p>Returns the index of the current input of this clock.</p>


#### Request {#Clock.GetInput_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.GetInput_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetNumInputs {#Clock.GetNumInputs}

<p>Returns the number of inputs this clock has.
Any value between 0 and UINT32_MAX is a valid return for this method.
A Root Oscillator may return 0 for instance, if it has no inputs.</p>


#### Request {#Clock.GetNumInputs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.GetNumInputs_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>n</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetRate {#Clock.GetRate}

<p>Returns the current rate that a given clock is running at.</p>


#### Request {#Clock.GetRate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.GetRate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### IsEnabled {#Clock.IsEnabled}

<p>Returns <code>true</code> if a given clock is running.
May query the hardware or return a cached value.</p>


#### Request {#Clock.IsEnabled_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.IsEnabled_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### QuerySupportedRate {#Clock.QuerySupportedRate}

<p>Query the hardware for the highest supported rate that does not
exceed hz_in.</p>


#### Request {#Clock.QuerySupportedRate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hz_in</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Clock.QuerySupportedRate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>hz_out</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SetInput {#Clock.SetInput}

<p>Sets the input of this clock by index. I.e. by selecting a mux.
This clock has N inputs defined 0 through N-1, which are valid arguemts
as the index to SetInput.</p>


#### Request {#Clock.SetInput_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Clock.SetInput_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetRate {#Clock.SetRate}

<p>Attempt to set the rate of the clock provider.</p>


#### Request {#Clock.SetRate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>hz</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Clock.SetRate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Device {#Device}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=15)*



### GetCount {#Device.GetCount}



#### Request {#Device.GetCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### Measure {#Device.Measure}



#### Request {#Device.Measure_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>clock</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Device.Measure_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrequencyInfo'>FrequencyInfo</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### FrequencyInfo  {#FrequencyInfo data-text="FrequencyInfo"}
*Defined in [fuchsia.hardware.clock/clock.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrequencyInfo.name">
            <td><code>name</code></td>
            <td>
                <code>uint8[30]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrequencyInfo.frequency">
            <td><code>frequency</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.clock/clock.fidl;l=6">NAME_LEN</a></td>
            <td>
                    <code>30</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



