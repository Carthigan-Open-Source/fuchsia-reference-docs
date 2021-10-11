<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.identity.external

<p>Defines the protocols used to interface with non-Fuchsia forms of identity,
such as OAuth and OpenID identity providers.</p>
<p>New identity providers or service providers may be added to the system by
implementing the server side of one or more of these protocols, the core
identity system will act as the client.</p>
<p>Clients wishing to acquire tokens should use the system token management
protocols in <code>fuchsia.identity.tokens</code> instead of depending on this library
directly.</p>


## **PROTOCOLS**

## Oauth {#Oauth}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=35)*

<p>A protocol to request the creation, exchange, and revokation of Oauth 2.0
tokens.</p>


### CreateRefreshToken {#Oauth.CreateRefreshToken}

<p>Creates a new refresh token. If this request is successful
the refresh token will be returned. Optionally an access token with
the default client ID and scope may also be returned (if no token is
available the fields in access_token will be unpopulated).</p>


#### Request {#Oauth.CreateRefreshToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#OauthRefreshTokenRequest'>OauthRefreshTokenRequest</a></code>
            </td>
        </tr></table>


#### Response {#Oauth.CreateRefreshToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Oauth_CreateRefreshToken_Result'>Oauth_CreateRefreshToken_Result</a></code>
            </td>
        </tr></table>

### GetAccessTokenFromRefreshToken {#Oauth.GetAccessTokenFromRefreshToken}

<p>Exchanges a refresh token for an access token.</p>


#### Request {#Oauth.GetAccessTokenFromRefreshToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#OauthAccessTokenFromOauthRefreshTokenRequest'>OauthAccessTokenFromOauthRefreshTokenRequest</a></code>
            </td>
        </tr></table>


#### Response {#Oauth.GetAccessTokenFromRefreshToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Oauth_GetAccessTokenFromRefreshToken_Result'>Oauth_GetAccessTokenFromRefreshToken_Result</a></code>
            </td>
        </tr></table>

### RevokeAccessToken {#Oauth.RevokeAccessToken}

<p>Attempts to revoke the supplied access token.</p>


#### Request {#Oauth.RevokeAccessToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>access_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthAccessToken'>OauthAccessToken</a></code>
            </td>
        </tr></table>


#### Response {#Oauth.RevokeAccessToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Oauth_RevokeAccessToken_Result'>Oauth_RevokeAccessToken_Result</a></code>
            </td>
        </tr></table>

### RevokeRefreshToken {#Oauth.RevokeRefreshToken}

<p>Attempts to revoke the supplied refresh token.</p>


#### Request {#Oauth.RevokeRefreshToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>refresh_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthRefreshToken'>OauthRefreshToken</a></code>
            </td>
        </tr></table>


#### Response {#Oauth.RevokeRefreshToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Oauth_RevokeRefreshToken_Result'>Oauth_RevokeRefreshToken_Result</a></code>
            </td>
        </tr></table>

## OauthOpenIdConnect {#OauthOpenIdConnect}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=95)*

<p>A protocol to perform exchanges between Oauth 2.0 and OpenID Connect tokens.</p>


### GetIdTokenFromRefreshToken {#OauthOpenIdConnect.GetIdTokenFromRefreshToken}

<p>Exchanges an OAuth refresh token for an OpenID Connect ID token.</p>


#### Request {#OauthOpenIdConnect.GetIdTokenFromRefreshToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#OpenIdTokenFromOauthRefreshTokenRequest'>OpenIdTokenFromOauthRefreshTokenRequest</a></code>
            </td>
        </tr></table>


#### Response {#OauthOpenIdConnect.GetIdTokenFromRefreshToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#OauthOpenIdConnect_GetIdTokenFromRefreshToken_Result'>OauthOpenIdConnect_GetIdTokenFromRefreshToken_Result</a></code>
            </td>
        </tr></table>

### GetUserInfoFromAccessToken {#OauthOpenIdConnect.GetUserInfoFromAccessToken}

<p>Exchanges an OAuth access token for an OpenID Connect UserInfo.</p>


#### Request {#OauthOpenIdConnect.GetUserInfoFromAccessToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#OpenIdUserInfoFromOauthAccessTokenRequest'>OpenIdUserInfoFromOauthAccessTokenRequest</a></code>
            </td>
        </tr></table>


