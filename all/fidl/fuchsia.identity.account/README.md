<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.identity.account

<p>Defines the protocols used to interface with the core Fuchsia identity
system.</p>
<p>Clients may use these protocols to access, maintain, and authenticate the
Fuchsia accounts and personae defined by the identity system.</p>
<p>The entry point is the discoverable <code>AccountManager</code> protocol. This provides
access to all accounts of the device and should only be accessible to a
small number of privileged clients. <code>AccountManager</code> may be used to acquire
less powerful <code>Account</code> and <code>Persona</code> handles that may then be passed to
other parts of the system.</p>


## **PROTOCOLS**

## Account {#Account}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=77)*

<p>A protocol that exposes information about the personae and recovery account
for a Fuchsia account and provides methods to manipulate these. It also
exposes a writable data directory.</p>
<p>An Account provides access to sensitive long term identifiers and is only
intended only for use by a small number of trusted system components.</p>


### CreateAuthMechanismEnrollment {#Account.CreateAuthMechanismEnrollment}

<p>Create a new enrollment of the provided authentication mechanism,
and add it to the account.</p>
<p><code>auth_mechanism_id</code> The identifier of the authentication mechanism to
use for the enrollment.</p>
<p>Returns: The <code>AuthMechanismEnrollmentId</code> of the created enrollment.</p>


#### Request {#Account.CreateAuthMechanismEnrollment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_mechanism_id</code></td>
            <td>
                <code><a class='link' href='#AuthMechanismId'>AuthMechanismId</a></code>
            </td>
        </tr></table>


#### Response {#Account.CreateAuthMechanismEnrollment_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_CreateAuthMechanismEnrollment_Result'>Account_CreateAuthMechanismEnrollment_Result</a></code>
            </td>
        </tr></table>

### GetAccountName {#Account.GetAccountName}

<p>Returns a human readable name for the account. Account names are set by
a human and are not guaranteed to be meaningful or unique, even among
the accounts on a single device.</p>


#### Request {#Account.GetAccountName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Account.GetAccountName_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr></table>

### GetAuthMechanismEnrollments {#Account.GetAuthMechanismEnrollments}

<p>Returns all authentication mechanism enrollments.</p>


#### Request {#Account.GetAuthMechanismEnrollments_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Account.GetAuthMechanismEnrollments_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_GetAuthMechanismEnrollments_Result'>Account_GetAuthMechanismEnrollments_Result</a></code>
            </td>
        </tr></table>

### GetAuthState {#Account.GetAuthState}

<p>Returns the current <code>AuthState</code> of the target.</p>
<p><code>scenario</code> The scenario to produce the authentication state for.</p>
<p>Returns: <code>auth_state</code> The target's current authentication state.</p>


#### Request {#Account.GetAuthState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
        </tr></table>


#### Response {#Account.GetAuthState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_GetAuthState_Result'>AuthTarget_GetAuthState_Result</a></code>
            </td>
        </tr></table>

### GetDataDirectory {#Account.GetDataDirectory}

<p>Connects a channel to access a data directory of the account. The directory is
writable, and is initially empty for a newly created account. The
directory is persisted according to the lifetime of the account and is
never modified by the account system.</p>
<p>NOTE: This method should only be called by the root session
component instance. Multiple component instance clients are not yet
supported.</p>
<p><code>data_directory</code> The server end of a <code>fuchsia.io.Directory</code> channel</p>


#### Request {#Account.GetDataDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data_directory</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Account.GetDataDirectory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_GetDataDirectory_Result'>Account_GetDataDirectory_Result</a></code>
            </td>
        </tr></table>

### GetDefaultPersona {#Account.GetDefaultPersona}

<p>Connects a channel to read properties of and access tokens for
the default persona for the account.</p>
<p><code>persona</code> The server end of a <code>Persona</code> channel</p>
<p>Returns: <code>id</code> The identifier for the default persona</p>


#### Request {#Account.GetDefaultPersona_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>persona</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Persona'>Persona</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Account.GetDefaultPersona_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_GetDefaultPersona_Result'>Account_GetDefaultPersona_Result</a></code>
            </td>
        </tr></table>

### GetLifetime {#Account.GetLifetime}

<p>Returns the account's lifetime.</p>


#### Request {#Account.GetLifetime_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Account.GetLifetime_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lifetime</code></td>
            <td>
                <code><a class='link' href='#Lifetime'>Lifetime</a></code>
            </td>
        </tr></table>

### GetPersona {#Account.GetPersona}

<p>Connects a channel to read properties of and access tokens for
one of the personae for the account.</p>
<p><code>id</code> The persona's identifier as returned by GetPersonaIds()
<code>persona</code> The server end of a <code>Persona</code> channel</p>


#### Request {#Account.GetPersona_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#LocalPersonaId'>LocalPersonaId</a></code>
            </td>
        </tr><tr>
            <td><code>persona</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Persona'>Persona</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Account.GetPersona_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_GetPersona_Result'>Account_GetPersona_Result</a></code>
            </td>
        </tr></table>

### GetPersonaIds {#Account.GetPersonaIds}

<p>Returns a vector of all the personae defined for the account.
NOTE: Currently all Fuchsia accounts have exactly one persona.</p>


#### Request {#Account.GetPersonaIds_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Account.GetPersonaIds_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>persona_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;[128]</code>
            </td>
        </tr></table>

### GetRecoveryAccount {#Account.GetRecoveryAccount}

<p>Returns the service provider account that can be used to access the
Fuchsia account if more direct methods of authentication are not
available, provided such an account exists.</p>
<p>Returns: The <code>ServiceProviderAccount</code> used for recovery if one exists</p>


#### Request {#Account.GetRecoveryAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Account.GetRecoveryAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_GetRecoveryAccount_Result'>Account_GetRecoveryAccount_Result</a></code>
            </td>
        </tr></table>

### Lock {#Account.Lock}

<p>Lock an account. After a successful call, all Account and Persona
channels for this account will be terminated. If storage unlock is not
enabled for the account, a FailedPrecondition error is returned.</p>


#### Request {#Account.Lock_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Account.Lock_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_Lock_Result'>Account_Lock_Result</a></code>
            </td>
        </tr></table>

### RegisterAuthListener {#Account.RegisterAuthListener}

<p>Connects a channel that will receive changes in the authentication
state of the target.</p>
<p><code>listener</code> The client end of an <code>AuthListener</code> channel
<code>initial_state</code> If true, the listener will receive the initial auth
state in addition to any changes.
<code>granularity</code> An <code>AuthChangeGranularity</code> expressing the magnitude of
change in authentication state than should lead to a
callback</p>


#### Request {#Account.RegisterAuthListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#AuthListener'>AuthListener</a></code>
            </td>
        </tr><tr>
            <td><code>initial_state</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>granularity</code></td>
            <td>
                <code><a class='link' href='#AuthChangeGranularity'>AuthChangeGranularity</a></code>
            </td>
        </tr></table>


