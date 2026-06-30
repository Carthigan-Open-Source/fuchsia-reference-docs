<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.input.report

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## InputDevice {#InputDevice}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=41)*
<p>An <code>InputDevice</code> driver represents a single physical input device.
The InputDevice maintains an internal FIFO of <code>MAX_DEVICE_REPORT_COUNT</code>
reports for each client that connects. Reports are removed from the FIFO
once they are read by the client. If the FIFO is full, it will drop the
oldest report to make room for an incoming report.</p>


### GetDescriptor {#InputDevice.GetDescriptor}

<p>Gets the device descriptor for this device.</p>



#### Request {#InputDevice.GetDescriptor_Request}

&lt;EMPTY&gt;


#### Response {#InputDevice.GetDescriptor_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
        </tr>
</table>

### GetFeatureReport {#InputDevice.GetFeatureReport}

<p>Get the feature report for a given device. This requests the state of
the device's features.</p>



#### Request {#InputDevice.GetFeatureReport_Request}

&lt;EMPTY&gt;


#### Response {#InputDevice.GetFeatureReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InputDevice_GetFeatureReport_Result'>InputDevice_GetFeatureReport_Result</a></code>
            </td>
        </tr>
</table>

### GetInputReport {#InputDevice.GetInputReport}

<p>For general cases, InputReportReader is the preferred way of getting
InputReports. For devices that don't send InputReports naturally, this
method can be used to request a report from the device type indicated.
Does not block, and returns ZX_ERR_NOT_SUPPORTED if <code>GetInputReport</code> or
<code>device_type</code> are not supported.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>



#### Request {#InputDevice.GetInputReport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>device_type</code></td>
            <td>
                <code><a class='link' href='#DeviceType'>DeviceType</a></code>
            </td>
        </tr>
</table>


#### Response {#InputDevice.GetInputReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InputDevice_GetInputReport_Result'>InputDevice_GetInputReport_Result</a></code>
            </td>
        </tr>
</table>

### GetInputReportsReader {#InputDevice.GetInputReportsReader}

<p>Open a new InputReportsReader on this device. Each reader receives
their own reports.</p>



#### Request {#InputDevice.GetInputReportsReader_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>reader</code></td>
            <td>
                <code>server_end:<a class='link' href='#InputReportsReader'>InputReportsReader</a></code>
            </td>
        </tr>
</table>


### SendOutputReport {#InputDevice.SendOutputReport}

<p>Send a single output report to the device. This will throw an error
if the output report does not follow the OutputDescriptor.</p>



#### Request {#InputDevice.SendOutputReport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#OutputReport'>OutputReport</a></code>
            </td>
        </tr>
</table>


#### Response {#InputDevice.SendOutputReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InputDevice_SendOutputReport_Result'>InputDevice_SendOutputReport_Result</a></code>
            </td>
        </tr>
</table>

### SetFeatureReport {#InputDevice.SetFeatureReport}

<p>Set the feature report for a given device. This sets the state of
the device's features.</p>



#### Request {#InputDevice.SetFeatureReport_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#FeatureReport'>FeatureReport</a></code>
            </td>
        </tr>
</table>


#### Response {#InputDevice.SetFeatureReport_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InputDevice_SetFeatureReport_Result'>InputDevice_SetFeatureReport_Result</a></code>
            </td>
        </tr>
</table>

## InputReportsReader {#InputReportsReader}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=24)*
<p>Each <code>InputReportsReader</code> has its own FIFO of InputReports that it maintains.
When ReadInputReports is called it drains the InputReports FIFO.
If too many InputReports are created before the FIFO is drained, then
the oldest InputReport will be silently discarded.</p>


### ReadInputReports {#InputReportsReader.ReadInputReports}

<p>This is a Hanging-Get function to read the reports in the
InputReport FIFO. This will not reply until there is at least one
report available.
If there is already one outstanding Hanging-Get, calling this
again will return ZX_ERR_ALREADY_BOUND.</p>



#### Request {#InputReportsReader.ReadInputReports_Request}

&lt;EMPTY&gt;


