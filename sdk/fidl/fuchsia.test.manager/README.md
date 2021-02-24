[TOC]

# fuchsia.test.manager


## **PROTOCOLS**

## Harness {#Harness}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=60)*

<p>Launches a test that implements the <code>fuchsia.test.Suite</code> protocol
(either directly or via a runner adapter). The test must be a
v2 component test.</p>
<p>Designed to be used by run_test_suite to execute v2 tests.</p>
<p>If test suite doesn't expose <code>fuchsia.test.Suite</code> protocol, this
call will suceed but call on suite protocol will fail with <code>PEER_CLOSED</code> error.</p>

### LaunchSuite {#fuchsia.test.manager/Harness.LaunchSuite}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>test_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LaunchOptions'>LaunchOptions</a></code>
            </td>
        </tr><tr>
            <td><code>suite</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.test/'>fuchsia.test</a>/<a class='link' href='../fuchsia.test/#Suite'>Suite</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#SuiteController'>SuiteController</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Harness_LaunchSuite_Result'>Harness_LaunchSuite_Result</a></code>
            </td>
        </tr></table>

## SuiteController {#SuiteController}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=46)*

<p>Controller for running suite. Suite would be destroyed when client end of this protocol is closed.</p>

### Kill {#fuchsia.test.manager/SuiteController.Kill}

<p>Destroys running suite.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### Harness_LaunchSuite_Response {#Harness_LaunchSuite_Response}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=62)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### LaunchError {#LaunchError}
Type: <code>uint32</code>

*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=27)*

<p>Error for <code>LaunchSuite</code> call.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LaunchError.RESOURCE_UNAVAILABLE">
            <td><code>RESOURCE_UNAVAILABLE</code></td>
            <td><code>1</code></td>
            <td><p>There were insufficient resources to perform the operation.</p>
</td>
        </tr><tr id="LaunchError.INSTANCE_CANNOT_RESOLVE">
            <td><code>INSTANCE_CANNOT_RESOLVE</code></td>
            <td><code>2</code></td>
            <td><p>Cannot resolve <code>test_url</code>.</p>
</td>
        </tr><tr id="LaunchError.INVALID_ARGS">
            <td><code>INVALID_ARGS</code></td>
            <td><code>3</code></td>
            <td><p>Invalid argument(s) passed.</p>
</td>
        </tr><tr id="LaunchError.FAILED_TO_CONNECT_TO_TEST_SUITE">
            <td><code>FAILED_TO_CONNECT_TO_TEST_SUITE</code></td>
            <td><code>4</code></td>
            <td><p>Failed to connect to the <code>fuchsia.test.TestSuite</code> that the test should
expose.</p>
</td>
        </tr><tr id="LaunchError.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>5</code></td>
            <td><p>Some internal error occured. Something wrong with test manager setup. Check logs and report bug.</p>
</td>
        </tr></table>



## **TABLES**

### LaunchOptions {#LaunchOptions}


*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=21)*

<p>Options to run particular test suite.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="LaunchOptions.logs_iterator">
            <td>1</td>
            <td><code>logs_iterator</code></td>
            <td>
                <code><a class='link' href='#LogsIterator'>LogsIterator</a></code>
            </td>
            <td><p>Isolated logs from the test component will be streamed through this iterator.</p>
</td>
        </tr></table>



## **UNIONS**

### Harness_LaunchSuite_Result {#Harness_LaunchSuite_Result}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=62)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Harness_LaunchSuite_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Harness_LaunchSuite_Response'>Harness_LaunchSuite_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Harness_LaunchSuite_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#LaunchError'>LaunchError</a></code>
            </td>
            <td></td>
        </tr></table>

### LogsIterator {#LogsIterator}
*Defined in [fuchsia.test.manager/test_manager.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.test.manager/test_manager.fidl;l=13)*

<p>Holds the server end of an iterator over the isolated logs of a test.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LogsIterator.archive">
            <td><code>archive</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.developer.remotecontrol/'>fuchsia.developer.remotecontrol</a>/<a class='link' href='../fuchsia.developer.remotecontrol/#ArchiveIterator'>ArchiveIterator</a>&gt;</code>
            </td>
            <td><p>Server end of the iterator, when this protocol is used by host-side clients.</p>
</td>
        </tr><tr id="LogsIterator.batch">
            <td><code>batch</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#BatchIterator'>BatchIterator</a>&gt;</code>
            </td>
            <td><p>Server end of the iterator, when this protocol is used by Fuchsia clients.</p>
</td>
        </tr></table>







