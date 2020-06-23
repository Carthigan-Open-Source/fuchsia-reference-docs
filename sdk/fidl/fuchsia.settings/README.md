[TOC]

# fuchsia.settings


## **PROTOCOLS**

## Accessibility {#Accessibility}
*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#14)*

<p>Modify or watch accessibility settings that are persisted.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/Accessibility.Set}

<p>Sets [AccessibilitySettings] settings. Any field not explicitly set in the table performs a
no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#AccessibilitySettings'>AccessibilitySettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Accessibility_Set_Result'>Accessibility_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/Accessibility.Watch}

<p>This call may fail if AccessibilitySettings are not accessible, possibly because of file
system errors, not being supported on this product, or general service failures.</p>
<p>TO BE DEPRECATED: new watches will use Watch2 in the future.</p>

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
                <code><a class='link' href='#Accessibility_Watch_Result'>Accessibility_Watch_Result</a></code>
            </td>
        </tr></table>

### Watch2 {#fuchsia.settings/Accessibility.Watch2}

<p>Gets the current value of all accessibility settings. Returns
immediately on first call; subsequent calls return when any of the
values change.</p>
<ul>
<li><code>settings</code> all current values of the accessibility settings.</li>
</ul>
<ul>
<li>see <a class='link' href='#AccessibilitySettings'>AccessibilitySettings</a> for their meaning.</li>
</ul>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#AccessibilitySettings'>AccessibilitySettings</a></code>
            </td>
        </tr></table>

## Audio {#Audio}
*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#14)*

<p>Settings related to audio.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/Audio.Set}

<p>Sets audio settings. Any field not explicitly set in the table performs a
no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#AudioSettings'>AudioSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Audio_Set_Result'>Audio_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/Audio.Watch}

<p>TO BE DEPRECATED: new watches will use Watch2 in the future.</p>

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
                <code><a class='link' href='#Audio_Watch_Result'>Audio_Watch_Result</a></code>
            </td>
        </tr></table>

### Watch2 {#fuchsia.settings/Audio.Watch2}

<p>Gets the current [AudioSettings]. Returns immediately on first call;
subsequent calls return when the value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#AudioSettings'>AudioSettings</a></code>
            </td>
        </tr></table>

## Device {#Device}
*Defined in [fuchsia.settings/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/device.fidl#12)*

<p>Settings related to device info.</p>
<p>Supported SettingsEpitaph enums:
FILE_READ_ERROR, INTERNAL_SERVICE_ERROR</p>

### Watch {#fuchsia.settings/Device.Watch}

<p>Notifies of a change in information about the device.</p>
<p>On a given connection, the first call will return the current <code>settings</code> value while
subsequent calls will only return the new <code>settings</code> value upon a value change. This
follows the hanging get pattern.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_settings</code></td>
            <td>
                <code><a class='link' href='#DeviceSettings'>DeviceSettings</a></code>
            </td>
        </tr></table>

## Display {#Display}
*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#14)*

<p>Settings related to display.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/Display.Set}

<p>Sets display settings. Any field not explicitly set in the table performs a
no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#DisplaySettings'>DisplaySettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Display_Set_Result'>Display_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/Display.Watch}

<p>TO BE DEPRECATED: new watches will use Watch2 in the future.</p>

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
                <code><a class='link' href='#Display_Watch_Result'>Display_Watch_Result</a></code>
            </td>
        </tr></table>

### Watch2 {#fuchsia.settings/Display.Watch2}

<p>Gets the current [DisplaySettings]. Returns immediately on first call;
subsequent calls return when the value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#DisplaySettings'>DisplaySettings</a></code>
            </td>
        </tr></table>

### WatchLightSensor {#fuchsia.settings/Display.WatchLightSensor}

<p>DEPRECATED: new watches should use WatchLightSensor2.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>delta</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Display_WatchLightSensor_Result'>Display_WatchLightSensor_Result</a></code>
            </td>
        </tr></table>

### WatchLightSensor2 {#fuchsia.settings/Display.WatchLightSensor2}

<p>Obtains the current data from the light sensor. Returns immediately on
first call; subsequent calls return when the light sensor value changes
by a certain amount measured in lux.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>delta</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>light_sensor_data</code></td>
            <td>
                <code><a class='link' href='#LightSensorData'>LightSensorData</a></code>
            </td>
        </tr></table>

## DoNotDisturb {#DoNotDisturb}
*Defined in [fuchsia.settings/do_not_disturb.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/do_not_disturb.fidl#16)*

<p>Modify or watch do-not-disturb (DND) mode. While DND is active, distractions
created by the device are reduced or eliminated. E.g. bootup is silent,
incoming calls could be rejected or silent, and notifications could be
paused, silent, or hidden. High-priority disruptions like alarms can be
allowed.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/DoNotDisturb.Set}

