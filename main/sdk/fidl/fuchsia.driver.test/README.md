<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.driver.test

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## DriverLists {#DriverLists}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=52)*
<p>This protocol is served when running with the driver_test_realm to be used by the
driver index to dynamically get the list of drivers.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetDriverLists {#DriverLists.GetDriverLists}




#### Request {#DriverLists.GetDriverLists_Request}

&lt;EMPTY&gt;


#### Response {#DriverLists.GetDriverLists_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DriverLists_GetDriverLists_Result'>DriverLists_GetDriverLists_Result</a></code>
            </td>
        </tr>
</table>

## Internal {#Internal}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=21)*
<p>This protocol is served when running with the driver_test_realm to be used by the
fake-resolver component to access the various directories and metadata of the test it needs.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetBootDirectory {#Internal.GetBootDirectory}

<p>Get the '/boot' directory to be used for the "fuchsia-boot:///" resolver.
If an invalid |boot_dir| is returned, the driver test realm's '/pkg' directory is
treated as the boot directory.</p>



#### Request {#Internal.GetBootDirectory_Request}

&lt;EMPTY&gt;


#### Response {#Internal.GetBootDirectory_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Internal_GetBootDirectory_Result'>Internal_GetBootDirectory_Result</a></code>
            </td>
        </tr>
</table>

### GetBootDriverOverrides {#Internal.GetBootDriverOverrides}




#### Request {#Internal.GetBootDriverOverrides_Request}

&lt;EMPTY&gt;


#### Response {#Internal.GetBootDriverOverrides_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Internal_GetBootDriverOverrides_Result'>Internal_GetBootDriverOverrides_Result</a></code>
            </td>
        </tr>
</table>

### GetTestPackage {#Internal.GetTestPackage}

<p>Gets the test component's package directory. This is used to read drivers in this package.
If a test resolution context is available through |GetTestResolutionContext|, subpackages
in this test package are also discovered.</p>



#### Request {#Internal.GetTestPackage_Request}

&lt;EMPTY&gt;


#### Response {#Internal.GetTestPackage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Internal_GetTestPackage_Result'>Internal_GetTestPackage_Result</a></code>
            </td>
        </tr>
</table>

### GetTestResolutionContext {#Internal.GetTestResolutionContext}

<p>Gets the test component's resolution context. This is used to open subpackages of the
test package.</p>



#### Request {#Internal.GetTestResolutionContext_Request}

&lt;EMPTY&gt;


#### Response {#Internal.GetTestResolutionContext_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Internal_GetTestResolutionContext_Result'>Internal_GetTestResolutionContext_Result</a></code>
            </td>
        </tr>
</table>

## ManifestProvider {#ManifestProvider}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=220)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetManifest {#ManifestProvider.GetManifest}




#### Request {#ManifestProvider.GetManifest_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GetManifestRequest'>GetManifestRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#ManifestProvider.GetManifest_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ManifestProvider_GetManifest_Result'>ManifestProvider_GetManifest_Result</a></code>
            </td>
        </tr>
</table>

## Realm {#Realm}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=202)*
<p>This protocol is for the DriverTestRealm. It is an integration test
framework for drivers.</p>


### Start {#Realm.Start}

<p>Start the realm. Calling this will cause DriverTestRealm to start
servicing other protocols (like /dev/). <code>args</code> is used to configure
the DriverTestRealm.</p>
<ul>
<li>error <code>ZX_ERR_ALREADY_EXISTS</code> the realm has already had <code>Start</code> called.</li>
</ul>



#### Request {#Realm.Start_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#RealmArgs'>RealmArgs</a></code>
            </td>
        </tr>
</table>


#### Response {#Realm.Start_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Realm_Start_Result'>Realm_Start_Result</a></code>
            </td>
        </tr>
</table>

## ResourceProvider {#ResourceProvider}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=62)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetDeviceTree {#ResourceProvider.GetDeviceTree}




#### Request {#ResourceProvider.GetDeviceTree_Request}

&lt;EMPTY&gt;


#### Response {#ResourceProvider.GetDeviceTree_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ResourceProvider_GetDeviceTree_Result'>ResourceProvider_GetDeviceTree_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### DriverLists_GetDriverLists_Response  {#DriverLists_GetDriverLists_Response data-text="DriverLists_GetDriverLists_Response"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=54)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DriverLists_GetDriverLists_Response.boot_drivers">
            <td><code>boot_drivers</code></td>
            <td>
                <code>vector&lt;string:150&gt;:200</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DriverLists_GetDriverLists_Response.base_drivers">
            <td><code>base_drivers</code></td>
            <td>
                <code>vector&lt;string:150&gt;:200</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DriverLog  {#DriverLog data-text="DriverLog"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=28)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DriverLog.name">
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#DriverName'>DriverName</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DriverLog.log_level">
            <td><code>log_level</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics.types/'>fuchsia.diagnostics.types</a>/<a class='link' href='../fuchsia.diagnostics.types/#Severity'>Severity</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Expose  {#Expose data-text="Expose"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=47)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Expose.service_name">
            <td><code>service_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Expose.collection">
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#Collection'>Collection</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Internal_GetBootDirectory_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Internal_GetBootDirectory_Response data-text="Internal_GetBootDirectory_Response"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=38)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Internal_GetBootDirectory_Response.boot_dir">
            <td><code>boot_dir</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Internal_GetBootDriverOverrides_Response  {#Internal_GetBootDriverOverrides_Response data-text="Internal_GetBootDriverOverrides_Response"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=42)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Internal_GetBootDriverOverrides_Response.boot_overrides">
            <td><code>boot_overrides</code></td>
            <td>
                <code>vector&lt;string:150&gt;:200</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Internal_GetTestPackage_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Internal_GetTestPackage_Response data-text="Internal_GetTestPackage_Response"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=25)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Internal_GetTestPackage_Response.test_pkg_dir">
            <td><code>test_pkg_dir</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Internal_GetTestResolutionContext_Response  {#Internal_GetTestResolutionContext_Response data-text="Internal_GetTestResolutionContext_Response"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=31)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Internal_GetTestResolutionContext_Response.context">
            <td><code>context</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.resolution/'>fuchsia.component.resolution</a>/<a class='link' href='../fuchsia.component.resolution/#Context'>Context</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ManifestProvider_GetManifest_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ManifestProvider_GetManifest_Response data-text="ManifestProvider_GetManifest_Response"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=221)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ManifestProvider_GetManifest_Response.manifest">
            <td><code>manifest</code></td>
            <td>
                <code>handle&lt;stream&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Offer  {#Offer data-text="Offer"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=41)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Offer.protocol_name">
            <td><code>protocol_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Offer.collection">
            <td><code>collection</code></td>
            <td>
                <code><a class='link' href='#Collection'>Collection</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Realm_Start_Response  {#Realm_Start_Response data-text="Realm_Start_Response"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=210)*

&lt;EMPTY&gt;

### ResourceProvider_GetDeviceTree_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ResourceProvider_GetDeviceTree_Response data-text="ResourceProvider_GetDeviceTree_Response"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=63)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ResourceProvider_GetDeviceTree_Response.devicetree">
            <td><code>devicetree</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SoftwareDevice  {#SoftwareDevice data-text="SoftwareDevice"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=53)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SoftwareDevice.device_name">
            <td><code>device_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Name of the platform device to create under the platform bus. The
platform bus also gives the device a <code>fuchsia.COMPATIBLE</code> property of
"fuchsia,&lt;device_name&gt;", which is what the device's driver must match
in its bind rules. Must not be empty.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Collection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Collection data-text="Collection"}
Type: <code>uint32</code>

*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=34)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Collection.UNKNOWN">
<td><h3 id="Collection.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Collection.BOOT_DRIVERS">
<td><h3 id="Collection.BOOT_DRIVERS" class="add-link hide-from-toc">BOOT_DRIVERS</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="Collection.PACKAGE_DRIVERS">
<td><h3 id="Collection.PACKAGE_DRIVERS" class="add-link hide-from-toc">PACKAGE_DRIVERS</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### GetManifestRequest  {#GetManifestRequest data-text="GetManifestRequest"}


*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=214)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GetManifestRequest.using_subpackage">
<td><h3 id="GetManifestRequest.using_subpackage" class="add-link hide-from-toc">1</h3></td>
            <td><code>using_subpackage</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>

### RealmArgs [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#RealmArgs data-text="RealmArgs"}


*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=62)*
<p>A list of arguments that can be used to configure DriverTestRealm.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="RealmArgs.boot">
<td><h3 id="RealmArgs.boot" class="add-link hide-from-toc">1</h3></td>
            <td><code>boot</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>This is what DriverManager will see as its boot directory.
Default: DriverTestRealm's package directory</p>
</td>
        </tr>
        <tr id="RealmArgs.root_driver">
<td><h3 id="RealmArgs.root_driver" class="add-link hide-from-toc">2</h3></td>
            <td><code>root_driver</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The URL for the driver that will be bound to root.
Default: fuchsia-boot:///dtr#meta/test-parent-sys.cm
NOTE: The test parent driver is not included by default. This must
be included in your package to work correctly.</p>
</td>
        </tr>
        <tr id="RealmArgs.driver_tests_enable_all">
<td><h3 id="RealmArgs.driver_tests_enable_all" class="add-link hide-from-toc">4</h3></td>
            <td><code>driver_tests_enable_all</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If this is true, then DriverManager will enable the unit tests
for each driver that is loaded.
Default: false</p>
</td>
        </tr>
        <tr id="RealmArgs.driver_tests_enable">
<td><h3 id="RealmArgs.driver_tests_enable" class="add-link hide-from-toc">5</h3></td>
            <td><code>driver_tests_enable</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverName'>DriverName</a>&gt;</code>
            </td>
            <td><p>If this is true, then DriverManager will enable the unit tests
for each driver in this vector.
Default: empty</p>
</td>
        </tr>
        <tr id="RealmArgs.driver_tests_disable">
<td><h3 id="RealmArgs.driver_tests_disable" class="add-link hide-from-toc">6</h3></td>
            <td><code>driver_tests_disable</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverName'>DriverName</a>&gt;</code>
            </td>
            <td><p>If this is true, then DriverManager will disable the unit tests
for each driver in this vector. This overrides both a specific
request for enabling a test and the 'driver_tests_enable_all'
parameter.
Default: empty</p>
</td>
        </tr>
        <tr id="RealmArgs.driver_log_level">
<td><h3 id="RealmArgs.driver_log_level" class="add-link hide-from-toc">7</h3></td>
            <td><code>driver_log_level</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverLog'>DriverLog</a>&gt;</code>
            </td>
            <td><p>Set a log level for the specific driver.
Default: Log levels are set to INFO</p>
</td>
        </tr>
        <tr id="RealmArgs.driver_disable">
<td><h3 id="RealmArgs.driver_disable" class="add-link hide-from-toc">8</h3></td>
            <td><code>driver_disable</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverName'>DriverName</a>&gt;</code>
            </td>
            <td><p>Disable specific drivers. These drivers will not be bound or loaded.
Default: empty</p>
</td>
        </tr>
        <tr id="RealmArgs.driver_bind_eager">
<td><h3 id="RealmArgs.driver_bind_eager" class="add-link hide-from-toc">9</h3></td>
            <td><code>driver_bind_eager</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DriverName'>DriverName</a>&gt;</code>
            </td>
            <td><p>Specify drivers to bind 'eagerly'. This turns a driver that normally
binds as a fallback driver into a driver that will be bound normally.
Default: empty</p>
</td>
        </tr>
        <tr id="RealmArgs.board_name">
<td><h3 id="RealmArgs.board_name" class="add-link hide-from-toc">10</h3></td>
            <td><code>board_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Specify the board name that drivers are aware of.
Default: driver-integration-test</p>
</td>
        </tr>
        <tr id="RealmArgs.offers">
<td><h3 id="RealmArgs.offers" class="add-link hide-from-toc">11</h3></td>
            <td><code>offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Offer'>Offer</a>&gt;</code>
            </td>
            <td><p>DEPRECATED: Use dtr_offers.
Specify additional offers from the test to a driver collection
Default: empty</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="RealmArgs.exposes">
<td><h3 id="RealmArgs.exposes" class="add-link hide-from-toc">12</h3></td>
            <td><code>exposes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Expose'>Expose</a>&gt;</code>
            </td>
            <td><p>DEPRECATED: Use dtr_exposes.
Specify services to expose from the test to a driver collection
Default: empty</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="RealmArgs.pkg">
<td><h3 id="RealmArgs.pkg" class="add-link hide-from-toc">13</h3></td>
            <td><code>pkg</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
            <td><p>DEPRECATED: Use test_component to provide resolved test component.
The driver test realm can load drivers packaged with the test suite
through this directory. Note that this directory must be readable
and executable.</p>
<p>This can be used if the test suite needs to use some drivers packaged
with the DriverTestRealm in addition to drivers packaged with the test
suite. In that case, the user can leave RealmArgs::boot unset and use
RealmArgs::pkg and RealmArgs::driver_urls.</p>
<p>Drivers in this directory can be registered using the <code>driver_urls</code>
argument below.</p>
<p>Default: DriverTestRealm's package directory.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="RealmArgs.dtr_offers">
<td><h3 id="RealmArgs.dtr_offers" class="add-link hide-from-toc">14</h3></td>
            <td><code>dtr_offers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.test/'>fuchsia.component.test</a>/<a class='link' href='../fuchsia.component.test/#Capability'>Capability</a>&gt;</code>
            </td>
            <td><p>Specify offers from the test to the driver test realm.
The driver test realm will forward these to the driver collections.
Default: empty</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>
</td>
        </tr>
        <tr id="RealmArgs.dtr_exposes">
<td><h3 id="RealmArgs.dtr_exposes" class="add-link hide-from-toc">15</h3></td>
            <td><code>dtr_exposes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.component.test/'>fuchsia.component.test</a>/<a class='link' href='../fuchsia.component.test/#Capability'>Capability</a>&gt;</code>
            </td>
            <td><p>Specify exposes from the driver test realm to the test.
The driver test realm will forward these from the driver collections.
Default: empty</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 22</span></div>
</td>
        </tr>
        <tr id="RealmArgs.test_component">
<td><h3 id="RealmArgs.test_component" class="add-link hide-from-toc">16</h3></td>
            <td><code>test_component</code></td>
            <td>
                <code><a class='link' href='../fuchsia.component.resolution/'>fuchsia.component.resolution</a>/<a class='link' href='../fuchsia.component.resolution/#Component'>Component</a></code>
            </td>
            <td><p>The resolved component information of the test component that is starting
the driver test realm. This will be used to discover drivers that the test
wants to provide to the driver test realm. Drivers can be both in the test
component package, or a subpackage of the test component package.
By default all drivers discovered that don't also exist in the |boot| directory
will be considered to be base drivers.
Use |boot_driver_components| to provide a list of drivers that should be
boot drivers.
Default: empty</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 23</span></div>
</td>
        </tr>
        <tr id="RealmArgs.driver_index_stop_timeout_millis">
<td><h3 id="RealmArgs.driver_index_stop_timeout_millis" class="add-link hide-from-toc">17</h3></td>
            <td><code>driver_index_stop_timeout_millis</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>How long the driver index waits idle before it saves state, escrows its handles
with the component framework, and shuts down.
Default: never shuts down</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="RealmArgs.software_devices">
<td><h3 id="RealmArgs.software_devices" class="add-link hide-from-toc">18</h3></td>
            <td><code>software_devices</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SoftwareDevice'>SoftwareDevice</a>&gt;:20</code>
            </td>
            <td><p>A list of software only devices that should be created. Typically this is used
to create fake hardware for tests. Devices will be spawned as platform devices
under the platform bus. Note that the platform bus must be the root driver for
this to do anything meaningful.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="RealmArgs.boot_driver_components">
<td><h3 id="RealmArgs.boot_driver_components" class="add-link hide-from-toc">19</h3></td>
            <td><code>boot_driver_components</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td><p>The list of driver component names that should be considered as boot drivers.
Boot drivers are started in the boot-drivers collection which has more
capabilities available to it.
Entries should be the component name (eg: "my_driver_component.cm").
Default: empty</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 24</span></div>
</td>
        </tr>
        <tr id="RealmArgs.devicetree">
<td><h3 id="RealmArgs.devicetree" class="add-link hide-from-toc">20</h3></td>
            <td><code>devicetree</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>Devicetree blob that should be handed to the board driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="RealmArgs.platform_vid">
<td><h3 id="RealmArgs.platform_vid" class="add-link hide-from-toc">21</h3></td>
            <td><code>platform_vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Platform Vendor ID which should be specified to the platform bus driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="RealmArgs.platform_pid">
<td><h3 id="RealmArgs.platform_pid" class="add-link hide-from-toc">22</h3></td>
            <td><code>platform_pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Platform ID which should be specified to the platform bus driver.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
</table>


## **UNIONS**

### DriverLists_GetDriverLists_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#DriverLists_GetDriverLists_Result data-text="DriverLists_GetDriverLists_Result"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="DriverLists_GetDriverLists_Result.response">
<td><h3 id="DriverLists_GetDriverLists_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DriverLists_GetDriverLists_Response'>DriverLists_GetDriverLists_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="DriverLists_GetDriverLists_Result.err">
<td><h3 id="DriverLists_GetDriverLists_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Internal_GetBootDirectory_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Internal_GetBootDirectory_Result data-text="Internal_GetBootDirectory_Result"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Internal_GetBootDirectory_Result.response">
<td><h3 id="Internal_GetBootDirectory_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Internal_GetBootDirectory_Response'>Internal_GetBootDirectory_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Internal_GetBootDirectory_Result.err">
<td><h3 id="Internal_GetBootDirectory_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Internal_GetBootDriverOverrides_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Internal_GetBootDriverOverrides_Result data-text="Internal_GetBootDriverOverrides_Result"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=42)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Internal_GetBootDriverOverrides_Result.response">
<td><h3 id="Internal_GetBootDriverOverrides_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Internal_GetBootDriverOverrides_Response'>Internal_GetBootDriverOverrides_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Internal_GetBootDriverOverrides_Result.err">
<td><h3 id="Internal_GetBootDriverOverrides_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Internal_GetTestPackage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Internal_GetTestPackage_Result data-text="Internal_GetTestPackage_Result"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Internal_GetTestPackage_Result.response">
<td><h3 id="Internal_GetTestPackage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Internal_GetTestPackage_Response'>Internal_GetTestPackage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Internal_GetTestPackage_Result.err">
<td><h3 id="Internal_GetTestPackage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Internal_GetTestResolutionContext_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Internal_GetTestResolutionContext_Result data-text="Internal_GetTestResolutionContext_Result"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=31)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Internal_GetTestResolutionContext_Result.response">
<td><h3 id="Internal_GetTestResolutionContext_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Internal_GetTestResolutionContext_Response'>Internal_GetTestResolutionContext_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Internal_GetTestResolutionContext_Result.err">
<td><h3 id="Internal_GetTestResolutionContext_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ManifestProvider_GetManifest_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ManifestProvider_GetManifest_Result data-text="ManifestProvider_GetManifest_Result"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=221)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ManifestProvider_GetManifest_Result.response">
<td><h3 id="ManifestProvider_GetManifest_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ManifestProvider_GetManifest_Response'>ManifestProvider_GetManifest_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ManifestProvider_GetManifest_Result.err">
<td><h3 id="ManifestProvider_GetManifest_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Realm_Start_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Realm_Start_Result data-text="Realm_Start_Result"}
*Defined in [fuchsia.driver.test/realm.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=210)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Realm_Start_Result.response">
<td><h3 id="Realm_Start_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Realm_Start_Response'>Realm_Start_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_Start_Result.err">
<td><h3 id="Realm_Start_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Realm_Start_Result.framework_err">
<td><h3 id="Realm_Start_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### ResourceProvider_GetDeviceTree_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ResourceProvider_GetDeviceTree_Result data-text="ResourceProvider_GetDeviceTree_Result"}
*Defined in [fuchsia.driver.test/internal.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=63)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ResourceProvider_GetDeviceTree_Result.response">
<td><h3 id="ResourceProvider_GetDeviceTree_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ResourceProvider_GetDeviceTree_Response'>ResourceProvider_GetDeviceTree_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ResourceProvider_GetDeviceTree_Result.err">
<td><h3 id="ResourceProvider_GetDeviceTree_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_DRIVERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=15">MAX_DRIVERS</a></td>
                <td>
                    <code>200</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_DRIVER_URL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/internal.fidl;l=13">MAX_DRIVER_URL</a></td>
                <td>
                    <code>150</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="MAX_SOFTWARE_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=19">MAX_SOFTWARE_DEVICES</a></td>
                <td>
                    <code>20</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="DriverName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.driver.test/realm.fidl;l=16">DriverName</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='../fidl/'>fidl</a>/<a class='link' href='../fidl/#MAX'>MAX</a></code>]</td>
            <td><p>A driver name is the name defined in ZIRCON_DRIVER_BEGIN begin macro
for a specific driver.</p>
</td>
        </tr>
</table>