#### Response {#InputReportsReader.ReadInputReports_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#InputReportsReader_ReadInputReports_Result'>InputReportsReader_ReadInputReports_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Axis  {#Axis data-text="Axis"}
*Defined in [fuchsia.input.report/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/units.fidl;l=67)*
<p>An <code>Axis</code> is defined as a <code>range</code> and a <code>unit</code>.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Axis.range">
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Axis.unit">
            <td><code>unit</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InputDevice_GetFeatureReport_Response  {#InputDevice_GetFeatureReport_Response data-text="InputDevice_GetFeatureReport_Response"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=61)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InputDevice_GetFeatureReport_Response.report">
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#FeatureReport'>FeatureReport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InputDevice_GetInputReport_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InputDevice_GetInputReport_Response data-text="InputDevice_GetInputReport_Response"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=79)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InputDevice_GetInputReport_Response.report">
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#InputReport'>InputReport</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InputDevice_SendOutputReport_Response  {#InputDevice_SendOutputReport_Response data-text="InputDevice_SendOutputReport_Response"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=57)*

&lt;EMPTY&gt;

### InputDevice_SetFeatureReport_Response  {#InputDevice_SetFeatureReport_Response data-text="InputDevice_SetFeatureReport_Response"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=69)*

&lt;EMPTY&gt;

### InputReportsReader_ReadInputReports_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InputReportsReader_ReadInputReports_Response data-text="InputReportsReader_ReadInputReports_Response"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=30)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InputReportsReader_ReadInputReports_Response.reports">
            <td><code>reports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InputReport'>InputReport</a>&gt;:50</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Range  {#Range data-text="Range"}
*Defined in [fuchsia.input.report/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/units.fidl;l=61)*
<p>Describe a <code>Range</code> of values.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Range.min">
            <td><code>min</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Range.max">
            <td><code>max</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SensorAxis  {#SensorAxis data-text="SensorAxis"}
*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=47)*
<p>A <code>SensorAxis</code> is a normal <code>Axis</code> with an additional <code>SensorType</code> to describe what the
axis is measuring.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SensorAxis.axis">
            <td><code>axis</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SensorAxis.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#SensorType'>SensorType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Unit  {#Unit data-text="Unit"}
*Defined in [fuchsia.input.report/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/units.fidl;l=55)*
<p>Describes a given unit by giving the unit and the unit's exponent.
E.g: Nanometers would have type METERS and exponent -9.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Unit.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#UnitType'>UnitType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Unit.exponent">
            <td><code>exponent</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### ConsumerControlButton [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConsumerControlButton data-text="ConsumerControlButton"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/consumer_control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/consumer_control.fidl;l=12)*
<p>These ControlButtons represent on/off buttons whose purpose is to change
the host's configuration.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConsumerControlButton.VOLUME_UP">
<td><h3 id="ConsumerControlButton.VOLUME_UP" class="add-link hide-from-toc">VOLUME_UP</h3></td>
            <td><code>1</code></td>
            <td><p>This button represents increasing volume.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.VOLUME_DOWN">
<td><h3 id="ConsumerControlButton.VOLUME_DOWN" class="add-link hide-from-toc">VOLUME_DOWN</h3></td>
            <td><code>2</code></td>
            <td><p>This button represents decreasing volume.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.PAUSE">
<td><h3 id="ConsumerControlButton.PAUSE" class="add-link hide-from-toc">PAUSE</h3></td>
            <td><code>3</code></td>
            <td><p>This button represents pausing.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.FACTORY_RESET">
<td><h3 id="ConsumerControlButton.FACTORY_RESET" class="add-link hide-from-toc">FACTORY_RESET</h3></td>
            <td><code>4</code></td>
            <td><p>This button represents factory resetting the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.MIC_MUTE">
<td><h3 id="ConsumerControlButton.MIC_MUTE" class="add-link hide-from-toc">MIC_MUTE</h3></td>
            <td><code>5</code></td>
            <td><p>This button represents muting the microphone on the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.REBOOT">
<td><h3 id="ConsumerControlButton.REBOOT" class="add-link hide-from-toc">REBOOT</h3></td>
            <td><code>6</code></td>
            <td><p>This button represents rebooting the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.CAMERA_DISABLE">
<td><h3 id="ConsumerControlButton.CAMERA_DISABLE" class="add-link hide-from-toc">CAMERA_DISABLE</h3></td>
            <td><code>7</code></td>
            <td><p>This button represents disabling the camera on the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.FUNCTION">
<td><h3 id="ConsumerControlButton.FUNCTION" class="add-link hide-from-toc">FUNCTION</h3></td>
            <td><code>8</code></td>
            <td><p>This button represents a function.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.POWER">
<td><h3 id="ConsumerControlButton.POWER" class="add-link hide-from-toc">POWER</h3></td>
            <td><code>9</code></td>
            <td><p>This button represents a power button.</p>
</td>
        </tr>
</table>

### DeviceType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#DeviceType data-text="DeviceType"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=12)*
<p>The InputReport field to be populated by InputDevice.GetInputReport.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DeviceType.MOUSE">
<td><h3 id="DeviceType.MOUSE" class="add-link hide-from-toc">MOUSE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="DeviceType.SENSOR">
<td><h3 id="DeviceType.SENSOR" class="add-link hide-from-toc">SENSOR</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="DeviceType.TOUCH">
<td><h3 id="DeviceType.TOUCH" class="add-link hide-from-toc">TOUCH</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="DeviceType.KEYBOARD">
<td><h3 id="DeviceType.KEYBOARD" class="add-link hide-from-toc">KEYBOARD</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="DeviceType.CONSUMER_CONTROL">
<td><h3 id="DeviceType.CONSUMER_CONTROL" class="add-link hide-from-toc">CONSUMER_CONTROL</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>

### LedType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#LedType data-text="LedType"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/led.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/led.fidl;l=10)*
<p>An LedType represents an LED on a device that can be turned on or off.
When applicable, the definition of each LED is derived from one of the
following sources albeit with a Fuchsia-specific numeric value:</p>
<ul>
<li>USB HID usage codes for usage page 0x0008 (LED)</li>
</ul>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="LedType.NUM_LOCK">
<td><h3 id="LedType.NUM_LOCK" class="add-link hide-from-toc">NUM_LOCK</h3></td>
            <td><code>1</code></td>
            <td><p>LED to indicate a Keyboard's number lock is enabled.
Corresponds to USB HID page 0x0008 usage 0x0001</p>
</td>
        </tr>
        <tr id="LedType.CAPS_LOCK">
<td><h3 id="LedType.CAPS_LOCK" class="add-link hide-from-toc">CAPS_LOCK</h3></td>
            <td><code>2</code></td>
            <td><p>LED to indicate a Keyboard's capital lock is enabled.
Corresponds to USB HID page 0x0008 usage 0x0002</p>
</td>
        </tr>
        <tr id="LedType.SCROLL_LOCK">
<td><h3 id="LedType.SCROLL_LOCK" class="add-link hide-from-toc">SCROLL_LOCK</h3></td>
            <td><code>3</code></td>
            <td><p>LED to indicate a Keyboard's scroll lock is enabled.
Corresponds to USB HID page 0x0008 usage 0x0003</p>
</td>
        </tr>
        <tr id="LedType.COMPOSE">
<td><h3 id="LedType.COMPOSE" class="add-link hide-from-toc">COMPOSE</h3></td>
            <td><code>4</code></td>
            <td><p>LED to indicate a Keyboard's composition mode is enabled.
Corresponds to USB HID page 0x0008 usage 0x0004</p>
</td>
        </tr>
        <tr id="LedType.KANA">
<td><h3 id="LedType.KANA" class="add-link hide-from-toc">KANA</h3></td>
            <td><code>5</code></td>
            <td><p>LED to indicate a Keyboard's Kana mode is enabled.
Corresponds to USB HID page 0x0008 usage 0x0005</p>
</td>
        </tr>
</table>

### SensorReportingState [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SensorReportingState data-text="SensorReportingState"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=69)*
<p><code>SensorReportingState</code> determines when a sensor will send reports.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SensorReportingState.REPORT_NO_EVENTS">
<td><h3 id="SensorReportingState.REPORT_NO_EVENTS" class="add-link hide-from-toc">REPORT_NO_EVENTS</h3></td>
            <td><code>1</code></td>
            <td><p>No events will be sent from the sensor.</p>
</td>
        </tr>
        <tr id="SensorReportingState.REPORT_ALL_EVENTS">
<td><h3 id="SensorReportingState.REPORT_ALL_EVENTS" class="add-link hide-from-toc">REPORT_ALL_EVENTS</h3></td>
            <td><code>2</code></td>
            <td><p>All events will be sent from the sensor. For most sensors, this
frequency can be set by <code>report_interval</code>.</p>
</td>
        </tr>
        <tr id="SensorReportingState.REPORT_THRESHOLD_EVENTS">
<td><h3 id="SensorReportingState.REPORT_THRESHOLD_EVENTS" class="add-link hide-from-toc">REPORT_THRESHOLD_EVENTS</h3></td>
            <td><code>3</code></td>
            <td><p>Only events that cross a threshold will be reported.</p>
</td>
        </tr>
</table>

### SensorType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SensorType data-text="SensorType"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=16)*
<p>Each sensor value has a corresponding SensorType, which explains what the
value is measuring in the world.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SensorType.ACCELEROMETER_X">
<td><h3 id="SensorType.ACCELEROMETER_X" class="add-link hide-from-toc">ACCELEROMETER_X</h3></td>
            <td><code>1</code></td>
            <td><p>Acceleration on the X axis.</p>
</td>
        </tr>
        <tr id="SensorType.ACCELEROMETER_Y">
<td><h3 id="SensorType.ACCELEROMETER_Y" class="add-link hide-from-toc">ACCELEROMETER_Y</h3></td>
            <td><code>2</code></td>
            <td><p>Acceleration on the Y axis.</p>
</td>
        </tr>
        <tr id="SensorType.ACCELEROMETER_Z">
<td><h3 id="SensorType.ACCELEROMETER_Z" class="add-link hide-from-toc">ACCELEROMETER_Z</h3></td>
            <td><code>3</code></td>
            <td><p>Acceleration on the Z axis.</p>
</td>
        </tr>
        <tr id="SensorType.MAGNETOMETER_X">
<td><h3 id="SensorType.MAGNETOMETER_X" class="add-link hide-from-toc">MAGNETOMETER_X</h3></td>
            <td><code>4</code></td>
            <td><p>Strength of the Magnetic Field in the X axis.</p>
</td>
        </tr>
        <tr id="SensorType.MAGNETOMETER_Y">
<td><h3 id="SensorType.MAGNETOMETER_Y" class="add-link hide-from-toc">MAGNETOMETER_Y</h3></td>
            <td><code>5</code></td>
            <td><p>Strength of the Magnetic Field in the Y axis.</p>
</td>
        </tr>
        <tr id="SensorType.MAGNETOMETER_Z">
<td><h3 id="SensorType.MAGNETOMETER_Z" class="add-link hide-from-toc">MAGNETOMETER_Z</h3></td>
            <td><code>6</code></td>
            <td><p>Strength of the Magnetic Field in the Z axis.</p>
</td>
        </tr>
        <tr id="SensorType.GYROSCOPE_X">
<td><h3 id="SensorType.GYROSCOPE_X" class="add-link hide-from-toc">GYROSCOPE_X</h3></td>
            <td><code>7</code></td>
            <td><p>Angular Velocity in the X direction moving counter-clockwise.</p>
</td>
        </tr>
        <tr id="SensorType.GYROSCOPE_Y">
<td><h3 id="SensorType.GYROSCOPE_Y" class="add-link hide-from-toc">GYROSCOPE_Y</h3></td>
            <td><code>8</code></td>
            <td><p>Angular Velocity in the Y direction moving counter-clockwise.</p>
</td>
        </tr>
        <tr id="SensorType.GYROSCOPE_Z">
<td><h3 id="SensorType.GYROSCOPE_Z" class="add-link hide-from-toc">GYROSCOPE_Z</h3></td>
            <td><code>9</code></td>
            <td><p>Angular Velocity in the Z direction moving counter-clockwise.</p>
</td>
        </tr>
        <tr id="SensorType.LIGHT_ILLUMINANCE">
<td><h3 id="SensorType.LIGHT_ILLUMINANCE" class="add-link hide-from-toc">LIGHT_ILLUMINANCE</h3></td>
            <td><code>10</code></td>
            <td><p>Ambient level of Light.</p>
</td>
        </tr>
        <tr id="SensorType.LIGHT_RED">
<td><h3 id="SensorType.LIGHT_RED" class="add-link hide-from-toc">LIGHT_RED</h3></td>
            <td><code>11</code></td>
            <td><p>Ambient level of Red Light.</p>
</td>
        </tr>
        <tr id="SensorType.LIGHT_GREEN">
<td><h3 id="SensorType.LIGHT_GREEN" class="add-link hide-from-toc">LIGHT_GREEN</h3></td>
            <td><code>12</code></td>
            <td><p>Ambient level of Green Light.</p>
</td>
        </tr>
        <tr id="SensorType.LIGHT_BLUE">
<td><h3 id="SensorType.LIGHT_BLUE" class="add-link hide-from-toc">LIGHT_BLUE</h3></td>
            <td><code>13</code></td>
            <td><p>Ambient level of Blue Light.</p>
</td>
        </tr>
</table>

### TouchButton [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TouchButton data-text="TouchButton"}
Type: <code>uint8</code>

*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=158)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TouchButton.PALM">
<td><h3 id="TouchButton.PALM" class="add-link hide-from-toc">PALM</h3></td>
            <td><code>1</code></td>
            <td><p>Represents palm on touchscreen.</p>
</td>
        </tr>
        <tr id="TouchButton.SWIPE_UP">
<td><h3 id="TouchButton.SWIPE_UP" class="add-link hide-from-toc">SWIPE_UP</h3></td>
            <td><code>2</code></td>
            <td><p>Represents a swipe up gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="TouchButton.SWIPE_LEFT">
<td><h3 id="TouchButton.SWIPE_LEFT" class="add-link hide-from-toc">SWIPE_LEFT</h3></td>
            <td><code>3</code></td>
            <td><p>Represents a swipe left gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="TouchButton.SWIPE_RIGHT">
