<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.fshost



## **PROTOCOLS**

## Admin {#Admin}
*Defined in [fuchsia.fshost/fshost.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fshost/fshost.fidl;l=28)*

<p>Manages fshost lifecycle</p>


### Shutdown {#Admin.Shutdown}

<p>Causes fshost to unmount all filesystems and exit. Fshost has
successfully unmounted all filesystems when this function returns, and
exits immediately after writing the response to this function.</p>


#### Request {#Admin.Shutdown_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Admin.Shutdown_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## BlockWatcher {#BlockWatcher}
*Defined in [fuchsia.fshost/fshost.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.fshost/fshost.fidl;l=10)*

<p>Manages the block watcher.</p>


### Pause {#BlockWatcher.Pause}

<p>Pauses the block watcher. This causes the block watcher to drop all
new block device events.
Returns ZX_ERR_UNAVAILABLE if the watcher has been paused too many times.</p>


#### Request {#BlockWatcher.Pause_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BlockWatcher.Pause_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Resume {#BlockWatcher.Resume}

<p>Resumes the block watcher. The block watcher won't resume until every
Pause() call has had a corresponding Resume().
Returns ZX_ERR_BAD_STATE if the watcher isn't paused.</p>


#### Request {#BlockWatcher.Resume_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BlockWatcher.Resume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













