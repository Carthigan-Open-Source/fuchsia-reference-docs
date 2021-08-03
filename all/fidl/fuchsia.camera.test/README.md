<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.camera.test



## **PROTOCOLS**

## DeviceWatcherTester {#DeviceWatcherTester}
*Defined in [fuchsia.camera.test/device_watcher_tester.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/camera/bin/device_watcher/device_watcher_tester.test.fidl;l=11)*

<p>This interface provides manipulation methods for a standard DeviceWatcher. This is intended for
test purposes only.</p>


### InjectDevice {#DeviceWatcherTester.InjectDevice}

<p>Inserts the given controller implementation as a new device.</p>


#### Request {#DeviceWatcherTester.InjectDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>camera</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.camera/'>fuchsia.hardware.camera</a>/<a class='link' href='../fuchsia.hardware.camera/#Device'>Device</a></code>
            </td>
        </tr></table>





## **STRUCTS**