#### Response {#OauthOpenIdConnect.GetUserInfoFromAccessToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#OauthOpenIdConnect_GetUserInfoFromAccessToken_Result'>OauthOpenIdConnect_GetUserInfoFromAccessToken_Result</a></code>
            </td>
        </tr></table>

## OpenIdConnect {#OpenIdConnect}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=68)*

<p>A protocol to request the creation, exchange, and revokation of OpenID
Connect tokens.</p>


### RevokeIdToken {#OpenIdConnect.RevokeIdToken}

<p>Attempts to revoke the supplied ID token.</p>


#### Request {#OpenIdConnect.RevokeIdToken_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OpenIdToken'>OpenIdToken</a></code>
            </td>
        </tr></table>


#### Response {#OpenIdConnect.RevokeIdToken_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#OpenIdConnect_RevokeIdToken_Result'>OpenIdConnect_RevokeIdToken_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### OauthOpenIdConnect_GetIdTokenFromRefreshToken_Response  {#OauthOpenIdConnect_GetIdTokenFromRefreshToken_Response data-text="OauthOpenIdConnect_GetIdTokenFromRefreshToken_Response"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=99)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OauthOpenIdConnect_GetIdTokenFromRefreshToken_Response.id_token">
            <td><code>id_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OpenIdToken'>OpenIdToken</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### OauthOpenIdConnect_GetUserInfoFromAccessToken_Response  {#OauthOpenIdConnect_GetUserInfoFromAccessToken_Response data-text="OauthOpenIdConnect_GetUserInfoFromAccessToken_Response"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=106)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OauthOpenIdConnect_GetUserInfoFromAccessToken_Response.user_info">
            <td><code>user_info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OpenIdUserInfo'>OpenIdUserInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Oauth_CreateRefreshToken_Response  {#Oauth_CreateRefreshToken_Response data-text="Oauth_CreateRefreshToken_Response"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=42)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Oauth_CreateRefreshToken_Response.refresh_token">
            <td><code>refresh_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthRefreshToken'>OauthRefreshToken</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Oauth_CreateRefreshToken_Response.access_token">
            <td><code>access_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthAccessToken'>OauthAccessToken</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Oauth_GetAccessTokenFromRefreshToken_Response  {#Oauth_GetAccessTokenFromRefreshToken_Response data-text="Oauth_GetAccessTokenFromRefreshToken_Response"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=50)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Oauth_GetAccessTokenFromRefreshToken_Response.access_token">
            <td><code>access_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthAccessToken'>OauthAccessToken</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Oauth_RevokeAccessToken_Response  {#Oauth_RevokeAccessToken_Response data-text="Oauth_RevokeAccessToken_Response"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=62)*




&lt;EMPTY&gt;

### Oauth_RevokeRefreshToken_Response  {#Oauth_RevokeRefreshToken_Response data-text="Oauth_RevokeRefreshToken_Response"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=57)*




&lt;EMPTY&gt;

### OpenIdConnect_RevokeIdToken_Response  {#OpenIdConnect_RevokeIdToken_Response data-text="OpenIdConnect_RevokeIdToken_Response"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=72)*




&lt;EMPTY&gt;



## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.identity.external/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/common.fidl;l=7)*

<p>Specifies the reason that a fuchsia.identity.external method failed.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td><p>Some other problem occurred that cannot be classified using one of the
more specific statuses.</p>

</td>
        </tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>2</code></td>
            <td><p>An internal error occurred. This usually indicates a bug within the
component implementation.</p>

</td>
        </tr><tr id="Error.CONFIG">
            <td><code>CONFIG</code></td>
            <td><code>3</code></td>
            <td><p>The component instance was not configured correctly at initialization
and is unable to perform useful work.</p>

</td>
        </tr><tr id="Error.UNSUPPORTED_OPERATION">
            <td><code>UNSUPPORTED_OPERATION</code></td>
            <td><code>4</code></td>
            <td><p>The requested operation is not supported by this implementation. An
example is requesting a type of token that the service provider does not
support.</p>

</td>
        </tr><tr id="Error.INVALID_REQUEST">
            <td><code>INVALID_REQUEST</code></td>
            <td><code>5</code></td>
            <td><p>The method request was not valid or was malformed in some way, such as
omitting required fields. Invalid requests for unsupported operations
will return <code>UNSUPPORTED_OPERATION</code>.</p>

