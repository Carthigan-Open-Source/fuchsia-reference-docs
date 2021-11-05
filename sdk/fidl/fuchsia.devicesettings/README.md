<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.devicesettings



## **PROTOCOLS**

## DeviceSettingsManager {#DeviceSettingsManager}
*Defined in [fuchsia.devicesettings/devicesettings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.devicesettings/devicesettings.fidl;l=22)*

<p>Manager interface used to manage settings</p>


### GetInteger {#DeviceSettingsManager.GetInteger}



#### Request {#DeviceSettingsManager.GetInteger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#DeviceSettingsManager.GetInteger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>val</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### GetString {#DeviceSettingsManager.GetString}



#### Request {#DeviceSettingsManager.GetString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#DeviceSettingsManager.GetString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>val</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### SetInteger {#DeviceSettingsManager.SetInteger}

<p>Returns false on database error and true on success.</p>


#### Request {#DeviceSettingsManager.SetInteger_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response {#DeviceSettingsManager.SetInteger_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### SetString {#DeviceSettingsManager.SetString}

<p>Returns false on database error and true on success.</p>


#### Request {#DeviceSettingsManager.SetString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>val</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#DeviceSettingsManager.SetString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### Watch {#DeviceSettingsManager.Watch}

<p>Register a watcher to be called when a setting changes
Returns Status::ok, Status::errInvalidSetting or Status::errUnknown</p>


#### Request {#DeviceSettingsManager.Watch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#DeviceSettingsWatcher'>DeviceSettingsWatcher</a></code>
            </td>
        </tr></table>


#### Response {#DeviceSettingsManager.Watch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## DeviceSettingsWatcher {#DeviceSettingsWatcher}
*Defined in [fuchsia.devicesettings/devicesettings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.devicesettings/devicesettings.fidl;l=64)*

<p>A watcher for device settings changes</p>


### OnChangeSettings {#DeviceSettingsWatcher.OnChangeSettings}



#### Request {#DeviceSettingsWatcher.OnChangeSettings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#ValueType'>ValueType</a></code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### Status [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Status}
Type: <code>uint8</code>

*Defined in [fuchsia.devicesettings/devicesettings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.devicesettings/devicesettings.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.ok">
            <td><code>ok</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Status.errNotSet">
            <td><code>errNotSet</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Status.errInvalidSetting">
            <td><code>errInvalidSetting</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Status.errRead">
            <td><code>errRead</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Status.errIncorrectType">
            <td><code>errIncorrectType</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="Status.errUnknown">
            <td><code>errUnknown</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>

### ValueType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ValueType}
Type: <code>uint8</code>

*Defined in [fuchsia.devicesettings/devicesettings.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.devicesettings/devicesettings.fidl;l=15)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ValueType.number">
            <td><code>number</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ValueType.text">
            <td><code>text</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>











