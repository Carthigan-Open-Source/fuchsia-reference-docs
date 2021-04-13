[TOC]

# fuchsia.virtualization.hardware


## **PROTOCOLS**

## KeyboardListener {#KeyboardListener}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=103)*

<p>Provides a way for VirtioInput to listen to keyboard events.</p>

### OnKeyboardEvent {#fuchsia.virtualization.hardware/KeyboardListener.OnKeyboardEvent}

<p>Called when a view receives keyboard events.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#KeyboardEvent'>KeyboardEvent</a></code>
            </td>
        </tr></table>



## PointerListener {#PointerListener}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=110)*

<p>Provides a way for VirtioInput to listen to pointer events.</p>

### OnPointerEvent {#fuchsia.virtualization.hardware/PointerListener.OnPointerEvent}

<p>Called when a view receives pointer events.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#PointerEvent'>PointerEvent</a></code>
            </td>
        </tr></table>



### OnSizeChanged {#fuchsia.virtualization.hardware/PointerListener.OnSizeChanged}

<p>Called when a view's size changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.gfx/'>fuchsia.ui.gfx</a>/<a class='link' href='../fuchsia.ui.gfx/#vec3'>vec3</a></code>
            </td>
        </tr></table>



## VirtioBalloon {#VirtioBalloon}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=71)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioBalloon.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetMemStats {#fuchsia.virtualization.hardware/VirtioBalloon.GetMemStats}

<p>Get memory statistics from the balloon device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>mem_stats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.virtualization/'>fuchsia.virtualization</a>/<a class='link' href='../fuchsia.virtualization/#MemStat'>MemStat</a>&gt;?</code>
            </td>
        </tr></table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioBalloon.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioBalloon.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioBalloon.Start}

