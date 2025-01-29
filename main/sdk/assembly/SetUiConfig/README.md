# SetUiConfig

Platform configuration options for the input area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="with_camera">
            <td><code>with_camera</code></td>
            <td><code>bool</code></td>
            <td>If set, uses the setui configured with camera settings.  Else uses setui without camera.</td>
            <td></td>
        </tr>
        <tr id="use_icu">
            <td><code>use_icu</code></td>
            <td><code><a class='link' href="../ICUType">ICUType</code></td>
            <td>If set, the setui config is added to the product configuration.</td>
            <td>with_icu</td>
        </tr>
        <tr id="light_hardware_config">
            <td><code>light_hardware_config</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>The lights (LEDs) controlled by settings UI</td>
            <td></td>
        </tr>
        <tr id="interface">
            <td><code>interface</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="input_device_config">
            <td><code>input_device_config</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>The input devices used with settings UI</td>
            <td></td>
        </tr>
        <tr id="external_brightness_controller">
            <td><code>external_brightness_controller</code></td>
            <td><code>bool</code></td>
            <td>If an external brightness controller is being used (as opposed to brightness being controlled by setui)</td>
            <td></td>
        </tr>
        <tr id="display">
            <td><code>display</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="agent">
            <td><code>agent</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>The setui agents to start</td>
            <td></td>
        </tr>
</table>
