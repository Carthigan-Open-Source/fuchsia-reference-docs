[TOC]

# fuchsia.factory.camera


## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.factory.camera/factory.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/factory/factory.test.fidl#24)*

<p>This interface provides access to factory-only functionality in the ISP driver.</p>

### CaptureFrames {#fuchsia.factory.camera/Controller.CaptureFrames}

<p>Instructs the device to capture a frame from the stream, and write it to disk.</p>
<ul>
<li>request <code>amount</code> The number of frames to capture.</li>
<li>request <code>dir_path</code> Specifies where to write the captured frames.</li>
</ul>
<ul>
<li>response <code>s</code> The operation's status code:
<code>ZX_OK</code> if the operation succeeded.
<code>ZX_ERR_UNAVAILABLE</code> if there are no active streams to capture from.
<code>ZX_ERR_NOT_DIR</code> if the specified <code>dir_path</code> does not exist or is
not a directory.</li>
<li>response <code>image_info</code> A struct outlining the image's properties, e.g.
width/height, pixel format, etc.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>amount</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>dir_path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>image_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.images/'>fuchsia.images</a>/<a class='link' href='../fuchsia.images/#ImageInfo'>ImageInfo</a></code>
            </td>
        </tr></table>

### DisplayToScreen {#fuchsia.factory.camera/Controller.DisplayToScreen}