<p>Start the balloon device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioBlock {#VirtioBlock}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=83)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioBlock.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioBlock.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioBlock.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioBlock.Start}

<p>Start the block device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>string[20]</code>
            </td>
        </tr><tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.virtualization/'>fuchsia.virtualization</a>/<a class='link' href='../fuchsia.virtualization/#BlockMode'>BlockMode</a></code>
            </td>
        </tr><tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.virtualization/'>fuchsia.virtualization</a>/<a class='link' href='../fuchsia.virtualization/#BlockFormat'>BlockFormat</a></code>
            </td>
        </tr><tr>
            <td><code>file</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## VirtioConsole {#VirtioConsole}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=94)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioConsole.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioConsole.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioConsole.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioConsole.Start}

<p>Start the console device. This uses <code>socket</code> to handle input and output.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr><tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioDevice {#VirtioDevice}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=56)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioDevice.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioDevice.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioDevice.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioGpu {#VirtioGpu}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=119)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioGpu.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioGpu.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### OnConfigChanged {#fuchsia.virtualization.hardware/VirtioGpu.OnConfigChanged}

<p>Called when a device's configuration is changed.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Ready {#fuchsia.virtualization.hardware/VirtioGpu.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioGpu.Start}

<p>Start the GPU device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr><tr>
            <td><code>keyboard_listener</code></td>
            <td>
                <code><a class='link' href='#KeyboardListener'>KeyboardListener</a>?</code>
            </td>
        </tr><tr>
            <td><code>pointer_listener</code></td>
            <td>
                <code><a class='link' href='#PointerListener'>PointerListener</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioInput {#VirtioInput}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=131)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioInput.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioInput.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioInput.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioInput.Start}

<p>Start the input device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioMagma {#VirtioMagma}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=139)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioMagma.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioMagma.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioMagma.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioMagma.Start}

<p>Start the magma device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr><tr>
            <td><code>vmar</code></td>
            <td>
                <code>handle&lt;vmar&gt;</code>
            </td>
        </tr><tr>
            <td><code>wayland_importer</code></td>
            <td>
                <code><a class='link' href='#VirtioWaylandImporter'>VirtioWaylandImporter</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## VirtioNet {#VirtioNet}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=149)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioNet.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioNet.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioNet.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioNet.Start}

<p>Start the net device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr><tr>
            <td><code>mac_address</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.ethernet/'>fuchsia.hardware.ethernet</a>/<a class='link' href='../fuchsia.hardware.ethernet/#MacAddress'>MacAddress</a></code>
            </td>
        </tr><tr>
            <td><code>enable_bridge</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioRng {#VirtioRng}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=158)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioRng.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NotifyQueue {#fuchsia.virtualization.hardware/VirtioRng.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioRng.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioRng.Start}

<p>Start the RNG device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioWayland {#VirtioWayland}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=187)*


### ConfigureQueue {#fuchsia.virtualization.hardware/VirtioWayland.ConfigureQueue}

<p>Configure a <code>queue</code> for the device. This specifies the <code>size</code> and the
guest physical addresses of the queue: <code>desc</code>, <code>avail</code>, and <code>used</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>desc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>avail</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr><tr>
            <td><code>used</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetImporter {#fuchsia.virtualization.hardware/VirtioWayland.GetImporter}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>importer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#VirtioWaylandImporter'>VirtioWaylandImporter</a>&gt;</code>
            </td>
        </tr></table>



### NotifyQueue {#fuchsia.virtualization.hardware/VirtioWayland.NotifyQueue}

<p>Notify a <code>queue</code> for the device. Primarily used for black-box testing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>queue</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### Ready {#fuchsia.virtualization.hardware/VirtioWayland.Ready}

<p>Ready a device. This provides the set of <code>negotiated_features</code> that the
driver and device have agreed upon.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>negotiated_features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Start {#fuchsia.virtualization.hardware/VirtioWayland.Start}

<p>Start the wayland device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_info</code></td>
            <td>
                <code><a class='link' href='#StartInfo'>StartInfo</a></code>
            </td>
        </tr><tr>
            <td><code>vmar</code></td>
            <td>
                <code>handle&lt;vmar&gt;</code>
            </td>
        </tr><tr>
            <td><code>dispatcher</code></td>
            <td>
                <code><a class='link' href='../fuchsia.virtualization/'>fuchsia.virtualization</a>/<a class='link' href='../fuchsia.virtualization/#WaylandDispatcher'>WaylandDispatcher</a></code>
            </td>
        </tr><tr>
            <td><code>sysmem_allocator</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#Allocator'>Allocator</a></code>
            </td>
        </tr><tr>
            <td><code>scenic_allocator</code></td>
            <td>
                <code><a class='link' href='../fuchsia.scenic.allocation/'>fuchsia.scenic.allocation</a>/<a class='link' href='../fuchsia.scenic.allocation/#Allocator'>Allocator</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## VirtioWaylandImporter {#VirtioWaylandImporter}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=181)*


### ExportImage {#fuchsia.virtualization.hardware/VirtioWaylandImporter.ExportImage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vfd_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#VirtioImage'>VirtioImage</a>?</code>
            </td>
        </tr></table>

### ImportImage {#fuchsia.virtualization.hardware/VirtioWaylandImporter.ImportImage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#VirtioImage'>VirtioImage</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vfd_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



## **STRUCTS**

### StartInfo {#StartInfo}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=36)*

<p>Contains the basic information required to start execution of a device.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartInfo.trap">
            <td><code>trap</code></td>
            <td>
                <code><a class='link' href='#Trap'>Trap</a></code>
            </td>
            <td><p>The trap associated with a device. It is up to the device to set this
trap during device setup.</p>
</td>
            <td>No default</td>
        </tr><tr id="StartInfo.guest">
            <td><code>guest</code></td>
            <td>
                <code>handle&lt;guest&gt;?</code>
            </td>
            <td><p>The guest associated with a device. This handle should be used to setup
device traps, and then be released before device operation begins.</p>
</td>
            <td>No default</td>
        </tr><tr id="StartInfo.event">
            <td><code>event</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td><p>The event associated with a device interrupt. This is how the device will
notify the guest of events it should process.</p>
<p>The meaning of the different signals that can be raised on the event are
documented by the EVENT_* constants above.</p>
</td>
            <td>No default</td>
        </tr><tr id="StartInfo.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The VMO used to represent guest physical memory.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Trap {#Trap}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=27)*

<p>Contains the details of a device trap.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Trap.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#gpaddr'>gpaddr</a></code>
            </td>
            <td><p>The address of the device trap. This must be page-aligned.</p>
</td>
            <td>No default</td>
        </tr><tr id="Trap.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The size of the device trap. This must be a multiple of the page size.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### VirtioImage {#VirtioImage}
*Defined in [fuchsia.virtualization.hardware/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=172)*

<p>VirtioImages are shared with VirtioMagma, enabling guest clients to allocate
GBM and Vulkan compatible images and share them with Sommelier as dma-bufs.
An image corresponds to a single buffer collection, and also contains some
opaque image info needed by VirtioMagma.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VirtioImage.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VirtioImage.token">
            <td><code>token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VirtioImage.info">
            <td><code>info</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="EVENT_SET_CONFIG">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=22">EVENT_SET_CONFIG</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Set a flag to inspect configs on the next interrupt.</p>
</td>
        </tr>
    <tr id="EVENT_SET_INTERRUPT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=24">EVENT_SET_INTERRUPT</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>If a flag is set, send an interrupt to the device.</p>
</td>
        </tr>
    <tr id="EVENT_SET_QUEUE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=20">EVENT_SET_QUEUE</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Set a flag to inspect queues on the next interrupt.</p>
</td>
        </tr>
    <tr id="VIRTIO_WAYLAND_INVALID_VFD_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=178">VIRTIO_WAYLAND_INVALID_VFD_ID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="VIRTIO_WAYLAND_MAX_IMAGE_INFO_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.virtualization.hardware/device.fidl;l=166">VIRTIO_WAYLAND_MAX_IMAGE_INFO_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Sufficient to contain the opaque image info.</p>
</td>
        </tr>
    
</table>



