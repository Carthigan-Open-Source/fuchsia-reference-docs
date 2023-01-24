<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.auth

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 11</span> <span class="fidl-attribute fidl-version">Deprecated: 10</span> <span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## AttestationSigner {#AttestationSigner}
*Defined in [fuchsia.auth/attestation_signer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/attestation_signer.fidl;l=22)*


### SignData {#AttestationSigner.SignData}

<p>Cryptographically signs the <code>plaintext</code> data sent in request using a
crypto key configured at initialization.</p>
<p>Returns the raw bytes of the <code>signature</code> string on success. Otherwise,
an error status is returned.</p>



#### Request {#AttestationSigner.SignData_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>plaintext</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>


#### Response {#AttestationSigner.SignData_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#AttestationSignerStatus'>AttestationSignerStatus</a></code>
            </td>
        </tr>
        <tr>
            <td><code>signature</code></td>
            <td>
                <code>vector&lt;uint8&gt;?</code>
            </td>
        </tr>
</table>

## AuthenticationContextProvider {#AuthenticationContextProvider}
*Defined in [fuchsia.auth/token_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/token_manager.fidl;l=94)*
<p>Implemented by a privileged system component with the ability to display UI
to the end user.</p>
<p>This is provided during the initialization of TokenManager service and is
used for any subsequent authorize calls. The UI contexts created by this
interface are used to display OAuth login and permission screens to the end
user.</p>


### GetAuthenticationUIContext {#AuthenticationContextProvider.GetAuthenticationUIContext}




#### Request {#AuthenticationContextProvider.GetAuthenticationUIContext_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#AuthenticationUIContext'>AuthenticationUIContext</a>&gt;</code>
            </td>
        </tr>
</table>


## AuthenticationUIContext {#AuthenticationUIContext}
*Defined in [fuchsia.auth/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/auth_provider.fidl;l=36)*
<p>This interface is implemented by base shell. It is used to notify the
base shell that a view for login needs to be started / stopped.</p>


### StartOverlay {#AuthenticationUIContext.StartOverlay}

<p>Requests base shell to display <code>view_holder_token</code> for authentication.
Another call to StartOverlay() will not be made until StopOverlay()
has been called.</p>



#### Request {#AuthenticationUIContext.StartOverlay_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>view_holder_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewHolderToken'>ViewHolderToken</a></code>
            </td>
        </tr>
</table>


### StopOverlay {#AuthenticationUIContext.StopOverlay}

<p>Requests base shell to stop displaying the auth view.</p>



#### Request {#AuthenticationUIContext.StopOverlay_Request}

&lt;EMPTY&gt;


## TokenManager {#TokenManager}
*Defined in [fuchsia.auth/token_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/token_manager.fidl;l=131)*
<p>This interface manages OAuth tokens at the Fuchsia system level for different
auth identity providers.</p>
<p>If user authorization is required for minting tokens, TokenManager uses the
<code>auth_context_provider's</code> UI context for displaying OAuth UI to the end user.</p>
<p>After initialization, TokenManager handles are typically handed out by
Framework to components like Ledger and Agents. These components fetch
OAuth tokens from any configured auth provider, and use the
<code>auth_context_provider</code> initialized above for new authorizations.</p>


### Authorize {#TokenManager.Authorize}

<p>The first step of OAuth is to get authorization from the user. For Fuchsia
components, this is accomplished by displaying OAuth permissions in a view
provided by the caller. This view will use <code>auth_ui_context</code> if supplied,
or the <code>auth_context_provider</code> supplied at TokenManager creation if not.
The component's OAuth configuration is provided in <code>app_config</code> and
<code>app_scopes</code>. An optional <code>user_profile_id</code> that uniquely identifies an
account for a given auth provider may be provided to identify an existing
account during a re-auth flow.</p>
<p>IoT ID authorization includes a mode where the user authorizes on a second
device and that device acquires an auth code from the auth provider.
In this mode, the auth code may be supplied in <code>auth_code</code> and no local
user interface will be displayed.</p>
<p>After the user has successfully authorized, Token manager receives and
securely stores a persistent credential, such as an OAuth refresh token,
for the intended scopes. TokenManager later uses this credential for
minting short lived tokens.</p>
<p>If the operation is successful, an OK status is returned along with user
profile information in <code>user_profile_info</code> such as the user's email,
image_url, profile_url, and first and last names as configured on the auth
provider backend system.</p>



#### Request {#TokenManager.Authorize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
        </tr>
        <tr>
            <td><code>auth_ui_context</code></td>
            <td>
                <code><a class='link' href='#AuthenticationUIContext'>AuthenticationUIContext</a>?</code>
            </td>
        </tr>
        <tr>
            <td><code>app_scopes</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>user_profile_id</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
        <tr>
            <td><code>auth_code</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
</table>


