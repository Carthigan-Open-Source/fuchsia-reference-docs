[TOC]

# fuchsia.settings.policy


## **PROTOCOLS**

## VolumePolicyController {#VolumePolicyController}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#14)*

<p>Provides access to enumerating and modifying policies for the
fuchsia.settings.Audio API.</p>

### AddPolicy {#fuchsia.settings.policy/VolumePolicyController.AddPolicy}

<p>Adds a policy for the given target.</p>
<p>Returns a policy_id for the added policy, which can be used to remove the
policy with RemovePolicy.</p>
<p>If the policy being added contradicts an existing policy, the add
call will return an error. An example would be specifying a max volume
for a stream that is lower than an existing min volume.</p>
<p>If the transform specified in the PolicyParameters is not enumerated in
the available_transforms of the policy property, the connection will be
closed.</p>
<p>Adding a policy will immediately adjust the audio setting values if they
don't yet conform to the policy, such as reducing the volume if it's
greater than a specified maximum volume.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
        </tr><tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#PolicyParameters'>PolicyParameters</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#VolumePolicyController_AddPolicy_Result'>VolumePolicyController_AddPolicy_Result</a></code>
            </td>
        </tr></table>

### GetProperties {#fuchsia.settings.policy/VolumePolicyController.GetProperties}

<p>Gets a list of volume policy properties, including possible transforms
and active policies for the property.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Property'>Property</a>&gt;</code>
            </td>
        </tr></table>

### RemovePolicy {#fuchsia.settings.policy/VolumePolicyController.RemovePolicy}

<p>Removes a policy with the given policy id.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>policy_id</code></td>
            <td>
                <code><a class='link' href='#PolicyId'>PolicyId</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#VolumePolicyController_RemovePolicy_Result'>VolumePolicyController_RemovePolicy_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### VolumePolicyController_AddPolicy_Response {#VolumePolicyController_AddPolicy_Response}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VolumePolicyController_AddPolicy_Response.policy_id">
            <td><code>policy_id</code></td>
            <td>
                <code><a class='link' href='#PolicyId'>PolicyId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### VolumePolicyController_RemovePolicy_Response {#VolumePolicyController_RemovePolicy_Response}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#38)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.settings.policy/error.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/error.fidl#8)*

<p>Common error code used across policies.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.FAILED">
            <td><code>FAILED</code></td>
            <td><code>1</code></td>
            <td><p>Generic internal failure.</p>
</td>
        </tr><tr id="Error.UNKNOWN_POLICY">
            <td><code>UNKNOWN_POLICY</code></td>
            <td><code>2</code></td>
            <td><p>The specified policy ID is not known.</p>
<p>This may happen if another client removed a policy between a Get call
and a RemovePolicy call.</p>
</td>
        </tr><tr id="Error.INVALID_POLICY">
            <td><code>INVALID_POLICY</code></td>
            <td><code>3</code></td>
            <td><p>The specified policy contradicts an existing policy.</p>
<p>This may happen if another client added a policy between a Get call
and an AddPolicy call.</p>
</td>
        </tr></table>

### Transform {#Transform}
Type: <code>uint8</code>

*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#67)*

<p>Possible transforms for a policy target.</p>
<p>A transform is an operation that is applied to a policy property when the
fuchsia.settings.Audio API is used. Multiple transforms of the same time can
be active for a single property.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Transform.MAX">
            <td><code>MAX</code></td>
            <td><code>1</code></td>
            <td><p>Limits the maximum value of an audio stream to a certain level.</p>
</td>
        </tr><tr id="Transform.MIN">
            <td><code>MIN</code></td>
            <td><code>2</code></td>
            <td><p>Limits the minimum value of an audio stream to a certain level.</p>
</td>
        </tr><tr id="Transform.MUTE">
            <td><code>MUTE</code></td>
            <td><code>3</code></td>
            <td><p>Locks the mute state of an audio stream. Any changes to the mute state
in Set calls to fuchsia.settings.Audio will be ignored, but the call
itself will not rejected.</p>
</td>
        </tr><tr id="Transform.DISABLE">
            <td><code>DISABLE</code></td>
            <td><code>4</code></td>
            <td><p>Disables modifying a given audio stream entirely, rejecting all Set
calls to fuchsia.settings.Audio by closing the connection.</p>
</td>
        </tr></table>



## **TABLES**

