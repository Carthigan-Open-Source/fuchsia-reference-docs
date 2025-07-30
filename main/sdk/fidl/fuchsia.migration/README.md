<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.migration

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## CastProvider {#CastProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=30)*


### Get {#CastProvider.Get}




#### Request {#CastProvider.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


### Processed {#CastProvider.Processed}




#### Request {#CastProvider.Processed_Request}

&lt;EMPTY&gt;


## DisplayProvider {#DisplayProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=35)*


### Get {#DisplayProvider.Get}




#### Request {#DisplayProvider.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


### Processed {#DisplayProvider.Processed}




#### Request {#DisplayProvider.Processed_Request}

&lt;EMPTY&gt;


## FxfsProvisioner {#FxfsProvisioner}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=67)*
<p>Protocol to provision Fxfs partition.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Provision {#FxfsProvisioner.Provision}




#### Request {#FxfsProvisioner.Provision_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>partition_manager</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


#### Response {#FxfsProvisioner.Provision_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#FxfsProvisioner_Provision_Result'>FxfsProvisioner_Provision_Result</a></code>
            </td>
        </tr>
</table>

## KronkProvider {#KronkProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=40)*


### Get {#KronkProvider.Get}




#### Request {#KronkProvider.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


### Processed {#KronkProvider.Processed}




#### Request {#KronkProvider.Processed_Request}

&lt;EMPTY&gt;


## ProductPolicyProvider {#ProductPolicyProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=50)*


### Get {#ProductPolicyProvider.Get}




#### Request {#ProductPolicyProvider.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


### Processed {#ProductPolicyProvider.Processed}




#### Request {#ProductPolicyProvider.Processed_Request}

&lt;EMPTY&gt;


## Provider {#Provider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=22)*


### Get {#Provider.Get}




#### Request {#Provider.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


### Processed {#Provider.Processed}




#### Request {#Provider.Processed_Request}

&lt;EMPTY&gt;


## State {#State}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=56)*
<p>Protocol to watch for changes when a migration of system data is started.</p>


### Watch {#State.Watch}

<p>Hanging get. Will return immediatedly on first call per connection
and then on change after that.</p>



#### Request {#State.Watch_Request}

&lt;EMPTY&gt;


#### Response {#State.Watch_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#MigrationState'>MigrationState</a></code>
            </td>
        </tr>
</table>

## UltrasoundProvider {#UltrasoundProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=45)*


### Get {#UltrasoundProvider.Get}




#### Request {#UltrasoundProvider.Get_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>dir</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>


### Processed {#UltrasoundProvider.Processed}




#### Request {#UltrasoundProvider.Processed_Request}

&lt;EMPTY&gt;



## **STRUCTS**

### FxfsProvisioner_Provision_Response  {#FxfsProvisioner_Provision_Response data-text="FxfsProvisioner_Provision_Response"}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=72)*

&lt;EMPTY&gt;


## **ENUMS**

### MigrationStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#MigrationStatus data-text="MigrationStatus"}
Type: <code>uint32</code>

*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=9)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="MigrationStatus.UNKNOWN">
<td><h3 id="MigrationStatus.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="MigrationStatus.IN_PROGRESS">
<td><h3 id="MigrationStatus.IN_PROGRESS" class="add-link hide-from-toc">IN_PROGRESS</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="MigrationStatus.COMPLETE">
<td><h3 id="MigrationStatus.COMPLETE" class="add-link hide-from-toc">COMPLETE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="MigrationStatus.ENCOUNTERED_ERROR">
<td><h3 id="MigrationStatus.ENCOUNTERED_ERROR" class="add-link hide-from-toc">ENCOUNTERED_ERROR</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### MigrationState  {#MigrationState data-text="MigrationState"}


*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=17)*
<p>Table for state of migration operations.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MigrationState.status">
<td><h3 id="MigrationState.status" class="add-link hide-from-toc">1</h3></td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#MigrationStatus'>MigrationStatus</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="MigrationState.progress_percentage">
<td><h3 id="MigrationState.progress_percentage" class="add-link hide-from-toc">2</h3></td>
            <td><code>progress_percentage</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### FxfsProvisioner_Provision_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#FxfsProvisioner_Provision_Result data-text="FxfsProvisioner_Provision_Result"}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=72)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="FxfsProvisioner_Provision_Result.response">
<td><h3 id="FxfsProvisioner_Provision_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FxfsProvisioner_Provision_Response'>FxfsProvisioner_Provision_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FxfsProvisioner_Provision_Result.err">
<td><h3 id="FxfsProvisioner_Provision_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="FxfsProvisioner_Provision_Result.framework_err">
<td><h3 id="FxfsProvisioner_Provision_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



