<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.testing.deadline





## **STRUCTS**

### DeadlineId  {#DeadlineId data-text="DeadlineId"}
*Defined in [fuchsia.testing.deadline/deadline.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/named-timer/deadline.fidl;l=9)*

<p>An identifier for a specific deadline.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeadlineId.component_id">
            <td><code>component_id</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>A string indicating which component registered a deadline.</p>

</td>
            <td>No default</td>
        </tr><tr id="DeadlineId.code">
            <td><code>code</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>A string indicating the specific deadline reached.</p>

</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="IDENTIFIER_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fake-clock/named-timer/deadline.fidl;l=6">IDENTIFIER_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