</td>
        </tr><tr id="Error.RESOURCE">
            <td><code>RESOURCE</code></td>
            <td><code>6</code></td>
            <td><p>A local resource error occurred such as an I/O, FIDL, or memory
allocation failure.</p>

</td>
        </tr><tr id="Error.NETWORK">
            <td><code>NETWORK</code></td>
            <td><code>7</code></td>
            <td><p>A network error occurred while communicating with the auth server or the
server was unreachable.</p>

</td>
        </tr><tr id="Error.SERVER">
            <td><code>SERVER</code></td>
            <td><code>8</code></td>
            <td><p>The auth server returned a failure or an invalid response. This may
indicate either a failure of the server itself or an incompatibility
between the server and the component implementation.</p>

</td>
        </tr><tr id="Error.INVALID_TOKEN">
            <td><code>INVALID_TOKEN</code></td>
            <td><code>9</code></td>
            <td><p>The token supplied to perform an exchange operation is not valid and
should be discarded. This can occur following server-side revocation.</p>

</td>
        </tr><tr id="Error.INSUFFICIENT_TOKEN">
            <td><code>INSUFFICIENT_TOKEN</code></td>
            <td><code>10</code></td>
            <td><p>The token supplied to perform an exchange operation was valid but was
not sufficiently powerful to complete the requested exchange.</p>

</td>
        </tr><tr id="Error.ABORTED">
            <td><code>ABORTED</code></td>
            <td><code>11</code></td>
            <td><p>The user cancelled or failed an interactive authentication operation.</p>

</td>
        </tr></table>



## **TABLES**

### OauthAccessTokenFromOauthRefreshTokenRequest  {#OauthAccessTokenFromOauthRefreshTokenRequest data-text="OauthAccessTokenFromOauthRefreshTokenRequest"}


*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=21)*

<p>The request format used to exchange an OAuth 2.0 Refresh Token for an
Access Token.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="OauthAccessTokenFromOauthRefreshTokenRequest.refresh_token">
            <td>1</td>
            <td><code>refresh_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthRefreshToken'>OauthRefreshToken</a></code>
            </td>
            <td><p>The Refresh token to exchange. This field is required.</p>

</td>
        </tr><tr id="OauthAccessTokenFromOauthRefreshTokenRequest.client_id">
            <td>2</td>
            <td><code>client_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#ClientId'>ClientId</a></code>
            </td>
            <td><p>The OAuth ClientID for the component requesting the token. If absent, a
default ClientID defined by the implementation will be used.</p>

</td>
        </tr><tr id="OauthAccessTokenFromOauthRefreshTokenRequest.scopes">
            <td>3</td>
            <td><code>scopes</code></td>
            <td>
                <code>vector&lt;string&gt;[64]</code>
            </td>
            <td><p>The list of OAuth scope strings to request. If absent or empty, a
default set of scopes defined by the implementation will be used.</p>

</td>
        </tr></table>

### OauthRefreshTokenRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#OauthRefreshTokenRequest data-text="OauthRefreshTokenRequest"}


*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=10)*

<p>The request format used to create a new OAuth 2.0 Refresh Token.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="OauthRefreshTokenRequest.account_id">
            <td>1</td>
            <td><code>account_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#AccountId'>AccountId</a></code>
            </td>
            <td><p>The account to create the token for, if known. If omitted, the user will
be prompted to specify an account.</p>

</td>
        </tr><tr id="OauthRefreshTokenRequest.ui_context">
            <td>2</td>
            <td><code>ui_context</code></td>
            <td>
                <code><a class='link' href='../fuchsia.auth/'>fuchsia.auth</a>/<a class='link' href='../fuchsia.auth/#AuthenticationUIContext'>AuthenticationUIContext</a></code>
            </td>
            <td><p>A UI Context used to overlay a view in which the user can interactively
authenticate. This field is required.</p>

</td>
        </tr></table>

### OpenIdTokenFromOauthRefreshTokenRequest  {#OpenIdTokenFromOauthRefreshTokenRequest data-text="OpenIdTokenFromOauthRefreshTokenRequest"}


*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=77)*

<p>The request format used to exchange an OAuth 2.0 Refresh Token for an
OpenID Connect ID token.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="OpenIdTokenFromOauthRefreshTokenRequest.refresh_token">
            <td>1</td>
            <td><code>refresh_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthRefreshToken'>OauthRefreshToken</a></code>
            </td>
            <td><p>The refresh token to exchange. This field is required.</p>

