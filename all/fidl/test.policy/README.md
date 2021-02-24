[TOC]

# test.policy


## **PROTOCOLS**

## Access {#Access}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/security_policy/capability_allowlist/policy.test.fidl;l=20)*


### AccessRestrictedDirectory {#test.policy/Access.AccessRestrictedDirectory}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### AccessRestrictedProtocol {#test.policy/Access.AccessRestrictedProtocol}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### AccessUnrestrictedDirectory {#test.policy/Access.AccessUnrestrictedDirectory}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### AccessUnrestrictedProtocol {#test.policy/Access.AccessUnrestrictedProtocol}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## ExitController {#ExitController}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/security_policy/main_process_critical/policy.test.fidl;l=8)*


### Exit {#test.policy/ExitController.Exit}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## ProtectedOperations {#ProtectedOperations}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/security_policy/ambient_mark_vmo_exec/policy.test.fidl;l=10)*


### AmbientReplaceAsExecutable {#test.policy/ProtectedOperations.AmbientReplaceAsExecutable}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ProtectedOperations_AmbientReplaceAsExecutable_Result'>ProtectedOperations_AmbientReplaceAsExecutable_Result</a></code>
            </td>
        </tr></table>

## Restricted {#Restricted}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/security_policy/capability_allowlist/policy.test.fidl;l=8)*


### GetRestricted {#test.policy/Restricted.GetRestricted}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

## Unrestricted {#Unrestricted}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/security_policy/capability_allowlist/policy.test.fidl;l=14)*


### GetUnrestricted {#test.policy/Unrestricted.GetUnrestricted}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**

### ProtectedOperations_AmbientReplaceAsExecutable_Response {#ProtectedOperations_AmbientReplaceAsExecutable_Response}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/security_policy/ambient_mark_vmo_exec/policy.test.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProtectedOperations_AmbientReplaceAsExecutable_Response.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### ProtectedOperations_AmbientReplaceAsExecutable_Result {#ProtectedOperations_AmbientReplaceAsExecutable_Result}
*Defined in [test.policy/policy.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/tests/security_policy/ambient_mark_vmo_exec/policy.test.fidl;l=13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ProtectedOperations_AmbientReplaceAsExecutable_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ProtectedOperations_AmbientReplaceAsExecutable_Response'>ProtectedOperations_AmbientReplaceAsExecutable_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="ProtectedOperations_AmbientReplaceAsExecutable_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







