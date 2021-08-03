<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.feedback.internal



## **PROTOCOLS**

## CrashReportsDirectoryMigrator {#CrashReportsDirectoryMigrator}
*Defined in [fuchsia.feedback.internal/directory_migrator.internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/developer/forensics/feedback/fidl/directory_migrator.internal.fidl;l=38)*

<p>Protocol for getting handles to &quot;/data&quot; and &quot;/cache&quot; of crash_reports.cmx.</p>


### GetDirectories {#CrashReportsDirectoryMigrator.GetDirectories}



#### Request {#CrashReportsDirectoryMigrator.GetDirectories_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#CrashReportsDirectoryMigrator.GetDirectories_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr><tr>
            <td><code>cache_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr></table>

## DirectoryMigrator {#DirectoryMigrator}
*Defined in [fuchsia.feedback.internal/directory_migrator.internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/developer/forensics/feedback/fidl/directory_migrator.internal.fidl;l=23)*

<p>Protocol a Feedback protocol can compose so the serving component can expose handles to its
&quot;/data&quot; and &quot;/cache&quot; for the explicit purpose of migrating data. The returned handles will have
read and write access on the directory and are created by the Feedback component implementing
one of the below protocols.</p>
<p>If &quot;/data&quot; or &quot;/cache&quot; cannot be opened, a nulled handle will be returned.</p>
<p>The component receiving the handles is responsible for deleting data after it has been
successfully migrated.</p>
<p>Note: This protocol exists solely for the purpose of combining Feedback's components into a
single component and isn't served by any component. The below protocols offer discoverable
interfaces for each of the Feedback components. This should not be used for any other purposes
and will be deleted after the merge has completed.</p>


### GetDirectories {#DirectoryMigrator.GetDirectories}



#### Request {#DirectoryMigrator.GetDirectories_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DirectoryMigrator.GetDirectories_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr><tr>
            <td><code>cache_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr></table>

## FeedbackDataDirectoryMigrator {#FeedbackDataDirectoryMigrator}
*Defined in [fuchsia.feedback.internal/directory_migrator.internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/developer/forensics/feedback/fidl/directory_migrator.internal.fidl;l=32)*

<p>Protocol for getting handles to &quot;/data&quot; and &quot;/cache&quot; of feedback_data.cmx.</p>


### GetDirectories {#FeedbackDataDirectoryMigrator.GetDirectories}



#### Request {#FeedbackDataDirectoryMigrator.GetDirectories_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#FeedbackDataDirectoryMigrator.GetDirectories_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr><tr>
            <td><code>cache_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr></table>

## LastRebootDirectoryMigrator {#LastRebootDirectoryMigrator}
*Defined in [fuchsia.feedback.internal/directory_migrator.internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/developer/forensics/feedback/fidl/directory_migrator.internal.fidl;l=44)*

<p>Protocol for getting handles to &quot;/data&quot; and &quot;/cache&quot; of last_reboot.cm.</p>


### GetDirectories {#LastRebootDirectoryMigrator.GetDirectories}



#### Request {#LastRebootDirectoryMigrator.GetDirectories_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#LastRebootDirectoryMigrator.GetDirectories_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr><tr>
            <td><code>cache_dir</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**













