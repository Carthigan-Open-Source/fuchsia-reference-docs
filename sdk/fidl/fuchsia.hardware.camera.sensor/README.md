<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.camera.sensor



## **PROTOCOLS**

## CameraSensor2 {#CameraSensor2}
*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=110)*

<p>Exposes a product-agnostic interface to the camera's sensor.
Allows clients to get and set sensor constraints, sensor mode,
and its dynamic operating state.</p>
<p>Most methods provide a <code>zx.status</code> return value. This can be:
ZX_OK                      - The operation was successful.
ZX_ERR_INTERNAL            - The sensor has not been initialized or has encountered an
otherwise unspecified error.
ZX_ERR_NOT_SUPPORTED       - The operation is not supported on the current device.
ZX_ERR_INVALID_ARGS        - Invalid args for this operation.
ZX_ERR_OUT_OF_RANGE        - Args fall outside of min/max constraints.
ZX_ERR_BUFFER_TOO_SMALL    - Buffer provided cannot hold all required data.
ZX_ERR_IO_NOT_PRESENT      - There is no sensor device present or bound.</p>


### DeInit {#CameraSensor2.DeInit}

<p>De-Initializes the sensor.</p>


#### Request {#CameraSensor2.DeInit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.DeInit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetAnalogGain {#CameraSensor2.GetAnalogGain}

<p>Retrieve analog gain value.</p>


#### Request {#CameraSensor2.GetAnalogGain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetAnalogGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### GetAvailableModes {#CameraSensor2.GetAvailableModes}

<p>Retrieve a vector of available modes.</p>


#### Request {#CameraSensor2.GetAvailableModes_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetAvailableModes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>modes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OperatingMode'>OperatingMode</a>&gt;</code>
            </td>
        </tr></table>

### GetDigitalGain {#CameraSensor2.GetDigitalGain}

<p>Retrieve digital gain value.</p>


#### Request {#CameraSensor2.GetDigitalGain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetDigitalGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### GetExtensionValue {#CameraSensor2.GetExtensionValue}

<p>This subset of the API provides implementers with the flexibility to provide custom
endpoints for elements not otherwise included.
Retrieves the specified element. The caller must reference the implementer's ID list.</p>


#### Request {#CameraSensor2.GetExtensionValue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.GetExtensionValue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExtensionValueDataType'>ExtensionValueDataType</a></code>
            </td>
        </tr></table>

### GetIntegrationTime {#CameraSensor2.GetIntegrationTime}

<p>Retrieve integration time value.</p>


#### Request {#CameraSensor2.GetIntegrationTime_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetIntegrationTime_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>int_time</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### GetOtpData {#CameraSensor2.GetOtpData}

<p>Retrieve the specified amount of OTP data at the offset and write them to
the provided vmo.</p>


#### Request {#CameraSensor2.GetOtpData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>byte_count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.GetOtpData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>otp_data</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>

### GetOtpSize {#CameraSensor2.GetOtpSize}

<p>Retrieve the total size of the data stored in the OTP module.</p>


#### Request {#CameraSensor2.GetOtpSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetOtpSize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>size</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetSensorId {#CameraSensor2.GetSensorId}

<p>Retrieves the sensor's ID.</p>


#### Request {#CameraSensor2.GetSensorId_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetSensorId_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetTestCursorData {#CameraSensor2.GetTestCursorData}

<p>Retrieves the test cursor data being used.</p>


#### Request {#CameraSensor2.GetTestCursorData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetTestCursorData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Rect'>Rect</a></code>
            </td>
        </tr></table>

### GetTestPatternData {#CameraSensor2.GetTestPatternData}

<p>Retrieves the test pattern data being used.</p>


#### Request {#CameraSensor2.GetTestPatternData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetTestPatternData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#ColorVal'>ColorVal</a></code>
            </td>
        </tr></table>

### GetTestPatternMode {#CameraSensor2.GetTestPatternMode}