#### Response {#Account.RegisterAuthListener_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_RegisterAuthListener_Result'>AuthTarget_RegisterAuthListener_Result</a></code>
            </td>
        </tr></table>

### RemoveAuthMechanismEnrollment {#Account.RemoveAuthMechanismEnrollment}

<p>Remove an authentication mechanism enrollment for the account.</p>
<p><code>enrollment_id</code> The id of the enrollment to remove.</p>


#### Request {#Account.RemoveAuthMechanismEnrollment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>enrollment_id</code></td>
            <td>
                <code><a class='link' href='#AuthMechanismEnrollmentId'>AuthMechanismEnrollmentId</a></code>
            </td>
        </tr></table>


#### Response {#Account.RemoveAuthMechanismEnrollment_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_RemoveAuthMechanismEnrollment_Result'>Account_RemoveAuthMechanismEnrollment_Result</a></code>
            </td>
        </tr></table>

### SetRecoveryAccount {#Account.SetRecoveryAccount}

<p>Sets the service provider account that can be used to access the Fuchsia
account if more direct methods of authentication are not available.</p>
<p><code>account</code> The <code>ServiceProviderAccount</code> to use as the recovery account.
This must be an existing account that has already been
provisioned on the current device using TokenManager.</p>


#### Request {#Account.SetRecoveryAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>account</code></td>
            <td>
                <code><a class='link' href='../fuchsia.auth/'>fuchsia.auth</a>/<a class='link' href='../fuchsia.auth/#ServiceProviderAccount'>ServiceProviderAccount</a></code>
            </td>
        </tr></table>


#### Response {#Account.SetRecoveryAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Account_SetRecoveryAccount_Result'>Account_SetRecoveryAccount_Result</a></code>
            </td>
        </tr></table>

## AccountListener {#AccountListener}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=190)*

<p>A protocol to receive events when the set of accounts on a device or the
authentication states of these accounts change.</p>
<p>AccountListeners may be registered through the AccountManager protocol
and this registration also defines which types of event should be sent to
the listener. Optionally, the AccountListener will receive an initial state
event onto which the change events may be safely accumulated.</p>
<p>All methods include an empty response to follow the &quot;Throttle push using
acknowledgements&quot; FIDL design pattern.</p>


### OnAccountAdded {#AccountListener.OnAccountAdded}

<p>A method that is called when a new account is added to the device.
This method is only called if AccountListenerOptions.add_account was
set when creating the AccountListener.</p>
<p><code>account_state</code> The initial state for the newly added account.</p>


#### Request {#AccountListener.OnAccountAdded_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>account_state</code></td>
            <td>
                <code><a class='link' href='#InitialAccountState'>InitialAccountState</a></code>
            </td>
        </tr></table>


#### Response {#AccountListener.OnAccountAdded_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnAccountRemoved {#AccountListener.OnAccountRemoved}

<p>A method that is called when a provisioned account is removed.
This method is only called if AccountListenerOptions.remove_account was
set when creating the AccountListener.</p>


#### Request {#AccountListener.OnAccountRemoved_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>account_id</code></td>
            <td>
                <code><a class='link' href='#LocalAccountId'>LocalAccountId</a></code>
            </td>
        </tr></table>


#### Response {#AccountListener.OnAccountRemoved_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnAuthStateChanged {#AccountListener.OnAuthStateChanged}

<p>A method that is called when the authentication state of any provisioned
account changes.</p>


#### Request {#AccountListener.OnAuthStateChanged_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>account_auth_state</code></td>
            <td>
                <code><a class='link' href='#AccountAuthState'>AccountAuthState</a></code>
            </td>
        </tr></table>


#### Response {#AccountListener.OnAuthStateChanged_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnInitialize {#AccountListener.OnInitialize}

<p>A method that is called to communicate the initial set of accounts and
their authentication states. OnInitialize is called exactly once if and
only if AccountListenerOptions.initial_state was set when creating the
AccountListener. When called, it will always be the first call on the
channel. If no accounts are present on the device the vector will be
empty.</p>
<p><code>account_states</code> The set of initial states.</p>


#### Request {#AccountListener.OnInitialize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>account_states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InitialAccountState'>InitialAccountState</a>&gt;[128]</code>
            </td>
        </tr></table>


#### Response {#AccountListener.OnInitialize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## AccountManager {#AccountManager}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=16)*

<p>AccountManager manages the overall state of Fuchsia accounts and personae on
a Fuchsia device, installation of the AuthProviders that are used to obtain
authentication tokens for these accounts, and access to TokenManagers for
these accounts.</p>
<p>The AccountManager is the most powerful protocol in the authentication
system and is intended only for use by the most trusted parts of the system.</p>


### GetAccount {#AccountManager.GetAccount}

<p>Connects a channel to read properties of and perform operations on
one account. If the account is locked, an interactive authentication
attempt will be invoked as part of this call.</p>
<p><code>id</code> The account's identifier as returned by GetAccountIds()
<code>context_provider</code> An <code>AuthenticationContextProvider</code> capable of
supplying UI contexts used for interactive
authentication on this account
<code>account</code> The server end of an <code>Account</code> channel</p>


#### Request {#AccountManager.GetAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#LocalAccountId'>LocalAccountId</a></code>
            </td>
        </tr><tr>
            <td><code>context_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.auth/'>fuchsia.auth</a>/<a class='link' href='../fuchsia.auth/#AuthenticationContextProvider'>AuthenticationContextProvider</a></code>
            </td>
        </tr><tr>
            <td><code>account</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Account'>Account</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#AccountManager.GetAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountManager_GetAccount_Result'>AccountManager_GetAccount_Result</a></code>
            </td>
        </tr></table>

### GetAccountAuthStates {#AccountManager.GetAccountAuthStates}

<p>Returns a vector of all accounts provisioned on the current
device and the current authentication state for each.</p>
<p><code>scenario</code> The scenario to produce authentication states for.</p>
<p>Returns: <code>account_auth_states</code> The current authentication state for each
account given the provided scenario.</p>


#### Request {#AccountManager.GetAccountAuthStates_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
        </tr></table>


#### Response {#AccountManager.GetAccountAuthStates_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountManager_GetAccountAuthStates_Result'>AccountManager_GetAccountAuthStates_Result</a></code>
            </td>
        </tr></table>

### GetAccountIds {#AccountManager.GetAccountIds}

<p>Returns a vector of all accounts provisioned on the current device.</p>


#### Request {#AccountManager.GetAccountIds_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccountManager.GetAccountIds_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>account_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;[128]</code>
            </td>
        </tr></table>

### GetAuthenticationMechanisms {#AccountManager.GetAuthenticationMechanisms}

