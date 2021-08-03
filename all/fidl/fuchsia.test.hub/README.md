<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.test.hub



## **PROTOCOLS**

## HubReport {#HubReport}
*Defined in [fuchsia.test.hub/hub.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/fidl/hub.fidl;l=15)*

<p>A protocol used in testing by a component instance to propagate its view of
hub directory to the integration test.</p>


### ListDirectory {#HubReport.ListDirectory}

<p>Returns a list of the entiries within the directories specified by the
provided path.</p>


#### Request {#HubReport.ListDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;string&gt;[100]</code>
            </td>
        </tr></table>


#### Response {#HubReport.ListDirectory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ReportFileContent {#HubReport.ReportFileContent}

<p>Returns the content of the file specified by the provided path.</p>


#### Request {#HubReport.ReportFileContent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>content</code></td>
            <td>
                <code>string[8192]</code>
            </td>
        </tr></table>


#### Response {#HubReport.ReportFileContent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NUM_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/fidl/hub.fidl;l=10">MAX_NUM_ENTRIES</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of entries to report within a directory in tests.
This capacity is currently set somewhat arbitrarily.</p>

</td>
        </tr>
    
</table>



