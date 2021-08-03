<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.elf.test



## **PROTOCOLS**

## Context {#Context}
*Defined in [fuchsia.elf.test/context.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/src/elf_runner/tests/environ/fidl/context.test.fidl;l=10)*



### GetEnviron {#Context.GetEnviron}

<p>Returns the environment set for this component.</p>


#### Request {#Context.GetEnviron_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Context.GetEnviron_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>environ</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>



## **STRUCTS**











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ENV_VARS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/src/elf_runner/tests/environ/fidl/context.test.fidl;l=6">MAX_ENV_VARS</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>int32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VAR_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/src/elf_runner/tests/environ/fidl/context.test.fidl;l=7">MAX_VAR_LEN</a></td>
            <td>
                    <code>132</code>
                </td>
                <td><code>int32</code></td>
            <td>
</td>
        </tr>
    
</table>



