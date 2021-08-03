<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.samplertestcontroller



## **PROTOCOLS**

## SamplerTestController {#SamplerTestController}
*Defined in [fuchsia.samplertestcontroller/sampler_test_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/sampler_test_controller.test.fidl;l=11)*



### IncrementInt {#SamplerTestController.IncrementInt}



#### Request {#SamplerTestController.IncrementInt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>property_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



### WaitForSample {#SamplerTestController.WaitForSample}



#### Request {#SamplerTestController.WaitForSample_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SamplerTestController.WaitForSample_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SamplerTestController_WaitForSample_Result'>SamplerTestController_WaitForSample_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### SamplerTestController_WaitForSample_Response  {#SamplerTestController_WaitForSample_Response data-text="SamplerTestController_WaitForSample_Response"}
*Defined in [fuchsia.samplertestcontroller/sampler_test_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/sampler_test_controller.test.fidl;l=15)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### SamplingError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SamplingError}
Type: <code>int32</code>

*Defined in [fuchsia.samplertestcontroller/sampler_test_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/sampler_test_controller.test.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SamplingError.MULTIPLE_SAMPLE_CALLBACKS_ERROR">
            <td><code>MULTIPLE_SAMPLE_CALLBACKS_ERROR</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### SamplerTestController_WaitForSample_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#SamplerTestController_WaitForSample_Result data-text="SamplerTestController_WaitForSample_Result"}
*Defined in [fuchsia.samplertestcontroller/sampler_test_controller.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/sampler/tests/fidl/sampler_test_controller.test.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SamplerTestController_WaitForSample_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SamplerTestController_WaitForSample_Response'>SamplerTestController_WaitForSample_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="SamplerTestController_WaitForSample_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SamplingError'>SamplingError</a></code>
            </td>
            <td>
</td>
        </tr></table>