#### Response {#TokenManager.Authorize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>user_profile_info</code></td>
            <td>
                <code><a class='link' href='#UserProfileInfo'>UserProfileInfo</a>?</code>
            </td>
        </tr>
</table>

### DeleteAllTokens {#TokenManager.DeleteAllTokens}

<p>Deletes and revokes all long lived and short lived tokens generated for
an account and on behalf of a Fuchsia component. The component's OAuth
configuration is provided in <code>app_config</code> and <code>user_profile_id</code>
is a unique account identifier returned by the Authorize() or
ListProfileIds() calls.</p>
<p>Deletion of tokens involves three steps:</p>
<ol>
<li>Revoking credentials remotely at the auth provider.</li>
<li>Deleting short lived tokens from the in-memory cache.</li>
<li>Deleting persistent credentials stored locally on disk.</li>
</ol>
<p>If <code>force</code> is false then a failure at step 1 will terminate the method,
ensuring client and server state remain consistent. If <code>force</code> is true
then steps 2&amp;3 will be performed and the method will return OK even if
step 1 fails, ensuring the local credentials are wiped in all
circumstances.</p>



#### Request {#TokenManager.DeleteAllTokens_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
        </tr>
        <tr>
            <td><code>user_profile_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>force</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#TokenManager.DeleteAllTokens_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### GetAccessToken {#TokenManager.GetAccessToken}

<p>Returns a downscoped access token from an auth provider for the given user
<code>user_profile_id</code> and <code>scopes</code> to a Fuchsia component. The component's
OAuth configuration is provided in <code>app_config</code> and the <code>user_profile_id</code>
is the unique user identifier returned by the Authorize() call.</p>
<p>In the interests of performance, Token Manager does not place the supplied
scopes in a canonical order during caching. To benefit from caching of
tokens, clients must request the same scopes in the same order across
calls.</p>
<p>The access token is returned from cache if possible, otherwise the auth
provider is used to exchange the persistent credential for a new access
token.</p>



#### Request {#TokenManager.GetAccessToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
        </tr>
        <tr>
            <td><code>user_profile_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>app_scopes</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
</table>


#### Response {#TokenManager.GetAccessToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>access_token</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
</table>

### GetIdToken {#TokenManager.GetIdToken}

<p>Returns a JWT identity token from an auth provider to a Fuchsia component
intended for the given <code>audience</code>. The component's OAuth configuration is
supplied in <code>app_config</code>, the intended recipient of the id_token is
supplied in <code>audience</code>, and <code>user_profile_id</code> is a unique account
identifier returned by the Authorize() or ListProfileIds() calls.</p>
<p><code>user_profile_id</code> is the unique user identifier returned by the
Authorize() call.</p>
<p>The identity token is returned from cache if possible, otherwise the auth
provider is used to exchange the persistant credential for a new identity
token.</p>



#### Request {#TokenManager.GetIdToken_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
        </tr>
        <tr>
            <td><code>user_profile_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>audience</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
</table>


#### Response {#TokenManager.GetIdToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>id_token</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr>
</table>

### ListProfileIds {#TokenManager.ListProfileIds}

<p>Returns a vector of all currently authorized user_profile_ids for a
component's OAuth configuration provided in <code>app_config</code>.</p>



#### Request {#TokenManager.ListProfileIds_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>app_config</code></td>
            <td>
                <code><a class='link' href='#AppConfig'>AppConfig</a></code>
            </td>
        </tr>
</table>


#### Response {#TokenManager.ListProfileIds_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>user_profile_ids</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr>
</table>

## TokenManagerFactory {#TokenManagerFactory}
*Defined in [fuchsia.auth/token_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/token_manager.fidl;l=104)*
<p>This interface provides a discoverable mechanism to create TokenManager
instances for each user, and to supply auth provider configuration
information using the structs defined in <code>auth_provider.fidl</code>.</p>


### GetTokenManager {#TokenManagerFactory.GetTokenManager}

<p>Creates an OAuth TokenManager instance scoped for the component specified
by <code>application_url</code>, the Fuchsia user specified by <code>user_id</code>, and the list
of auth providers specified in <code>auth_provider_configs</code>.</p>
<p><code>auth_context_provider</code> is used to generate AuthenticationUIContexts during
TokenManager methods that require UI, unless the caller of those methods
supplies an alternative AuthenticationUIContext.</p>



#### Request {#TokenManagerFactory.GetTokenManager_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>user_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>application_url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr>
        <tr>
            <td><code>auth_provider_configs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AuthProviderConfig'>AuthProviderConfig</a>&gt;</code>
            </td>
        </tr>
        <tr>
            <td><code>auth_context_provider</code></td>
            <td>
                <code><a class='link' href='#AuthenticationContextProvider'>AuthenticationContextProvider</a></code>
            </td>
        </tr>
        <tr>
            <td><code>token_manager</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#TokenManager'>TokenManager</a>&gt;</code>
            </td>
        </tr>
