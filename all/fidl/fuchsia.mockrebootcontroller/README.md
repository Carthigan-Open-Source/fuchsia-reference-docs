[TOC]

# fuchsia.mockrebootcontroller


## **PROTOCOLS**

## MockRebootController {#MockRebootController}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/sampler/tests/fidl-for-test/mock_reboot_controller.test.fidl;l=13)*


### CrashRebootChannel {#fuchsia.mockrebootcontroller/MockRebootController.CrashRebootChannel}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_CrashRebootChannel_Result'>MockRebootController_CrashRebootChannel_Result</a></code>
            </td>
        </tr></table>

### TriggerReboot {#fuchsia.mockrebootcontroller/MockRebootController.TriggerReboot}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_TriggerReboot_Result'>MockRebootController_TriggerReboot_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### MockRebootController_CrashRebootChannel_Response {#MockRebootController_CrashRebootChannel_Response}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/sampler/tests/fidl-for-test/mock_reboot_controller.test.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### MockRebootController_TriggerReboot_Response {#MockRebootController_TriggerReboot_Response}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/sampler/tests/fidl-for-test/mock_reboot_controller.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### RebootError {#RebootError}
Type: <code>int32</code>

*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/sampler/tests/fidl-for-test/mock_reboot_controller.test.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RebootError.CLIENT_ERROR">
            <td><code>CLIENT_ERROR</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="RebootError.NO_CLIENT_SET">
            <td><code>NO_CLIENT_SET</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### MockRebootController_CrashRebootChannel_Result {#MockRebootController_CrashRebootChannel_Result}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/sampler/tests/fidl-for-test/mock_reboot_controller.test.fidl;l=15)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MockRebootController_CrashRebootChannel_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_CrashRebootChannel_Response'>MockRebootController_CrashRebootChannel_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="MockRebootController_CrashRebootChannel_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RebootError'>RebootError</a></code>
            </td>
            <td></td>
        </tr></table>

### MockRebootController_TriggerReboot_Result {#MockRebootController_TriggerReboot_Result}
*Defined in [fuchsia.mockrebootcontroller/mock_reboot_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/diagnostics/sampler/tests/fidl-for-test/mock_reboot_controller.test.fidl;l=14)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MockRebootController_TriggerReboot_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#MockRebootController_TriggerReboot_Response'>MockRebootController_TriggerReboot_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="MockRebootController_TriggerReboot_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#RebootError'>RebootError</a></code>
            </td>
            <td></td>
        </tr></table>







