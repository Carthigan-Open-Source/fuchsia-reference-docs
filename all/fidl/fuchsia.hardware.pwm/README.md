<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.pwm



## **PROTOCOLS**

## Pwm {#Pwm}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pwm/pwm.fidl;l=39)*



### Disable {#Pwm.Disable}

<p>Disables the PWM.
@Returns : |s| : ZX_OK  if success.</p>


#### Request {#Pwm.Disable_Request}
&lt;EMPTY&gt;


#### Response {#Pwm.Disable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Enable {#Pwm.Enable}

<p>Enables the PWM.
@Returns : |s| : ZX_OK if success.</p>


#### Request {#Pwm.Enable_Request}
&lt;EMPTY&gt;


#### Response {#Pwm.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetConfig {#Pwm.GetConfig}

<p>Gets the current config of the PWM.
@Returns : |s| : ZX_OK if success.
@Returns : |config| : current config of PWM.</p>


#### Request {#Pwm.GetConfig_Request}
&lt;EMPTY&gt;


#### Response {#Pwm.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PwmConfig'>PwmConfig</a></code>
            </td>
        </tr></table>

### SetConfig {#Pwm.SetConfig}

<p>Sets the configurations of the PWM
|config| : Configurations.
@Returns : |s| : ZX_OK if success.</p>


#### Request {#Pwm.SetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PwmConfig'>PwmConfig</a></code>
            </td>
        </tr></table>


#### Response {#Pwm.SetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Pwm {#Pwm}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=17)*



### Disable {#Pwm.Disable}



#### Request {#Pwm.Disable_Request}
&lt;EMPTY&gt;


#### Response {#Pwm.Disable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Pwm_Disable_Result'>Pwm_Disable_Result</a></code>
            </td>
        </tr></table>

### Enable {#Pwm.Enable}



#### Request {#Pwm.Enable_Request}
&lt;EMPTY&gt;


#### Response {#Pwm.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Pwm_Enable_Result'>Pwm_Enable_Result</a></code>
            </td>
        </tr></table>

### GetConfig {#Pwm.GetConfig}



#### Request {#Pwm.GetConfig_Request}
&lt;EMPTY&gt;


#### Response {#Pwm.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Pwm_GetConfig_Result'>Pwm_GetConfig_Result</a></code>
            </td>
        </tr></table>

### SetConfig {#Pwm.SetConfig}



#### Request {#Pwm.SetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PwmConfig'>PwmConfig</a></code>
            </td>
        </tr></table>


#### Response {#Pwm.SetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Pwm_SetConfig_Result'>Pwm_SetConfig_Result</a></code>
            </td>
        </tr></table>

## PwmImpl {#PwmImpl}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pwm/pwm.fidl;l=72)*



### Disable {#PwmImpl.Disable}

<p>Disables the PWM.
|idx| : Index of requested PWM.
@Returns : |s| : ZX_OK  if success.</p>


#### Request {#PwmImpl.Disable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#PwmImpl.Disable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Enable {#PwmImpl.Enable}

<p>Enables the PWM.
|idx| : Index of requested PWM.
@Returns : |s| : ZX_OK if success.</p>


#### Request {#PwmImpl.Enable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#PwmImpl.Enable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetConfig {#PwmImpl.GetConfig}

<p>Gets the current config of the PWM.
|idx| : Index of requested PWM.
@Returns: |s| : ZX_OK if success.
@Returns : |config| : current config of PWM.</p>


#### Request {#PwmImpl.GetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#PwmImpl.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PwmConfig'>PwmConfig</a></code>
            </td>
        </tr></table>

### SetConfig {#PwmImpl.SetConfig}

<p>Sets the configurations of the PWM.
|idx| : Index of requested PWM.
|config| : Configurations.
@Returns : |s| : ZX_OK if success.</p>


#### Request {#PwmImpl.SetConfig_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PwmConfig'>PwmConfig</a></code>
            </td>
        </tr></table>


#### Response {#PwmImpl.SetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### PwmConfig  {#PwmConfig data-text="PwmConfig"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.pwm/pwm.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PwmConfig.polarity">
            <td><code>polarity</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PwmConfig.period_ns">
            <td><code>period_ns</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PwmConfig.duty_cycle">
            <td><code>duty_cycle</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>duty_cycle range: [0.0, 100.0]</p>

</td>
            <td>No default</td>
        </tr><tr id="PwmConfig.mode_config">
            <td><code>mode_config</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>mode_config should be mode specific parameters. The first parameter should always be mode.
For example, a PWM supporting regular mode and 2 timer mode should have:
struct mode_config_regular {};</p>
<p>struct mode_config_two_timer {
uint32_t period_ns2;
float duty_cycle2;
uint8_t timer1;
uint8_t timer2;
};</p>
<p>struct mode_config {
uint32_t mode;
union {
struct mode_config_regular regular;
struct mode_config_two_timer two_timer;
};
};</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PwmConfig  {#PwmConfig data-text="PwmConfig"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PwmConfig.polarity">
            <td><code>polarity</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PwmConfig.period_ns">
            <td><code>period_ns</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PwmConfig.duty_cycle">
            <td><code>duty_cycle</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PwmConfig.mode_config">
            <td><code>mode_config</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Pwm_Disable_Response  {#Pwm_Disable_Response data-text="Pwm_Disable_Response"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=27)*




&lt;EMPTY&gt;

### Pwm_Enable_Response  {#Pwm_Enable_Response data-text="Pwm_Enable_Response"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=26)*




&lt;EMPTY&gt;

### Pwm_GetConfig_Response  {#Pwm_GetConfig_Response data-text="Pwm_GetConfig_Response"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=18)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Pwm_GetConfig_Response.config">
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#PwmConfig'>PwmConfig</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Pwm_SetConfig_Response  {#Pwm_SetConfig_Response data-text="Pwm_SetConfig_Response"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=24)*




&lt;EMPTY&gt;







## **UNIONS**

### Pwm_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Pwm_Disable_Result data-text="Pwm_Disable_Result"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=27)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Pwm_Disable_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Pwm_Disable_Response'>Pwm_Disable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Pwm_Disable_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Pwm_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Pwm_Enable_Result data-text="Pwm_Enable_Result"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=26)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Pwm_Enable_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Pwm_Enable_Response'>Pwm_Enable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Pwm_Enable_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Pwm_GetConfig_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Pwm_GetConfig_Result data-text="Pwm_GetConfig_Result"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=18)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Pwm_GetConfig_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Pwm_GetConfig_Response'>Pwm_GetConfig_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Pwm_GetConfig_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Pwm_SetConfig_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Pwm_SetConfig_Result data-text="Pwm_SetConfig_Result"}
*Defined in [fuchsia.hardware.pwm/pwm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pwm/pwm.fidl;l=24)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Pwm_SetConfig_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Pwm_SetConfig_Response'>Pwm_SetConfig_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Pwm_SetConfig_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