<p>Retrieves the test pattern mode the sensor is set to.
0            – No pattern (default)
1            – Solid colour
2            – 100% colour bars
3            – Fade to grey’ colour bars
4            - PN9
5-255        - Reserved
256-65535    – Manufacturer specific</p>


#### Request {#CameraSensor2.GetTestPatternMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.GetTestPatternMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>

### Init {#CameraSensor2.Init}

<p>Initializes the sensor.</p>


#### Request {#CameraSensor2.Init_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.Init_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetAnalogGain {#CameraSensor2.SetAnalogGain}

<p>Changes analog gain value.</p>


#### Request {#CameraSensor2.SetAnalogGain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetAnalogGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### SetDigitalGain {#CameraSensor2.SetDigitalGain}

<p>Changes digital gain value.</p>


#### Request {#CameraSensor2.SetDigitalGain_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetDigitalGain_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### SetExtensionValue {#CameraSensor2.SetExtensionValue}

<p>This subset of the API provides implementers with the flexibility to provide custom
endpoints for elements not otherwise included.
Changes the specified element. The caller must reference the implementer's ID list.</p>


#### Request {#CameraSensor2.SetExtensionValue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExtensionValueDataType'>ExtensionValueDataType</a></code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetExtensionValue_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ExtensionValueDataType'>ExtensionValueDataType</a></code>
            </td>
        </tr></table>

### SetIntegrationTime {#CameraSensor2.SetIntegrationTime}

<p>Changes Integration Time.</p>


#### Request {#CameraSensor2.SetIntegrationTime_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>int_time</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetIntegrationTime_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>int_time</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>

### SetMode {#CameraSensor2.SetMode}

<p>Use a specific mode for the initialization sequence.</p>


#### Request {#CameraSensor2.SetMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetTestCursorData {#CameraSensor2.SetTestCursorData}

<p>Changes the sensor's cursor-related parameters.</p>


#### Request {#CameraSensor2.SetTestCursorData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Rect'>Rect</a></code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetTestCursorData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetTestPatternData {#CameraSensor2.SetTestPatternData}

<p>Changes data used by the test pattern. Only used by certain modes.</p>


#### Request {#CameraSensor2.SetTestPatternData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#ColorVal'>ColorVal</a></code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetTestPatternData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetTestPatternMode {#CameraSensor2.SetTestPatternMode}

<p>Changes the sensor's test pattern mode.</p>


#### Request {#CameraSensor2.SetTestPatternMode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#CameraSensor2.SetTestPatternMode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### StartStreaming {#CameraSensor2.StartStreaming}

<p>Start streaming.
Is safe to call this if streaming is already started.</p>


#### Request {#CameraSensor2.StartStreaming_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.StartStreaming_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### StopStreaming {#CameraSensor2.StopStreaming}

<p>Stop streaming.
It is safe to call this if streaming is already stopped.</p>


#### Request {#CameraSensor2.StopStreaming_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.StopStreaming_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Update {#CameraSensor2.Update}

<p>Update the sensor with new parameters.</p>


#### Request {#CameraSensor2.Update_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CameraSensor2.Update_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### FrameRateInfo  {#FrameRateInfo data-text="FrameRateInfo"}
*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=87)*

<p>This structure maps the sensor's frame rates to coarse max integration time.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FrameRateInfo.frame_rate">
            <td><code>frame_rate</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#FrameRate'>FrameRate</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FrameRateInfo.max_coarse_integration_time">
            <td><code>max_coarse_integration_time</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### OperatingMode  {#OperatingMode data-text="OperatingMode"}
*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=56)*

