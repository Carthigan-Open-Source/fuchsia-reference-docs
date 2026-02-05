<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.scheduler

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 20</span></div>


## **PROTOCOLS**

## RoleManager {#RoleManager}
*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=54)*
<p>Allows callers to modify the runtime profiles of zircon objects.</p>


### GetProfileForRole {#RoleManager.GetProfileForRole}

<p>Returns a profile handle for the requested role.</p>
<ul>
<li>request <code>target</code> is the type of profile to retrieve.</li>
<li>request <code>role</code> is the name of the role to retrieve.</li>
<li>request <code>input_parameters</code> is a vector of key/value pairs used to
distinguish between multiple variants of the same role.</li>
</ul>
<ul>
<li>response <code>profile</code> is the handle to the requested profile.</li>
<li>response <code>output_parameters</code> is a vector of key/value pairs that
roles can be configured to emit.</li>
</ul>
<ul>
<li>error a zx_status value indicating success or failure.</li>
</ul>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#RoleManager.GetProfileForRole_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RoleManagerGetProfileForRoleRequest'>RoleManagerGetProfileForRoleRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#RoleManager.GetProfileForRole_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RoleManager_GetProfileForRole_Result'>RoleManager_GetProfileForRole_Result</a></code>
            </td>
        </tr>
</table>

### SetRole {#RoleManager.SetRole}

<p>Sets the given object's performance parameters based on the requested
role. The exact parameters of the role are system dependent and may
vary based on device-specific tuning and/or runtime system goals.</p>
<ul>
<li>request <code>target</code> is a handle to a zircon object to which a profile
can be applied.</li>
<li>request <code>role</code> is the name of the role to apply to the target.</li>
<li>request <code>input_parameters</code> is a vector of key/value pairs used to
distinguish between multiple variants of the same role.</li>
</ul>
<ul>
<li>response <code>output_parameters</code> is a vector of key/value pairs that
roles can be configured to emit.</li>
</ul>
<ul>
<li>error a zx_status value indicating success or failure.</li>
</ul>



#### Request {#RoleManager.SetRole_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RoleManagerSetRoleRequest'>RoleManagerSetRoleRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#RoleManager.SetRole_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#RoleManager_SetRole_Result'>RoleManager_SetRole_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Parameter  {#Parameter data-text="Parameter"}
*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=22)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Parameter.key">
            <td><code>key</code></td>
            <td>
                <code>string:512</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Parameter.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#ParameterValue'>ParameterValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RoleName  {#RoleName data-text="RoleName"}
*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=32)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RoleName.role">
            <td><code>role</code></td>
            <td>
                <code>string:2048</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### RoleType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RoleType data-text="RoleType"}
Type: <code>uint32</code>

*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=44)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RoleType.TASK">
<td><h3 id="RoleType.TASK" class="add-link hide-from-toc">TASK</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="RoleType.MEMORY">
<td><h3 id="RoleType.MEMORY" class="add-link hide-from-toc">MEMORY</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### RoleManagerGetProfileForRoleRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RoleManagerGetProfileForRoleRequest data-text="RoleManagerGetProfileForRoleRequest"}


*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=86)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleManagerGetProfileForRoleRequest.target">
<td><h3 id="RoleManagerGetProfileForRoleRequest.target" class="add-link hide-from-toc">1</h3></td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#RoleType'>RoleType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManagerGetProfileForRoleRequest.role">
<td><h3 id="RoleManagerGetProfileForRoleRequest.role" class="add-link hide-from-toc">2</h3></td>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#RoleName'>RoleName</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManagerGetProfileForRoleRequest.input_parameters">
<td><h3 id="RoleManagerGetProfileForRoleRequest.input_parameters" class="add-link hide-from-toc">3</h3></td>
            <td><code>input_parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Parameter'>Parameter</a>&gt;:512</code>
            </td>
            <td></td>
        </tr>
</table>

### RoleManagerSetRoleRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RoleManagerSetRoleRequest data-text="RoleManagerSetRoleRequest"}


*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=67)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleManagerSetRoleRequest.target">
<td><h3 id="RoleManagerSetRoleRequest.target" class="add-link hide-from-toc">1</h3></td>
            <td><code>target</code></td>
            <td>
                <code><a class='link' href='#RoleTarget'>RoleTarget</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManagerSetRoleRequest.role">