<p>Displays a single stream the DUT's screen.</p>
<ul>
<li>request <code>stream_index</code> The index of the stream in the DUT's
<code>fuchsia.camera3.Device.Configuration</code> vector.</li>
</ul>
<ul>
<li>response <code>s</code> The operation's status code:
<code>ZX_OK</code> if the operation succeeded.
<code>ZX_ERR_UNAVAILABLE</code> if there are no active streams to display from.
<code>ZX_ERR_NOT_SUPPORTED</code> if the DUT does not have a screen.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>stream_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetOtpData {#fuchsia.factory.camera/Controller.GetOtpData}

<p>Retrieves the data stored in the camera module's One-Time Programmable Memory.</p>
<ul>
<li>response <code>s</code> The operation's status code:
<code>ZX_OK</code> if the operation succeeded.
<code>ZX_ERR_IO</code> if the camera module is not initialized or is otherwise
unavailable.
<code>ZX_ERR_NOT_SUPPORTED</code> if the camera module does not have an OTP.</li>
<li>response <code>otp_data</code> A handle to a VMO containing the requested OTP data.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetSensorTemperature {#fuchsia.factory.camera/Controller.GetSensorTemperature}

<p>Retrieves the sensor's temperature.</p>
<ul>
<li>response <code>s</code> The operation's status code:
<code>ZX_OK</code> if the operation succeeded.
<code>ZX_ERR_IO</code> if the sensor is not initialized or otherwise unavailable.
<code>ZX_ERR_NOT_SUPPORTED</code> if the sensor does not support this feature.</li>
<li>response <code>temp</code> The sensor's operating temperature (in degrees Kelvin).</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>temp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### SetAEMode {#fuchsia.factory.camera/Controller.SetAEMode}

<p>Enables or disables the ISP's Auto Exposure feature.</p>
<ul>
<li>request <code>mode</code> An AE mode.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ExposureMode'>ExposureMode</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetAWBMode {#fuchsia.factory.camera/Controller.SetAWBMode}

<p>Enables or disables the ISP's Auto White Balance (AWB) feature.</p>
<ul>
<li>request <code>mode</code> An AWB mode.</li>
<li>request <code>temp</code> The white balance temperature to use (in degrees Kelvin).
Has no effect if the mode is not set to MANUAL.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#WhiteBalanceMode'>WhiteBalanceMode</a></code>
            </td>
        </tr><tr>
            <td><code>temp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetExposure {#fuchsia.factory.camera/Controller.SetExposure}

<p>Sets the parameters for the sensor's manual exposure settings.</p>
<ul>
<li>request <code>integration_time</code> The sensor's integration time parameter.
Has no effect if the AE mode is not set to FULL_MANUAL or
MANUAL_EXPOSURE_TIME.</li>
<li>request <code>analog_gain</code> The sensor's analog gain parameter.
Has no effect if the AE mode is not set to FULL_MANUAL or
MANUAL_GAIN.</li>
<li>request <code>digital_gain</code> The sensor's digital gain parameter.
Has no effect if the AE mode is not set to FULL_MANUAL or
MANUAL_GAIN.</li>
</ul>
<ul>
<li>See <a class='link' href='#camera-sensor.banjo'>camera-sensor.banjo</a> for more information on these params:
//sdk/banjo/ddk.protocol.camera.sensor/camera-sensor.banjo</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>integration_time</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>analog_gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>digital_gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetSensorMode {#fuchsia.factory.camera/Controller.SetSensorMode}

<p>Selects the sensor mode.</p>
<ul>
<li>request <code>mode</code> The index of one of the predefined sensor modes (fps, resolution,
etc).</li>
</ul>
<ul>
<li>See <a class='link' href='#camera-sensor.banjo'>camera-sensor.banjo</a> for more information on this param:
//sdk/banjo/ddk.protocol.camera.sensor/camera-sensor.banjo</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetTestPatternMode {#fuchsia.factory.camera/Controller.SetTestPatternMode}

<p>Selects the sensor test pattern mode.</p>
<ul>
<li>request <code>mode</code> One of the predefined sensor test pattern modes.</li>
</ul>
<ul>
<li>See <a class='link' href='#camera-sensor.banjo'>camera-sensor.banjo</a> for more information on this param:
//sdk/banjo/ddk.protocol.camera.sensor/camera-sensor.banjo</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StartStreaming {#fuchsia.factory.camera/Controller.StartStreaming}

<p>Connects to all available streams and begins streaming.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StopStreaming {#fuchsia.factory.camera/Controller.StopStreaming}

<p>Stops streaming.
This is safe to call even if there are no active streams.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Isp {#Isp}
*Defined in [fuchsia.factory.camera/factory.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/factory/factory.test.fidl#127)*

<p>This interface provides access to factory-only functionality in the ISP driver.</p>

### GetOtpData {#fuchsia.factory.camera/Isp.GetOtpData}

<p>Retrieves the data stored in the camera module's One-Time Programmable Memory.</p>
<ul>
<li>response <code>s</code> The operation's status code:
<code>ZX_OK</code> if the operation succeeded.
<code>ZX_ERR_IO</code> if the camera module is not initialized or is otherwise
unavailable.
<code>ZX_ERR_NOT_SUPPORTED</code> if the camera module does not have an OTP.</li>
<li>response <code>otp_data</code> A handle to a VMO containing the requested OTP data.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### GetSensorTemperature {#fuchsia.factory.camera/Isp.GetSensorTemperature}

<p>Retrieves the sensor's temperature.</p>
<ul>
<li>response <code>s</code> The operation's status code:
<code>ZX_OK</code> if the operation succeeded.
<code>ZX_ERR_IO</code> if the sensor is not initialized or is otherwise unavailable.
<code>ZX_ERR_NOT_SUPPORTED</code> if the sensor does not support this feature.</li>
<li>response <code>temp</code> The sensor's operating temperature (in degrees Kelvin).</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>temp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### SetAEMode {#fuchsia.factory.camera/Isp.SetAEMode}

<p>Enables or disables the ISP's Auto Exposure feature.</p>
<ul>
<li>request <code>mode</code> An AE mode.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#ExposureMode'>ExposureMode</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetAWBMode {#fuchsia.factory.camera/Isp.SetAWBMode}

<p>Enables or disables the ISP's Auto White Balance (AWB) feature.</p>
<ul>
<li>request <code>mode</code> An AWB mode.</li>
<li>request <code>temp</code> The white balance temperature to use (in degrees Kelvin).
Has no effect if the mode is not set to MANUAL.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#WhiteBalanceMode'>WhiteBalanceMode</a></code>
            </td>
        </tr><tr>
            <td><code>temp</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetExposure {#fuchsia.factory.camera/Isp.SetExposure}

<p>Sets the parameters for the sensor's manual exposure settings.</p>
<ul>
<li>request <code>integration_time</code> The sensor's integration time parameter.
Has no effect if the AE mode is not set to FULL_MANUAL or
MANUAL_EXPOSURE_TIME.</li>
<li>request <code>analog_gain</code> The sensor's analog gain parameter.
Has no effect if the AE mode is not set to FULL_MANUAL or
MANUAL_GAIN.</li>
<li>request <code>digital_gain</code> The sensor's digital gain parameter.
Has no effect if the AE mode is not set to FULL_MANUAL or
MANUAL_GAIN.</li>
</ul>
<ul>
<li>See <a class='link' href='#camera-sensor.banjo'>camera-sensor.banjo</a> for more information on these params:
//sdk/banjo/ddk.protocol.camera.sensor/camera-sensor.banjo</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>integration_time</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>analog_gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>digital_gain</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetSensorMode {#fuchsia.factory.camera/Isp.SetSensorMode}

<p>Selects the sensor mode.</p>
<ul>
<li>request <code>mode</code> The index of one of the predefined sensor modes (fps, resolution,
etc).</li>
</ul>
<ul>
<li>See <a class='link' href='#camera-sensor.banjo'>camera-sensor.banjo</a> for more information on this param:
//sdk/banjo/ddk.protocol.camera.sensor/camera-sensor.banjo</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetTestPatternMode {#fuchsia.factory.camera/Isp.SetTestPatternMode}

<p>Selects the sensor test pattern mode.</p>
<ul>
<li>request <code>mode</code> One of the predefined sensor test pattern modes.</li>
</ul>
<ul>
<li>See <a class='link' href='#camera-sensor.banjo'>camera-sensor.banjo</a> for more information on this param:
//sdk/banjo/ddk.protocol.camera.sensor/camera-sensor.banjo</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>mode</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### ExposureMode {#ExposureMode}
Type: <code>uint8</code>

*Defined in [fuchsia.factory.camera/factory.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/factory/factory.test.fidl#15)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>AUTO</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>FULL_MANUAL</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>MANUAL_GAIN</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>MANUAL_EXPOSURE_TIME</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### WhiteBalanceMode {#WhiteBalanceMode}
Type: <code>uint8</code>

*Defined in [fuchsia.factory.camera/factory.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/camera/bin/factory/factory.test.fidl#10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>AUTO</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>MANUAL</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>