<td><h3 id="TouchButton.SWIPE_RIGHT" class="add-link hide-from-toc">SWIPE_RIGHT</h3></td>
            <td><code>4</code></td>
            <td><p>Represents a swipe right gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
        <tr id="TouchButton.SWIPE_DOWN">
<td><h3 id="TouchButton.SWIPE_DOWN" class="add-link hide-from-toc">SWIPE_DOWN</h3></td>
            <td><code>5</code></td>
            <td><p>Represents a swipe down gesture on the touchscreen.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 31</span></div>
</td>
        </tr>
</table>

### TouchConfigurationInputMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TouchConfigurationInputMode data-text="TouchConfigurationInputMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=77)*
<p>Input mode indicating which top-level collection should be used for input reporting.
These values must correspond to the input modes defined in 16.7 of the HID Usage Tables
for Universal Serial Bus (USB) Spec (https://usb.org/sites/default/files/hut1_22.pdf).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TouchConfigurationInputMode.MOUSE_COLLECTION">
<td><h3 id="TouchConfigurationInputMode.MOUSE_COLLECTION" class="add-link hide-from-toc">MOUSE_COLLECTION</h3></td>
            <td><code>0</code></td>
            <td><p>Use the Mouse Collection for reporting data.</p>
</td>
        </tr>
        <tr id="TouchConfigurationInputMode.WINDOWS_PRECISION_TOUCHPAD_COLLECTION">
<td><h3 id="TouchConfigurationInputMode.WINDOWS_PRECISION_TOUCHPAD_COLLECTION" class="add-link hide-from-toc">WINDOWS_PRECISION_TOUCHPAD_COLLECTION</h3></td>
            <td><code>3</code></td>
            <td><p>Use the Windows Precision Touchpad Collection for reporting data. Defined by Windows
Precision Touchpad Required HID Top-Level Collections: https://docs.microsoft.com/
en-us/windows-hardware/design/component-guidelines/windows-precision-touchpad-required
-hid-top-level-collections).</p>
</td>
        </tr>
</table>

### TouchType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TouchType data-text="TouchType"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=12)*
<p>The device type from which the touch originated.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TouchType.TOUCHSCREEN">
<td><h3 id="TouchType.TOUCHSCREEN" class="add-link hide-from-toc">TOUCHSCREEN</h3></td>
            <td><code>1</code></td>
            <td><p>A touch screen has direct finger input associated with a display.</p>
</td>
        </tr>
        <tr id="TouchType.TOUCHPAD">
<td><h3 id="TouchType.TOUCHPAD" class="add-link hide-from-toc">TOUCHPAD</h3></td>
            <td><code>2</code></td>
            <td><p>A touch pad is a pointer device that tracks finger positions.</p>
</td>
        </tr>
</table>

### UnitType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UnitType data-text="UnitType"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/units.fidl;l=12)*
<p>This provides an easy, standardized way to specify units. New units can
be added as needed. Each UnitType should be named after a specific unit that
should be fully distinguished by the name (E.g: Use METERS instead of
DISTANCE). More complicated units that need to be differentiated should
begin with SI_ (for Internation System of Units) or ENGLISH_ (for English
System of Units).</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UnitType.NONE">
<td><h3 id="UnitType.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td><p>The device did not specify units.</p>
</td>
        </tr>
        <tr id="UnitType.OTHER">
<td><h3 id="UnitType.OTHER" class="add-link hide-from-toc">OTHER</h3></td>
            <td><code>1</code></td>
            <td><p>The device specified units that are not convertible to any of the other units.</p>
</td>
        </tr>
        <tr id="UnitType.METERS">
<td><h3 id="UnitType.METERS" class="add-link hide-from-toc">METERS</h3></td>
            <td><code>2</code></td>
            <td><p>A measurement of distance in meters.</p>
</td>
        </tr>
        <tr id="UnitType.GRAMS">
<td><h3 id="UnitType.GRAMS" class="add-link hide-from-toc">GRAMS</h3></td>
            <td><code>3</code></td>
            <td><p>A measurement of mass in grams.</p>
</td>
        </tr>
        <tr id="UnitType.DEGREES">
<td><h3 id="UnitType.DEGREES" class="add-link hide-from-toc">DEGREES</h3></td>
            <td><code>4</code></td>
            <td><p>A measurement of rotation in degrees.</p>
</td>
        </tr>
        <tr id="UnitType.ENGLISH_ANGULAR_VELOCITY">
<td><h3 id="UnitType.ENGLISH_ANGULAR_VELOCITY" class="add-link hide-from-toc">ENGLISH_ANGULAR_VELOCITY</h3></td>
            <td><code>5</code></td>
            <td><p>A measurement of angular velocity in degrees per second.</p>
</td>
        </tr>
        <tr id="UnitType.SI_LINEAR_VELOCITY">
<td><h3 id="UnitType.SI_LINEAR_VELOCITY" class="add-link hide-from-toc">SI_LINEAR_VELOCITY</h3></td>
            <td><code>6</code></td>
            <td><p>A measurement of linear velocity in meters per second.</p>
</td>
        </tr>
        <tr id="UnitType.SI_LINEAR_ACCELERATION">
<td><h3 id="UnitType.SI_LINEAR_ACCELERATION" class="add-link hide-from-toc">SI_LINEAR_ACCELERATION</h3></td>
            <td><code>7</code></td>
            <td><p>A measurement of acceleration in meters per second squared.</p>
</td>
        </tr>
        <tr id="UnitType.WEBERS">
<td><h3 id="UnitType.WEBERS" class="add-link hide-from-toc">WEBERS</h3></td>
            <td><code>8</code></td>
            <td><p>A measure of magnetic flux in webers.</p>
</td>
        </tr>
        <tr id="UnitType.CANDELAS">
<td><h3 id="UnitType.CANDELAS" class="add-link hide-from-toc">CANDELAS</h3></td>
            <td><code>9</code></td>
            <td><p>A measurement of luminous intensity in candelas.</p>
</td>
        </tr>
        <tr id="UnitType.PASCALS">
<td><h3 id="UnitType.PASCALS" class="add-link hide-from-toc">PASCALS</h3></td>
            <td><code>10</code></td>
            <td><p>A measurement of pressure in pascals.</p>
</td>
        </tr>
        <tr id="UnitType.LUX">
<td><h3 id="UnitType.LUX" class="add-link hide-from-toc">LUX</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="UnitType.SECONDS">
<td><h3 id="UnitType.SECONDS" class="add-link hide-from-toc">SECONDS</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
</table>

### VendorGoogleProductId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VendorGoogleProductId data-text="VendorGoogleProductId"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/device_ids.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device_ids.fidl;l=19)*
<p>Below are ProductIds which represents which product this Input device represents. If the
Input device is a HID device, the ProductId maps directly to the HID
ProductId. If the Input device is not a HID device, then the ProductId
will be greater than 0xFFFF, which is the max HID ProductId.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VendorGoogleProductId.FOCALTECH_TOUCHSCREEN">
<td><h3 id="VendorGoogleProductId.FOCALTECH_TOUCHSCREEN" class="add-link hide-from-toc">FOCALTECH_TOUCHSCREEN</h3></td>
            <td><code>65537</code></td>
            <td><p>Below are the non-HID VendorIds</p>
</td>
        </tr>
        <tr id="VendorGoogleProductId.AMS_LIGHT_SENSOR">
<td><h3 id="VendorGoogleProductId.AMS_LIGHT_SENSOR" class="add-link hide-from-toc">AMS_LIGHT_SENSOR</h3></td>
            <td><code>65538</code></td>
            <td></td>
        </tr>
        <tr id="VendorGoogleProductId.PC_PS2_KEYBOARD">
<td><h3 id="VendorGoogleProductId.PC_PS2_KEYBOARD" class="add-link hide-from-toc">PC_PS2_KEYBOARD</h3></td>
            <td><code>65539</code></td>
            <td></td>
        </tr>
        <tr id="VendorGoogleProductId.PC_PS2_MOUSE">
<td><h3 id="VendorGoogleProductId.PC_PS2_MOUSE" class="add-link hide-from-toc">PC_PS2_MOUSE</h3></td>
            <td><code>65540</code></td>
            <td></td>
        </tr>
        <tr id="VendorGoogleProductId.ADC_BUTTONS">
<td><h3 id="VendorGoogleProductId.ADC_BUTTONS" class="add-link hide-from-toc">ADC_BUTTONS</h3></td>
            <td><code>65541</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VendorGoogleProductId.GOODIX_TOUCHSCREEN">
<td><h3 id="VendorGoogleProductId.GOODIX_TOUCHSCREEN" class="add-link hide-from-toc">GOODIX_TOUCHSCREEN</h3></td>
            <td><code>65542</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VendorGoogleProductId.HID_BUTTONS">
<td><h3 id="VendorGoogleProductId.HID_BUTTONS" class="add-link hide-from-toc">HID_BUTTONS</h3></td>
            <td><code>65543</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VendorGoogleProductId.VIRTIO_MOUSE">
<td><h3 id="VendorGoogleProductId.VIRTIO_MOUSE" class="add-link hide-from-toc">VIRTIO_MOUSE</h3></td>
            <td><code>65544</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VendorGoogleProductId.VIRTIO_KEYBOARD">
