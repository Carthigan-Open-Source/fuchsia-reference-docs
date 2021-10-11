<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.identity.internal



## **PROTOCOLS**

## AccountHandlerContext {#AccountHandlerContext}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=151)*

<p>An interface that supplies the account and authentication services that
an AccountHandler needs to perform its role in the system.</p>
<p>This service is supplied into the namespace of AccountHandler by the
component that launches it (i.e. the AccountManager).</p>


### GetOauth {#AccountHandlerContext.GetOauth}

<p>Connects to the <code>Oauth</code> implementation for a particular service provider,
launching it if necessary.</p>
<p><code>auth_provider_type</code> An OAuth identity provider matching a configuration
set in an AuthProviderConfig.auth_provider_type
<code>oauth</code> The server end of an <code>Oauth</code> channel</p>


#### Request {#AccountHandlerContext.GetOauth_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_provider_type</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>oauth</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.identity.external/'>fuchsia.identity.external</a>/<a class='link' href='../fuchsia.identity.external/#Oauth'>Oauth</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#AccountHandlerContext.GetOauth_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOauth_Result'>AccountHandlerContext_GetOauth_Result</a></code>
            </td>
        </tr></table>

### GetOauthOpenIdConnect {#AccountHandlerContext.GetOauthOpenIdConnect}

<p>Connects to the <code>OauthOpenIdConnect</code> implementation for a particular
service provider, launching it if necessary.</p>
<p><code>auth_provider_type</code> An OpenID Connect identity provider matching a
configuration set in an
AuthProviderConfig.auth_provider_type
<code>oauth_open_id_connect</code> The server end of an <code>OauthOpenIDConnect</code> channel</p>


#### Request {#AccountHandlerContext.GetOauthOpenIdConnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_provider_type</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>oauth_open_id_connect</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.identity.external/'>fuchsia.identity.external</a>/<a class='link' href='../fuchsia.identity.external/#OauthOpenIdConnect'>OauthOpenIdConnect</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#AccountHandlerContext.GetOauthOpenIdConnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOauthOpenIdConnect_Result'>AccountHandlerContext_GetOauthOpenIdConnect_Result</a></code>
            </td>
        </tr></table>

### GetOpenIdConnect {#AccountHandlerContext.GetOpenIdConnect}

<p>Connects to the <code>OpenIdConnect</code> implementation for a particular service
provider, launching it if necessary.</p>
<p><code>auth_provider_type</code> An OpenID Connect identity provider matching a
configuration set in an
AuthProviderConfig.auth_provider_type
<code>open_id_connect</code> The server end of an <code>OpenIDConnect</code> channel</p>


#### Request {#AccountHandlerContext.GetOpenIdConnect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_provider_type</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>open_id_connect</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.identity.external/'>fuchsia.identity.external</a>/<a class='link' href='../fuchsia.identity.external/#OpenIdConnect'>OpenIdConnect</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#AccountHandlerContext.GetOpenIdConnect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOpenIdConnect_Result'>AccountHandlerContext_GetOpenIdConnect_Result</a></code>
            </td>
        </tr></table>

### GetStorageUnlockAuthMechanism {#AccountHandlerContext.GetStorageUnlockAuthMechanism}

<p>Connects to a <code>StorageUnlockMechanism</code> implementation identified by its
auth mechanism ID, launching the associated Authenticator if necessary.</p>
<p><code>auth_mechanism_id</code> An identifier matching an authentication mechanism
configured by the account system.
<code>storage_unlock_mechanism</code> The server end of an <code>StorageUnlockMechanism</code> channel</p>


#### Request {#AccountHandlerContext.GetStorageUnlockAuthMechanism_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_mechanism_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#AuthMechanismId'>AuthMechanismId</a></code>
            </td>
        </tr><tr>
            <td><code>storage_unlock_mechanism</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.identity.authentication/'>fuchsia.identity.authentication</a>/<a class='link' href='../fuchsia.identity.authentication/#StorageUnlockMechanism'>StorageUnlockMechanism</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#AccountHandlerContext.GetStorageUnlockAuthMechanism_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetStorageUnlockAuthMechanism_Result'>AccountHandlerContext_GetStorageUnlockAuthMechanism_Result</a></code>
            </td>
        </tr></table>

## AccountHandlerControl {#AccountHandlerControl}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=67)*

<p>The control channel for an AccountHandler component.</p>
<p>This interface is intended only for use by the AccountManager component that
starts instances of AccountHandler. We define which account the handler
should be handling one time via this channel rather than via startup flags to
provide additional flexibility given the range of scenarios:</p>
<ul>
<li>The account is completely new</li>
<li>The account is being added to the current device for the first time</li>
<li>Account information is already present on the local disk and is readable</li>
<li>Account information is already present on the local disk but is not yet
readable because the disk is not yet decrypted.</li>
</ul>
<p>A given Account Handler progresses through the following state machine:</p>
<pre><code>              |
              V
      +---------------+
      | Uninitialized |------------+
      +---------------+            |
              |                    |
              |                    | Preload
              |                    V
              |           +------------------+
              |           |      Locked      |
              |           +------------------+
              |                    ^
              |                    |
              |                    |
              |                    | LockAccount /
              | CreateAccount      | UnlockAccount
              |                    |
              |                    |
              |                    |
              V                    |
      +---------------+            |
      |  Initialized  |&lt;-----------+
      +---------------+
              |
              | Terminate
              V
      +---------------+
      |   Finished    |
      +---------------+
