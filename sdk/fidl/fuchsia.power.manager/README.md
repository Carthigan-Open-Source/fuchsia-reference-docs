<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.power.manager



## **PROTOCOLS**

## DriverManagerRegistration {#DriverManagerRegistration}
*Defined in [fuchsia.power.manager/register.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.manager/register.fidl;l=21)*

<p>Protocol for the Driver Manager to register the required protocol instances with the
Power Manager.</p>


### Register {#DriverManagerRegistration.Register}

<p>Registers a [fuchsia.device.manager/SystemStateTransition] and [fuchsia.io.Directory] with
the Power Manager. The Power Manager expects to receive this call exactly once and it will
be inoperable until the call is made successfully. If the call succeeds, the
DriverManagerRegistration channel will no longer serve any purpose and may be closed. If
the call fails, the Power Manager will leave the channel open and await a retry.</p>
<ul>
<li>request <code>system_state_transition</code> a [fuchsia.device.manager/SystemStateTransition] that
allows the Power Manager to set the Driver Manager termination behavior. This is an
essential piece involved in coordinating orderly system shutdown.</li>
<li>request <code>dir</code> a [fuchsia.io.Directory] that represents the devfs (/dev) served by the
Driver Manager.</li>
</ul>
<ul>
<li>error a [fuchsia.power.manager.Error] value indicating the reason (if any) that Register
failed.</li>
</ul>


#### Request {#DriverManagerRegistration.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>system_state_transition</code></td>
            <td>
                <code><a class='link' href='../fuchsia.device.manager/'>fuchsia.device.manager</a>/<a class='link' href='../fuchsia.device.manager/#SystemStateTransition'>SystemStateTransition</a></code>
            </td>
        </tr><tr>
            <td><code>dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr></table>


#### Response {#DriverManagerRegistration.Register_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DriverManagerRegistration_Register_Result'>DriverManagerRegistration_Register_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DriverManagerRegistration_Register_Response  {#DriverManagerRegistration_Register_Response data-text="DriverManagerRegistration_Register_Response"}
*Defined in [fuchsia.power.manager/register.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.manager/register.fidl;l=48)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### RegistrationError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RegistrationError}
Type: <code>uint32</code>

*Defined in [fuchsia.power.manager/register.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.manager/register.fidl;l=10)*

<p>Error codes for the DriverManagerRegistration protocol.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RegistrationError.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>0</code></td>
            <td><p>The component encountered an unspecified error while performing the operation.</p>

</td>
        </tr><tr id="RegistrationError.INVALID_HANDLE">
            <td><code>INVALID_HANDLE</code></td>
            <td><code>1</code></td>
            <td><p>At least one handle provided was invalid.</p>

</td>
        </tr></table>





## **UNIONS**

### DriverManagerRegistration_Register_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DriverManagerRegistration_Register_Result data-text="DriverManagerRegistration_Register_Result"}
*Defined in [fuchsia.power.manager/register.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power.manager/register.fidl;l=48)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DriverManagerRegistration_Register_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverManagerRegistration_Register_Response'>DriverManagerRegistration_Register_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DriverManagerRegistration_Register_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RegistrationError'>RegistrationError</a></code>
            </td>
            <td>
</td>
        </tr></table>