<td><h3 id="RoleManagerSetRoleRequest.role" class="add-link hide-from-toc">2</h3></td>
            <td><code>role</code></td>
            <td>
                <code><a class='link' href='#RoleName'>RoleName</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManagerSetRoleRequest.input_parameters">
<td><h3 id="RoleManagerSetRoleRequest.input_parameters" class="add-link hide-from-toc">3</h3></td>
            <td><code>input_parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Parameter'>Parameter</a>&gt;:512</code>
            </td>
            <td></td>
        </tr>
</table>

### RoleManager_GetProfileForRole_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RoleManager_GetProfileForRole_Response data-text="RoleManager_GetProfileForRole_Response"}


*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=90)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleManager_GetProfileForRole_Response.profile">
<td><h3 id="RoleManager_GetProfileForRole_Response.profile" class="add-link hide-from-toc">1</h3></td>
            <td><code>profile</code></td>
            <td>
                <code>handle&lt;profile&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManager_GetProfileForRole_Response.output_parameters">
<td><h3 id="RoleManager_GetProfileForRole_Response.output_parameters" class="add-link hide-from-toc">2</h3></td>
            <td><code>output_parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Parameter'>Parameter</a>&gt;:512</code>
            </td>
            <td></td>
        </tr>
</table>

### RoleManager_SetRole_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RoleManager_SetRole_Response data-text="RoleManager_SetRole_Response"}


*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=71)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleManager_SetRole_Response.output_parameters">
<td><h3 id="RoleManager_SetRole_Response.output_parameters" class="add-link hide-from-toc">1</h3></td>
            <td><code>output_parameters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Parameter'>Parameter</a>&gt;:512</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### ParameterValue [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ParameterValue data-text="ParameterValue"}
*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=15)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ParameterValue.float_value">
<td><h3 id="ParameterValue.float_value" class="add-link hide-from-toc">1</h3></td>
            <td><code>float_value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ParameterValue.int_value">
<td><h3 id="ParameterValue.int_value" class="add-link hide-from-toc">2</h3></td>
            <td><code>int_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ParameterValue.string_value">
<td><h3 id="ParameterValue.string_value" class="add-link hide-from-toc">3</h3></td>
            <td><code>string_value</code></td>
            <td>
                <code>string:2048</code>
            </td>
            <td></td>
        </tr>
</table>

### RoleManager_GetProfileForRole_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RoleManager_GetProfileForRole_Result data-text="RoleManager_GetProfileForRole_Result"}
*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=90)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleManager_GetProfileForRole_Result.response">
<td><h3 id="RoleManager_GetProfileForRole_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RoleManager_GetProfileForRole_Response'>RoleManager_GetProfileForRole_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManager_GetProfileForRole_Result.err">
<td><h3 id="RoleManager_GetProfileForRole_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManager_GetProfileForRole_Result.framework_err">
<td><h3 id="RoleManager_GetProfileForRole_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RoleManager_SetRole_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RoleManager_SetRole_Result data-text="RoleManager_SetRole_Result"}
*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=71)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleManager_SetRole_Result.response">
<td><h3 id="RoleManager_SetRole_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RoleManager_SetRole_Response'>RoleManager_SetRole_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManager_SetRole_Result.err">
<td><h3 id="RoleManager_SetRole_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleManager_SetRole_Result.framework_err">
<td><h3 id="RoleManager_SetRole_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### RoleTarget [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RoleTarget data-text="RoleTarget"}
*Defined in [fuchsia.scheduler/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=38)*
<p>A Zircon object to which a profile can be applied.
Currently, only threads and vmars are supported.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="RoleTarget.thread">
<td><h3 id="RoleTarget.thread" class="add-link hide-from-toc">1</h3></td>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="RoleTarget.vmar">
<td><h3 id="RoleTarget.vmar" class="add-link hide-from-toc">2</h3></td>
            <td><code>vmar</code></td>
            <td>
                <code>handle&lt;vmar&gt;</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=9">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_PARAMETER_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=12">MAX_PARAMETER_COUNT</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_PARAMETER_KEY_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=10">MAX_PARAMETER_KEY_LENGTH</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_PARAMETER_VALUE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.scheduler/role.fidl;l=11">MAX_PARAMETER_VALUE_LENGTH</a></td>
                <td>
                    <code>2048</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
</table>
