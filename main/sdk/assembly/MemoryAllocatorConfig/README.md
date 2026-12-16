# MemoryAllocatorConfig

Standard library memory allocator configuration options.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="scudo_options">
            <td><code>scudo_options</code></td>
            <td><code>object</code></td>
            <td>Runtime configuration for Scudo heap allocation. \[See Scudo flags
documentation](https://cs.opensource.google/fuchsia/fuchsia/+/main:third_party/scudo/src/flags.inc)
for details. It is shadowed by `SCUDO_OPTIONS` environ variable from the component
manifest.</td>
            <td></td>
        </tr>
</table>