<p>Returns all available authentication mechanisms.</p>


#### Request {#AccountManager.GetAuthenticationMechanisms_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#AccountManager.GetAuthenticationMechanisms_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountManager_GetAuthenticationMechanisms_Result'>AccountManager_GetAuthenticationMechanisms_Result</a></code>
            </td>
        </tr></table>

### ProvisionFromAuthProvider {#AccountManager.ProvisionFromAuthProvider}

<p>Adds a Fuchsia account to the current device based on authenticating
to a service provider (such as Google). If the service provider account
is not already a recovery account for any Fuchsia account, a new Fuchsia
account will be created with its recovery account set to the service
provider account. If a storage unlock-capable authentication mechanism
is provided, a single enrollment will be created of that mecahnism.</p>
<p><code>auth_context_provider</code> An <code>AuthenticationContextProvider</code> capable of
supplying UI contexts used for interactive
authentication
<code>auth_provider_type</code> A unique identifier for an installed <code>AuthProvider</code>
that should be used to authenticate with the
service provider
<code>lifetime</code> The lifetime of the account
<code>auth_mechanism_id</code> An <code>AuthMechanismId</code> for a storage
unlock-capable authentication mechanism. If
provided, a single enrollment of that
mechanism will be created for storage
unlock.</p>
<p>Returns: <code>account_id</code> The identifier of the newly added account</p>


#### Request {#AccountManager.ProvisionFromAuthProvider_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_context_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.auth/'>fuchsia.auth</a>/<a class='link' href='../fuchsia.auth/#AuthenticationContextProvider'>AuthenticationContextProvider</a></code>
            </td>
        </tr><tr>
            <td><code>auth_provider_type</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr><tr>
            <td><code>lifetime</code></td>
            <td>
                <code><a class='link' href='#Lifetime'>Lifetime</a></code>
            </td>
        </tr><tr>
            <td><code>auth_mechanism_id</code></td>
            <td>
                <code><a class='link' href='#AuthMechanismId'>AuthMechanismId</a></code>
            </td>
        </tr></table>


#### Response {#AccountManager.ProvisionFromAuthProvider_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountManager_ProvisionFromAuthProvider_Result'>AccountManager_ProvisionFromAuthProvider_Result</a></code>
            </td>
        </tr></table>

### ProvisionNewAccount {#AccountManager.ProvisionNewAccount}

<p>Adds a new, initially empty, Fuchsia account to the current device. If a
storage unlock-capable authentication mechanism is provided, a single
enrollment will be created of that mecahnism.</p>
<p><code>lifetime</code> The lifetime of the account
<code>auth_mechanism_id</code> An <code>AuthMechanismId</code> for a storage
unlock-capable authentication mechanism. If
provided, a single enrollment of that
mechanism will be created for storage
unlock.</p>
<p>Returns: <code>account_id</code> The identifier of the newly added account</p>


#### Request {#AccountManager.ProvisionNewAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lifetime</code></td>
            <td>
                <code><a class='link' href='#Lifetime'>Lifetime</a></code>
            </td>
        </tr><tr>
            <td><code>auth_mechanism_id</code></td>
            <td>
                <code><a class='link' href='#AuthMechanismId'>AuthMechanismId</a></code>
            </td>
        </tr></table>


#### Response {#AccountManager.ProvisionNewAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountManager_ProvisionNewAccount_Result'>AccountManager_ProvisionNewAccount_Result</a></code>
            </td>
        </tr></table>

### RegisterAccountListener {#AccountManager.RegisterAccountListener}

<p>Connects a channel that will receive changes in the provisioned
accounts and their authentication state. Optionally this channel will
also receive the initial set of accounts and authentication states onto
which changes may be applied.</p>
<p><code>listener</code> The client end of an <code>AccountListener</code> channel
<code>options</code> An <code>AccountListenerOptions</code> that defines the set of events to
be sent to the listener.</p>


#### Request {#AccountManager.RegisterAccountListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#AccountListener'>AccountListener</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#AccountListenerOptions'>AccountListenerOptions</a></code>
            </td>
        </tr></table>


#### Response {#AccountManager.RegisterAccountListener_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountManager_RegisterAccountListener_Result'>AccountManager_RegisterAccountListener_Result</a></code>
            </td>
        </tr></table>

### RemoveAccount {#AccountManager.RemoveAccount}

<p>Removes a provisioned Fuchsia account from the current device, revoking
any credentials that are held for the account.</p>
<p><code>id</code> The account's identifier as returned by GetAccountIds()
<code>force</code> If true, continues removing the account even if revocation of
credentials fails. If false, any revocation failure will result
in an error and the account will remain. In this case, a subset
of the credentials may have been deleted.</p>


#### Request {#AccountManager.RemoveAccount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#LocalAccountId'>LocalAccountId</a></code>
            </td>
        </tr><tr>
            <td><code>force</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#AccountManager.RemoveAccount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AccountManager_RemoveAccount_Result'>AccountManager_RemoveAccount_Result</a></code>
            </td>
        </tr></table>

## AuthListener {#AuthListener}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=20)*

<p>A protocol to receive events when the authentication state of an account
changes.</p>
<p>AuthListeners may be registered through the <code>AuthTarget</code> protocol and this
registration also defines the types of authentication state changes that
should be sent to the listener.</p>
<p>All methods include an empty response to follow the &quot;Throttle push using
acknowledgements&quot; FIDL design pattern.</p>


### OnAuthStateChanged {#AuthListener.OnAuthStateChanged}

<p>A method that is called when the authentication state of the account
changes.</p>


#### Request {#AuthListener.OnAuthStateChanged_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_state</code></td>
            <td>
                <code><a class='link' href='#AuthState'>AuthState</a></code>
            </td>
        </tr></table>


#### Response {#AuthListener.OnAuthStateChanged_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnInitialize {#AuthListener.OnInitialize}

<p>A method that is called when the AccountListener is first connected.</p>


#### Request {#AuthListener.OnInitialize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>auth_state</code></td>
            <td>
                <code><a class='link' href='#AuthState'>AuthState</a></code>
            </td>
        </tr></table>


#### Response {#AuthListener.OnInitialize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## AuthTarget {#AuthTarget}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=39)*

<p>A protocol that is extended by other protocols defining an entity
(referred to as the &quot;target&quot;) with an authentication state, such as a
Fuchsia account or persona.</p>
<p>AuthTarget defines a set of methods to monitor the current authentication
state of an entity and to request changes in that authentication state.</p>


### GetAuthState {#AuthTarget.GetAuthState}

<p>Returns the current <code>AuthState</code> of the target.</p>
<p><code>scenario</code> The scenario to produce the authentication state for.</p>
<p>Returns: <code>auth_state</code> The target's current authentication state.</p>


#### Request {#AuthTarget.GetAuthState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
        </tr></table>