<td><h3 id="VendorGoogleProductId.VIRTIO_KEYBOARD" class="add-link hide-from-toc">VIRTIO_KEYBOARD</h3></td>
            <td><code>65545</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VendorGoogleProductId.VIRTIO_TOUCHSCREEN">
<td><h3 id="VendorGoogleProductId.VIRTIO_TOUCHSCREEN" class="add-link hide-from-toc">VIRTIO_TOUCHSCREEN</h3></td>
            <td><code>65546</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="VendorGoogleProductId.GOLDFISH_ACCELERATION_SENSOR">
<td><h3 id="VendorGoogleProductId.GOLDFISH_ACCELERATION_SENSOR" class="add-link hide-from-toc">GOLDFISH_ACCELERATION_SENSOR</h3></td>
            <td><code>2417819649</code></td>
            <td></td>
        </tr>
        <tr id="VendorGoogleProductId.GOLDFISH_GYROSCOPE_SENSOR">
<td><h3 id="VendorGoogleProductId.GOLDFISH_GYROSCOPE_SENSOR" class="add-link hide-from-toc">GOLDFISH_GYROSCOPE_SENSOR</h3></td>
            <td><code>2417819650</code></td>
            <td></td>
        </tr>
        <tr id="VendorGoogleProductId.GOLDFISH_RGBC_LIGHT_SENSOR">
<td><h3 id="VendorGoogleProductId.GOLDFISH_RGBC_LIGHT_SENSOR" class="add-link hide-from-toc">GOLDFISH_RGBC_LIGHT_SENSOR</h3></td>
            <td><code>2417819651</code></td>
            <td></td>
        </tr>
</table>

### VendorId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#VendorId data-text="VendorId"}
Type: <code>uint32</code>

*Defined in [fuchsia.input.report/device_ids.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device_ids.fidl;l=10)*
<p>The VendorId represents the vendor that created this Input device. If the
Input device is a HID device, the VendorId maps directly to the HID
VendorId. If the Input device is not a HID device, then the VendorId
will be greater than 0xFFFF, which is the max HID VendorId.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="VendorId.GOOGLE">
<td><h3 id="VendorId.GOOGLE" class="add-link hide-from-toc">GOOGLE</h3></td>
            <td><code>6353</code></td>
            <td><p>Below are the HID VendorIds, range 0x0000 - 0xFFFF.</p>
</td>
        </tr>
</table>


## **TABLES**

### ConsumerControlDescriptor  {#ConsumerControlDescriptor data-text="ConsumerControlDescriptor"}


*Defined in [fuchsia.input.report/consumer_control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/consumer_control.fidl;l=51)*
<p>A Fuchsia ConsumerControl represents a device thats purpose is to change
values on the host. Typical controls are Volume, Power, Media Playback.
(Consider a TV remote to be a typical ConsumerControl).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConsumerControlDescriptor.input">
<td><h3 id="ConsumerControlDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#ConsumerControlInputDescriptor'>ConsumerControlInputDescriptor</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ConsumerControlInputDescriptor  {#ConsumerControlInputDescriptor data-text="ConsumerControlInputDescriptor"}


*Defined in [fuchsia.input.report/consumer_control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/consumer_control.fidl;l=43)*
<p>Describes the format of the input report that will be sent from the
ConsumerControl device to the host.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConsumerControlInputDescriptor.buttons">
<td><h3 id="ConsumerControlInputDescriptor.buttons" class="add-link hide-from-toc">1</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ConsumerControlButton'>ConsumerControlButton</a>&gt;:255</code>
            </td>
            <td><p>The list of buttons that this device contains.</p>
</td>
        </tr>
</table>

### ConsumerControlInputReport  {#ConsumerControlInputReport data-text="ConsumerControlInputReport"}


*Defined in [fuchsia.input.report/consumer_control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/consumer_control.fidl;l=56)*
<p>A single report created by a ConsumerControl device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConsumerControlInputReport.pressed_buttons">
<td><h3 id="ConsumerControlInputReport.pressed_buttons" class="add-link hide-from-toc">1</h3></td>
            <td><code>pressed_buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ConsumerControlButton'>ConsumerControlButton</a>&gt;:255</code>
            </td>
            <td><p>The list of buttons that are currently pressed down.</p>
</td>
        </tr>
</table>

### ContactInputDescriptor  {#ContactInputDescriptor data-text="ContactInputDescriptor"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=20)*
<p><code>ContactInputDescriptor</code> describes the fields associated with a touch on a touch device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ContactInputDescriptor.position_x">
<td><h3 id="ContactInputDescriptor.position_x" class="add-link hide-from-toc">1</h3></td>
            <td><code>position_x</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>Describes the reporting of the x-axis.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ContactInputDescriptor.position_y">
<td><h3 id="ContactInputDescriptor.position_y" class="add-link hide-from-toc">2</h3></td>
            <td><code>position_y</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>Describes the reporting of the y-axis.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ContactInputDescriptor.pressure">
<td><h3 id="ContactInputDescriptor.pressure" class="add-link hide-from-toc">3</h3></td>
            <td><code>pressure</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>Pressure of the contact.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="ContactInputDescriptor.contact_width">
<td><h3 id="ContactInputDescriptor.contact_width" class="add-link hide-from-toc">4</h3></td>
            <td><code>contact_width</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>Width of the area of contact.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="ContactInputDescriptor.contact_height">
<td><h3 id="ContactInputDescriptor.contact_height" class="add-link hide-from-toc">5</h3></td>
            <td><code>contact_height</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>Height of the area of contact.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### ContactInputReport  {#ContactInputReport data-text="ContactInputReport"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=111)*
<p><code>ContactInputReport</code> describes one touch on a touch device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ContactInputReport.contact_id">
<td><h3 id="ContactInputReport.contact_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>contact_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Identifier for this contact.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ContactInputReport.position_x">
<td><h3 id="ContactInputReport.position_x" class="add-link hide-from-toc">2</h3></td>
            <td><code>position_x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>A contact's position on the x axis.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ContactInputReport.position_y">
<td><h3 id="ContactInputReport.position_y" class="add-link hide-from-toc">3</h3></td>
            <td><code>position_y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>A contact's position on the y axis.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="ContactInputReport.pressure">
<td><h3 id="ContactInputReport.pressure" class="add-link hide-from-toc">4</h3></td>
            <td><code>pressure</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Pressure of the contact.</p>
<p>Required iff <code>pressure</code> is present in the descriptor.</p>
</td>
        </tr>
        <tr id="ContactInputReport.contact_width">
<td><h3 id="ContactInputReport.contact_width" class="add-link hide-from-toc">5</h3></td>
            <td><code>contact_width</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Width of the bounding box around the touch contact. Combined with
<code>contact_height</code>, this describes the area of the touch contact.
<code>contact_width</code> and <code>contact_height</code> should both have units of distance,
and they should be in the same units as <code>position_x</code> and <code>position_y</code>.</p>
<p>Required iff <code>contact_width</code> is present in the descriptor.</p>
</td>
        </tr>
        <tr id="ContactInputReport.contact_height">
<td><h3 id="ContactInputReport.contact_height" class="add-link hide-from-toc">6</h3></td>
            <td><code>contact_height</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Height of the bounding box around the touch contact. Combined with
<code>contact_width</code>, this describes the area of the touch contact.
<code>contact_width</code> and <code>contact_height</code> should both have units of distance,
and they should be in the same units as <code>position_x</code> and <code>position_y</code>.</p>
<p>Required iff <code>contact_height</code> is present in the descriptor.</p>
</td>
        </tr>
        <tr id="ContactInputReport.confidence">
<td><h3 id="ContactInputReport.confidence" class="add-link hide-from-toc">7</h3></td>
            <td><code>confidence</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Also known as touch valid. Indicates the device’s confidence that the touch
contact was an intended, valid contact. The device should report 0 if the
contact is not a valid touch. The device should report 1 if the contact is
intended and valid (e.g. a pointing touch).</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### DeviceDescriptor  {#DeviceDescriptor data-text="DeviceDescriptor"}


*Defined in [fuchsia.input.report/descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/descriptor.fidl;l=51)*
<p><code>DeviceDescriptor</code> describes a physical input device. Some physical devices may
send multiple types of reports (E.g: a physical touchscreen can send touch and
stylus reports, so it will have both a TouchDescriptor and a StylusDescriptor).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceDescriptor.mouse">
<td><h3 id="DeviceDescriptor.mouse" class="add-link hide-from-toc">2</h3></td>
            <td><code>mouse</code></td>
            <td>
                <code><a class='link' href='#MouseDescriptor'>MouseDescriptor</a></code>
            </td>
            <td><p>Describes the mouse part of the device.</p>
<p>Optional. Present iff the device is/has a mouse.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.sensor">
<td><h3 id="DeviceDescriptor.sensor" class="add-link hide-from-toc">3</h3></td>
            <td><code>sensor</code></td>
            <td>
                <code><a class='link' href='#SensorDescriptor'>SensorDescriptor</a></code>
            </td>
            <td><p>Describes the sensor part of the device.</p>