</table>



## **STRUCTS**

### AppConfig  {#AppConfig data-text="AppConfig"}
*Defined in [fuchsia.auth/token_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/token_manager.fidl;l=70)*
<p>Stores OAuth configuration details for a given client application. These
details are used in the OAuth authorization step.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AppConfig.auth_provider_type">
            <td><code>auth_provider_type</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>An OAuth identity provider matching a configuration set in
AuthProviderConfig.auth_provider_type.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AppConfig.client_id">
            <td><code>client_id</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>OAuth client id.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AppConfig.client_secret">
            <td><code>client_secret</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>OAuth client secret.
This field is optional and will only be used on calls to Authorize.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AppConfig.redirect_uri">
            <td><code>redirect_uri</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>OAuth application's redirect uri.
This field is optional and will only be used on calls to Authorize.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### AuthProviderConfig  {#AuthProviderConfig data-text="AuthProviderConfig"}
*Defined in [fuchsia.auth/token_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/token_manager.fidl;l=48)*
<p>Stores configuration parameters required to connect to available
<code>AuthProvider</code>s. It is used by TokenManager to instantiate all auth providers
during startup.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AuthProviderConfig.auth_provider_type">
            <td><code>auth_provider_type</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Type of OAuth Identity provider. An identity provider authenticates and
authorizes users for accessing their services. They also provide unique
identifiers for users to interact with the system and may provide
information about the user that is known to the provider.</p>
<p>Sample auth provider types include:
Dev : An identity provider that's used for development and testing.
Google: Uses Google as the identity provider. Authorization from Google
requires a working network connection and a web view.
Spotify: Uses Spotify as an identity provider.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AuthProviderConfig.url">
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Url of the Fuchsia component implementing the AuthProvider.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="AuthProviderConfig.params">
            <td><code>params</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td><p>Optional parameters specified during AuthProvider startup.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### ServiceProviderAccount  {#ServiceProviderAccount data-text="ServiceProviderAccount"}
*Defined in [fuchsia.auth/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/common.fidl;l=13)*
<p>A unique identifier for an account with some service provider, comprised of
the identity of the service provider and an account identity supplied by that
service provider.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ServiceProviderAccount.identity_provider_domain">
            <td><code>identity_provider_domain</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The primary domain of the identity provider, such as &quot;www.google.com&quot;.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="ServiceProviderAccount.user_profile_id">
            <td><code>user_profile_id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>User identifier as supplied by the identity provider. Some identity
providers send verified email address as the identifier, some send an
opaque string.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### UserProfileInfo  {#UserProfileInfo data-text="UserProfileInfo"}
*Defined in [fuchsia.auth/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/auth_provider.fidl;l=11)*
<p>User attributes returned to callers on authorizing a new user at any auth
provider. These attributes are generated by calling the auth provider's
user profile apis.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UserProfileInfo.id">
            <td><code>id</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>User identifier returned by the backend identity provider server to
identify the user after successful authorization. Some identity providers
send verified email address as the identifier, and some send an opaque
string as the user identifier.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="UserProfileInfo.display_name">
            <td><code>display_name</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>The name that is displayed on the base shell while logging in. Display
name is fetched from user profile attributes as configured by the user at
the given identity provider.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="UserProfileInfo.url">
            <td><code>url</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>User's profile url that is used by the base shell while logging in.
Profile url is fetched from user profile attributes as configured by the
user at the given identity provider.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="UserProfileInfo.image_url">
            <td><code>image_url</code></td>
            <td>
                <code>string?</code>
            </td>
            <td><p>User's profile image url that is used by the base shell while logging in.
Profile image url is fetched from user profile attributes as configured by
the user at the given identity provider.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### AttestationSignerStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AttestationSignerStatus data-text="AttestationSignerStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.auth/attestation_signer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/attestation_signer.fidl;l=11)*
<p>This file contains an interface to cryptographically sign any plain text data
using any crypto key. This interface is useful for signing JWT's in device
attestation based authentication.</p>
<p>Specifies the success/failure status from the attestation signer.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AttestationSignerStatus.OK">
<td><h3 id="AttestationSignerStatus.OK" class="add-link hide-from-toc">OK</h3></td>
            <td><code>0</code></td>
            <td><p>The command completed successfully</p>
</td>
        </tr>
        <tr id="AttestationSignerStatus.INVALID_ARGUMENT">
<td><h3 id="AttestationSignerStatus.INVALID_ARGUMENT" class="add-link hide-from-toc">INVALID_ARGUMENT</h3></td>
            <td><code>1</code></td>
            <td><p>The command referred to a missing, or an invalid argument.</p>
</td>
        </tr>
        <tr id="AttestationSignerStatus.SIGNING_ERROR">
