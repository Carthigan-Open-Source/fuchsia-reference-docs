<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.mockrebootcontroller



## **PROTOCOLS**

## MockRebootController {#MockRebootController}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/mock_reboot_controller.test.fidl;l=12)*



### CrashRebootChannel {#MockRebootController.CrashRebootChannel}



#### Request {#MockRebootController.CrashRebootChannel_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MockRebootController.CrashRebootChannel_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_CrashRebootChannel_Result'>MockRebootController_CrashRebootChannel_Result</a></code>
            </td>
        </tr></table>

### TriggerReboot {#MockRebootController.TriggerReboot}



#### Request {#MockRebootController.TriggerReboot_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MockRebootController.TriggerReboot_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_TriggerReboot_Result'>MockRebootController_TriggerReboot_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### MockRebootController_CrashRebootChannel_Response  {#MockRebootController_CrashRebootChannel_Response data-text="MockRebootController_CrashRebootChannel_Response"}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/mock_reboot_controller.test.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### MockRebootController_TriggerReboot_Response  {#MockRebootController_TriggerReboot_Response data-text="MockRebootController_TriggerReboot_Response"}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/mock_reboot_controller.test.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### RebootError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RebootError}
Type: <code>int32</code>

*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/mock_reboot_controller.test.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RebootError.CLIENT_ERROR">
            <td><code>CLIENT_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="RebootError.NO_CLIENT_SET">
            <td><code>NO_CLIENT_SET</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### MockRebootController_CrashRebootChannel_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MockRebootController_CrashRebootChannel_Result data-text="MockRebootController_CrashRebootChannel_Result"}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/mock_reboot_controller.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MockRebootController_CrashRebootChannel_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_CrashRebootChannel_Response'>MockRebootController_CrashRebootChannel_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MockRebootController_CrashRebootChannel_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RebootError'>RebootError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### MockRebootController_TriggerReboot_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MockRebootController_TriggerReboot_Result data-text="MockRebootController_TriggerReboot_Result"}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/mock_reboot_controller.test.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MockRebootController_TriggerReboot_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_TriggerReboot_Response'>MockRebootController_TriggerReboot_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MockRebootController_TriggerReboot_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RebootError'>RebootError</a></code>
            </td>
            <td>
</td>
        </tr></table>







