<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.settings.policy

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>




## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.settings.policy/error.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/error.fidl;l=9)*
<p>Common error code used across policies.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.FAILED">
<td><h3 id="Error.FAILED" class="add-link hide-from-toc">FAILED</h3></td>
            <td><code>1</code></td>
            <td><p>Generic internal failure.</p>
</td>
        </tr>
        <tr id="Error.UNKNOWN_POLICY">
<td><h3 id="Error.UNKNOWN_POLICY" class="add-link hide-from-toc">UNKNOWN_POLICY</h3></td>
            <td><code>2</code></td>
            <td><p>The specified policy ID is not known.</p>
<p>This may happen if another client removed a policy between a Get call
and a RemovePolicy call.</p>
</td>
        </tr>
        <tr id="Error.INVALID_POLICY">
<td><h3 id="Error.INVALID_POLICY" class="add-link hide-from-toc">INVALID_POLICY</h3></td>
            <td><code>3</code></td>
            <td><p>The specified policy contradicts an existing policy.</p>
<p>This may happen if another client added a policy between a Get call
and an AddPolicy call.</p>
</td>
        </tr>
</table>

### Transform [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Transform data-text="Transform"}
Type: <code>uint8</code>

*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/volume_policy.fidl;l=85)*
<p>Possible transforms for a policy target.</p>
<p>A transform is an operation that is applied to a policy property when the
fuchsia.settings.Audio API is used. Multiple transforms of the same time can
be active for a single property.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 26</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Transform.MAX">
<td><h3 id="Transform.MAX" class="add-link hide-from-toc">MAX</h3></td>
            <td><code>1</code></td>
            <td><p>Limits the maximum value of an audio stream to a certain level.</p>
<p>Max volume limits are transparent to clients of fuchsia.settings.Audio.
Clients will always be able to set the volume to 1.0 (max) to prevent
user confusion about not being able to set the volume to max. The
internal volume, which is communicated to AudioCore to set the true
volume level, will always be clamped to the specified maximum.</p>
<p>Externally, the volume percentage will always be a percentage of the max
allowed by policy. For example, if the max limit is set to 0.8, a client
setting the volume to 1.0 translates to 0.8 internally. An external
volume of 0.5 would be scaled to 0.4 internally.</p>
<p>If a min volume limit is present, the minimum external volume will be
the min volume limit divided by the max volume limit. For example, if
the max volume limit is 0.8 and the min volume limit is 0.2, the lowest
possible external volume is 0.25, since 0.2 is 25% of 0.8. The min range
is not transparent to clients to prevent the confusion of volume being
at 0% but still being able to hear audio.</p>
</td>
        </tr>
        <tr id="Transform.MIN">
<td><h3 id="Transform.MIN" class="add-link hide-from-toc">MIN</h3></td>
            <td><code>2</code></td>
            <td><p>Limits the minimum value of an audio stream to a certain level.</p>
<p>If the volume is below the specified minimum level when the policy is
added, it will automatically be raised to the specified minimum. Calls
to set the volume below the minimum level will not fail, but the actual
volume will stay above the specified minimum level.</p>
<p>Note that the minimum volume limit is a limit on the internal "true"
volume level. If a maximum volume policy is set, the minimum that
clients of fuchsia.settings.Audio will see is higher. See the
documentation of the MAX volume transform for more information.</p>
</td>
        </tr>
</table>


## **TABLES**

### Policy  {#Policy data-text="Policy"}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/volume_policy.fidl;l=123)*
<p>Definition for a policy that is applied to the fuchsia.settings.Audio API.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 26</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Policy.policy_id">
<td><h3 id="Policy.policy_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>policy_id</code></td>
            <td>
                <code><a class='link' href='#PolicyId'>PolicyId</a></code>
            </td>
            <td><p>Unique identifier for this policy.</p>
<p>Returned from AddPolicy and also used by RemovePolicy.</p>
</td>
        </tr>
        <tr id="Policy.parameters">
<td><h3 id="Policy.parameters" class="add-link hide-from-toc">2</h3></td>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='#PolicyParameters'>PolicyParameters</a></code>
            </td>
            <td><p>Parameters for this policy.</p>
</td>
        </tr>
</table>

### Property  {#Property data-text="Property"}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/volume_policy.fidl;l=59)*
<p>A controllable property of the fuchsia.settings.Audio API that can have
transforms applied to it.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 26</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Property.target">
<td><h3 id="Property.target" class="add-link hide-from-toc">1</h3></td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#Target'>Target</a></code>
            </td>
            <td><p>Unique aspect of settings that this property controls.</p>
<p>Only one property may control any given target.</p>
</td>
        </tr>
        <tr id="Property.available_transforms">
<td><h3 id="Property.available_transforms" class="add-link hide-from-toc">2</h3></td>
            <td><code>available_transforms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Transform'>Transform</a>&gt;</code>
            </td>
            <td><p>List of available transform types for this property.</p>
</td>
        </tr>
        <tr id="Property.active_policies">
<td><h3 id="Property.active_policies" class="add-link hide-from-toc">3</h3></td>
            <td><code>active_policies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Policy'>Policy</a>&gt;</code>
            </td>
            <td><p>List of active policies for this property.</p>
</td>
        </tr>
</table>

### Volume  {#Volume data-text="Volume"}


*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/volume_policy.fidl;l=149)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 26</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Volume.volume">
<td><h3 id="Volume.volume" class="add-link hide-from-toc">1</h3></td>
            <td><code>volume</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>A volume between 0.0 and 1.0 inclusive.</p>
</td>
        </tr>
</table>


## **UNIONS**

### PolicyParameters [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PolicyParameters data-text="PolicyParameters"}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/volume_policy.fidl;l=138)*
<p>Specifies the type of policy transform and its arguments.</p>
<p>The chosen union field implies the type of transform that the arguments
apply to.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 26</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PolicyParameters.min">
<td><h3 id="PolicyParameters.min" class="add-link hide-from-toc">1</h3></td>
            <td><code>min</code></td>
            <td>
                <code><a class='link' href='#Volume'>Volume</a></code>
            </td>
            <td><p>This parameter should be included for the MIN transform and specifies
the volume level to clamp the audio stream to.</p>
</td>
        </tr>
        <tr id="PolicyParameters.max">
<td><h3 id="PolicyParameters.max" class="add-link hide-from-toc">2</h3></td>
            <td><code>max</code></td>
            <td>
                <code><a class='link' href='#Volume'>Volume</a></code>
            </td>
            <td><p>This parameter should be included for the MAX transform and specifies
the volume level to clamp the audio stream to.</p>
</td>
        </tr>
</table>

### Target [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Target data-text="Target"}
*Defined in [fuchsia.settings.policy/volume_policy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/volume_policy.fidl;l=74)*
<p>Specifies what aspect of the settings a property controls.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 26</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Target.stream">
<td><h3 id="Target.stream" class="add-link hide-from-toc">1</h3></td>
            <td><code>stream</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#AudioRenderUsage'>AudioRenderUsage</a></code>
            </td>
            <td><p>An audio stream that can have policies applied to it.</p>
</td>
        </tr>
</table>




## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PolicyId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.settings.policy/volume_policy.fidl;l=9">PolicyId</a></td>
            <td>
                <code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 31</span> <span class="fidl-attribute fidl-version">Deprecated: 26</span></div>
</td>
        </tr>
</table>
