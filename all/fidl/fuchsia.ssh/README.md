<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ssh



## **PROTOCOLS**

## AuthorizedKeys {#AuthorizedKeys}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=18)*

<p>Protocol for managing SSH keys on a device.</p>


### AddKey {#AuthorizedKeys.AddKey}

<p>Add a key to the device's authorized key list.</p>


#### Request {#AuthorizedKeys.AddKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#SshAuthorizedKeyEntry'>SshAuthorizedKeyEntry</a></code>
            </td>
        </tr></table>


#### Response {#AuthorizedKeys.AddKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthorizedKeys_AddKey_Result'>AuthorizedKeys_AddKey_Result</a></code>
            </td>
        </tr></table>

### RemoveKey {#AuthorizedKeys.RemoveKey}

<p>Remove the given key. |key| should be a value returned by |KeyIterator|.</p>


#### Request {#AuthorizedKeys.RemoveKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#SshAuthorizedKeyEntry'>SshAuthorizedKeyEntry</a></code>
            </td>
        </tr></table>


#### Response {#AuthorizedKeys.RemoveKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthorizedKeys_RemoveKey_Result'>AuthorizedKeys_RemoveKey_Result</a></code>
            </td>
        </tr></table>

### WatchKeys {#AuthorizedKeys.WatchKeys}

<p>Watch for keys by sending events to the given KeyWatcher.</p>


#### Request {#AuthorizedKeys.WatchKeys_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#KeyWatcher'>KeyWatcher</a>&gt;</code>
            </td>
        </tr></table>



## KeyWatcher {#KeyWatcher}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=55)*

<p>Used to send updates about the authorized key list from server to client.</p>


### Next {#KeyWatcher.Next}

<p>Blocks until the next event is ready.</p>


#### Request {#KeyWatcher.Next_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#KeyWatcher.Next_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#KeyEvent'>KeyEvent</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AuthorizedKeys_AddKey_Response  {#AuthorizedKeys_AddKey_Response data-text="AuthorizedKeys_AddKey_Response"}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AuthorizedKeys_RemoveKey_Response  {#AuthorizedKeys_RemoveKey_Response data-text="AuthorizedKeys_RemoveKey_Response"}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### KeyEvent  {#KeyEvent data-text="KeyEvent"}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=47)*

<p>Event for an SSH key being added or removed.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="KeyEvent.event">
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#KeyEventType'>KeyEventType</a></code>
            </td>
            <td><p>What is happening to this key?</p>

</td>
            <td>No default</td>
        </tr><tr id="KeyEvent.key">
            <td><code>key</code></td>
            <td>
                <code><a class='link' href='#SshAuthorizedKeyEntry'>SshAuthorizedKeyEntry</a>?</code>
            </td>
            <td><p>The key. Present for all KeyEventType except FINISHED_EXISTING.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### SshAuthorizedKeyEntry  {#SshAuthorizedKeyEntry data-text="SshAuthorizedKeyEntry"}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SshAuthorizedKeyEntry.key">
            <td><code>key</code></td>
            <td>
                <code>string[8192]</code>
            </td>
            <td><p>The entry in authorized_keys.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### KeyEventType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#KeyEventType}
Type: <code>uint32</code>

*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="KeyEventType.EXISTING">
            <td><code>EXISTING</code></td>
            <td><code>1</code></td>
            <td><p>This key already existed when WatchKeys was called.</p>

</td>
        </tr><tr id="KeyEventType.ADDED">
            <td><code>ADDED</code></td>
            <td><code>2</code></td>
            <td><p>This key was added after WatchKeys was called.</p>

</td>
        </tr><tr id="KeyEventType.REMOVED">
            <td><code>REMOVED</code></td>
            <td><code>3</code></td>
            <td><p>This key was removed after WatchKeys was called.</p>

</td>
        </tr><tr id="KeyEventType.FINISHED_EXISTING">
            <td><code>FINISHED_EXISTING</code></td>
            <td><code>4</code></td>
            <td><p>This is the end of the EXISTING keys.</p>

</td>
        </tr></table>





## **UNIONS**

### AuthorizedKeys_AddKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AuthorizedKeys_AddKey_Result data-text="AuthorizedKeys_AddKey_Result"}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AuthorizedKeys_AddKey_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AuthorizedKeys_AddKey_Response'>AuthorizedKeys_AddKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AuthorizedKeys_AddKey_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AuthorizedKeys_RemoveKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AuthorizedKeys_RemoveKey_Result data-text="AuthorizedKeys_RemoveKey_Result"}
*Defined in [fuchsia.ssh/ssh.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AuthorizedKeys_RemoveKey_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AuthorizedKeys_RemoveKey_Response'>AuthorizedKeys_RemoveKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AuthorizedKeys_RemoveKey_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SSH_KEY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ssh/ssh.fidl;l=9">MAX_SSH_KEY_LENGTH</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of a single SSH key. See sshd(8).</p>

</td>
        </tr>
    
</table>



