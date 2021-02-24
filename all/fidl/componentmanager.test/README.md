[TOC]

# componentmanager.test


## **PROTOCOLS**

## TestOutcomeReport {#TestOutcomeReport}
*Defined in [componentmanager.test/componentmanager.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/utc-time/componentmanager.test.fidl;l=24)*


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
*Defined in [componentmanager.test/componentmanager.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/utc-time/componentmanager.test.fidl;l=19)*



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
*Defined in [componentmanager.test/componentmanager.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/utc-time/componentmanager.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SuccessOutcome.backstop">
            <td><code>backstop</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SuccessOutcome.current_time">
            <td><code>current_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### TestOutcome {#TestOutcome}
*Defined in [componentmanager.test/componentmanager.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/utc-time/componentmanager.test.fidl;l=9)*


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







