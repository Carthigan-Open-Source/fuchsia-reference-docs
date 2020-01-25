[TOC]

# fuchsia.castsetup

<p>For internal Google use only.
This API is not to be used within the Fuchsia tree.</p>

## **PROTOCOLS**

## StateWatcher {#StateWatcher}
*Defined in [fuchsia.castsetup/cast_setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/cast_setup.fidl#9)*

<p>Interface that allows watching of changes to the cast setup state.</p>

### Watch {#Watch}

<p>Will immediately return on first call; subsequent calls will return on
change.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
        </tr></table>

## ApiRequestHandler {#ApiRequestHandler}
*Defined in [fuchsia.castsetup/server.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/server.fidl#17)*

<p>Registered API that handles an incoming request.</p>

### HandleRequest {#HandleRequest}

<p>Called to handle a request to this setup API. The request |data| is JSON.
The response |data| must be JSON.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

## ApiRegistry {#ApiRegistry}
*Defined in [fuchsia.castsetup/server.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/server.fidl#31)*

<p>Registry that hosts APIs on behalf of clients.</p>

### RegisterApi {#RegisterApi}

<p>Registers an API that may accept incoming data.</p>
<p>|path| identifies how to access the API. If multiple registrations occur with
the same path, then the last registration is bound, and the rest are unbound.</p>
<p>|accepts_data| indicates whether this API should allow callers to provide
data in the form of a JSON string.</p>
<p>|security_state| indicates what level of security the caller must
adhere to.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr><tr>
            <td><code>api_mode</code></td>
            <td>
                <code><a class='link' href='#ApiMode'>ApiMode</a></code>
            </td>
        </tr><tr>
            <td><code>security_state</code></td>
            <td>
                <code><a class='link' href='#SecurityState'>SecurityState</a></code>
            </td>
        </tr><tr>
            <td><code>api_handler</code></td>
            <td>
                <code><a class='link' href='#ApiRequestHandler'>ApiRequestHandler</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.castsetup/cast_setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/cast_setup.fidl#12)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*Defined in [fuchsia.castsetup/server.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/server.fidl#20)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>data</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.castsetup/server.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/server.fidl#20)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>response_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.castsetup/server.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/server.fidl#42)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>api_mode</code></td>
            <td>
                <code><a class='link' href='#ApiMode'>ApiMode</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>security_state</code></td>
            <td>
                <code><a class='link' href='#SecurityState'>SecurityState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>api_handler</code></td>
            <td>
                <code><a class='link' href='#ApiRequestHandler'>ApiRequestHandler</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### State {#State}
Type: <code>uint32</code>

*Defined in [fuchsia.castsetup/cast_setup.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/cast_setup.fidl#16)*

<p>Enum of different possible setup states</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td><p>State is not determined.</p>
</td>
        </tr><tr>
            <td><code>IN_PROGRESS</code></td>
            <td><code>1</code></td>
            <td><p>Setup is not complete and is in progress.</p>
</td>
        </tr><tr>
            <td><code>OFFLINE</code></td>
            <td><code>2</code></td>
            <td><p>Configured once but disconnected for now.</p>
</td>
        </tr><tr>
            <td><code>COMPLETE</code></td>
            <td><code>3</code></td>
            <td><p>Setup is complete and device is connected.</p>
</td>
        </tr></table>

### SecurityState {#SecurityState}
Type: <code>uint32</code>

*Defined in [fuchsia.castsetup/server.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/server.fidl#10)*

<p>Specifies the required security for a client of the API.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>SECURITY_STATE_NONE</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECURITY_STATE_ENCRYPTED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>SECURITY_STATE_TRUSTED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### ApiMode {#ApiMode}
Type: <code>uint32</code>

*Defined in [fuchsia.castsetup/server.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.castsetup/server.fidl#24)*

<p>API operation mode to specify during registration.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>ACCEPTS_NO_DATA</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>ACCEPTS_DATA</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>













