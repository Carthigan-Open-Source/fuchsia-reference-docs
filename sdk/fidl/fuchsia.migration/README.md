[TOC]

# fuchsia.migration


## **PROTOCOLS**

## CastProvider {#CastProvider}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#27)*


### Get {#fuchsia.migration/CastProvider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#fuchsia.migration/CastProvider.Processed}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## DisplayProvider {#DisplayProvider}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#32)*


### Get {#fuchsia.migration/DisplayProvider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#fuchsia.migration/DisplayProvider.Processed}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## KronkProvider {#KronkProvider}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#37)*


### Get {#fuchsia.migration/KronkProvider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#fuchsia.migration/KronkProvider.Processed}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Provider {#Provider}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#21)*


### Get {#fuchsia.migration/Provider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#fuchsia.migration/Provider.Processed}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## State {#State}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#58)*

<p>Protocol to watch for changes when a migration of system data is started.</p>

### Watch {#fuchsia.migration/State.Watch}

<p>Hanging get. Will return immediatedly on first call per connection
and then on change after that.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#MigrationState'>MigrationState</a></code>
            </td>
        </tr></table>

## ThreadProvider {#ThreadProvider}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#42)*


### Get {#fuchsia.migration/ThreadProvider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#fuchsia.migration/ThreadProvider.Processed}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## UltrasoundProvider {#UltrasoundProvider}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#47)*


### Get {#fuchsia.migration/UltrasoundProvider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#fuchsia.migration/UltrasoundProvider.Processed}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## WeaveProvider {#WeaveProvider}
*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#52)*


### Get {#fuchsia.migration/WeaveProvider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### Processed {#fuchsia.migration/WeaveProvider.Processed}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**



## **ENUMS**

### MigrationStatus {#MigrationStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#8)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MigrationStatus.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MigrationStatus.IN_PROGRESS">
            <td><code>IN_PROGRESS</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="MigrationStatus.COMPLETE">
            <td><code>COMPLETE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="MigrationStatus.ENCOUNTERED_ERROR">
            <td><code>ENCOUNTERED_ERROR</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### MigrationState {#MigrationState}


*Defined in [fuchsia.migration/migration.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.migration/migration.fidl#16)*

<p>Table for state of migration operations.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MigrationState.status">
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#MigrationStatus'>MigrationStatus</a></code>
            </td>
            <td></td>
        </tr><tr id="MigrationState.progress_percentage">
            <td>2</td>
            <td><code>progress_percentage</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr></table>