### Disable {#Disable}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#131)*

<p>Argument to be included for a DISABLE transform. Currently empty but may be
allow arguments in the future.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### Mute {#Mute}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#123)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Mute.mute">
            <td>1</td>
            <td><code>mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Locks the mute state of the stream to always muted if true, or never
muted if false.</p>
</td>
        </tr></table>

### Policy {#Policy}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#85)*

<p>Definition for a policy that is applied to the fuchsia.settings.Audio API.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Policy.policy_id">
            <td>1</td>
            <td><code>policy_id</code></td>
            <td>
                <code><a class='link' href='#PolicyId'>PolicyId</a></code>
            </td>
            <td><p>Unique identifier for this policy.</p>
<p>Returned from AddPolicy and also used by RemovePolicy.</p>
</td>
        </tr><tr id="Policy.parameters">
            <td>2</td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#PolicyParameters'>PolicyParameters</a></code>
            </td>
            <td><p>Parameters for this policy.</p>
</td>
        </tr></table>

### Property {#Property}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#43)*

<p>A controllable property of the fuchsia.settings.Audio API that can have
transforms applied to it.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Property.target">
            <td>1</td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Unique aspect of settings that this property controls.</p>
<p>Only one property may control any given target.</p>
</td>
        </tr><tr id="Property.available_transforms">
            <td>2</td>
            <td><code>available_transforms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Transform'>Transform</a>&gt;</code>
            </td>
            <td><p>List of available transform types for this property.</p>
</td>
        </tr><tr id="Property.active_policies">
            <td>3</td>
            <td><code>active_policies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Policy'>Policy</a>&gt;</code>
            </td>
            <td><p>List of active policies for this property.</p>
</td>
        </tr></table>

### Volume {#Volume}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#118)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Volume.volume">
            <td>1</td>
            <td><code>volume</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>A volume between 0.0 and 1.0 inclusive.</p>
</td>
        </tr></table>



## **UNIONS**

### PolicyParameters {#PolicyParameters}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#99)*

<p>Specifies the type of policy transform and its arguments.</p>
<p>The chosen union field implies the type of transform that the arguments
apply to.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PolicyParameters.min">
            <td><code>min</code></td>
            <td>
                <code><a class='link' href='#Volume'>Volume</a></code>
            </td>
            <td><p>This parameter should be included for the MIN transform and specifies
the volume level to clamp the audio stream to.</p>
</td>
        </tr><tr id="PolicyParameters.max">
            <td><code>max</code></td>
            <td>
                <code><a class='link' href='#Volume'>Volume</a></code>
            </td>
            <td><p>This parameter should be included for the MAX transform and specifies
the volume level to clamp the audio stream to.</p>
</td>
        </tr><tr id="PolicyParameters.mute">
            <td><code>mute</code></td>
            <td>
                <code><a class='link' href='#Mute'>Mute</a></code>
            </td>
            <td><p>This parameter should be included for the MUTE transform and specifies
the state to lock the mute status of an audio stream to.</p>
</td>
        </tr><tr id="PolicyParameters.disable">
            <td><code>disable</code></td>
            <td>
                <code><a class='link' href='#Disable'>Disable</a></code>
            </td>
            <td><p>This parameter should be included for the DISABLE transform and causes
all Set calls to fuchsia.settings.Audio to be rejected by closing the
connection.</p>
</td>
        </tr></table>

### Target {#Target}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#57)*

<p>Specifies what aspect of the settings a property controls.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Target.stream">
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderUsage'>AudioRenderUsage</a></code>
            </td>
            <td><p>An audio stream that can have policies applied to it.</p>
</td>
        </tr></table>

### VolumePolicyController_AddPolicy_Result {#VolumePolicyController_AddPolicy_Result}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#35)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="VolumePolicyController_AddPolicy_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VolumePolicyController_AddPolicy_Response'>VolumePolicyController_AddPolicy_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="VolumePolicyController_AddPolicy_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### VolumePolicyController_RemovePolicy_Result {#VolumePolicyController_RemovePolicy_Result}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#38)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="VolumePolicyController_RemovePolicy_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#VolumePolicyController_RemovePolicy_Response'>VolumePolicyController_RemovePolicy_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="VolumePolicyController_RemovePolicy_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>







## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PolicyId">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.settings.policy/volume_policy.fidl#9">PolicyId</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr></table>