</td>
        </tr><tr id="OpenIdTokenFromOauthRefreshTokenRequest.audiences">
            <td>2</td>
            <td><code>audiences</code></td>
            <td>
                <code>vector&lt;string&gt;[16]</code>
            </td>
            <td><p>The OpenID audience strings that the ID token should be issued to. If
absent or empty, a default set of scopes defined by the implementation
will be used.</p>

</td>
        </tr></table>

### OpenIdUserInfoFromOauthAccessTokenRequest  {#OpenIdUserInfoFromOauthAccessTokenRequest data-text="OpenIdUserInfoFromOauthAccessTokenRequest"}


*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=88)*

<p>The request format used to exchange an OAuth 2.0 Access Token for a User
Info response as defined by OpenID Connect.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="OpenIdUserInfoFromOauthAccessTokenRequest.access_token">
            <td>1</td>
            <td><code>access_token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.identity.tokens/'>fuchsia.identity.tokens</a>/<a class='link' href='../fuchsia.identity.tokens/#OauthAccessToken'>OauthAccessToken</a></code>
            </td>
            <td><p>The Access token to exchange. This field is required.</p>

</td>
        </tr></table>



## **UNIONS**

### OauthOpenIdConnect_GetIdTokenFromRefreshToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OauthOpenIdConnect_GetIdTokenFromRefreshToken_Result data-text="OauthOpenIdConnect_GetIdTokenFromRefreshToken_Result"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=99)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="OauthOpenIdConnect_GetIdTokenFromRefreshToken_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#OauthOpenIdConnect_GetIdTokenFromRefreshToken_Response'>OauthOpenIdConnect_GetIdTokenFromRefreshToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OauthOpenIdConnect_GetIdTokenFromRefreshToken_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### OauthOpenIdConnect_GetUserInfoFromAccessToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OauthOpenIdConnect_GetUserInfoFromAccessToken_Result data-text="OauthOpenIdConnect_GetUserInfoFromAccessToken_Result"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=106)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="OauthOpenIdConnect_GetUserInfoFromAccessToken_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#OauthOpenIdConnect_GetUserInfoFromAccessToken_Response'>OauthOpenIdConnect_GetUserInfoFromAccessToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OauthOpenIdConnect_GetUserInfoFromAccessToken_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Oauth_CreateRefreshToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Oauth_CreateRefreshToken_Result data-text="Oauth_CreateRefreshToken_Result"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=42)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Oauth_CreateRefreshToken_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Oauth_CreateRefreshToken_Response'>Oauth_CreateRefreshToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Oauth_CreateRefreshToken_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Oauth_GetAccessTokenFromRefreshToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Oauth_GetAccessTokenFromRefreshToken_Result data-text="Oauth_GetAccessTokenFromRefreshToken_Result"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=50)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Oauth_GetAccessTokenFromRefreshToken_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Oauth_GetAccessTokenFromRefreshToken_Response'>Oauth_GetAccessTokenFromRefreshToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Oauth_GetAccessTokenFromRefreshToken_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Oauth_RevokeAccessToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Oauth_RevokeAccessToken_Result data-text="Oauth_RevokeAccessToken_Result"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=62)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Oauth_RevokeAccessToken_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Oauth_RevokeAccessToken_Response'>Oauth_RevokeAccessToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Oauth_RevokeAccessToken_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Oauth_RevokeRefreshToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Oauth_RevokeRefreshToken_Result data-text="Oauth_RevokeRefreshToken_Result"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=57)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Oauth_RevokeRefreshToken_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Oauth_RevokeRefreshToken_Response'>Oauth_RevokeRefreshToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Oauth_RevokeRefreshToken_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### OpenIdConnect_RevokeIdToken_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#OpenIdConnect_RevokeIdToken_Result data-text="OpenIdConnect_RevokeIdToken_Result"}
*Defined in [fuchsia.identity.external/auth_provider.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.external/auth_provider.fidl;l=72)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="OpenIdConnect_RevokeIdToken_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#OpenIdConnect_RevokeIdToken_Response'>OpenIdConnect_RevokeIdToken_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="OpenIdConnect_RevokeIdToken_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