<p>Optional. Present iff the device is/has a sensor.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.touch">
<td><h3 id="DeviceDescriptor.touch" class="add-link hide-from-toc">4</h3></td>
            <td><code>touch</code></td>
            <td>
                <code><a class='link' href='#TouchDescriptor'>TouchDescriptor</a></code>
            </td>
            <td><p>Describes the touch part (such as a touchscreen or touchpad) of the
device.</p>
<p>Optional. Present iff the device is/has a touch device.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.keyboard">
<td><h3 id="DeviceDescriptor.keyboard" class="add-link hide-from-toc">5</h3></td>
            <td><code>keyboard</code></td>
            <td>
                <code><a class='link' href='#KeyboardDescriptor'>KeyboardDescriptor</a></code>
            </td>
            <td><p>Describes the keyboard part of the device.</p>
<p>Optional. Present iff the device is/has a keyboard.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.consumer_control">
<td><h3 id="DeviceDescriptor.consumer_control" class="add-link hide-from-toc">6</h3></td>
            <td><code>consumer_control</code></td>
            <td>
                <code><a class='link' href='#ConsumerControlDescriptor'>ConsumerControlDescriptor</a></code>
            </td>
            <td><p>Describes the consumer control part of the device.</p>
<p>Optional. Present iff the device is/has a consumer control device.</p>
</td>
        </tr>
        <tr id="DeviceDescriptor.device_information">
<td><h3 id="DeviceDescriptor.device_information" class="add-link hide-from-toc">7</h3></td>
            <td><code>device_information</code></td>
            <td>
                <code><a class='link' href='#DeviceInformation'>DeviceInformation</a></code>
            </td>
            <td><p>Identifies the physical device.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### DeviceInformation  {#DeviceInformation data-text="DeviceInformation"}


*Defined in [fuchsia.input.report/descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/descriptor.fidl;l=17)*
<p>DeviceInformation provides more information about the device and lets a
client distinguish between devices (e.g between two touchscreens that come
from different vendors). If the device is a HID device, then the id
information will come from the device itself. Other, non-HID devices may
assign the ids in the driver, so it will be the driver author's
responsibility to assign sensible ids.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceInformation.vendor_id">
<td><h3 id="DeviceInformation.vendor_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>vendor_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="DeviceInformation.product_id">
<td><h3 id="DeviceInformation.product_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>product_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="DeviceInformation.version">
<td><h3 id="DeviceInformation.version" class="add-link hide-from-toc">3</h3></td>
            <td><code>version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Optional.</p>
</td>
        </tr>
        <tr id="DeviceInformation.polling_rate">
<td><h3 id="DeviceInformation.polling_rate" class="add-link hide-from-toc">4</h3></td>
            <td><code>polling_rate</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>The time interval between each poll of the device.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="DeviceInformation.manufacturer_name">
<td><h3 id="DeviceInformation.manufacturer_name" class="add-link hide-from-toc">5</h3></td>
            <td><code>manufacturer_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Human-readable name of the manufacturer. Optional.
Must be non-empty if present.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DeviceInformation.product_name">
<td><h3 id="DeviceInformation.product_name" class="add-link hide-from-toc">6</h3></td>
            <td><code>product_name</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Human-readable name of the product. Optional.
Must be non-empty if present.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="DeviceInformation.serial_number">
<td><h3 id="DeviceInformation.serial_number" class="add-link hide-from-toc">7</h3></td>
            <td><code>serial_number</code></td>
            <td>
                <code>string:256</code>
            </td>
            <td><p>Serial number of the device. Optional.
Must be non-empty if present.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### FeatureReport  {#FeatureReport data-text="FeatureReport"}


*Defined in [fuchsia.input.report/report.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/report.fidl;l=63)*
<p>A single report containing the feature information for an input device.
Feature reports obtained from the device show the current state of the
device. Sending a feature report to the device sets the device in that
state.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FeatureReport.sensor">
<td><h3 id="FeatureReport.sensor" class="add-link hide-from-toc">1</h3></td>
            <td><code>sensor</code></td>
            <td>
                <code><a class='link' href='#SensorFeatureReport'>SensorFeatureReport</a></code>
            </td>
            <td><p>Optional. Present iff the device is/has a sensor.</p>
</td>
        </tr>
        <tr id="FeatureReport.touch">
<td><h3 id="FeatureReport.touch" class="add-link hide-from-toc">2</h3></td>
            <td><code>touch</code></td>
            <td>
                <code><a class='link' href='#TouchFeatureReport'>TouchFeatureReport</a></code>
            </td>
            <td><p>Optional. Present iff the device is/has a touch device.</p>
</td>
        </tr>
</table>

### InputReport [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InputReport data-text="InputReport"}


*Defined in [fuchsia.input.report/report.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/report.fidl;l=12)*
<p>An <code>InputReport</code> is a single report that is created by an input device.
An <code>InputReport</code> can contain one of many different report types. The report
types are not mutually exclusive. The <code>event_time</code> is the time in
nanoseconds when the report was generated.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InputReport.event_time">
<td><h3 id="InputReport.event_time" class="add-link hide-from-toc">1</h3></td>
            <td><code>event_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Time'>Time</a></code>
            </td>
            <td><p>The monotonic time when the event was generated.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="InputReport.mouse">
<td><h3 id="InputReport.mouse" class="add-link hide-from-toc">2</h3></td>
            <td><code>mouse</code></td>
            <td>
                <code><a class='link' href='#MouseInputReport'>MouseInputReport</a></code>
            </td>
            <td><p>Optional. Present iff the device reports mouse input.</p>
</td>
        </tr>
        <tr id="InputReport.trace_id">
<td><h3 id="InputReport.trace_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>trace_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Unique ID to connect trace async begin/end events.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="InputReport.sensor">
<td><h3 id="InputReport.sensor" class="add-link hide-from-toc">4</h3></td>
            <td><code>sensor</code></td>
            <td>
                <code><a class='link' href='#SensorInputReport'>SensorInputReport</a></code>
            </td>
            <td><p>Optional. Present iff the device reports sensor input.</p>
</td>
        </tr>
        <tr id="InputReport.touch">
<td><h3 id="InputReport.touch" class="add-link hide-from-toc">5</h3></td>
            <td><code>touch</code></td>
            <td>
                <code><a class='link' href='#TouchInputReport'>TouchInputReport</a></code>
            </td>
            <td><p>Optional. Present iff the device reports touch input.</p>
</td>
        </tr>
        <tr id="InputReport.keyboard">
<td><h3 id="InputReport.keyboard" class="add-link hide-from-toc">6</h3></td>
            <td><code>keyboard</code></td>
            <td>
                <code><a class='link' href='#KeyboardInputReport'>KeyboardInputReport</a></code>
            </td>
            <td><p>Optional. Present iff the device reports keyboard input.</p>
</td>
        </tr>
        <tr id="InputReport.consumer_control">
<td><h3 id="InputReport.consumer_control" class="add-link hide-from-toc">7</h3></td>
            <td><code>consumer_control</code></td>
            <td>
                <code><a class='link' href='#ConsumerControlInputReport'>ConsumerControlInputReport</a></code>
            </td>
            <td><p>Optional. Present iff the device reports consumer control input.</p>
</td>
        </tr>
        <tr id="InputReport.report_id">
<td><h3 id="InputReport.report_id" class="add-link hide-from-toc">8</h3></td>
            <td><code>report_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>A device may have multiple input descriptors of the same type. This
field specifies which descriptor this InputReport corresponds to.
Omitted if the device has no more than one descriptor for each type.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="InputReport.wake_lease">
<td><h3 id="InputReport.wake_lease" class="add-link hide-from-toc">9</h3></td>
            <td><code>wake_lease</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>Optional wake lease for power baton passing.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>

### KeyboardDescriptor  {#KeyboardDescriptor data-text="KeyboardDescriptor"}


*Defined in [fuchsia.input.report/keyboard.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=34)*
<p>The capabilities of a keyboard device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardDescriptor.input">
<td><h3 id="KeyboardDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#KeyboardInputDescriptor'>KeyboardInputDescriptor</a></code>
            </td>
            <td><p>Required.</p>
</td>
        </tr>
        <tr id="KeyboardDescriptor.output">
<td><h3 id="KeyboardDescriptor.output" class="add-link hide-from-toc">2</h3></td>
            <td><code>output</code></td>
            <td>
                <code><a class='link' href='#KeyboardOutputDescriptor'>KeyboardOutputDescriptor</a></code>
            </td>
            <td><p>Optional. Present iff the keyboard supports output.</p>
</td>
        </tr>
</table>

### KeyboardInputDescriptor  {#KeyboardInputDescriptor data-text="KeyboardInputDescriptor"}


*Defined in [fuchsia.input.report/keyboard.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=16)*
<p>Describes the format of the input report that will be sent from the keyboard
to the device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardInputDescriptor.keys3">
<td><h3 id="KeyboardInputDescriptor.keys3" class="add-link hide-from-toc">2</h3></td>
            <td><code>keys3</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Key'>Key</a>&gt;:256</code>
            </td>
            <td><p>The list of keys that this keyboard contains. Must be non-empty.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### KeyboardInputReport  {#KeyboardInputReport data-text="KeyboardInputReport"}


