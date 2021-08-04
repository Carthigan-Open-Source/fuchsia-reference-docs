<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.migration



## **PROTOCOLS**

## CastProvider {#CastProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=28)*



### Get {#CastProvider.Get}



#### Request {#CastProvider.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#CastProvider.Processed}



#### Request {#CastProvider.Processed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## DisplayProvider {#DisplayProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=33)*



### Get {#DisplayProvider.Get}



#### Request {#DisplayProvider.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#DisplayProvider.Processed}



#### Request {#DisplayProvider.Processed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## KronkProvider {#KronkProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=38)*



### Get {#KronkProvider.Get}



#### Request {#KronkProvider.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#KronkProvider.Processed}



#### Request {#KronkProvider.Processed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## ProductPolicyProvider {#ProductPolicyProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=48)*



### Get {#ProductPolicyProvider.Get}



#### Request {#ProductPolicyProvider.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#ProductPolicyProvider.Processed}



#### Request {#ProductPolicyProvider.Processed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Provider {#Provider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=20)*



### Get {#Provider.Get}



#### Request {#Provider.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#Provider.Processed}



#### Request {#Provider.Processed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## State {#State}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=54)*

<p>Protocol to watch for changes when a migration of system data is started.</p>


### Watch {#State.Watch}

<p>Hanging get. Will return immediatedly on first call per connection
and then on change after that.</p>


#### Request {#State.Watch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#State.Watch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#MigrationState'>MigrationState</a></code>
            </td>
        </tr></table>

## UltrasoundProvider {#UltrasoundProvider}
*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=43)*



### Get {#UltrasoundProvider.Get}



#### Request {#UltrasoundProvider.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#UltrasoundProvider.Processed}



#### Request {#UltrasoundProvider.Processed_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**



## **ENUMS**

### MigrationStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MigrationStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MigrationStatus.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="MigrationStatus.IN_PROGRESS">
            <td><code>IN_PROGRESS</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="MigrationStatus.COMPLETE">
            <td><code>COMPLETE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="MigrationStatus.ENCOUNTERED_ERROR">
            <td><code>ENCOUNTERED_ERROR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### MigrationState  {#MigrationState data-text="MigrationState"}


*Defined in [fuchsia.migration/migration.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.migration/migration.fidl;l=15)*

<p>Table for state of migration operations.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MigrationState.status">
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#MigrationStatus'>MigrationStatus</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MigrationState.progress_percentage">
            <td>2</td>
            <td><code>progress_percentage</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
        </tr></table>