<td><h3 id="AttestationSignerStatus.SIGNING_ERROR" class="add-link hide-from-toc">SIGNING_ERROR</h3></td>
            <td><code>2</code></td>
            <td><p>There was an error in generating crypto signatures for the given
plaintext. This usually indicates errors for misconfigured keys or
signature algorithms from the underlying crypto library.</p>
</td>
        </tr>
</table>

### Status [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Status data-text="Status"}
Type: <code>uint32</code>

*Defined in [fuchsia.auth/token_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.auth/token_manager.fidl;l=7)*
<p>Specifies the success/failure status of TokenManager calls.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Status.OK">
<td><h3 id="Status.OK" class="add-link hide-from-toc">OK</h3></td>
            <td><code>0</code></td>
            <td><p>The command completed successfully</p>
</td>
        </tr>
        <tr id="Status.AUTH_PROVIDER_SERVICE_UNAVAILABLE">
<td><h3 id="Status.AUTH_PROVIDER_SERVICE_UNAVAILABLE" class="add-link hide-from-toc">AUTH_PROVIDER_SERVICE_UNAVAILABLE</h3></td>
            <td><code>1</code></td>
            <td><p>The command referred to a missing, misconfigured, or failed auth provider.
Retrying is not recommended.</p>
</td>
        </tr>
        <tr id="Status.AUTH_PROVIDER_SERVER_ERROR">
<td><h3 id="Status.AUTH_PROVIDER_SERVER_ERROR" class="add-link hide-from-toc">AUTH_PROVIDER_SERVER_ERROR</h3></td>
            <td><code>2</code></td>
            <td><p>The auth server was reachable but responded with an error. These errors
are typically caused by a configuration problem or a revoked token and so
should not be retried.</p>
</td>
        </tr>
        <tr id="Status.INTERNAL_ERROR">
<td><h3 id="Status.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>3</code></td>
            <td><p>An internal error occurred. This usually indicates a bug within the Token
Manager itself. Retry is optional.</p>
</td>
        </tr>
        <tr id="Status.INVALID_AUTH_CONTEXT">
<td><h3 id="Status.INVALID_AUTH_CONTEXT" class="add-link hide-from-toc">INVALID_AUTH_CONTEXT</h3></td>
            <td><code>4</code></td>
            <td><p>An invalid or non-functional AuthContextProvider was provided. Retrying is
unlikely to correct this error.</p>
</td>
        </tr>
        <tr id="Status.INVALID_REQUEST">
<td><h3 id="Status.INVALID_REQUEST" class="add-link hide-from-toc">INVALID_REQUEST</h3></td>
            <td><code>5</code></td>
            <td><p>The request was malformed in some way, such as using an empty string for
the user_profile_id. The request should not be retried.</p>
</td>
        </tr>
        <tr id="Status.USER_NOT_FOUND">
<td><h3 id="Status.USER_NOT_FOUND" class="add-link hide-from-toc">USER_NOT_FOUND</h3></td>
            <td><code>6</code></td>
            <td><p>The requested user profile could not be found in the database. The request
should not be retried.</p>
</td>
        </tr>
        <tr id="Status.IO_ERROR">
<td><h3 id="Status.IO_ERROR" class="add-link hide-from-toc">IO_ERROR</h3></td>
            <td><code>7</code></td>
            <td><p>A local error occurred such as disk I/O or memory allocation. Retry, after
a delay, is recommended.</p>
</td>
        </tr>
        <tr id="Status.UNKNOWN_ERROR">
<td><h3 id="Status.UNKNOWN_ERROR" class="add-link hide-from-toc">UNKNOWN_ERROR</h3></td>
            <td><code>8</code></td>
            <td><p>Some other problem occurred that cannot be classified using one of the more
specific statuses. Retry is optional.</p>
</td>
        </tr>
        <tr id="Status.REAUTH_REQUIRED">
<td><h3 id="Status.REAUTH_REQUIRED" class="add-link hide-from-toc">REAUTH_REQUIRED</h3></td>
            <td><code>9</code></td>
            <td><p>The auth server requires that the user reauthenticate. The client should
call the Authorize method.</p>
</td>
        </tr>
        <tr id="Status.USER_CANCELLED">
<td><h3 id="Status.USER_CANCELLED" class="add-link hide-from-toc">USER_CANCELLED</h3></td>
            <td><code>10</code></td>
            <td><p>The user cancelled the flow. User consent is required before any retry.</p>
</td>
        </tr>
        <tr id="Status.NETWORK_ERROR">
<td><h3 id="Status.NETWORK_ERROR" class="add-link hide-from-toc">NETWORK_ERROR</h3></td>
            <td><code>11</code></td>
            <td><p>A network error occurred while communicating with the auth server. Retry,
after a delay, is recommended.</p>
</td>
        </tr>
</table>





