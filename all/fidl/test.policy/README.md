<link rel="stylesheet" href="../style.css" />

[TOC]

# test.policy



## **PROTOCOLS**

## Access {#Access}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/security_policy/capability_allowlist/policy.test.fidl;l=23)*



### AccessRestrictedDirectory {#Access.AccessRestrictedDirectory}



#### Request {#Access.AccessRestrictedDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Access.AccessRestrictedDirectory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### AccessRestrictedProtocol {#Access.AccessRestrictedProtocol}



#### Request {#Access.AccessRestrictedProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Access.AccessRestrictedProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### AccessUnrestrictedDirectory {#Access.AccessUnrestrictedDirectory}



#### Request {#Access.AccessUnrestrictedDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Access.AccessUnrestrictedDirectory_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### AccessUnrestrictedProtocol {#Access.AccessUnrestrictedProtocol}



#### Request {#Access.AccessUnrestrictedProtocol_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Access.AccessUnrestrictedProtocol_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## ExitController {#ExitController}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/security_policy/main_process_critical/policy.test.fidl;l=7)*



### Exit {#ExitController.Exit}



#### Request {#ExitController.Exit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## ProtectedOperations {#ProtectedOperations}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/security_policy/ambient_mark_vmo_exec/policy.test.fidl;l=9)*



### AmbientReplaceAsExecutable {#ProtectedOperations.AmbientReplaceAsExecutable}



#### Request {#ProtectedOperations.AmbientReplaceAsExecutable_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#ProtectedOperations.AmbientReplaceAsExecutable_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProtectedOperations_AmbientReplaceAsExecutable_Result'>ProtectedOperations_AmbientReplaceAsExecutable_Result</a></code>
            </td>
        </tr></table>

## Restricted {#Restricted}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/security_policy/capability_allowlist/policy.test.fidl;l=7)*



### GetRestricted {#Restricted.GetRestricted}



#### Request {#Restricted.GetRestricted_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Restricted.GetRestricted_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## Unrestricted {#Unrestricted}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/security_policy/capability_allowlist/policy.test.fidl;l=15)*



### GetUnrestricted {#Unrestricted.GetUnrestricted}



#### Request {#Unrestricted.GetUnrestricted_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Unrestricted.GetUnrestricted_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**

### ProtectedOperations_AmbientReplaceAsExecutable_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProtectedOperations_AmbientReplaceAsExecutable_Response data-text="ProtectedOperations_AmbientReplaceAsExecutable_Response"}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/security_policy/ambient_mark_vmo_exec/policy.test.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProtectedOperations_AmbientReplaceAsExecutable_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### ProtectedOperations_AmbientReplaceAsExecutable_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ProtectedOperations_AmbientReplaceAsExecutable_Result data-text="ProtectedOperations_AmbientReplaceAsExecutable_Result"}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/tests/security_policy/ambient_mark_vmo_exec/policy.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProtectedOperations_AmbientReplaceAsExecutable_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProtectedOperations_AmbientReplaceAsExecutable_Response'>ProtectedOperations_AmbientReplaceAsExecutable_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProtectedOperations_AmbientReplaceAsExecutable_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>







