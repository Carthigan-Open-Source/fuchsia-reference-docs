[TOC]

# fuchsia.feedback.testing


## **PROTOCOLS**

## FakeCrashReporterQuerier {#FakeCrashReporterQuerier}
*Defined in [fuchsia.feedback.testing/query.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/developer/forensics/testing/fakes/query.test.fidl;l=10)*

<p>FakeCrashReporterQuerier provides a way to query a fake crash reporter component to ensure that
crash reports are being filed as expected.</p>

### WatchFile {#fuchsia.feedback.testing/FakeCrashReporterQuerier.WatchFile}

<p>Returns the number of reports that have been filed with the fake crash reporter ever.</p>
<p>This method follows the hanging-get pattern and won't return a value until the number of
reports filed since the last call has changed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num_filed</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**













