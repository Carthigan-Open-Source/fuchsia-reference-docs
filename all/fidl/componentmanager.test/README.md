[TOC]

# componentmanager.test


## **PROTOCOLS**

## TestOutcomeReport {#TestOutcomeReport}
*Defined in [componentmanager.test/componentmanager.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/utc-time/componentmanager.test.fidl#21)*


### Report {#componentmanager.test/TestOutcomeReport.Report}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>outcome</code></td>
            <td>
                <code><a class='link' href='#TestOutcome'>TestOutcome</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### FailedOutcome {#FailedOutcome}
*Defined in [componentmanager.test/componentmanager.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/utc-time/componentmanager.test.fidl#16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FailedOutcome.message">
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuccessOutcome {#SuccessOutcome}
*Defined in [componentmanager.test/componentmanager.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/utc-time/componentmanager.test.fidl#12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuccessOutcome.backstop_nanos">
            <td><code>backstop_nanos</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### TestOutcome {#TestOutcome}
*Defined in [componentmanager.test/componentmanager.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/sys/component_manager/tests/utc-time/componentmanager.test.fidl#7)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TestOutcome.success">
            <td><code>success</code></td>
            <td>
                <code><a class='link' href='#SuccessOutcome'>SuccessOutcome</a></code>
            </td>
            <td></td>
        </tr><tr id="TestOutcome.failed">
            <td><code>failed</code></td>
            <td>
                <code><a class='link' href='#FailedOutcome'>FailedOutcome</a></code>
            </td>
            <td></td>
        </tr></table>