*Defined in [fuchsia.input.report/keyboard.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=43)*
<p>A single report created by a keyboard device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardInputReport.pressed_keys3">
<td><h3 id="KeyboardInputReport.pressed_keys3" class="add-link hide-from-toc">2</h3></td>
            <td><code>pressed_keys3</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#Key'>Key</a>&gt;:256</code>
            </td>
            <td><p>The list of keys that are currently pressed down.</p>
<p>Required. Empty iff no keys are pressed.</p>
</td>
        </tr>
</table>

### KeyboardOutputDescriptor  {#KeyboardOutputDescriptor data-text="KeyboardOutputDescriptor"}


*Defined in [fuchsia.input.report/keyboard.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=26)*
<p>Describes the format of the output report that can be sent to the keyboard.</p>
<p>At least one of the fields below must be present.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardOutputDescriptor.leds">
<td><h3 id="KeyboardOutputDescriptor.leds" class="add-link hide-from-toc">1</h3></td>
            <td><code>leds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LedType'>LedType</a>&gt;:256</code>
            </td>
            <td><p>The list of keyboard LEDs that can be toggled.</p>
<p>Optional. Present iff the device has LEDs.</p>
</td>
        </tr>
</table>

### KeyboardOutputReport  {#KeyboardOutputReport data-text="KeyboardOutputReport"}


*Defined in [fuchsia.input.report/keyboard.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=53)*
<p>A single report containing output information for a keyboard.</p>
<p>At least one of the fields below must be present.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="KeyboardOutputReport.enabled_leds">
<td><h3 id="KeyboardOutputReport.enabled_leds" class="add-link hide-from-toc">1</h3></td>
            <td><code>enabled_leds</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LedType'>LedType</a>&gt;:256</code>
            </td>
            <td><p>The device's LEDs will be on iff contained in this list.</p>
<p>Optional. Present iff <code>leds</code> is present in <code>KeyboardOutputDescriptor</code>.</p>
</td>
        </tr>
</table>

### MouseDescriptor  {#MouseDescriptor data-text="MouseDescriptor"}


*Defined in [fuchsia.input.report/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/mouse.fidl;l=55)*
<p>The capabilities of a mouse device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MouseDescriptor.input">
<td><h3 id="MouseDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#MouseInputDescriptor'>MouseInputDescriptor</a></code>
            </td>
            <td><p>Describes the input capabilities of the device.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### MouseInputDescriptor  {#MouseInputDescriptor data-text="MouseInputDescriptor"}


*Defined in [fuchsia.input.report/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/mouse.fidl;l=14)*
<p>Describes the format of the input report that will be sent from the mouse
to the device.</p>
<p>At least one of the fields below must be present.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MouseInputDescriptor.movement_x">
<td><h3 id="MouseInputDescriptor.movement_x" class="add-link hide-from-toc">1</h3></td>
            <td><code>movement_x</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative X movement.</p>
<p>Optional. Present iff the mouse reports relative X movement.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.movement_y">
<td><h3 id="MouseInputDescriptor.movement_y" class="add-link hide-from-toc">2</h3></td>
            <td><code>movement_y</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative Y movement.</p>
<p>Optional. Present iff the mouse reports relative Y movement.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.scroll_v">
<td><h3 id="MouseInputDescriptor.scroll_v" class="add-link hide-from-toc">3</h3></td>
            <td><code>scroll_v</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative vertical scroll.</p>
<p>Optional. Present iff the mouse reports relative vertical scroll.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.scroll_h">
<td><h3 id="MouseInputDescriptor.scroll_h" class="add-link hide-from-toc">4</h3></td>
            <td><code>scroll_h</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>The range of relative horizontal scroll.</p>
<p>Optional. Present iff the mouse reports relative horizontal scroll.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.buttons">
<td><h3 id="MouseInputDescriptor.buttons" class="add-link hide-from-toc">5</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td><p>IDs of the mouse buttons.</p>
<p>Optional. Present iff the mouse reports button state. Must be non-empty
if present.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.position_x">
<td><h3 id="MouseInputDescriptor.position_x" class="add-link hide-from-toc">6</h3></td>
            <td><code>position_x</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>The range of the position of X.
The main use of position is from virtual mice like over VNC.</p>
<p>Optional. Present iff the mouse reports absolute X position.</p>
</td>
        </tr>
        <tr id="MouseInputDescriptor.position_y">
<td><h3 id="MouseInputDescriptor.position_y" class="add-link hide-from-toc">7</h3></td>
            <td><code>position_y</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>The range of the position of Y.
The main use of position is from virtual mice like over VNC.</p>
<p>Optional. Present iff the mouse reports absolute Y position.</p>
</td>
        </tr>
</table>

### MouseInputReport  {#MouseInputReport data-text="MouseInputReport"}


*Defined in [fuchsia.input.report/mouse.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/mouse.fidl;l=68)*
<p><code>MouseReport</code> gives the relative movement of the mouse and currently
pressed buttons. Relative means the movement seen between the previous
report and this report. The client is responsible for tracking this and
converting it to absolute movement.</p>
<p>At least one of the fields below must be present.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MouseInputReport.movement_x">
<td><h3 id="MouseInputReport.movement_x" class="add-link hide-from-toc">1</h3></td>
            <td><code>movement_x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Relative X positional displacement.</p>
<p>Optional. Present iff the mouse reports relative X movement.
Must not co-exist with <code>position_x</code> and <code>position_y</code>.</p>
</td>
        </tr>
        <tr id="MouseInputReport.movement_y">
<td><h3 id="MouseInputReport.movement_y" class="add-link hide-from-toc">2</h3></td>
            <td><code>movement_y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Relative Y positional displacement.</p>
<p>Optional. Present iff the mouse reports relative Y movement.
Must not co-exist with <code>position_x</code> and <code>position_y</code>.</p>
</td>
        </tr>
        <tr id="MouseInputReport.scroll_v">
<td><h3 id="MouseInputReport.scroll_v" class="add-link hide-from-toc">3</h3></td>
            <td><code>scroll_v</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Relative vertical scrolling displacement.</p>
<p>Optional. Present iff the mouse reports relative vertical scroll.</p>
</td>
        </tr>
        <tr id="MouseInputReport.scroll_h">
<td><h3 id="MouseInputReport.scroll_h" class="add-link hide-from-toc">4</h3></td>
            <td><code>scroll_h</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>Relative horizontal scrolling displacement.</p>
<p>Optional. Present iff the mouse reports relative horizontal scroll.</p>
</td>
        </tr>
        <tr id="MouseInputReport.pressed_buttons">
<td><h3 id="MouseInputReport.pressed_buttons" class="add-link hide-from-toc">5</h3></td>
            <td><code>pressed_buttons</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td><p>A list of currently pressed buttons.</p>
<p>Optional. Empty iff no button is pressed. Present iff the mouse reports
button state.</p>
</td>
        </tr>
        <tr id="MouseInputReport.position_x">
<td><h3 id="MouseInputReport.position_x" class="add-link hide-from-toc">6</h3></td>
            <td><code>position_x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The position of X.
The main use of position is from virtual mice like over VNC.</p>
<p>Optional. Present iff the mouse reports absolute X position.
Must not co-exist with <code>movement_x</code> and <code>movement_y</code>.</p>
</td>
        </tr>
        <tr id="MouseInputReport.position_y">
<td><h3 id="MouseInputReport.position_y" class="add-link hide-from-toc">7</h3></td>
            <td><code>position_y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The position of Y.
The main use of position is from virtual mice like over VNC.</p>
<p>Optional. Present iff the mouse reports absolute Y position.
Must not co-exist with <code>movement_x</code> and <code>movement_y</code>.</p>
</td>
        </tr>
</table>

### OutputDescriptor  {#OutputDescriptor data-text="OutputDescriptor"}


*Defined in [fuchsia.input.report/descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/descriptor.fidl;l=87)*
<p>Describes the output reports that a physical input device will accept.
Output information typically represents device output to the user
(E.g: LEDs, tactile feedback, etc).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="OutputDescriptor.keyboard">
<td><h3 id="OutputDescriptor.keyboard" class="add-link hide-from-toc">1</h3></td>
            <td><code>keyboard</code></td>
            <td>
                <code><a class='link' href='#KeyboardOutputDescriptor'>KeyboardOutputDescriptor</a></code>
            </td>
            <td><p>Describes the keyboard output part of the device.</p>
<p>Optional. Present iff the device is/has a keyboard.</p>
</td>
        </tr>
</table>

### OutputReport  {#OutputReport data-text="OutputReport"}


*Defined in [fuchsia.input.report/report.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/report.fidl;l=54)*
<p>A single report containing output information for an input device.
Output information typically represents device output to the user
(E.g: LEDs, tactile feedback, etc).</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="OutputReport.keyboard">
<td><h3 id="OutputReport.keyboard" class="add-link hide-from-toc">1</h3></td>
            <td><code>keyboard</code></td>
            <td>
                <code><a class='link' href='#KeyboardOutputReport'>KeyboardOutputReport</a></code>
            </td>
            <td><p>Optional. Present iff the device is/has a keyboard.</p>
</td>
        </tr>
</table>