#### Response {#AuthTarget.GetAuthState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_GetAuthState_Result'>AuthTarget_GetAuthState_Result</a></code>
            </td>
        </tr></table>

### RegisterAuthListener {#AuthTarget.RegisterAuthListener}

<p>Connects a channel that will receive changes in the authentication
state of the target.</p>
<p><code>listener</code> The client end of an <code>AuthListener</code> channel
<code>initial_state</code> If true, the listener will receive the initial auth
state in addition to any changes.
<code>granularity</code> An <code>AuthChangeGranularity</code> expressing the magnitude of
change in authentication state than should lead to a
callback</p>


#### Request {#AuthTarget.RegisterAuthListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#AuthListener'>AuthListener</a></code>
            </td>
        </tr><tr>
            <td><code>initial_state</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>granularity</code></td>
            <td>
                <code><a class='link' href='#AuthChangeGranularity'>AuthChangeGranularity</a></code>
            </td>
        </tr></table>


#### Response {#AuthTarget.RegisterAuthListener_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_RegisterAuthListener_Result'>AuthTarget_RegisterAuthListener_Result</a></code>
            </td>
        </tr></table>

## Persona {#Persona}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=206)*

<p>A protocol that exposes basic information about a Fuchsia persona and access
to the authentication tokens that are visible through it.</p>
<p>Note a Persona purposefully does not provide access to a long term
identifier for the persona. This is to support components in the system that
work with short lived identifiers (e.g. SessionManager), but note that long
term identifiers can usually still be derived via the TokenManger protocol.</p>


### GetAuthState {#Persona.GetAuthState}

<p>Returns the current <code>AuthState</code> of the target.</p>
<p><code>scenario</code> The scenario to produce the authentication state for.</p>
<p>Returns: <code>auth_state</code> The target's current authentication state.</p>


#### Request {#Persona.GetAuthState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
        </tr></table>


#### Response {#Persona.GetAuthState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_GetAuthState_Result'>AuthTarget_GetAuthState_Result</a></code>
            </td>
        </tr></table>

### GetKeyManager {#Persona.GetKeyManager}

<p>Connects a channel to access and manage key material that is consistent
across all devices with access to this persona.</p>
<p>Persona key storage is a very limited resource. Only a small number of
core components should use KeyManager, often in order to supply more
scalable forms of synchronization to other applications (e.g. Ledger).</p>
<p><code>application_url</code> A url for the component that this channel will be
used by. Applications are only allowed to access
their own keys.
<code>key_manager</code> The server end of a <code>KeyManager</code> channel</p>


#### Request {#Persona.GetKeyManager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>application_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
        </tr><tr>
            <td><code>key_manager</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.identity.keys/'>fuchsia.identity.keys</a>/<a class='link' href='../fuchsia.identity.keys/#KeyManager'>KeyManager</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Persona.GetKeyManager_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Persona_GetKeyManager_Result'>Persona_GetKeyManager_Result</a></code>
            </td>
        </tr></table>

### GetLifetime {#Persona.GetLifetime}

<p>Returns the lifetime of this persona.</p>


#### Request {#Persona.GetLifetime_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Persona.GetLifetime_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lifetime</code></td>
            <td>
                <code><a class='link' href='#Lifetime'>Lifetime</a></code>
            </td>
        </tr></table>

### GetTokenManager {#Persona.GetTokenManager}

<p>Connects a channel to acquire and revoke authentication tokens for
service provider (aka cloud service) accounts that are visible through
this persona.</p>
<p><code>application_url</code> A url for the Fuchsia agent that this channel will be
used by. Applications are only allowed to access
tokens that they created.
<code>token_manager</code> The server end of a <code>TokenManager</code> channel</p>


#### Request {#Persona.GetTokenManager_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>application_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
        </tr><tr>
            <td><code>token_manager</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.auth/'>fuchsia.auth</a>/<a class='link' href='../fuchsia.auth/#TokenManager'>TokenManager</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Persona.GetTokenManager_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Persona_GetTokenManager_Result'>Persona_GetTokenManager_Result</a></code>
            </td>
        </tr></table>

### RegisterAuthListener {#Persona.RegisterAuthListener}

<p>Connects a channel that will receive changes in the authentication
state of the target.</p>
<p><code>listener</code> The client end of an <code>AuthListener</code> channel
<code>initial_state</code> If true, the listener will receive the initial auth
state in addition to any changes.
<code>granularity</code> An <code>AuthChangeGranularity</code> expressing the magnitude of
change in authentication state than should lead to a
callback</p>


#### Request {#Persona.RegisterAuthListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
        </tr><tr>
            <td><code>listener</code></td>
            <td>
                <code><a class='link' href='#AuthListener'>AuthListener</a></code>
            </td>
        </tr><tr>
            <td><code>initial_state</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>granularity</code></td>
            <td>
                <code><a class='link' href='#AuthChangeGranularity'>AuthChangeGranularity</a></code>
            </td>
        </tr></table>


#### Response {#Persona.RegisterAuthListener_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_RegisterAuthListener_Result'>AuthTarget_RegisterAuthListener_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AccountAuthState  {#AccountAuthState data-text="AccountAuthState"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=138)*

<p>An <code>AuthState</code> along with the account that it applies to.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountAuthState.account_id">
            <td><code>account_id</code></td>
            <td>
                <code><a class='link' href='#LocalAccountId'>LocalAccountId</a></code>
            </td>
            <td><p>A unique identifier for the Fuchsia account on the current device.</p>

