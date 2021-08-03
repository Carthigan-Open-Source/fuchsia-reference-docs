<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.identity.internal



## **PROTOCOLS**

## AccountHandlerContext {#AccountHandlerContext}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=280)*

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
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=82)*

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
<pre><code>                                       |
                                       V
                               +---------------+
                +--------------| Uninitialized |------------+
                |              +---------------+            |
                |                      |                    |
                | PrepareForTransfer   |                    | Preload
                V                      |                    V
      +------------------+             |           +------------------+
      | PendingTransfer  |             |           |      Locked      |
      +------------------+             |           +------------------+
                |                      |                    ^
                | PerformTransfer      |                    |
                V                      |                    |
      +------------------+             |                    | LockAccount /
      |   Transferred    |             | CreateAccount      | UnlockAccount
      +------------------+             |                    |
                |                      |                    |
                | FinalizeTransfer     |                    |
                |                      V                    |
                |              +---------------+            |
                +-------------&gt;|  Initialized  |&lt;-----------+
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
<li><code>PendingTranfer</code> - the handler is awaiting an account transfer.  It has
created a public key pair that will be associated with the account on this
device, but contains no other account information.</li>
<li><code>Transferred</code> - the handler has received transferred account information
and is holding it in memory.  In this state, the account transfer is not
yet known to be valid, and is pending further validation from account
manager.  The account is not available for use, and regardless of the
intended lifetime of the account on this device, the account is not
saved to disk.</li>
<li><code>Locked</code> - the handler has loaded pre-authentication data, which lets it
unlock the account subsequently.</li>
<li><code>Initialized</code> - the handler has loaded account information and is ready
to serve requests for the <code>Account</code> interface.  If the account is
persistent on this device, then it is saved to disk.</li>
<li><code>Finished</code> - the handler is in the process of shutting down and will soon
terminate.</li>
</ul>


### CreateAccount {#AccountHandlerControl.CreateAccount}

<p>Creates a completely new Fuchsia account, optionally protecting the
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

### EncryptAccountData {#AccountHandlerControl.EncryptAccountData}

<p>Serializes and encrypts the account contained in the AccountHandler for
transfer.  The account will be serialized as <code>AccountData</code> and
encrypted using <code>target_public_key</code>.  The resulting
<code>EncryptedAccountData</code> should be passed to AccountHandler on the target
device using <code>PerformAccountTransfer</code>.</p>
<p><code>target_public_key</code> The public key used to encrypt the account data.</p>
<p>Returns: <code>encrypted_account_data</code> Bytes containing the encrypted account</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Initialized</code>
state.</p>


#### Request {#AccountHandlerControl.EncryptAccountData_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_public_key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.kms/'>fuchsia.kms</a>/<a class='link' href='../fuchsia.kms/#PublicKey'>PublicKey</a></code>
            </td>
        </tr></table>


#### Response {#AccountHandlerControl.EncryptAccountData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_EncryptAccountData_Result'>AccountHandlerControl_EncryptAccountData_Result</a></code>
            </td>
        </tr></table>

### FinalizeAccountTransfer {#AccountHandlerControl.FinalizeAccountTransfer}

<p>Completes the account transfer started through
<code>PrepareForAccountTransfer</code> and <code>PerformAccountTransfer</code>.  This saves
the account to disk if the account is persistent and makes it available
for use.</p>
<p>Moves the AccountHandler from the <code>Transferred</code> state to the
<code>Initialized</code> state.</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Transferred</code>
state.</p>


#### Request {#AccountHandlerControl.FinalizeAccountTransfer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccountHandlerControl.FinalizeAccountTransfer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_FinalizeAccountTransfer_Result'>AccountHandlerControl_FinalizeAccountTransfer_Result</a></code>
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

### GetGlobalIdHash {#AccountHandlerControl.GetGlobalIdHash}

<p>Generates a hash of the global account ID using the provided salt.
Returning a hash of the global ID lets the account system determine
whether two locally provisioned accounts represent the same account
without storing every account's global ID. A salt is added so that
accounts cannot be easily correlated across devices.</p>
<p>The AccountHandler must be in either the <code>Transferred</code> or <code>Initialized</code>
states.</p>
<p><code>salt</code> Bytes used as a salt while hashing global ID.</p>
<p>Returns: <code>id_hash</code> A hash of the global ID of the contained account</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in one of
<code>Transferred</code> or <code>Initialized</code> states.</p>


#### Request {#AccountHandlerControl.GetGlobalIdHash_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>salt</code></td>
            <td>
                <code><a class='link' href='#HashSalt'>HashSalt</a></code>
            </td>
        </tr></table>