### SelectiveReportingFeatureReport  {#SelectiveReportingFeatureReport data-text="SelectiveReportingFeatureReport"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=197)*
<p>Selective Reporting Feature Report indicating which types of input are reported.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SelectiveReportingFeatureReport.surface_switch">
<td><h3 id="SelectiveReportingFeatureReport.surface_switch" class="add-link hide-from-toc">1</h3></td>
            <td><code>surface_switch</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true, the device will report surface contacts.</p>
</td>
        </tr>
        <tr id="SelectiveReportingFeatureReport.button_switch">
<td><h3 id="SelectiveReportingFeatureReport.button_switch" class="add-link hide-from-toc">2</h3></td>
            <td><code>button_switch</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true, the device will report button state.</p>
</td>
        </tr>
</table>

### SensorDescriptor  {#SensorDescriptor data-text="SensorDescriptor"}


*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=128)*
<p>The capabilities of a sensor device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorDescriptor.input">
<td><h3 id="SensorDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorInputDescriptor'>SensorInputDescriptor</a>&gt;:255</code>
            </td>
            <td><p>Input descriptors.</p>
<p>Must not be empty.</p>
</td>
        </tr>
        <tr id="SensorDescriptor.feature">
<td><h3 id="SensorDescriptor.feature" class="add-link hide-from-toc">2</h3></td>
            <td><code>feature</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorFeatureDescriptor'>SensorFeatureDescriptor</a>&gt;:255</code>
            </td>
            <td><p>Feature descriptors.</p>
<p>Optional. Present iff sensor supports getting/setting features of the
sensor.</p>
</td>
        </tr>
</table>

### SensorFeatureDescriptor  {#SensorFeatureDescriptor data-text="SensorFeatureDescriptor"}


*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=83)*
<p>Describes the format of the sensor's feature report. Feature reports can be
requested from the sensor, or sent to the sensor.</p>
<p>At least one of the fields below must be present.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorFeatureDescriptor.report_interval">
<td><h3 id="SensorFeatureDescriptor.report_interval" class="add-link hide-from-toc">1</h3></td>
            <td><code>report_interval</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>Valid range of the reporting interval for the given <code>SensorType</code>.</p>
<p>Optional. Present iff sensor supports getting/setting the reporting
interval.</p>
</td>
        </tr>
        <tr id="SensorFeatureDescriptor.sensitivity">
<td><h3 id="SensorFeatureDescriptor.sensitivity" class="add-link hide-from-toc">2</h3></td>
            <td><code>sensitivity</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorAxis'>SensorAxis</a>&gt;:100</code>
            </td>
            <td><p>Valid range of the sensitivity for the given <code>SensorType</code>.</p>
<p>Optional. Present iff sensor supports getting/setting the sensitivity.</p>
</td>
        </tr>
        <tr id="SensorFeatureDescriptor.supports_reporting_state">
<td><h3 id="SensorFeatureDescriptor.supports_reporting_state" class="add-link hide-from-toc">3</h3></td>
            <td><code>supports_reporting_state</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True iff <code>SensorFeatureReport</code> supports setting/getting the
<code>SensorReportingState</code>.</p>
<p>Optional. Present iff sensor supports getting/setting the reporting
state.</p>
</td>
        </tr>
        <tr id="SensorFeatureDescriptor.threshold_high">
<td><h3 id="SensorFeatureDescriptor.threshold_high" class="add-link hide-from-toc">4</h3></td>
            <td><code>threshold_high</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorAxis'>SensorAxis</a>&gt;:100</code>
            </td>
            <td><p>Valid range of the high threshold values for the given <code>SensorType</code>.</p>
<p>Optional. Present iff sensor supports getting/setting the high
threshold values.</p>
</td>
        </tr>
        <tr id="SensorFeatureDescriptor.threshold_low">
<td><h3 id="SensorFeatureDescriptor.threshold_low" class="add-link hide-from-toc">5</h3></td>
            <td><code>threshold_low</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorAxis'>SensorAxis</a>&gt;:100</code>
            </td>
            <td><p>Valid range of the low threshold values for the given <code>SensorType</code>.</p>
<p>Optional. Present iff sensor supports getting/setting the low
threshold values.</p>
</td>
        </tr>
        <tr id="SensorFeatureDescriptor.sampling_rate">
<td><h3 id="SensorFeatureDescriptor.sampling_rate" class="add-link hide-from-toc">6</h3></td>
            <td><code>sampling_rate</code></td>
            <td>
                <code><a class='link' href='#Axis'>Axis</a></code>
            </td>
            <td><p>Valid range of sampling rates this sensor supports.</p>
<p>Optional. Present iff sensor supports getting/setting the sampling
rate.</p>
</td>
        </tr>
        <tr id="SensorFeatureDescriptor.report_id">
<td><h3 id="SensorFeatureDescriptor.report_id" class="add-link hide-from-toc">7</h3></td>
            <td><code>report_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>A sensor may have multiple feature descriptors of the same type.
Reports with the same report ID are associated with this descriptor.</p>
<p>Required iff the sensor has more than one feature descriptors.</p>
</td>
        </tr>
</table>

### SensorFeatureReport  {#SensorFeatureReport data-text="SensorFeatureReport"}


*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=156)*
<p>A SensorFeatureReport describes the features of a given sensor. If a
FeatureReport is sent to the Input Device it sets the configuration of the device.
If a FeatureReport is requested from the Input Device it shows the device's
current configuration.</p>
<p>At least one of the fields below must be present.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorFeatureReport.report_interval">
<td><h3 id="SensorFeatureReport.report_interval" class="add-link hide-from-toc">1</h3></td>
            <td><code>report_interval</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The time between reports sent by the sensor, in microseconds.</p>
<p>Must fall within the range specified in the descriptor's <code>report_interval</code>.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SensorFeatureReport.sensitivity">
<td><h3 id="SensorFeatureReport.sensitivity" class="add-link hide-from-toc">2</h3></td>
            <td><code>sensitivity</code></td>
            <td>
                <code>vector&lt;int64&gt;:100</code>
            </td>
            <td><p>The sensitivity for various <code>SensorType</code>. The order of the values
must match the sensor axes in <code>SensorDescriptor</code>.</p>
<p>Must fall within the range specified in the descriptor's <code>sensitivity</code>.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SensorFeatureReport.reporting_state">
<td><h3 id="SensorFeatureReport.reporting_state" class="add-link hide-from-toc">3</h3></td>
            <td><code>reporting_state</code></td>
            <td>
                <code><a class='link' href='#SensorReportingState'>SensorReportingState</a></code>
            </td>
            <td><p>Determines when the sensor will send reports.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SensorFeatureReport.threshold_high">
<td><h3 id="SensorFeatureReport.threshold_high" class="add-link hide-from-toc">4</h3></td>
            <td><code>threshold_high</code></td>
            <td>
                <code>vector&lt;int64&gt;:100</code>
            </td>
            <td><p>The high thresholds for various <code>SensorType</code>. The order must match the
sensor axes in <code>SensorDescriptor</code>.</p>
<p>Must fall within the range specified in the descriptor's <code>threshold_high</code>.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SensorFeatureReport.threshold_low">
<td><h3 id="SensorFeatureReport.threshold_low" class="add-link hide-from-toc">5</h3></td>
            <td><code>threshold_low</code></td>
            <td>
                <code>vector&lt;int64&gt;:100</code>
            </td>
            <td><p>The low thresholds for various <code>SensorType</code>. The order must match the
sensor axes in <code>SensorDescriptor</code>.</p>
<p>Optional.</p>
</td>
        </tr>
        <tr id="SensorFeatureReport.sampling_rate">
<td><h3 id="SensorFeatureReport.sampling_rate" class="add-link hide-from-toc">6</h3></td>
            <td><code>sampling_rate</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The rate at which the sensor is sampled.</p>
<p>Optional.</p>
</td>
        </tr>
</table>

### SensorInputDescriptor  {#SensorInputDescriptor data-text="SensorInputDescriptor"}


*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=54)*
<p>Describes the format of the input report that will be sent from the sensor
to the device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorInputDescriptor.values">
<td><h3 id="SensorInputDescriptor.values" class="add-link hide-from-toc">1</h3></td>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SensorAxis'>SensorAxis</a>&gt;:100</code>
            </td>
            <td><p>Describes the ranges of the values that the sensor device reports.
Must not be empty.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="SensorInputDescriptor.report_id">
<td><h3 id="SensorInputDescriptor.report_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>report_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>A sensor may have multiple input descriptors of the same type.
Reports with the same report ID are associated with this descriptor.</p>
<p>Required iff the sensor has more than one input descriptors.</p>
</td>
        </tr>
</table>

### SensorInputReport  {#SensorInputReport data-text="SensorInputReport"}


*Defined in [fuchsia.input.report/sensor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=142)*
<p><code>SensorReport</code> gives the values measured by a sensor at a given point in time.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SensorInputReport.values">
<td><h3 id="SensorInputReport.values" class="add-link hide-from-toc">1</h3></td>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;int64&gt;:100</code>
            </td>
            <td><p>The size and ordering of <code>values</code> must match the sensor axes in
<code>SensorDescriptor</code>.</p>
<p>Required.</p>
</td>
        </tr>
</table>