<p>A sensor can support several different predefined modes.
This structure keeps all necessary information about a mode.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OperatingMode.idx">
            <td><code>idx</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>This mode's index.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.identifier">
            <td><code>identifier</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>This mode's identifying string.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.fps">
            <td><code>fps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Maximum frames per second.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.resolution_in">
            <td><code>resolution_in</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Dimensions'>Dimensions</a></code>
            </td>
            <td><p>Input resolution, where |x| is pixel width and |y| is pixel height.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.resolution_out">
            <td><code>resolution_out</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Dimensions'>Dimensions</a></code>
            </td>
            <td><p>Output resolution, where |x| is pixel width and |y| is pixel height.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.exposures">
            <td><code>exposures</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>How many exposures this mode supports.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.dr_mode">
            <td><code>dr_mode</code></td>
            <td>
                <code><a class='link' href='#DynamicRangeMode'>DynamicRangeMode</a></code>
            </td>
            <td><p>A mode that reflects what dynamic range technique is being used.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.pixel_type">
            <td><code>pixel_type</code></td>
            <td>
                <code><a class='link' href='#PixelType'>PixelType</a></code>
            </td>
            <td><p>The pixel type (e.g. whether the output is in RAW8, RAW10, etc. format).</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.lanes">
            <td><code>lanes</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Lane count.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.mbps">
            <td><code>mbps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>MBps per lane.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.line_time">
            <td><code>line_time</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Line time.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.frame_time">
            <td><code>frame_time</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Frame time.</p>

</td>
            <td>No default</td>
        </tr><tr id="OperatingMode.readout">
            <td><code>readout</code></td>
            <td>
                <code><a class='link' href='#ReadoutConfig'>ReadoutConfig</a></code>
            </td>
            <td><p>A structure containing information on binning, skipping, and scaling
operations carried out on frame data.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ReadoutConfig  {#ReadoutConfig data-text="ReadoutConfig"}
*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=44)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ReadoutConfig.sampling_x">
            <td><code>sampling_x</code></td>
            <td>
                <code><a class='link' href='#SamplingParams'>SamplingParams</a></code>
            </td>
            <td><p>Describes sampling parameters for the x plane.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReadoutConfig.sampling_y">
            <td><code>sampling_y</code></td>
            <td>
                <code><a class='link' href='#SamplingParams'>SamplingParams</a></code>
            </td>
            <td><p>Describes sampling parameters for the y plane.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReadoutConfig.scaler_crop">
            <td><code>scaler_crop</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Rect'>Rect</a></code>
            </td>
            <td><p>The x and y offset as well as the width and height for cropping.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SamplingParams  {#SamplingParams data-text="SamplingParams"}
*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=38)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SamplingParams.mode">
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#BinningMode'>BinningMode</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SamplingParams.bin_amount">
            <td><code>bin_amount</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SamplingParams.skip_amount">
            <td><code>skip_amount</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BinningMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BinningMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BinningMode.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="BinningMode.ADDITIVE">
            <td><code>ADDITIVE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="BinningMode.AVERAGE">
            <td><code>AVERAGE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### DynamicRangeMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DynamicRangeMode}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=27)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DynamicRangeMode.LINEAR">
            <td><code>LINEAR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="DynamicRangeMode.WIDE">
            <td><code>WIDE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### PixelType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PixelType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=21)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PixelType.RAW8">
            <td><code>RAW8</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PixelType.RAW10">
            <td><code>RAW10</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PixelType.RAW12">
            <td><code>RAW12</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### ExtensionValueDataType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ExtensionValueDataType data-text="ExtensionValueDataType"}
*Defined in [fuchsia.hardware.camera.sensor/camera-sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=12)*

<p>A type used to distinguish extension parameters.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ExtensionValueDataType.int_value">
            <td><code>int_value</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
        </tr><tr id="ExtensionValueDataType.uint_value">
            <td><code>uint_value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr><tr id="ExtensionValueDataType.byte_array_value">
            <td><code>byte_array_value</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td>
</td>
        </tr><tr id="ExtensionValueDataType.dimension_value">
            <td><code>dimension_value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Dimensions'>Dimensions</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ExtensionValueDataType.constraints_value">
            <td><code>constraints_value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#MinMaxConstraints'>MinMaxConstraints</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ExtensionValueDataType.frame_rate_info_value">
            <td><code>frame_rate_info_value</code></td>
            <td>
                <code>[32]</code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="EXTENSION_VALUE_ARRAY_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.camera.sensor/camera-sensor.fidl;l=9">EXTENSION_VALUE_ARRAY_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