#### Response {#AccountHandlerControl.GetGlobalIdHash_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_GetGlobalIdHash_Result'>AccountHandlerControl_GetGlobalIdHash_Result</a></code>
            </td>
        </tr></table>

### GetPublicKey {#AccountHandlerControl.GetPublicKey}

<p>Retrieves the public key associated with this account on this device.
The public key is exposed so that the target AccountHandler's key can
be distributed to the source AccountHandler during an account transfer.
This allows the source AccountHandler to encrypt account data such that
only the target AccountHandler can decrypt the data.</p>
<p>Returns: <code>public_key</code> Public key in an asymmetric key pair associated
with this account on this device.</p>
<p>Fails with FAILED_PRECONDITION is the AccountHandler is not in one of
<code>PendingTransfer</code>, <code>Transferred</code>, or <code>Initialized</code> states.</p>


#### Request {#AccountHandlerControl.GetPublicKey_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccountHandlerControl.GetPublicKey_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_GetPublicKey_Result'>AccountHandlerControl_GetPublicKey_Result</a></code>
            </td>
        </tr></table>

### LockAccount {#AccountHandlerControl.LockAccount}

<p>Reach the <code>Locked</code> state, closing any open <code>Account</code> and <code>Persona</code> channels for the account.</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Initialized</code> or
<code>Locked</code> state.</p>


#### Request {#AccountHandlerControl.LockAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccountHandlerControl.LockAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_LockAccount_Result'>AccountHandlerControl_LockAccount_Result</a></code>
            </td>
        </tr></table>

### PerformAccountTransfer {#AccountHandlerControl.PerformAccountTransfer}

<p>Loads the encrypted account into memory, but does not make it available
for use yet.  The account data passed in is expected to be serialized as
an <code>AccountTransferContainer</code> and encrypted using the public key
retrieved from <code>GetPublicKey</code>.  This format of account data is provided
by <code>EncryptAccountData</code> on the source device.</p>
<p>Moves the AccountHandler from the <code>PendingTransfer</code> state to the
<code>Transferred</code> state.</p>
<p><code>encrypted_account_data</code> Account data retrieved on the source device
using <code>EncryptAccountData</code>.</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the
<code>PendingTransfer</code> state.</p>


#### Request {#AccountHandlerControl.PerformAccountTransfer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>encrypted_account_data</code></td>
            <td>
                <code><a class='link' href='#EncryptedAccountData'>EncryptedAccountData</a></code>
            </td>
        </tr></table>


#### Response {#AccountHandlerControl.PerformAccountTransfer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_PerformAccountTransfer_Result'>AccountHandlerControl_PerformAccountTransfer_Result</a></code>
            </td>
        </tr></table>

### Preload {#AccountHandlerControl.Preload}

<p>Loads pre-auth data, which allows the account to be unlocked later.</p>
<p>This moves the AccountHandler from the <code>Uninitialized</code> state to the <code>Locked</code> state.</p>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Uninitialized</code>
state.</p>


#### Request {#AccountHandlerControl.Preload_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccountHandlerControl.Preload_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_Preload_Result'>AccountHandlerControl_Preload_Result</a></code>
            </td>
        </tr></table>

### PrepareForAccountTransfer {#AccountHandlerControl.PrepareForAccountTransfer}

<p>Prepares the AccountHandler to receive an account from another device through
direct transfer.  This moves the AccountHandler from the <code>Uninitialized</code>
state to the <code>PendingTransfer</code> state.</p>
<p><code>PrepareForAccountTransfer</code> should be used in conjunction with
<code>PerformAccountTransfer</code>, <code>FinalizeAccountTransfer</code>, and
<code>EncryptAccountData</code> to provision an existing account on another device
(source) to this device (target).</p>
<p>The expected sequence of calls to setup an AccountHandler with a transferred
account is as follows:</p>
<ol>
<li><code>PrepareForAccountTransfer</code> is called on the target device.</li>
<li>The public key for the target device is retrieved using <code>GetPublicKey</code>
and handed to the source device.</li>
<li>Account data is encrypted on the source device using the public key
with <code>EncryptAccountData</code>.</li>
<li>The encrypted account data is passed in to AccountHandler on the target
device with <code>PerformAccountTransfer</code>.</li>
<li>After any validation, the transfer is finalized on the target device
with a call to <code>FinalizeAccountTransfer</code>.</li>
</ol>
<p>Fails with FAILED_PRECONDITION if the AccountHandler is not in the <code>Uninitialized</code>
state.</p>


#### Request {#AccountHandlerControl.PrepareForAccountTransfer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccountHandlerControl.PrepareForAccountTransfer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_PrepareForAccountTransfer_Result'>AccountHandlerControl_PrepareForAccountTransfer_Result</a></code>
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
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### UnlockAccount {#AccountHandlerControl.UnlockAccount}