</code></pre>
<ul>
<li><code>Uninitialized</code> - the handler has just been instantiated and contains no
account information.</li>
<li><code>Locked</code> - the handler has loaded pre-authentication data, which lets it
unlock the account subsequently.</li>
<li><code>Initialized</code> - the handler has loaded account information and is ready
to serve requests for the <code>Account</code> interface.  If the account is
persistent, then it is saved to disk.</li>
<li><code>Finished</code> - the handler is in the process of shutting down and will soon
terminate.</li>
</ul>


### CreateAccount {#AccountHandlerControl.CreateAccount}

<p>Creates a completely new system account, optionally protecting the
account with a single enrollment of an authentication mechanism.</p>
<p><code>auth_mechanism_id</code> An <code>AuthMechanismId</code> for a storage
unlock-capable authentication mechanism. If
provided, a single enrollment of that
mechanism will be created for storage
unlock.</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Uninitialized</code>
state.</p>


#### Request {#AccountHandlerControl.CreateAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_mechanism_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#AuthMechanismId'>AuthMechanismId</a></code>
            </td>
        </tr></table>


#### Response {#AccountHandlerControl.CreateAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_CreateAccount_Result'>AccountHandlerControl_CreateAccount_Result</a></code>
            </td>
        </tr></table>

### GetAccount {#AccountHandlerControl.GetAccount}

<p>Connects an interface to read properties of and perform operations on
the account handled by this handler. The AccountHandler must be in the
<code>Initialized</code> state.</p>
<p><code>context_provider</code> An <code>AuthenticationContextProvider</code> capable of
supplying UI contexts used for interactive
authentication on this account
<code>account</code> The server end of an <code>Account</code> channel</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Initialized</code>
state.</p>


#### Request {#AccountHandlerControl.GetAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_context_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.auth/'>fuchsia.auth</a>/<a class='link' href='../fuchsia.auth/#AuthenticationContextProvider'>AuthenticationContextProvider</a></code>
            </td>
        </tr><tr>
            <td><code>account</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Account'>Account</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#AccountHandlerControl.GetAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_GetAccount_Result'>AccountHandlerControl_GetAccount_Result</a></code>
            </td>
        </tr></table>

### LockAccount {#AccountHandlerControl.LockAccount}

<p>Reach the <code>Locked</code> state, closing any open <code>Account</code> and <code>Persona</code> channels for the account.</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Initialized</code> or
<code>Locked</code> state.</p>


#### Request {#AccountHandlerControl.LockAccount_Request}
&lt;EMPTY&gt;


#### Response {#AccountHandlerControl.LockAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_LockAccount_Result'>AccountHandlerControl_LockAccount_Result</a></code>
            </td>
        </tr></table>

### Preload {#AccountHandlerControl.Preload}

<p>Loads pre-auth data, which allows the account to be unlocked later.</p>
<p>This moves the AccountHandler from the <code>Uninitialized</code> state to the <code>Locked</code> state.</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Uninitialized</code>
state.</p>


#### Request {#AccountHandlerControl.Preload_Request}
&lt;EMPTY&gt;


#### Response {#AccountHandlerControl.Preload_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_Preload_Result'>AccountHandlerControl_Preload_Result</a></code>
            </td>
        </tr></table>

### RemoveAccount {#AccountHandlerControl.RemoveAccount}

<p>Deletes all persistent information about the Fuchsia account handled by
this handler, including all credentials and global identifiers.
Credential revocation is attempted before deletion. After a
successful call to RemoveAccount, all other open interfaces for this
account handler will be closed and any subsequent calls on the current
interface will fail.</p>
<p><code>force</code> If true, continues removing the account even if revocation of
credentials fails. If false, any revocation failure will result
in an error and the account will remain. In this case, a subset
of the credentials may have been deleted.</p>


#### Request {#AccountHandlerControl.RemoveAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>force</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#AccountHandlerControl.RemoveAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_RemoveAccount_Result'>AccountHandlerControl_RemoveAccount_Result</a></code>
            </td>
        </tr></table>

### Terminate {#AccountHandlerControl.Terminate}

<p>Signals that the AccountHandler should tear itself down. After the
receiver responds by closing its handle, the caller may terminate the
component if it hasn't already exited.</p>


#### Request {#AccountHandlerControl.Terminate_Request}
&lt;EMPTY&gt;



### UnlockAccount {#AccountHandlerControl.UnlockAccount}

<p>Reach the <code>Initialized</code> state, attempting authentication and unlocking the account where
necessary.</p>
<p>Fails with</p>
<ul>
<li>FAILED_PRECONDITION if the AccountHandler is not in the <code>Locked</code> or <code>Initialized</code> state.</li>
<li>FAILED_AUTH_ATTEMPT if the authentication attempt failed.</li>
</ul>