</td>
            <td>No default</td>
        </tr><tr id="AccountAuthState.auth_state">
            <td><code>auth_state</code></td>
            <td>
                <code><a class='link' href='#AuthState'>AuthState</a></code>
            </td>
            <td><p>An authentication state for the Fuchsia account.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AccountListenerOptions  {#AccountListenerOptions data-text="AccountListenerOptions"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=159)*

<p>The configuration for an AccountListener, defining the set of events that it
will receive.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountListenerOptions.initial_state">
            <td><code>initial_state</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the listener will receive an event containing the initial state
for all accounts. The initial auth states will be populated in this
event iff the scenario option is set.</p>

</td>
            <td>No default</td>
        </tr><tr id="AccountListenerOptions.add_account">
            <td><code>add_account</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the listener will receive events when a new account is added
to the device.</p>

</td>
            <td>No default</td>
        </tr><tr id="AccountListenerOptions.remove_account">
            <td><code>remove_account</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the listener will receive events when an account is removed
from the device.</p>

</td>
            <td>No default</td>
        </tr><tr id="AccountListenerOptions.scenario">
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a>?</code>
            </td>
            <td><p>The scenario to use for all AuthState data sent to the listener. If
scenario is not supplied no AuthState data will be populated.</p>

</td>
            <td>No default</td>
        </tr><tr id="AccountListenerOptions.granularity">
            <td><code>granularity</code></td>
            <td>
                <code><a class='link' href='#AuthChangeGranularity'>AuthChangeGranularity</a>?</code>
            </td>
            <td><p>An <code>AuthChangeGranularity</code> expressing the magnitude of change in
authentication state that will lead to AuthStateChange events.
If granularity is not populated AuthStateChange events will not be
sent. May only be populated if a scenario is provided.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AccountManager_GetAccountAuthStates_Response  {#AccountManager_GetAccountAuthStates_Response data-text="AccountManager_GetAccountAuthStates_Response"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=31)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountManager_GetAccountAuthStates_Response.account_auth_states">
            <td><code>account_auth_states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AccountAuthState'>AccountAuthState</a>&gt;[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AccountManager_GetAccount_Response  {#AccountManager_GetAccount_Response data-text="AccountManager_GetAccount_Response"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=48)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountManager_GetAuthenticationMechanisms_Response  {#AccountManager_GetAuthenticationMechanisms_Response data-text="AccountManager_GetAuthenticationMechanisms_Response"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=131)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountManager_GetAuthenticationMechanisms_Response.auth_mechanisms">
            <td><code>auth_mechanisms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AuthMechanismProperties'>AuthMechanismProperties</a>&gt;[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AccountManager_ProvisionFromAuthProvider_Response  {#AccountManager_ProvisionFromAuthProvider_Response data-text="AccountManager_ProvisionFromAuthProvider_Response"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=107)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountManager_ProvisionFromAuthProvider_Response.account_id">
            <td><code>account_id</code></td>
            <td>
                <code><a class='link' href='#LocalAccountId'>LocalAccountId</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AccountManager_ProvisionNewAccount_Response  {#AccountManager_ProvisionNewAccount_Response data-text="AccountManager_ProvisionNewAccount_Response"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=126)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AccountManager_ProvisionNewAccount_Response.account_id">
            <td><code>account_id</code></td>
            <td>
                <code><a class='link' href='#LocalAccountId'>LocalAccountId</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AccountManager_RegisterAccountListener_Response  {#AccountManager_RegisterAccountListener_Response data-text="AccountManager_RegisterAccountListener_Response"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=63)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AccountManager_RemoveAccount_Response  {#AccountManager_RemoveAccount_Response data-text="AccountManager_RemoveAccount_Response"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=79)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Account_CreateAuthMechanismEnrollment_Response  {#Account_CreateAuthMechanismEnrollment_Response data-text="Account_CreateAuthMechanismEnrollment_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=160)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Account_CreateAuthMechanismEnrollment_Response.enrollment_id">
            <td><code>enrollment_id</code></td>
            <td>
                <code><a class='link' href='#AuthMechanismEnrollmentId'>AuthMechanismEnrollmentId</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Account_GetAuthMechanismEnrollments_Response  {#Account_GetAuthMechanismEnrollments_Response data-text="Account_GetAuthMechanismEnrollments_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=145)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Account_GetAuthMechanismEnrollments_Response.enrollments">
            <td><code>enrollments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AuthMechanismEnrollmentMetadata'>AuthMechanismEnrollmentMetadata</a>&gt;[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Account_GetDataDirectory_Response  {#Account_GetDataDirectory_Response data-text="Account_GetDataDirectory_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=196)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Account_GetDefaultPersona_Response  {#Account_GetDefaultPersona_Response data-text="Account_GetDefaultPersona_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=109)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Account_GetDefaultPersona_Response.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#LocalPersonaId'>LocalPersonaId</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Account_GetPersona_Response  {#Account_GetPersona_Response data-text="Account_GetPersona_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=121)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Account_GetRecoveryAccount_Response  {#Account_GetRecoveryAccount_Response data-text="Account_GetRecoveryAccount_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=130)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Account_GetRecoveryAccount_Response.account">
            <td><code>account</code></td>
            <td>
                <code><a class='link' href='../fuchsia.auth/'>fuchsia.auth</a>/<a class='link' href='../fuchsia.auth/#ServiceProviderAccount'>ServiceProviderAccount</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Account_Lock_Response  {#Account_Lock_Response data-text="Account_Lock_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=181)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Account_RemoveAuthMechanismEnrollment_Response  {#Account_RemoveAuthMechanismEnrollment_Response data-text="Account_RemoveAuthMechanismEnrollment_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=171)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Account_SetRecoveryAccount_Response  {#Account_SetRecoveryAccount_Response data-text="Account_SetRecoveryAccount_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=142)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### AuthChangeGranularity  {#AuthChangeGranularity data-text="AuthChangeGranularity"}
*Defined in [fuchsia.identity.account/auth_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_state.fidl;l=119)*

<p>An expression of the types of changes to an auth state that should be
reported over listener interfaces. By default no changes will be reported.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthChangeGranularity.summary_changes">
            <td><code>summary_changes</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, any changes in the <code>AuthStateSummary</code> enumeration will be
reported.</p>

</td>
            <td>No default</td>
        </tr><tr id="AuthChangeGranularity.presence_changes">
            <td><code>presence_changes</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, any changes in the <code>AuthState.presence</code> enumeration will
be reported.</p>

</td>
            <td>No default</td>
        </tr><tr id="AuthChangeGranularity.engagement_changes">
            <td><code>engagement_changes</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, any changes in the <code>AuthState.engagement</code> enumeration will
be reported.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AuthMechanismEnrollmentMetadata  {#AuthMechanismEnrollmentMetadata data-text="AuthMechanismEnrollmentMetadata"}
*Defined in [fuchsia.identity.account/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=136)*

<p>Metadata about an enrollment, such as a human readable name.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthMechanismEnrollmentMetadata.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#AuthMechanismEnrollmentId'>AuthMechanismEnrollmentId</a></code>
            </td>
            <td><p>A unique identifier associated with the enrollment.</p>

</td>
            <td>No default</td>
        </tr><tr id="AuthMechanismEnrollmentMetadata.name">
            <td><code>name</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>A short text describing the enrollment, e.g. &quot;right thumb&quot; for a
fingerprint authenticator.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AuthMechanismProperties  {#AuthMechanismProperties data-text="AuthMechanismProperties"}
*Defined in [fuchsia.identity.account/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=121)*

<p>Properties describing the authentication mechanism.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthMechanismProperties.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#AuthMechanismId'>AuthMechanismId</a></code>
            </td>
            <td><p>A unique identifier for the authentication mechanism.</p>

</td>
            <td>No default</td>
        </tr><tr id="AuthMechanismProperties.storage_unlock">
            <td><code>storage_unlock</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, the authentication mechanism can be used for storage unlock.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AuthState  {#AuthState data-text="AuthState"}
*Defined in [fuchsia.identity.account/auth_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_state.fidl;l=97)*

<p>An assessment of the current presence and engagement of an account owner,
under the provided scenario, including the system's confidence in that
assessment and its timeliness.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthState.scenario">
            <td><code>scenario</code></td>
            <td>
                <code><a class='link' href='#Scenario'>Scenario</a></code>
            </td>
            <td><p>The scenario that was considered when creating this authentication
state.</p>

</td>
            <td>No default</td>
        </tr><tr id="AuthState.summary">
            <td><code>summary</code></td>
            <td>
                <code><a class='link' href='#AuthStateSummary'>AuthStateSummary</a></code>
            </td>
            <td><p>A high level assessment of whether the account owner is present and
engaged.</p>

</td>
            <td>No default</td>
        </tr><tr id="AuthState.presence">
            <td><code>presence</code></td>
            <td>
                <code><a class='link' href='#Presence'>Presence</a></code>
            </td>
            <td><p>An assessment of whether the account owner is present.</p>

</td>
            <td>No default</td>
        </tr><tr id="AuthState.engagement">
            <td><code>engagement</code></td>
            <td>
                <code><a class='link' href='#Engagement'>Engagement</a></code>
            </td>
            <td><p>An assessment of whether the account owner is engaged.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### AuthTarget_GetAuthState_Response  {#AuthTarget_GetAuthState_Response data-text="AuthTarget_GetAuthState_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=47)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AuthTarget_GetAuthState_Response.auth_state">
            <td><code>auth_state</code></td>
            <td>
                <code><a class='link' href='#AuthState'>AuthState</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### AuthTarget_RegisterAuthListener_Response  {#AuthTarget_RegisterAuthListener_Response data-text="AuthTarget_RegisterAuthListener_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=65)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### InitialAccountState  {#InitialAccountState data-text="InitialAccountState"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=147)*

<p>The initial state of an account, reported through an <code>AccountListener</code>.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InitialAccountState.account_id">
            <td><code>account_id</code></td>
            <td>
                <code><a class='link' href='#LocalAccountId'>LocalAccountId</a></code>
            </td>
            <td><p>A unique identifier for the Fuchsia account on the current device.</p>

</td>
            <td>No default</td>
        </tr><tr id="InitialAccountState.auth_state">
            <td><code>auth_state</code></td>
            <td>
                <code><a class='link' href='#AuthState'>AuthState</a>?</code>
            </td>
            <td><p>An authentication state for the Fuchsia account. It is only populated if
<code>AccountListenerOptions.scenario</code> was specified when the listener was
created.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Persona_GetKeyManager_Response  {#Persona_GetKeyManager_Response data-text="Persona_GetKeyManager_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=248)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Persona_GetTokenManager_Response  {#Persona_GetTokenManager_Response data-text="Persona_GetTokenManager_Response"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=229)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Scenario  {#Scenario data-text="Scenario"}
*Defined in [fuchsia.identity.account/auth_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_state.fidl;l=63)*

<p>Defines the context to consider when creating authentication states.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Scenario.include_test">
            <td><code>include_test</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If true, experimental or test authenticators are included when creating
authentication states and MUST NOT be used to hand out sensitive user
information.</p>

</td>
            <td>No default</td>
        </tr><tr id="Scenario.threat_scenario">
            <td><code>threat_scenario</code></td>
            <td>
                <code><a class='link' href='#ThreatScenario'>ThreatScenario</a></code>
            </td>
            <td><p>Defines the threat scenario to consider when creating
authentication states.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AuthStateSummary [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AuthStateSummary}
Type: <code>uint32</code>

*Defined in [fuchsia.identity.account/auth_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_state.fidl;l=75)*

<p>A high level assessment of whether the account owner is present and engaged.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AuthStateSummary.LOCKED">
            <td><code>LOCKED</code></td>
            <td><code>1</code></td>
            <td><p>The account itself is locked and inaccessible.</p>

</td>
        </tr><tr id="AuthStateSummary.NOT_KNOWN_TO_BE_PRESENT_OR_ENGAGED">
            <td><code>NOT_KNOWN_TO_BE_PRESENT_OR_ENGAGED</code></td>
            <td><code>2</code></td>
            <td><p>The account owner is probably physically close to the device but cannot
be said to be either actively using the device or be physically close
it.</p>

</td>
        </tr><tr id="AuthStateSummary.PRESENT_WITHOUT_KNOWN_ENGAGEMENT">
            <td><code>PRESENT_WITHOUT_KNOWN_ENGAGEMENT</code></td>
            <td><code>3</code></td>
            <td><p>The account owner is probably physically close to the device but cannot
be said to be actively using it.</p>

</td>
        </tr><tr id="AuthStateSummary.ENGAGED">
            <td><code>ENGAGED</code></td>
            <td><code>4</code></td>
            <td><p>The account owner is probably actively using the device.</p>

</td>
        </tr></table>

### Engagement [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Engagement}
Type: <code>uint32</code>

*Defined in [fuchsia.identity.account/auth_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_state.fidl;l=23)*

<p>An assessment of whether the account owner is engaged.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Engagement.LOCKED">
            <td><code>LOCKED</code></td>
            <td><code>1</code></td>
            <td><p>The account itself is locked and inaccessible.</p>

</td>
        </tr><tr id="Engagement.DISENGAGED">
            <td><code>DISENGAGED</code></td>
            <td><code>2</code></td>
            <td><p>The account owner is marked as disengaged.</p>

</td>
        </tr><tr id="Engagement.ENGAGEMENT_UNKNOWN">
            <td><code>ENGAGEMENT_UNKNOWN</code></td>
            <td><code>3</code></td>
            <td><p>No information (either affirming or dissenting) is available about the
current engagement of the account owner.</p>

</td>
        </tr><tr id="Engagement.ENGAGED">
            <td><code>ENGAGED</code></td>
            <td><code>4</code></td>
            <td><p>The account owner is marked as engaged.</p>

</td>
        </tr></table>

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.identity.account/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=64)*

<p>Specifies the reason that a fuchsia.identity.account method failed.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td><p>Some other problem occurred that cannot be classified using one of the
more specific statuses. Retry is optional.</p>

</td>
        </tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>2</code></td>
            <td><p>An internal error occurred. This usually indicates a bug within the
account system itself. Retry is optional.</p>

</td>
        </tr><tr id="Error.UNSUPPORTED_OPERATION">
            <td><code>UNSUPPORTED_OPERATION</code></td>
            <td><code>3</code></td>
            <td><p>The requested operation is not supported. This generally indicates that
implementation of a new feature is not yet complete. The request should
not be retried.</p>

</td>
        </tr><tr id="Error.INVALID_REQUEST">
            <td><code>INVALID_REQUEST</code></td>
            <td><code>4</code></td>
            <td><p>The request was malformed in some way, such as using an empty string for
auth_provider_type. The request should not be retried.</p>

</td>
        </tr><tr id="Error.RESOURCE">
            <td><code>RESOURCE</code></td>
            <td><code>5</code></td>
            <td><p>A local resource error occurred such as I/O, FIDL, or memory allocation
failure. Retry, after a delay, is recommended.</p>

</td>
        </tr><tr id="Error.NETWORK">
            <td><code>NETWORK</code></td>
            <td><code>6</code></td>
            <td><p>A network error occurred while communicating with an auth server.
Retry, after a delay, is recommended.</p>

</td>
        </tr><tr id="Error.NOT_FOUND">
            <td><code>NOT_FOUND</code></td>
            <td><code>7</code></td>
            <td><p>The requested account or persona is not present on the current device.
The request should not be retried.</p>

</td>
        </tr><tr id="Error.REMOVAL_IN_PROGRESS">
            <td><code>REMOVAL_IN_PROGRESS</code></td>
            <td><code>8</code></td>
            <td><p>The request cannot be processed due to an ongoing account or persona
removal. The removal is not guaranteed to suceed and so retry, after
a delay, is recommended.</p>

</td>
        </tr><tr id="Error.FAILED_PRECONDITION">
            <td><code>FAILED_PRECONDITION</code></td>
            <td><code>9</code></td>
            <td><p>The server is not in the state required to perform the requested
operation. The request should not be retried unless the server state
has been corrected before the retry.</p>

</td>
        </tr><tr id="Error.FAILED_AUTHENTICATION">
            <td><code>FAILED_AUTHENTICATION</code></td>
            <td><code>10</code></td>
            <td><p>The request cannot be processed due to a rejected authentication
attempt. User consent or input is required before any retry.</p>

</td>
        </tr></table>

### Lifetime [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Lifetime}
Type: <code>uint8</code>

*Defined in [fuchsia.identity.account/common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=35)*

<p>Provides an upper bound to how long a Fuchsia account can live on the
current device.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Lifetime.EPHEMERAL">
            <td><code>EPHEMERAL</code></td>
            <td><code>1</code></td>
            <td><p>The account lives at the longest to the end of the power cycle it
was created in.</p>

</td>
        </tr><tr id="Lifetime.PERSISTENT">
            <td><code>PERSISTENT</code></td>
            <td><code>2</code></td>
            <td><p>The account lives on the device until it is removed.</p>

</td>
        </tr></table>

### Presence [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Presence}
Type: <code>uint32</code>

*Defined in [fuchsia.identity.account/auth_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_state.fidl;l=7)*

<p>An assessment of whether the account owner is present.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Presence.LOCKED">
            <td><code>LOCKED</code></td>
            <td><code>1</code></td>
            <td><p>The account itself is locked and inaccessible.</p>

</td>
        </tr><tr id="Presence.ABSENT">
            <td><code>ABSENT</code></td>
            <td><code>2</code></td>
            <td><p>The account owner is marked as absent.</p>

</td>
        </tr><tr id="Presence.PRESENCE_UNKNOWN">
            <td><code>PRESENCE_UNKNOWN</code></td>
            <td><code>3</code></td>
            <td><p>No information (either affirming or dissenting) is available about the
current presence of the account owner.</p>

</td>
        </tr><tr id="Presence.PRESENT">
            <td><code>PRESENT</code></td>
            <td><code>4</code></td>
            <td><p>The account owner is marked as present.</p>

</td>
        </tr></table>

### ThreatScenario [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ThreatScenario}
Type: <code>uint32</code>

*Defined in [fuchsia.identity.account/auth_state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_state.fidl;l=39)*

<p>A type of attacker to consider when creating authentication states.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ThreatScenario.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td><p>No attackers are considered.</p>

</td>
        </tr><tr id="ThreatScenario.BASIC_ATTACKER">
            <td><code>BASIC_ATTACKER</code></td>
            <td><code>2</code></td>
            <td><p>People that may typically and frequently gain access to a user's device
are considered. Examples include nefarious roommates, coworkers,
houseguests, family members, or thieves. We assume limited technical
skills and/or motivation and commonly available technology.</p>
<p>Additionally, remote abusers performing an (initially untargeted) attack
are considered. We assume these attackers use the standard tools of
their trade such as password dumps, phishing toolkits, brute forcing, or
stolen identities.</p>

</td>
        </tr><tr id="ThreatScenario.ADVANCED_ATTACKER">
            <td><code>ADVANCED_ATTACKER</code></td>
            <td><code>3</code></td>
            <td><p>Technologically capable people or organizations who are motivated to
perform a targeted attack on a user are considered. Examples include
freelance security professionals, organized crime, law enforcement, and
government agencies.</p>

</td>
        </tr></table>





## **UNIONS**

### AccountManager_GetAccountAuthStates_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountManager_GetAccountAuthStates_Result data-text="AccountManager_GetAccountAuthStates_Result"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountManager_GetAccountAuthStates_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountManager_GetAccountAuthStates_Response'>AccountManager_GetAccountAuthStates_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountManager_GetAccountAuthStates_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountManager_GetAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountManager_GetAccount_Result data-text="AccountManager_GetAccount_Result"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountManager_GetAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountManager_GetAccount_Response'>AccountManager_GetAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountManager_GetAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountManager_GetAuthenticationMechanisms_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountManager_GetAuthenticationMechanisms_Result data-text="AccountManager_GetAuthenticationMechanisms_Result"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=131)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountManager_GetAuthenticationMechanisms_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountManager_GetAuthenticationMechanisms_Response'>AccountManager_GetAuthenticationMechanisms_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountManager_GetAuthenticationMechanisms_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountManager_ProvisionFromAuthProvider_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountManager_ProvisionFromAuthProvider_Result data-text="AccountManager_ProvisionFromAuthProvider_Result"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=107)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountManager_ProvisionFromAuthProvider_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountManager_ProvisionFromAuthProvider_Response'>AccountManager_ProvisionFromAuthProvider_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountManager_ProvisionFromAuthProvider_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountManager_ProvisionNewAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountManager_ProvisionNewAccount_Result data-text="AccountManager_ProvisionNewAccount_Result"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=126)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountManager_ProvisionNewAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountManager_ProvisionNewAccount_Response'>AccountManager_ProvisionNewAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountManager_ProvisionNewAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountManager_RegisterAccountListener_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountManager_RegisterAccountListener_Result data-text="AccountManager_RegisterAccountListener_Result"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountManager_RegisterAccountListener_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountManager_RegisterAccountListener_Response'>AccountManager_RegisterAccountListener_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountManager_RegisterAccountListener_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AccountManager_RemoveAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AccountManager_RemoveAccount_Result data-text="AccountManager_RemoveAccount_Result"}
*Defined in [fuchsia.identity.account/account_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/account_manager.fidl;l=79)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AccountManager_RemoveAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AccountManager_RemoveAccount_Response'>AccountManager_RemoveAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AccountManager_RemoveAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_CreateAuthMechanismEnrollment_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_CreateAuthMechanismEnrollment_Result data-text="Account_CreateAuthMechanismEnrollment_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=160)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_CreateAuthMechanismEnrollment_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_CreateAuthMechanismEnrollment_Response'>Account_CreateAuthMechanismEnrollment_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_CreateAuthMechanismEnrollment_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_GetAuthMechanismEnrollments_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_GetAuthMechanismEnrollments_Result data-text="Account_GetAuthMechanismEnrollments_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=145)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_GetAuthMechanismEnrollments_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_GetAuthMechanismEnrollments_Response'>Account_GetAuthMechanismEnrollments_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_GetAuthMechanismEnrollments_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_GetDataDirectory_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_GetDataDirectory_Result data-text="Account_GetDataDirectory_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=196)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_GetDataDirectory_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_GetDataDirectory_Response'>Account_GetDataDirectory_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_GetDataDirectory_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_GetDefaultPersona_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_GetDefaultPersona_Result data-text="Account_GetDefaultPersona_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_GetDefaultPersona_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_GetDefaultPersona_Response'>Account_GetDefaultPersona_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_GetDefaultPersona_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_GetPersona_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_GetPersona_Result data-text="Account_GetPersona_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=121)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_GetPersona_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_GetPersona_Response'>Account_GetPersona_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_GetPersona_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_GetRecoveryAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_GetRecoveryAccount_Result data-text="Account_GetRecoveryAccount_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=130)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_GetRecoveryAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_GetRecoveryAccount_Response'>Account_GetRecoveryAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_GetRecoveryAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_Lock_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_Lock_Result data-text="Account_Lock_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=181)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_Lock_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_Lock_Response'>Account_Lock_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_Lock_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_RemoveAuthMechanismEnrollment_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_RemoveAuthMechanismEnrollment_Result data-text="Account_RemoveAuthMechanismEnrollment_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=171)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_RemoveAuthMechanismEnrollment_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_RemoveAuthMechanismEnrollment_Response'>Account_RemoveAuthMechanismEnrollment_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_RemoveAuthMechanismEnrollment_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Account_SetRecoveryAccount_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Account_SetRecoveryAccount_Result data-text="Account_SetRecoveryAccount_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=142)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Account_SetRecoveryAccount_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Account_SetRecoveryAccount_Response'>Account_SetRecoveryAccount_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Account_SetRecoveryAccount_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AuthTarget_GetAuthState_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AuthTarget_GetAuthState_Result data-text="AuthTarget_GetAuthState_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AuthTarget_GetAuthState_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_GetAuthState_Response'>AuthTarget_GetAuthState_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AuthTarget_GetAuthState_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### AuthTarget_RegisterAuthListener_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#AuthTarget_RegisterAuthListener_Result data-text="AuthTarget_RegisterAuthListener_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="AuthTarget_RegisterAuthListener_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#AuthTarget_RegisterAuthListener_Response'>AuthTarget_RegisterAuthListener_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="AuthTarget_RegisterAuthListener_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Persona_GetKeyManager_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Persona_GetKeyManager_Result data-text="Persona_GetKeyManager_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=248)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Persona_GetKeyManager_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Persona_GetKeyManager_Response'>Persona_GetKeyManager_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Persona_GetKeyManager_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Persona_GetTokenManager_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Persona_GetTokenManager_Result data-text="Persona_GetTokenManager_Result"}
*Defined in [fuchsia.identity.account/auth_target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/auth_target.fidl;l=229)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Persona_GetTokenManager_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Persona_GetTokenManager_Response'>Persona_GetTokenManager_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Persona_GetTokenManager_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ACCOUNTS_PER_DEVICE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=9">MAX_ACCOUNTS_PER_DEVICE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of Fuchsia accounts that may be simultaneously
provisioned on a device. This number may be increased in the future.</p>

</td>
        </tr>
    <tr id="MAX_AUTH_MECHANISMS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=27">MAX_AUTH_MECHANISMS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of authentication mechanisms that can be registered
for a device.</p>

</td>
        </tr>
    <tr id="MAX_AUTH_MECHANISM_ENROLLMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=31">MAX_AUTH_MECHANISM_ENROLLMENTS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of authentication mechanism enrollments that may be
simultaneously defined within a Fuchsia account.</p>

</td>
        </tr>
    <tr id="MAX_AUTH_PROVIDER_TYPE_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=23">MAX_AUTH_PROVIDER_TYPE_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of an (UTF-8 encoded) auth provider type, in bytes.</p>

</td>
        </tr>
    <tr id="MAX_ID_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=17">MAX_ID_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of the global Fuchsia account and persona identifiers,
in bytes.</p>

</td>
        </tr>
    <tr id="MAX_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=20">MAX_NAME_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum length of the (UTF-8 encoded) human readable names, in bytes.</p>

</td>
        </tr>
    <tr id="MAX_PERSONAE_PER_ACCOUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=13">MAX_PERSONAE_PER_ACCOUNT</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of personae that may be simultaneously defined within a
Fuchsia account. This number may be increased in the future.</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AuthMechanismEnrollmentId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=133">AuthMechanismEnrollmentId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>An identifier for an enrollment of an authentication mechanism. It is
unique within an account and an authentication mechanism.</p>

</td>
        </tr><tr id="AuthMechanismId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=118">AuthMechanismId</a></td>
            <td>
                <code>string</code></td>
            <td><p>A fuchsia component URI pointing to a component containing an authentication
mechanism. It acts as a unique, stable identifier representing an
authentication mechanism.</p>

</td>
        </tr><tr id="GlobalAccountId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=46">GlobalAccountId</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_ID_SIZE'>MAX_ID_SIZE</a></code>]</td>
            <td><p>A globally unique identifier for a Fuchsia account that is constant across
the devices that the account is provisioned on. Identifiers are not human
readable.</p>

</td>
        </tr><tr id="LocalAccountId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=53">LocalAccountId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A unique identifier for a Fuchsia account on the current device. If the
account is removed and re-added it will receive a different LocalAccountId.
The same account will have different LocalAccountIds on different devices
and a particular LocalAccountId value may refer to different accounts on
different devices.</p>

</td>
        </tr><tr id="LocalPersonaId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.identity.account/common.fidl;l=61">LocalPersonaId</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A unique identifier for a Persona of a Fuchsia account on the current
device. If the account is removed and re-added its personae will receive
different LocalPersonaIds. A particular LocalPersonaId value may refer to
different personae and/or different accounts on different devices. The
LocalAccountId for an account cannot be derived from the LocalPersonaId of
its personae.</p>

</td>
        </tr></table>