<p>Reach the <code>Initialized</code> state, attempting authentication and unlocking the account where
necessary.</p>
<p>Fails with</p>
<ul>
<li>FAILED_PRECONDITION if the AccountHandler is not in the <code>Locked</code> or <code>Initialized</code> state.</li>
<li>FAILED_AUTH_ATTEMPT if the authentication attempt failed.</li>
</ul>


#### Request {#AccountHandlerControl.UnlockAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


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
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=314)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerContext_GetOauth_Response  {#AccountHandlerContext_GetOauth_Response data-text="AccountHandlerContext_GetOauth_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=290)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerContext_GetOpenIdConnect_Response  {#AccountHandlerContext_GetOpenIdConnect_Response data-text="AccountHandlerContext_GetOpenIdConnect_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=302)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerContext_GetStorageUnlockAuthMechanism_Response  {#AccountHandlerContext_GetStorageUnlockAuthMechanism_Response data-text="AccountHandlerContext_GetStorageUnlockAuthMechanism_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=325)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_CreateAccount_Response  {#AccountHandlerControl_CreateAccount_Response data-text="AccountHandlerControl_CreateAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=96)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_EncryptAccountData_Response  {#AccountHandlerControl_EncryptAccountData_Response data-text="AccountHandlerControl_EncryptAccountData_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=194)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountHandlerControl_EncryptAccountData_Response.encrypted_account_data">
            <td><code>encrypted_account_data</code></td>
            <td>
                <code><a class='link' href='#EncryptedAccountData'>EncryptedAccountData</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AccountHandlerControl_FinalizeAccountTransfer_Response  {#AccountHandlerControl_FinalizeAccountTransfer_Response data-text="AccountHandlerControl_FinalizeAccountTransfer_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=176)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_GetAccount_Response  {#AccountHandlerControl_GetAccount_Response data-text="AccountHandlerControl_GetAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=230)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_GetGlobalIdHash_Response  {#AccountHandlerControl_GetGlobalIdHash_Response data-text="AccountHandlerControl_GetGlobalIdHash_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=264)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountHandlerControl_GetGlobalIdHash_Response.id_hash">
            <td><code>id_hash</code></td>
            <td>
                <code><a class='link' href='#GlobalIdHash'>GlobalIdHash</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AccountHandlerControl_GetPublicKey_Response  {#AccountHandlerControl_GetPublicKey_Response data-text="AccountHandlerControl_GetPublicKey_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=243)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountHandlerControl_GetPublicKey_Response.public_key">
            <td><code>public_key</code></td>
            <td>
                <code><a class='link' href='../fuchsia.kms/'>fuchsia.kms</a>/<a class='link' href='../fuchsia.kms/#PublicKey'>PublicKey</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AccountHandlerControl_LockAccount_Response  {#AccountHandlerControl_LockAccount_Response data-text="AccountHandlerControl_LockAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=118)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_PerformAccountTransfer_Response  {#AccountHandlerControl_PerformAccountTransfer_Response data-text="AccountHandlerControl_PerformAccountTransfer_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=164)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_Preload_Response  {#AccountHandlerControl_Preload_Response data-text="AccountHandlerControl_Preload_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=104)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_PrepareForAccountTransfer_Response  {#AccountHandlerControl_PrepareForAccountTransfer_Response data-text="AccountHandlerControl_PrepareForAccountTransfer_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=143)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_RemoveAccount_Response  {#AccountHandlerControl_RemoveAccount_Response data-text="AccountHandlerControl_RemoveAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=211)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountHandlerControl_UnlockAccount_Response  {#AccountHandlerControl_UnlockAccount_Response data-text="AccountHandlerControl_UnlockAccount_Response"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=112)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>





## **TABLES**

### AccountData  {#AccountData data-text="AccountData"}


*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=329)*

<p>Contents of an account, used for serialization during account transfer.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="AccountData.global_id">
            <td>1</td>
            <td><code>global_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#GlobalAccountId'>GlobalAccountId</a></code>
            </td>
            <td><p>A globally unique identifier for the account.</p>

</td>
        </tr></table>



## **UNIONS**

### AccountHandlerContext_GetOauthOpenIdConnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetOauthOpenIdConnect_Result data-text="AccountHandlerContext_GetOauthOpenIdConnect_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=314)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetOauthOpenIdConnect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOauthOpenIdConnect_Response'>AccountHandlerContext_GetOauthOpenIdConnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetOauthOpenIdConnect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerContext_GetOauth_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetOauth_Result data-text="AccountHandlerContext_GetOauth_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=290)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetOauth_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOauth_Response'>AccountHandlerContext_GetOauth_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetOauth_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerContext_GetOpenIdConnect_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetOpenIdConnect_Result data-text="AccountHandlerContext_GetOpenIdConnect_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=302)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetOpenIdConnect_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetOpenIdConnect_Response'>AccountHandlerContext_GetOpenIdConnect_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetOpenIdConnect_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerContext_GetStorageUnlockAuthMechanism_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerContext_GetStorageUnlockAuthMechanism_Result data-text="AccountHandlerContext_GetStorageUnlockAuthMechanism_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=325)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerContext_GetStorageUnlockAuthMechanism_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerContext_GetStorageUnlockAuthMechanism_Response'>AccountHandlerContext_GetStorageUnlockAuthMechanism_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerContext_GetStorageUnlockAuthMechanism_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_CreateAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_CreateAccount_Result data-text="AccountHandlerControl_CreateAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=96)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_CreateAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_CreateAccount_Response'>AccountHandlerControl_CreateAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_CreateAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_EncryptAccountData_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_EncryptAccountData_Result data-text="AccountHandlerControl_EncryptAccountData_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=194)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_EncryptAccountData_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_EncryptAccountData_Response'>AccountHandlerControl_EncryptAccountData_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_EncryptAccountData_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_FinalizeAccountTransfer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_FinalizeAccountTransfer_Result data-text="AccountHandlerControl_FinalizeAccountTransfer_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=176)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_FinalizeAccountTransfer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_FinalizeAccountTransfer_Response'>AccountHandlerControl_FinalizeAccountTransfer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_FinalizeAccountTransfer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_GetAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_GetAccount_Result data-text="AccountHandlerControl_GetAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=230)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_GetAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_GetAccount_Response'>AccountHandlerControl_GetAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_GetAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_GetGlobalIdHash_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_GetGlobalIdHash_Result data-text="AccountHandlerControl_GetGlobalIdHash_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=264)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_GetGlobalIdHash_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_GetGlobalIdHash_Response'>AccountHandlerControl_GetGlobalIdHash_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_GetGlobalIdHash_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_GetPublicKey_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_GetPublicKey_Result data-text="AccountHandlerControl_GetPublicKey_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=243)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_GetPublicKey_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_GetPublicKey_Response'>AccountHandlerControl_GetPublicKey_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_GetPublicKey_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_LockAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_LockAccount_Result data-text="AccountHandlerControl_LockAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=118)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_LockAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_LockAccount_Response'>AccountHandlerControl_LockAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_LockAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_PerformAccountTransfer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_PerformAccountTransfer_Result data-text="AccountHandlerControl_PerformAccountTransfer_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=164)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_PerformAccountTransfer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_PerformAccountTransfer_Response'>AccountHandlerControl_PerformAccountTransfer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_PerformAccountTransfer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_Preload_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_Preload_Result data-text="AccountHandlerControl_Preload_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=104)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_Preload_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_Preload_Response'>AccountHandlerControl_Preload_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_Preload_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_PrepareForAccountTransfer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_PrepareForAccountTransfer_Result data-text="AccountHandlerControl_PrepareForAccountTransfer_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=143)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_PrepareForAccountTransfer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_PrepareForAccountTransfer_Response'>AccountHandlerControl_PrepareForAccountTransfer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_PrepareForAccountTransfer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_RemoveAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_RemoveAccount_Result data-text="AccountHandlerControl_RemoveAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=211)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_RemoveAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_RemoveAccount_Response'>AccountHandlerControl_RemoveAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_RemoveAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountHandlerControl_UnlockAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountHandlerControl_UnlockAccount_Result data-text="AccountHandlerControl_UnlockAccount_Result"}
*Defined in [fuchsia.identity.internal/account_handler.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=112)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountHandlerControl_UnlockAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountHandlerControl_UnlockAccount_Response'>AccountHandlerControl_UnlockAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountHandlerControl_UnlockAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.account/'>fuchsia.identity.account</a>/<a class='link' href='../fuchsia.identity.account/#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="HASH_SALT_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=13">HASH_SALT_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="HASH_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=12">HASH_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="EncryptedAccountData">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=335">EncryptedAccountData</a></td>
            <td>
                <code>vector</code>[<code>16000</code>]</td>
            <td><p>Encrypted form of AccountData.</p>

</td>
        </tr><tr id="GlobalIdHash">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=14">GlobalIdHash</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#HASH_SIZE'>HASH_SIZE</a></code>]</td>
            <td>
</td>
        </tr><tr id="HashSalt">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/identity/fidl/account_handler.fidl;l=15">HashSalt</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#HASH_SALT_SIZE'>HASH_SALT_SIZE</a></code>]</td>
            <td>
</td>
        </tr></table>