#### Request {#AccountHandlerControl.UnlockAccount_Request}
&lt;EMPTY&gt;


#### Response {#AccountHandlerControl.UnlockAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_UnlockAccount_Result'>AccountHandlerControl_UnlockAccount_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AccountHandlerContext_GetOauthOpenIdConnect_Response  {#AccountHandlerContext_GetOauthOpenIdConnect_Response data-text="AccountHandlerContext_GetOauthOpenIdConnect_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=185)*




&lt;EMPTY&gt;

### AccountHandlerContext_GetOauth_Response  {#AccountHandlerContext_GetOauth_Response data-text="AccountHandlerContext_GetOauth_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=161)*




&lt;EMPTY&gt;

### AccountHandlerContext_GetOpenIdConnect_Response  {#AccountHandlerContext_GetOpenIdConnect_Response data-text="AccountHandlerContext_GetOpenIdConnect_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=173)*




&lt;EMPTY&gt;

### AccountHandlerContext_GetStorageUnlockAuthMechanism_Response  {#AccountHandlerContext_GetStorageUnlockAuthMechanism_Response data-text="AccountHandlerContext_GetStorageUnlockAuthMechanism_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=196)*




&lt;EMPTY&gt;

### AccountHandlerControl_CreateAccount_Response  {#AccountHandlerControl_CreateAccount_Response data-text="AccountHandlerControl_CreateAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=81)*




&lt;EMPTY&gt;

### AccountHandlerControl_GetAccount_Response  {#AccountHandlerControl_GetAccount_Response data-text="AccountHandlerControl_GetAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=137)*




&lt;EMPTY&gt;

### AccountHandlerControl_LockAccount_Response  {#AccountHandlerControl_LockAccount_Response data-text="AccountHandlerControl_LockAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=103)*




&lt;EMPTY&gt;

### AccountHandlerControl_Preload_Response  {#AccountHandlerControl_Preload_Response data-text="AccountHandlerControl_Preload_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=89)*




&lt;EMPTY&gt;

### AccountHandlerControl_RemoveAccount_Response  {#AccountHandlerControl_RemoveAccount_Response data-text="AccountHandlerControl_RemoveAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=118)*




&lt;EMPTY&gt;

### AccountHandlerControl_UnlockAccount_Response  {#AccountHandlerControl_UnlockAccount_Response data-text="AccountHandlerControl_UnlockAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=97)*




&lt;EMPTY&gt;







## **UNIONS**

### AccountHandlerContext_GetOauthOpenIdConnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetOauthOpenIdConnect_Result data-text="AccountHandlerContext_GetOauthOpenIdConnect_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=185)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetOauthOpenIdConnect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOauthOpenIdConnect_Response'>AccountHandlerContext_GetOauthOpenIdConnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetOauthOpenIdConnect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerContext_GetOauth_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetOauth_Result data-text="AccountHandlerContext_GetOauth_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=161)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetOauth_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOauth_Response'>AccountHandlerContext_GetOauth_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetOauth_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerContext_GetOpenIdConnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetOpenIdConnect_Result data-text="AccountHandlerContext_GetOpenIdConnect_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=173)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetOpenIdConnect_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOpenIdConnect_Response'>AccountHandlerContext_GetOpenIdConnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetOpenIdConnect_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerContext_GetStorageUnlockAuthMechanism_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetStorageUnlockAuthMechanism_Result data-text="AccountHandlerContext_GetStorageUnlockAuthMechanism_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=196)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetStorageUnlockAuthMechanism_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetStorageUnlockAuthMechanism_Response'>AccountHandlerContext_GetStorageUnlockAuthMechanism_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetStorageUnlockAuthMechanism_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_CreateAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_CreateAccount_Result data-text="AccountHandlerControl_CreateAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=81)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_CreateAccount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_CreateAccount_Response'>AccountHandlerControl_CreateAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_CreateAccount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_GetAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_GetAccount_Result data-text="AccountHandlerControl_GetAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=137)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_GetAccount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_GetAccount_Response'>AccountHandlerControl_GetAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_GetAccount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_LockAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_LockAccount_Result data-text="AccountHandlerControl_LockAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=103)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_LockAccount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_LockAccount_Response'>AccountHandlerControl_LockAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_LockAccount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_Preload_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_Preload_Result data-text="AccountHandlerControl_Preload_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=89)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_Preload_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_Preload_Response'>AccountHandlerControl_Preload_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_Preload_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_RemoveAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_RemoveAccount_Result data-text="AccountHandlerControl_RemoveAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=118)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_RemoveAccount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_RemoveAccount_Response'>AccountHandlerControl_RemoveAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_RemoveAccount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_UnlockAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_UnlockAccount_Result data-text="AccountHandlerControl_UnlockAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=97)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_UnlockAccount_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_UnlockAccount_Response'>AccountHandlerControl_UnlockAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_UnlockAccount_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