### TouchDescriptor  {#TouchDescriptor data-text="TouchDescriptor"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=98)*
<p>The capabilities of a touch device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchDescriptor.input">
<td><h3 id="TouchDescriptor.input" class="add-link hide-from-toc">1</h3></td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#TouchInputDescriptor'>TouchInputDescriptor</a></code>
            </td>
            <td><p>Input descriptors.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="TouchDescriptor.feature">
<td><h3 id="TouchDescriptor.feature" class="add-link hide-from-toc">2</h3></td>
            <td><code>feature</code></td>
            <td>
                <code><a class='link' href='#TouchFeatureDescriptor'>TouchFeatureDescriptor</a></code>
            </td>
            <td><p>Feature descriptors.</p>
<p>Optional. Present iff the touch device has getable/setable features.</p>
</td>
        </tr>
</table>

### TouchFeatureDescriptor  {#TouchFeatureDescriptor data-text="TouchFeatureDescriptor"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=89)*
<p>Describes the format of the touchpad configuration's feature report. Feature reports
can be requested from the touchpad, or sent to the touchpad.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchFeatureDescriptor.supports_input_mode">
<td><h3 id="TouchFeatureDescriptor.supports_input_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>supports_input_mode</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether or not touch feature descriptor supports different input modes.</p>
</td>
        </tr>
        <tr id="TouchFeatureDescriptor.supports_selective_reporting">
<td><h3 id="TouchFeatureDescriptor.supports_selective_reporting" class="add-link hide-from-toc">2</h3></td>
            <td><code>supports_selective_reporting</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether or not touch feature descriptor supports selective reporting.</p>
</td>
        </tr>
</table>

### TouchFeatureReport  {#TouchFeatureReport data-text="TouchFeatureReport"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=209)*
<p>A TouchFeatureReport describes the features of a given touch device. If a
FeatureReport is sent to the Input Device it sets the configuration of the device.
If a FeatureReport is requested from the Input Device it shows the device's
current configuration.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchFeatureReport.input_mode">
<td><h3 id="TouchFeatureReport.input_mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>input_mode</code></td>
            <td>
                <code><a class='link' href='#TouchConfigurationInputMode'>TouchConfigurationInputMode</a></code>
            </td>
            <td><p>The input mode currently reporting.</p>
</td>
        </tr>
        <tr id="TouchFeatureReport.selective_reporting">
<td><h3 id="TouchFeatureReport.selective_reporting" class="add-link hide-from-toc">2</h3></td>
            <td><code>selective_reporting</code></td>
            <td>
                <code><a class='link' href='#SelectiveReportingFeatureReport'>SelectiveReportingFeatureReport</a></code>
            </td>
            <td><p>The current report types being reported.</p>
</td>
        </tr>
</table>

### TouchInputDescriptor  {#TouchInputDescriptor data-text="TouchInputDescriptor"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=49)*
<p>Describes the format of the input report that will be sent from the keyboard
to the device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchInputDescriptor.contacts">
<td><h3 id="TouchInputDescriptor.contacts" class="add-link hide-from-toc">1</h3></td>
            <td><code>contacts</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ContactInputDescriptor'>ContactInputDescriptor</a>&gt;:10</code>
            </td>
            <td><p>The contact descriptors associated with this touch descriptor.</p>
<p>Required. Must not be empty.</p>
</td>
        </tr>
        <tr id="TouchInputDescriptor.max_contacts">
<td><h3 id="TouchInputDescriptor.max_contacts" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_contacts</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The max number of contacts that this touch device can report at once.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="TouchInputDescriptor.touch_type">
<td><h3 id="TouchInputDescriptor.touch_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>touch_type</code></td>
            <td>
                <code><a class='link' href='#TouchType'>TouchType</a></code>
            </td>
            <td><p>The type of touch device being used.</p>
<p>Required.</p>
</td>
        </tr>
        <tr id="TouchInputDescriptor.buttons">
<td><h3 id="TouchInputDescriptor.buttons" class="add-link hide-from-toc">4</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TouchButton'>TouchButton</a>&gt;:10</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
</table>

### TouchInputReport  {#TouchInputReport data-text="TouchInputReport"}


*Defined in [fuchsia.input.report/touch.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=180)*
<p><code>TouchInputReport</code> describes the current contacts recorded by the touchscreen.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TouchInputReport.contacts">
<td><h3 id="TouchInputReport.contacts" class="add-link hide-from-toc">1</h3></td>
            <td><code>contacts</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ContactInputReport'>ContactInputReport</a>&gt;:10</code>
            </td>
            <td><p>The contacts currently being reported by the device.</p>
<p>Required. Empty iff there is no active contact.</p>
</td>
        </tr>
        <tr id="TouchInputReport.pressed_buttons">
<td><h3 id="TouchInputReport.pressed_buttons" class="add-link hide-from-toc">2</h3></td>
            <td><code>pressed_buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TouchButton'>TouchButton</a>&gt;:10</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 28</span></div>
</td>
        </tr>
</table>


## **UNIONS**

### InputDevice_GetFeatureReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InputDevice_GetFeatureReport_Result data-text="InputDevice_GetFeatureReport_Result"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=61)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InputDevice_GetFeatureReport_Result.response">
<td><h3 id="InputDevice_GetFeatureReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InputDevice_GetFeatureReport_Response'>InputDevice_GetFeatureReport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InputDevice_GetFeatureReport_Result.err">
<td><h3 id="InputDevice_GetFeatureReport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InputDevice_GetInputReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InputDevice_GetInputReport_Result data-text="InputDevice_GetInputReport_Result"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=79)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InputDevice_GetInputReport_Result.response">
<td><h3 id="InputDevice_GetInputReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InputDevice_GetInputReport_Response'>InputDevice_GetInputReport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InputDevice_GetInputReport_Result.err">
<td><h3 id="InputDevice_GetInputReport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InputDevice_SendOutputReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InputDevice_SendOutputReport_Result data-text="InputDevice_SendOutputReport_Result"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=57)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InputDevice_SendOutputReport_Result.response">
<td><h3 id="InputDevice_SendOutputReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InputDevice_SendOutputReport_Response'>InputDevice_SendOutputReport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InputDevice_SendOutputReport_Result.err">
<td><h3 id="InputDevice_SendOutputReport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InputDevice_SetFeatureReport_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InputDevice_SetFeatureReport_Result data-text="InputDevice_SetFeatureReport_Result"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=69)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InputDevice_SetFeatureReport_Result.response">
<td><h3 id="InputDevice_SetFeatureReport_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InputDevice_SetFeatureReport_Response'>InputDevice_SetFeatureReport_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InputDevice_SetFeatureReport_Result.err">
<td><h3 id="InputDevice_SetFeatureReport_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InputReportsReader_ReadInputReports_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#InputReportsReader_ReadInputReports_Result data-text="InputReportsReader_ReadInputReports_Result"}
*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=30)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InputReportsReader_ReadInputReports_Result.response">
<td><h3 id="InputReportsReader_ReadInputReports_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#InputReportsReader_ReadInputReports_Response'>InputReportsReader_ReadInputReports_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="InputReportsReader_ReadInputReports_Result.err">
<td><h3 id="InputReportsReader_ReadInputReports_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CONSUMER_CONTROL_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/consumer_control.fidl;l=8">CONSUMER_CONTROL_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Hardcoded max sizes for ConsumerControl vectors. These sizes should be increased
if we ever see a device with more objects than can be represented.</p>
</td>
        </tr>
        <tr id="KEYBOARD_MAX_NUM_KEYS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=10">KEYBOARD_MAX_NUM_KEYS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Hardcoded max sizes for keyboard vectors. These sizes should be increased
if we ever see keyboards with more objects than can be represented.</p>
</td>
        </tr>
        <tr id="KEYBOARD_MAX_NUM_LEDS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=11">KEYBOARD_MAX_NUM_LEDS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="KEYBOARD_MAX_PRESSED_KEYS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/keyboard.fidl;l=12">KEYBOARD_MAX_PRESSED_KEYS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DEVICE_REPORT_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=8">MAX_DEVICE_REPORT_COUNT</a></td>
                <td>
                    <code>50</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/descriptor.fidl;l=9">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_REPORT_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=8">MAX_REPORT_COUNT</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A hardcoded number of max reports. Because report ID is only 8 bits, only 255
different reports are allowed at a time.</p>
</td>
        </tr>
        <tr id="MOUSE_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/mouse.fidl;l=8">MOUSE_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A hardcoded number of max mouse buttons. This should be increased in the future
if we ever see mice with more buttons.</p>
</td>
        </tr>
        <tr id="SENSOR_MAX_VALUES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/sensor.fidl;l=12">SENSOR_MAX_VALUES</a></td>
                <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A hardcoded number of max sensor values. This should be increased in the future
if we ever see a sensor with more values.</p>
</td>
        </tr>
        <tr id="TOUCH_MAX_CONTACTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=8">TOUCH_MAX_CONTACTS</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A hardcoded number of max contacts per report. This should be increased in the future if
we see devices with more than the max amount.</p>
</td>
        </tr>
        <tr id="TOUCH_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/touch.fidl;l=9">TOUCH_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.input.report/device.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=85)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="input_device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input.report/device.fidl;l=86">input_device</a></td>
            <td>
                <code>fuchsia.input.report/InputDevice</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