<p>Sets <a class='link' href='#DoNotDisturbSettings'>DoNotDisturbSettings</a> settings. Any field not explicitly set in
the table performs a no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#DoNotDisturbSettings'>DoNotDisturbSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DoNotDisturb_Set_Result'>DoNotDisturb_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/DoNotDisturb.Watch}

<p>Gets the current <a class='link' href='#DoNotDisturbSettings'>DoNotDisturbSettings</a>. Returns immediately on first
call; subsequent calls return when the values change.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#DoNotDisturbSettings'>DoNotDisturbSettings</a></code>
            </td>
        </tr></table>

## Input {#Input}
*Defined in [fuchsia.settings/input.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/input.fidl#12)*

<p>Settings related to input to the device.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/Input.Set}

<p>Sets [InputDeviceSettings]. Any field not explicitly set in the table
performs a no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#InputDeviceSettings'>InputDeviceSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Input_Set_Result'>Input_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/Input.Watch}

<p>Gets the current [InputDeviceSettings]. Returns immediately on first call;
subsequent calls return when the value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#InputDeviceSettings'>InputDeviceSettings</a></code>
            </td>
        </tr></table>

## Intl {#Intl}
*Defined in [fuchsia.settings/intl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/intl.fidl#16)*

<p>Settings related to internationalization such as locale, time zone, and
temperature units.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR,
FILE_READ_ERROR</p>

### Set {#fuchsia.settings/Intl.Set}

<p>Sets [IntlSettings] settings. Any field not explicitly set in the table performs a
no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#IntlSettings'>IntlSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Intl_Set_Result'>Intl_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/Intl.Watch}

<p>TO BE DEPRECATED: new watches will use Watch2 in the future.</p>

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
                <code><a class='link' href='#Intl_Watch_Result'>Intl_Watch_Result</a></code>
            </td>
        </tr></table>

### Watch2 {#fuchsia.settings/Intl.Watch2}

<p>Gets the current [IntlSettings]. Returns immediately on first call;
subsequent calls return when the value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#IntlSettings'>IntlSettings</a></code>
            </td>
        </tr></table>

## Light {#Light}
*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#78)*


### SetLightGroupValues {#fuchsia.settings/Light.SetLightGroupValues}

<p>Sets the values for the lights in the group with the given name.</p>
<p>If the provided value does not match the light group's type, this
call will fail.</p>
<p>The requested changes may not take immediate effect if
the light is forced to a certain state by the device's hardware. This
call will still succeed, but the light's value may not change.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr><tr>
            <td><code>state</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LightState'>LightState</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Light_SetLightGroupValues_Result'>Light_SetLightGroupValues_Result</a></code>
            </td>
        </tr></table>

### WatchLightGroup {#fuchsia.settings/Light.WatchLightGroup}

<p>Fetches information on an individual light group on the device with the
given name. Returns immediately on first call; subsequent calls return
when the value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group</code></td>
            <td>
                <code><a class='link' href='#LightGroup'>LightGroup</a></code>
            </td>
        </tr></table>

### WatchLightGroups {#fuchsia.settings/Light.WatchLightGroups}

<p>Fetches information on the controllable light groups on the device.
Returns immediately on first call; subsequent calls return when the
value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>groups</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LightGroup'>LightGroup</a>&gt;</code>
            </td>
        </tr></table>

## NightMode {#NightMode}
*Defined in [fuchsia.settings/night_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/night_mode.fidl#18)*

<p>Modify or watch Night Mode setting. Night mode puts the device in a
restricted mode which can be overrided if the user prefers. During night
mode, the following settings apply as per night mode parameters:</p>
<ol>
<li>DoNotDisturb is enabled/not.</li>
<li>System volume is set to an override maximum.</li>
<li>LED Brightness is set to an overridable maximum.</li>
<li>Sleep mode is enabled/not.</li>
</ol>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/NightMode.Set}

<p>Sets <a class='link' href='#NightModeSettings'>NightModeSettings</a> settings. Any field not explicitly set in
the table performs a no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#NightModeSettings'>NightModeSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NightMode_Set_Result'>NightMode_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/NightMode.Watch}

<p>Gets the current <a class='link' href='#NightModeSettings'>NightModeSettings</a>. Returns immediately on first
call; subsequent calls return when the values change.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#NightModeSettings'>NightModeSettings</a></code>
            </td>
        </tr></table>

## Privacy {#Privacy}
*Defined in [fuchsia.settings/privacy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/privacy.fidl#12)*

<p>Settings related to privacy.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/Privacy.Set}

<p>Sets the privacy settings.</p>
<p>Any field not explicitly set in <code>settings</code> performs a no-op, and will not make any changes.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#PrivacySettings'>PrivacySettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Privacy_Set_Result'>Privacy_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/Privacy.Watch}

<p>TO BE DEPRECATED: new watches will use Watch2 in the future.</p>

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
                <code><a class='link' href='#Privacy_Watch_Result'>Privacy_Watch_Result</a></code>
            </td>
        </tr></table>

### Watch2 {#fuchsia.settings/Privacy.Watch2}

<p>Notifies of a change in privacy settings.</p>
<p>On a given connection, the server will return immediately if this is the first call made,
or if the <code>settings</code> value has changed since a previous call. Otherwise, the server will
wait on a value change before returning the new value. This follows the hanging get pattern.</p>
<p>If this call fails, it is considered a fatal error and the channel will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#PrivacySettings'>PrivacySettings</a></code>
            </td>
        </tr></table>

## Setup {#Setup}
*Defined in [fuchsia.settings/setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/setup.fidl#12)*

<p>Settings that influence the device's setup behavior.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/Setup.Set}

<p>Changes the settings specified in [SetupSettings]. Any field not set in
the table will not perform any system operation. An error will be
returned if the provided settings is an invalid change (for example, if
it is empty).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SetupSettings'>SetupSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Setup_Set_Result'>Setup_Set_Result</a></code>
            </td>
        </tr></table>

### Set2 {#fuchsia.settings/Setup.Set2}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SetupSettings'>SetupSettings</a></code>
            </td>
        </tr><tr>
            <td><code>reboot_device</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Setup_Set2_Result'>Setup_Set2_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/Setup.Watch}

<p>Gets the current [SetupSettings]. Returns immediately on first call;
subsequent calls return when the value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SetupSettings'>SetupSettings</a></code>
            </td>
        </tr></table>

## System {#System}
*Defined in [fuchsia.settings/system.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/system.fidl#12)*

<p>Settings related to the general system.</p>
<p>Supported SettingsEpitaph enums:
REQUEST_NOT_SUPPORTED, INTERNAL_SERVICE_ERROR, PERSISTENT_STORAGE_ERROR</p>

### Set {#fuchsia.settings/System.Set}

<p>Changes the settings specified in [SystemSettings]. Any field not set in the table will
not perform any system operation.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SystemSettings'>SystemSettings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#System_Set_Result'>System_Set_Result</a></code>
            </td>
        </tr></table>

### Watch {#fuchsia.settings/System.Watch}

<p>TO BE DEPRECATED: new watches will use Watch2 in the future.</p>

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
                <code><a class='link' href='#System_Watch_Result'>System_Watch_Result</a></code>
            </td>
        </tr></table>

### Watch2 {#fuchsia.settings/System.Watch2}

<p>Gets the current [SystemSettings]. Returns immediately on first call;
subsequent calls return when the value changes.</p>
<p>If this call fails, it is considered a fatal error and the channel
will be closed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SystemSettings'>SystemSettings</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Accessibility_Set_Response {#Accessibility_Set_Response}
*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#36)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Accessibility_Watch_Response {#Accessibility_Watch_Response}
*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#20)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#AccessibilitySettings'>AccessibilitySettings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Audio_Set_Response {#Audio_Set_Response}
*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Audio_Watch_Response {#Audio_Watch_Response}
*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#AudioSettings'>AudioSettings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Display_Set_Response {#Display_Set_Response}
*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Display_WatchLightSensor_Response {#Display_WatchLightSensor_Response}
*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>light_sensor_data</code></td>
            <td>
                <code><a class='link' href='#LightSensorData'>LightSensorData</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Display_Watch_Response {#Display_Watch_Response}
*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#DisplaySettings'>DisplaySettings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DoNotDisturb_Set_Response {#DoNotDisturb_Set_Response}
*Defined in [fuchsia.settings/do_not_disturb.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/do_not_disturb.fidl#26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Input_Set_Response {#Input_Set_Response}
*Defined in [fuchsia.settings/input.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/input.fidl#22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Intl_Set_Response {#Intl_Set_Response}
*Defined in [fuchsia.settings/intl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/intl.fidl#31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Intl_Watch_Response {#Intl_Watch_Response}
*Defined in [fuchsia.settings/intl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/intl.fidl#19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#IntlSettings'>IntlSettings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Light_SetLightGroupValues_Response {#Light_SetLightGroupValues_Response}
*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#103)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### NightMode_Set_Response {#NightMode_Set_Response}
*Defined in [fuchsia.settings/night_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/night_mode.fidl#28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Privacy_Set_Response {#Privacy_Set_Response}
*Defined in [fuchsia.settings/privacy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/privacy.fidl#30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Privacy_Watch_Response {#Privacy_Watch_Response}
*Defined in [fuchsia.settings/privacy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/privacy.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#PrivacySettings'>PrivacySettings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Setup_Set2_Response {#Setup_Set2_Response}
*Defined in [fuchsia.settings/setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/setup.fidl#28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Setup_Set_Response {#Setup_Set_Response}
*Defined in [fuchsia.settings/setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/setup.fidl#25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### System_Set_Response {#System_Set_Response}
*Defined in [fuchsia.settings/system.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/system.fidl#27)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### System_Watch_Response {#System_Watch_Response}
*Defined in [fuchsia.settings/system.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/system.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#SystemSettings'>SystemSettings</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AudioStreamSettingSource {#AudioStreamSettingSource}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#33)*

<p>The source of the volume settings. The volume is set according to the source.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>USER</code></td>
            <td><code>0</code></td>
            <td><p>The volume is set by the user. When the <code>source</code> in AudioStreamSettings is
set to this, the audio volume is set to <code>user_volume</code>.</p>
</td>
        </tr><tr>
            <td><code>SYSTEM</code></td>
            <td><code>1</code></td>
            <td><p>The system takes control of the volume. This is used when the system constantly
calculates and changes the volume. The volume is not stored for this source.</p>
</td>
        </tr></table>

### CaptionFontFamily {#CaptionFontFamily}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#108)*

<p>Font family groups for closed captions, specified by 47 CFR §79.102(k).</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>MONOSPACED_SERIF</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>PROPORTIONAL_SERIF</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>MONOSPACED_SANS_SERIF</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>PROPORTIONAL_SANS_SERIF</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr>
            <td><code>CASUAL</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr>
            <td><code>CURSIVE</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr>
            <td><code>SMALL_CAPITALS</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr></table>

### ColorBlindnessType {#ColorBlindnessType}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#61)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td><p>No color blindness.</p>
</td>
        </tr><tr>
            <td><code>PROTANOMALY</code></td>
            <td><code>1</code></td>
            <td><p>Red-green color blindness due to reduced sensitivity to red light.</p>
</td>
        </tr><tr>
            <td><code>DEUTERANOMALY</code></td>
            <td><code>2</code></td>
            <td><p>Red-green color blindness due to reduced sensitivity to green light.</p>
</td>
        </tr><tr>
            <td><code>TRITANOMALY</code></td>
            <td><code>3</code></td>
            <td><p>Blue-yellow color blindness. It is due to reduced sensitivity to blue
light.</p>
</td>
        </tr></table>

### EdgeStyle {#EdgeStyle}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#120)*

<p>Edge style for fonts as specified in 47 CFR §79.103(c)(7)</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td><p>No border around fonts.</p>
</td>
        </tr><tr>
            <td><code>DROP_SHADOW</code></td>
            <td><code>1</code></td>
            <td><p>A shadow &quot;behind&quot; and slightly offset from each edge.</p>
</td>
        </tr><tr>
            <td><code>RAISED</code></td>
            <td><code>2</code></td>
            <td><p>A bevel that mimics a 3D raised effect.</p>
</td>
        </tr><tr>
            <td><code>DEPRESSED</code></td>
            <td><code>3</code></td>
            <td><p>A bevel that mimics a 3D depressed effect.</p>
</td>
        </tr><tr>
            <td><code>OUTLINE</code></td>
            <td><code>4</code></td>
            <td><p>A plain border around each shapes.</p>
</td>
        </tr></table>

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/settings.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/settings.fidl#8)*

<p>Common error code used across different settings.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FAILED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>UNSUPPORTED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### HourCycle {#HourCycle}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/intl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/intl.fidl#36)*

<p>Whether if the time format should be using 12 hour or 24 hour clock. H indicates the
maximum number that the hour indicator will ever show.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>H11</code></td>
            <td><code>1</code></td>
            <td><p>12-hour clock, 0:10am after midnight.</p>
</td>
        </tr><tr>
            <td><code>H12</code></td>
            <td><code>2</code></td>
            <td><p>12-hour clock, 12:10am after midnight.</p>
</td>
        </tr><tr>
            <td><code>H23</code></td>
            <td><code>3</code></td>
            <td><p>24-hour clock, 0:10 after midnight.</p>
</td>
        </tr><tr>
            <td><code>H24</code></td>
            <td><code>4</code></td>
            <td><p>24-hour clock, 24:10 after midnight.</p>
</td>
        </tr></table>

### LightError {#LightError}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#62)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FAILED</code></td>
            <td><code>1</code></td>
            <td><p>Call failed for unspecified reasons.</p>
</td>
        </tr><tr>
            <td><code>UNSUPPORTED</code></td>
            <td><code>2</code></td>
            <td><p>Call not supported, this setting may not be present on this .</p>
</td>
        </tr><tr>
            <td><code>INVALID_NAME</code></td>
            <td><code>3</code></td>
            <td><p>An invalid/unknown light group name was provided.</p>
</td>
        </tr><tr>
            <td><code>INVALID_VALUE</code></td>
            <td><code>4</code></td>
            <td><p>An invalid LightValue was provided that did not match the light group's
LightType.</p>
</td>
        </tr></table>

### LightType {#LightType}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#12)*

<p>Enum describing the possible types of values for controlling a light.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>BRIGHTNESS</code></td>
            <td><code>1</code></td>
            <td><p>This type of light supports setting brightness to a uint8_t value.</p>
</td>
        </tr><tr>
            <td><code>RGB</code></td>
            <td><code>2</code></td>
            <td><p>This type of light supports setting an RGB value.</p>
</td>
        </tr><tr>
            <td><code>SIMPLE</code></td>
            <td><code>3</code></td>
            <td><p>Light can only be turned on or off.</p>
</td>
        </tr></table>

### LoginOverride {#LoginOverride}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/system.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/system.fidl#37)*

<p>What preferred login behavior has been set.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td><p>No override has been set.</p>
</td>
        </tr><tr>
            <td><code>AUTOLOGIN_GUEST</code></td>
            <td><code>2</code></td>
            <td><p>Do not require an account and login always as guest.</p>
</td>
        </tr><tr>
            <td><code>AUTH_PROVIDER</code></td>
            <td><code>3</code></td>
            <td><p>Requires a provisioned account through auth provider.</p>
</td>
        </tr></table>

### LowLightMode {#LowLightMode}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#71)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>DISABLE</code></td>
            <td><code>0</code></td>
            <td><p>Device should not be in low-light mode.</p>
</td>
        </tr><tr>
            <td><code>DISABLE_IMMEDIATELY</code></td>
            <td><code>1</code></td>
            <td><p>Device should not be in low-light mode and should transition
out of it immediately.</p>
</td>
        </tr><tr>
            <td><code>ENABLE</code></td>
            <td><code>2</code></td>
            <td><p>Device should be in low-light mode.</p>
</td>
        </tr></table>

### SettingsEpitaph {#SettingsEpitaph}
Type: <code>uint32</code>

*Defined in [fuchsia.settings/settings.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/settings.fidl#14)*

<p>Common epitaph messages used across different settings.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>REQUEST_NOT_SUPPORTED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>INTERNAL_SERVICE_ERROR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>PERSISTENT_STORAGE_ERROR</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>FILE_READ_ERROR</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### AccessibilitySettings {#AccessibilitySettings}


*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#40)*

<p>Supported accessibility settings.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>audio_description</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>For videos, use an alternative audio track (akin to changing languages)
that explains what is happening visually while there is no dialogue.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>screen_reader</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Read aloud elements of the screen selected by the user.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>color_inversion</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Invert colors on the screen.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>enable_magnification</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Interpret triple-tap on the touchscreen as a command to zoom in.</p>
</td>
        </tr><tr>
            <td>5</td>
            <td><code>color_correction</code></td>
            <td>
                <code><a class='link' href='#ColorBlindnessType'>ColorBlindnessType</a></code>
            </td>
            <td><p>What type of color-blindness, if any, to correct for.</p>
</td>
        </tr><tr>
            <td>6</td>
            <td><code>captions_settings</code></td>
            <td>
                <code><a class='link' href='#CaptionsSettings'>CaptionsSettings</a></code>
            </td>
            <td><p>What kind of sources get closed captions, and how they look.</p>
</td>
        </tr></table>

### AudioInput {#AudioInput}


*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#75)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the audio input is muted. Takes into consideration the hardware state.</p>
</td>
        </tr></table>

### AudioSettings {#AudioSettings}


*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#66)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>streams</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AudioStreamSettings'>AudioStreamSettings</a>&gt;[5]</code>
            </td>
            <td><p>Contains the volume setting for all audio stream settings. There should only be
one AudioStreamSettings for each fuchsia.media.AudioRenderUsage.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#AudioInput'>AudioInput</a></code>
            </td>
            <td><p>To be deprecated in favor of fuchsia.settings.InputDeviceSettings.</p>
</td>
        </tr></table>

### AudioStreamSettings {#AudioStreamSettings}


*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#54)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderUsage'>AudioRenderUsage</a></code>
            </td>
            <td><p>The audio stream which the settings are applying to.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='#AudioStreamSettingSource'>AudioStreamSettingSource</a></code>
            </td>
            <td><p>The volume of <code>stream</code> is set according to the volume settings from <code>source</code>.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>user_volume</code></td>
            <td>
                <code><a class='link' href='#Volume'>Volume</a></code>
            </td>
            <td><p>User level volume setting. If the <code>source</code> is USER, then the volume is set to
<code>user_volume</code>.</p>
</td>
        </tr></table>

### CaptionFontStyle {#CaptionFontStyle}


*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#95)*

<p>Font, size, and color of closed captions text.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>family</code></td>
            <td>
                <code><a class='link' href='#CaptionFontFamily'>CaptionFontFamily</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.types/'>fuchsia.ui.types</a>/<a class='link' href='../fuchsia.ui.types/#ColorRgba'>ColorRgba</a></code>
            </td>
            <td><p>47 CFR §79.103(c)(2) requires at least 3-bit RGB for user override of
closed-captions color.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>relative_size</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Size of closed captions text relative to the default captions size. A
range of [0.5, 2] is guaranteed to be supported (as 47 CFR §79.103(c)(4)
establishes).</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>char_edge_style</code></td>
            <td>
                <code><a class='link' href='#EdgeStyle'>EdgeStyle</a></code>
            </td>
            <td></td>
        </tr></table>

### CaptionsSettings {#CaptionsSettings}


*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#77)*

<p>What kind of sources get closed captions, and how they look.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>for_media</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Closed captions enabled for media sources of audio.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>for_tts</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Closed captions enabled for Text-To-Speech sources of audio.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>font_style</code></td>
            <td>
                <code><a class='link' href='#CaptionFontStyle'>CaptionFontStyle</a></code>
            </td>
            <td><p>Font style and color used for the closed captions text.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>window_color</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.types/'>fuchsia.ui.types</a>/<a class='link' href='../fuchsia.ui.types/#ColorRgba'>ColorRgba</a></code>
            </td>
            <td><p>Border color used around the closed captions window.</p>
</td>
        </tr><tr>
            <td>5</td>
            <td><code>background_color</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.types/'>fuchsia.ui.types</a>/<a class='link' href='../fuchsia.ui.types/#ColorRgba'>ColorRgba</a></code>
            </td>
            <td><p>Background color of the closed captions window.</p>
</td>
        </tr></table>

### DeviceSettings {#DeviceSettings}


*Defined in [fuchsia.settings/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/device.fidl#25)*

<p>Information about the device.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>build_tag</code></td>
            <td>
                <code>string[50]</code>
            </td>
            <td><p>The identifier representing the specific build that the device
is currently running. Read-only field, cannot be set by client.</p>
</td>
        </tr></table>

### DisplaySettings {#DisplaySettings}


*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#52)*

<p>DisplaySettings are used to determine the output state of the display.
The display can be toggled between two modes, auto-brightness on and
auto-brightness off. When auto-brightness is on a manual offset to the
total output brightness can be applied by setting <code>user_brightness_offset</code>.
When auto-brightness is off the display brightness is set manually by
setting brightness_value. All values can be set at any time to persist
settings for either mode.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>auto_brightness</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Auto brightness enabled</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>brightness_value</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Manually set brightness value [0.0 - 1.0]</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>user_brightness_offset</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>User defined offset to the total auto brightness output [-1.0 - 1.0]</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>low_light_mode</code></td>
            <td>
                <code><a class='link' href='#LowLightMode'>LowLightMode</a></code>
            </td>
            <td><p>The low light mode state of the device.</p>
</td>
        </tr></table>

### DoNotDisturbSettings {#DoNotDisturbSettings}


*Defined in [fuchsia.settings/do_not_disturb.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/do_not_disturb.fidl#30)*

<p>Settings related to do-not-disturb (DND) mode.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>user_initiated_do_not_disturb</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the device is in do-not-disturb (DND) mode. Change this value
if you're directly responding to a user-initiated event.</p>
<p>Note that the device could still be in DND mode even if this is set to
<code>false</code>, as <a class='link' href='#night_mode_initiated_do_not_disturb'>night_mode_initiated_do_not_disturb</a> might be <code>true</code>. To
actually disable DND mode, set both fields to <code>false</code>.</p>
<p>To know whether DND is enabled, you need to do a boolean OR of both
fields.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>night_mode_initiated_do_not_disturb</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the device is in do-not-disturb (DND) mode. Change this value
if you're trying to enable or disable DND based on a nightly schedule.</p>
<p>Note that the device could still be in DND mode even if this is set to
<code>false</code>, as <a class='link' href='#user_initiated_do_not_disturb'>user_initiated_do_not_disturb</a> might be <code>true</code>. Do not
set that field to <code>false</code> unless you're directly responding to a
user-initiated event.</p>
<p>To know whether DND is enabled, you need to do a boolean OR of both
fields.</p>
</td>
        </tr></table>

### InputDeviceSettings {#InputDeviceSettings}


*Defined in [fuchsia.settings/input.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/input.fidl#26)*

<p>Settings related to audio input. Replacement for fuchsia.settings.AudioSettings.input.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>microphone</code></td>
            <td>
                <code><a class='link' href='#Microphone'>Microphone</a></code>
            </td>
            <td></td>
        </tr></table>

### IntlSettings {#IntlSettings}


*Defined in [fuchsia.settings/intl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/intl.fidl#53)*

<p>Collection of internationalization-related settings.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>locales</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#LocaleId'>LocaleId</a>&gt;[10]</code>
            </td>
            <td><p>An ordered list of preferred locales.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>temperature_unit</code></td>
            <td>
                <code><a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#TemperatureUnit'>TemperatureUnit</a></code>
            </td>
            <td><p>The preferred temperature unit.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>time_zone_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#TimeZoneId'>TimeZoneId</a></code>
            </td>
            <td><p>The currently set time zone.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>hour_cycle</code></td>
            <td>
                <code><a class='link' href='#HourCycle'>HourCycle</a></code>
            </td>
            <td><p>The preferred hour cycle.</p>
</td>
        </tr></table>

### LightGroup {#LightGroup}


*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#44)*

<p>Information about a controllable light group. A group may have one or more
lights.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Identifier for this light group, clients should pass this back into the
service to set the group's light values.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the light group is enabled and changes will be visible to the
user. False if the light group is forced off by hardware. If the light
group is disabled, its value can still be set, but the change may not be
visible until the light group is back on.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#LightType'>LightType</a></code>
            </td>
            <td><p>Defines the acceptable value type for controlling this light group.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>lights</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LightState'>LightState</a>&gt;</code>
            </td>
            <td><p>States of the lights in this group.</p>
</td>
        </tr></table>

### LightSensorData {#LightSensorData}


*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#63)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>illuminance_lux</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Brightness from the light sensor measured in lux.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.types/'>fuchsia.ui.types</a>/<a class='link' href='../fuchsia.ui.types/#ColorRgb'>ColorRgb</a></code>
            </td>
            <td><p>Color measured by light sensor in rgb.</p>
</td>
        </tr></table>

### LightState {#LightState}


*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#24)*

<p>State of a given light.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#LightValue'>LightValue</a></code>
            </td>
            <td></td>
        </tr></table>

### Microphone {#Microphone}


*Defined in [fuchsia.settings/input.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/input.fidl#31)*

<p>Settings related to the microphone.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the microphone is muted.</p>
<p>This is only tracking the software mute state. The service will pick up the hardware state
and combine the two states to find the overall state. If either software or hardware is
muted, the overall state is muted. The two may be different if the device should not
listen regardless of hardware state, or if the software state is unmuted and the user
turns the microphone off.</p>
</td>
        </tr></table>

### NightModeSettings {#NightModeSettings}


*Defined in [fuchsia.settings/night_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/night_mode.fidl#32)*

<p>Settings related to Night mode.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>night_mode_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the device/user have opted in for NightMode routine.</p>
</td>
        </tr></table>

### PrivacySettings {#PrivacySettings}


*Defined in [fuchsia.settings/privacy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/privacy.fidl#33)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>user_data_sharing_consent</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Reflects the user consent to have their user data shared with the product owner, e.g., for
metrics collection and crash reporting.</p>
</td>
        </tr></table>

### SetupSettings {#SetupSettings}


*Defined in [fuchsia.settings/setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/setup.fidl#31)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>enabled_configuration_interfaces</code></td>
            <td>
                <code><a class='link' href='#ConfigurationInterfaces'>ConfigurationInterfaces</a></code>
            </td>
            <td><p>Specifies the network interfaces that the device can be configured
over during setup.</p>
</td>
        </tr></table>

### SystemSettings {#SystemSettings}


*Defined in [fuchsia.settings/system.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/system.fidl#31)*

<p>Settings related to the general system.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#LoginOverride'>LoginOverride</a></code>
            </td>
            <td><p>If set, indicates a login behavior specified at runtime.</p>
</td>
        </tr></table>

### Volume {#Volume}


*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#44)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>level</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The volume level ranged [0.0, 1.0]. The level maps to a dbfs value from a volume
curve in the setting service.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>True if the volume should be muted. If this is true, then the volume is silent,
regardless of <code>level</code>.</p>
</td>
        </tr></table>



## **UNIONS**

### Accessibility_Set_Result {#Accessibility_Set_Result}
*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#36)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Accessibility_Set_Response'>Accessibility_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Accessibility_Watch_Result {#Accessibility_Watch_Result}
*Defined in [fuchsia.settings/accessibility.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/accessibility.fidl#20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Accessibility_Watch_Response'>Accessibility_Watch_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Audio_Set_Result {#Audio_Set_Result}
*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#29)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Audio_Set_Response'>Audio_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Audio_Watch_Result {#Audio_Watch_Result}
*Defined in [fuchsia.settings/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/audio.fidl#17)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Audio_Watch_Response'>Audio_Watch_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Display_Set_Result {#Display_Set_Result}
*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#42)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Display_Set_Response'>Display_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Display_WatchLightSensor_Result {#Display_WatchLightSensor_Result}
*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#29)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Display_WatchLightSensor_Response'>Display_WatchLightSensor_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Display_Watch_Result {#Display_Watch_Result}
*Defined in [fuchsia.settings/display.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/display.fidl#17)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Display_Watch_Response'>Display_Watch_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### DoNotDisturb_Set_Result {#DoNotDisturb_Set_Result}
*Defined in [fuchsia.settings/do_not_disturb.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/do_not_disturb.fidl#26)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DoNotDisturb_Set_Response'>DoNotDisturb_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Input_Set_Result {#Input_Set_Result}
*Defined in [fuchsia.settings/input.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/input.fidl#22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Input_Set_Response'>Input_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Intl_Set_Result {#Intl_Set_Result}
*Defined in [fuchsia.settings/intl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/intl.fidl#31)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Intl_Set_Response'>Intl_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Intl_Watch_Result {#Intl_Watch_Result}
*Defined in [fuchsia.settings/intl.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/intl.fidl#19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Intl_Watch_Response'>Intl_Watch_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### LightValue {#LightValue}
*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#30)*

<p>Value of a light. Only one of the three values in the union will be present,
depending on the light's LightType.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>on</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Lights with LightType.SIMPLE will have this value.</p>
</td>
        </tr><tr>
            <td><code>brightness</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Lights with LightType.BRIGHTNESS will have this value, an integer from 0
to 255, where 0 means the light is off.</p>
</td>
        </tr><tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.types/'>fuchsia.ui.types</a>/<a class='link' href='../fuchsia.ui.types/#ColorRgb'>ColorRgb</a></code>
            </td>
            <td><p>Lights with LightType.RGB will have this value.</p>
</td>
        </tr></table>

### Light_SetLightGroupValues_Result {#Light_SetLightGroupValues_Result}
*Defined in [fuchsia.settings/light.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#103)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Light_SetLightGroupValues_Response'>Light_SetLightGroupValues_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LightError'>LightError</a></code>
            </td>
            <td></td>
        </tr></table>

### NightMode_Set_Result {#NightMode_Set_Result}
*Defined in [fuchsia.settings/night_mode.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/night_mode.fidl#28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NightMode_Set_Response'>NightMode_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Privacy_Set_Result {#Privacy_Set_Result}
*Defined in [fuchsia.settings/privacy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/privacy.fidl#30)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Privacy_Set_Response'>Privacy_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Privacy_Watch_Result {#Privacy_Watch_Result}
*Defined in [fuchsia.settings/privacy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/privacy.fidl#15)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Privacy_Watch_Response'>Privacy_Watch_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Setup_Set2_Result {#Setup_Set2_Result}
*Defined in [fuchsia.settings/setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/setup.fidl#28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Setup_Set2_Response'>Setup_Set2_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Setup_Set_Result {#Setup_Set_Result}
*Defined in [fuchsia.settings/setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/setup.fidl#25)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Setup_Set_Response'>Setup_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### System_Set_Result {#System_Set_Result}
*Defined in [fuchsia.settings/system.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/system.fidl#27)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#System_Set_Response'>System_Set_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### System_Watch_Result {#System_Watch_Result}
*Defined in [fuchsia.settings/system.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/system.fidl#15)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#System_Watch_Response'>System_Watch_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### ConfigurationInterfaces {#ConfigurationInterfaces}
Type: <code>uint32</code>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td>ETHERNET</td>
            <td>1</td>
            <td></td>
        </tr><tr>
            <td>WIFI</td>
            <td>2</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_LIGHT_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings/light.fidl#9">MAX_LIGHT_NAME_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



