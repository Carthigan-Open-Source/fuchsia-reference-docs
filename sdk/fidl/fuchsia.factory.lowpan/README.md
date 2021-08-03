<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.factory.lowpan



## **PROTOCOLS**

## FactoryDevice {#FactoryDevice}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=17)*

<p>Protocol for sending factory commands to a LoWPAN device.</p>
<p>Not to be confused with <code>FactoryDriver</code>.</p>
<p>This protocol is implemented by LoWPAN drivers and used by client tools that need to issue
factory commands. It is obtained from calling <code>FactoryLookup.Lookup()</code>.</p>


### SendMfgCommand {#FactoryDevice.SendMfgCommand}

<p>Send a proprietary manufacturing command to the device and return the response.</p>
<p>This method is intended to be used to facilitate device testing on the assembly line and is
typically only used during device manufacturing.</p>
<p>Commands are given as strings (command + arguments) and the response is also a string. The
usage and format of the commands is dependent on the firmware on the LoWPAN device.</p>
<p>When finished sending manufacturing commands, call <code>fuchsia.lowpan.test.DeviceTest.reset()</code>
to return the device to normal behavior.</p>


#### Request {#FactoryDevice.SendMfgCommand_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code>string[2000]</code>
            </td>
        </tr></table>


#### Response {#FactoryDevice.SendMfgCommand_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[2000]</code>
            </td>
        </tr></table>

## FactoryDriver {#FactoryDriver}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=55)*

<p>Protocol representing a LoWPAN driver instance that can serve <code>FactoryDevice</code> instances.</p>
<p>Not to be confused with <code>FactoryDevice</code>.</p>
<p>This protocol is implemented by LoWPAN drivers and used by the LoWPAN service when
handling calls to <code>FactoryLookup.Lookup()</code>. It is registered with the service via
a call to <code>FactoryRegister.Register()</code>.</p>


### GetFactoryDevice {#FactoryDriver.GetFactoryDevice}

<p>Used to obtain a <code>FactoryDevice</code> protocol instance.</p>


#### Request {#FactoryDriver.GetFactoryDevice_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_factory</code></td>
            <td>
                <code>request&lt;<a class='link' href='#FactoryDevice'>FactoryDevice</a>&gt;</code>
            </td>
        </tr></table>



## FactoryLookup {#FactoryLookup}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=40)*

<p>Protocol for looking up the LoWPAN factory protocol for a LoWPAN interface.</p>
<p>This protocol is implemented by the LoWPAN service and used by client tools that need to issue
factory commands.</p>


### Lookup {#FactoryLookup.Lookup}

<p>Connects the the associated <code>FactoryDevice</code> API for the given LoWPAN interface name.</p>


#### Request {#FactoryLookup.Lookup_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr><tr>
            <td><code>device_factory</code></td>
            <td>
                <code>request&lt;<a class='link' href='#FactoryDevice'>FactoryDevice</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#FactoryLookup.Lookup_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FactoryLookup_Lookup_Result'>FactoryLookup_Lookup_Result</a></code>
            </td>
        </tr></table>

## FactoryRegister {#FactoryRegister}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=66)*

<p>Protocol for registering the factory instance of a LoWPAN driver with the LoWPAN service.</p>
<p>This protocol is implemented by the LoWPAN service and used by LoWPAN drivers.</p>


### Register {#FactoryRegister.Register}

<p>Registers the given LoWPAN device factory API with the LoWPAN Service
using the given interface name.</p>
<p>The provided <code>FactoryDriver</code> will be used to connect requests made via
<code>FactoryLookup.Lookup()</code> for <code>FactoryDevice</code>.</p>


#### Request {#FactoryRegister.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#InterfaceName'>InterfaceName</a></code>
            </td>
        </tr><tr>
            <td><code>driver</code></td>
            <td>
                <code><a class='link' href='#FactoryDriver'>FactoryDriver</a></code>
            </td>
        </tr></table>


#### Response {#FactoryRegister.Register_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FactoryRegister_Register_Result'>FactoryRegister_Register_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### FactoryLookup_Lookup_Response  {#FactoryLookup_Lookup_Response data-text="FactoryLookup_Lookup_Response"}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=45)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FactoryRegister_Register_Response  {#FactoryRegister_Register_Response data-text="FactoryRegister_Register_Response"}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=75)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### FactoryLookup_Lookup_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FactoryLookup_Lookup_Result data-text="FactoryLookup_Lookup_Result"}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FactoryLookup_Lookup_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FactoryLookup_Lookup_Response'>FactoryLookup_Lookup_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FactoryLookup_Lookup_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ServiceError'>ServiceError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FactoryRegister_Register_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FactoryRegister_Register_Result data-text="FactoryRegister_Register_Result"}
*Defined in [fuchsia.factory.lowpan/factory.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=75)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FactoryRegister_Register_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FactoryRegister_Register_Response'>FactoryRegister_Register_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FactoryRegister_Register_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ServiceError'>ServiceError</a></code>
            </td>
            <td>
</td>
        </tr></table>







## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InterfaceName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=8">InterfaceName</a></td>
            <td>
                <code>string</code></td>
            <td>
</td>
        </tr><tr id="ServiceError">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.factory.lowpan/factory.fidl;l=9">ServiceError</a></td>
            <td>
                <code>fuchsia.lowpan.device/ServiceError</code></td>
            <td>
</td>
        </tr></table>

