<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.location.gnss.types

<p>Types related to GNSS locations.</p>
<p>This FIDL provides shared types used by GNSS drivers or services.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### LatLong  {#LatLong data-text="LatLong"}
*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=12)*
<p>Horizontal location on earth.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="LatLong.latitude_deg">
            <td><code>latitude_deg</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Latitude in degrees.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="LatLong.longitude_deg">
            <td><code>longitude_deg</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Longitude in degrees.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Error data-text="Error"}
Type: <code>uint32</code>

*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=126)*
<p>Errors returned in case of failures.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Error.MODEM_OFFLINE">
<td><h3 id="Error.MODEM_OFFLINE" class="add-link hide-from-toc">MODEM_OFFLINE</h3></td>
            <td><code>1</code></td>
            <td><p>Modem is offline.</p>
</td>
        </tr>
        <tr id="Error.GNSS_DISABLED">
<td><h3 id="Error.GNSS_DISABLED" class="add-link hide-from-toc">GNSS_DISABLED</h3></td>
            <td><code>2</code></td>
            <td><p>GNSS is disabled.</p>
</td>
        </tr>
        <tr id="Error.TIMEOUT">
<td><h3 id="Error.TIMEOUT" class="add-link hide-from-toc">TIMEOUT</h3></td>
            <td><code>3</code></td>
            <td><p>Timeout occurred while waiting for an action.</p>
</td>
        </tr>
        <tr id="Error.NO_FIX_AVAILABLE">
<td><h3 id="Error.NO_FIX_AVAILABLE" class="add-link hide-from-toc">NO_FIX_AVAILABLE</h3></td>
            <td><code>4</code></td>
            <td><p>No cached fix available.</p>
</td>
        </tr>
        <tr id="Error.INTERNAL_ERROR">
<td><h3 id="Error.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>5</code></td>
            <td><p>Failed due to internal error.</p>
</td>
        </tr>
        <tr id="Error.ACTIVE_SESSION_ONGOING">
<td><h3 id="Error.ACTIVE_SESSION_ONGOING" class="add-link hide-from-toc">ACTIVE_SESSION_ONGOING</h3></td>
            <td><code>6</code></td>
            <td><p>Active location session is ongoing.</p>
</td>
        </tr>
        <tr id="Error.MISSING_PARAMETERS">
<td><h3 id="Error.MISSING_PARAMETERS" class="add-link hide-from-toc">MISSING_PARAMETERS</h3></td>
            <td><code>7</code></td>
            <td><p>All required parameters are not available.</p>
</td>
        </tr>
        <tr id="Error.NOT_SUPPORTED">
<td><h3 id="Error.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>8</code></td>
            <td><p>Unsupported feature.</p>
</td>
        </tr>
        <tr id="Error.BAD_STATE">
<td><h3 id="Error.BAD_STATE" class="add-link hide-from-toc">BAD_STATE</h3></td>
            <td><code>9</code></td>
            <td><p>Bad state.</p>
</td>
        </tr>
</table>

### FixType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FixType data-text="FixType"}
Type: <code>uint32</code>

*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=81)*
<p>Fix types depending on how GNSS receivers determine the fix.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FixType.STANDALONE">
<td><h3 id="FixType.STANDALONE" class="add-link hide-from-toc">STANDALONE</h3></td>
            <td><code>1</code></td>
            <td><p>Fix calculated based on direct satellite signals.</p>
</td>
        </tr>
        <tr id="FixType.MS_BASED">
<td><h3 id="FixType.MS_BASED" class="add-link hide-from-toc">MS_BASED</h3></td>
            <td><code>2</code></td>
            <td><p>Fix calculated with assistance data from a server
for faster and more accurate fixes.</p>
</td>
        </tr>
        <tr id="FixType.MS_ASSISTED">
<td><h3 id="FixType.MS_ASSISTED" class="add-link hide-from-toc">MS_ASSISTED</h3></td>
            <td><code>3</code></td>
            <td><p>Fix calculated by offloading some of the position
calculation to a server.</p>
</td>
        </tr>
</table>


## **TABLES**

### Altitude  {#Altitude data-text="Altitude"}


*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=30)*
<p>Altitude with accuracy.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Altitude.altitude_meters">
<td><h3 id="Altitude.altitude_meters" class="add-link hide-from-toc">1</h3></td>
            <td><code>altitude_meters</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Altitude in meters above the WGS84 reference ellipsoid.
Required.</p>
</td>
        </tr>
        <tr id="Altitude.vertical_accuracy_meters">
<td><h3 id="Altitude.vertical_accuracy_meters" class="add-link hide-from-toc">2</h3></td>
            <td><code>vertical_accuracy_meters</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Estimated altitude accuracy in meters.
Optional.</p>
</td>
        </tr>
</table>

### Bearing  {#Bearing data-text="Bearing"}


*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=50)*
<p>Bearing with accuracy.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Bearing.bearing_deg">
<td><h3 id="Bearing.bearing_deg" class="add-link hide-from-toc">1</h3></td>
            <td><code>bearing_deg</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Bearing in degrees.
Required.</p>
</td>
        </tr>
        <tr id="Bearing.bearing_accuracy_deg">
<td><h3 id="Bearing.bearing_accuracy_deg" class="add-link hide-from-toc">2</h3></td>
            <td><code>bearing_accuracy_deg</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Estimated bearing accuracy in degrees.
Optional.</p>
</td>
        </tr>
</table>

### FixParams  {#FixParams data-text="FixParams"}


*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=93)*
<p>Parameters for fix calculation.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="FixParams.fix_type">
<td><h3 id="FixParams.fix_type" class="add-link hide-from-toc">1</h3></td>
            <td><code>fix_type</code></td>
            <td>
                <code><a class='link' href='#FixType'>FixType</a></code>
            </td>
            <td><p>Type of fix to establish.
Required.</p>
</td>
        </tr>
        <tr id="FixParams.max_time_secs">
<td><h3 id="FixParams.max_time_secs" class="add-link hide-from-toc">2</h3></td>
            <td><code>max_time_secs</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Maximum time to wait for a position fix.
Required.</p>
</td>
        </tr>
        <tr id="FixParams.max_dist_meters">
<td><h3 id="FixParams.max_dist_meters" class="add-link hide-from-toc">3</h3></td>
            <td><code>max_dist_meters</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The desired accuracy for the location fix.
The modem attempts to determine the location as accurately as possible,
but will stop searching after <code>max_time_secs</code> seconds or when
the estimated accuracy is within <code>max_dist_meters</code> meters.
Required.</p>
</td>
        </tr>
</table>

### HorizontalLocation  {#HorizontalLocation data-text="HorizontalLocation"}


*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=20)*
<p>Horizontal location with accuracy.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="HorizontalLocation.lat_long">
<td><h3 id="HorizontalLocation.lat_long" class="add-link hide-from-toc">1</h3></td>
            <td><code>lat_long</code></td>
            <td>
                <code><a class='link' href='#LatLong'>LatLong</a></code>
            </td>
            <td><p>Latitude and longitude.
Required.</p>
</td>
        </tr>
        <tr id="HorizontalLocation.horizontal_accuracy_meters">
<td><h3 id="HorizontalLocation.horizontal_accuracy_meters" class="add-link hide-from-toc">2</h3></td>
            <td><code>horizontal_accuracy_meters</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Estimated horizontal accuracy radius in meters.
Optional.</p>
</td>
        </tr>
</table>

### Location  {#Location data-text="Location"}


*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=63)*
<p>GNSS location.</p>
<p>Location provider leaves optional fields blank if the corresponding.
information is unavailable.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Location.lat_long">
<td><h3 id="Location.lat_long" class="add-link hide-from-toc">1</h3></td>
            <td><code>lat_long</code></td>
            <td>
                <code><a class='link' href='#HorizontalLocation'>HorizontalLocation</a></code>
            </td>
            <td><p>Horizontal location.
Required.</p>
</td>
        </tr>
        <tr id="Location.altitude">
<td><h3 id="Location.altitude" class="add-link hide-from-toc">2</h3></td>
            <td><code>altitude</code></td>
            <td>
                <code><a class='link' href='#Altitude'>Altitude</a></code>
            </td>
            <td><p>Altitude in meters above the WGS84 reference ellipsoid.
Optional.</p>
</td>
        </tr>
        <tr id="Location.speed">
<td><h3 id="Location.speed" class="add-link hide-from-toc">3</h3></td>
            <td><code>speed</code></td>
            <td>
                <code><a class='link' href='#Speed'>Speed</a></code>
            </td>
            <td><p>Speed at the time of calculating location.
Optional.</p>
</td>
        </tr>
        <tr id="Location.bearing">
<td><h3 id="Location.bearing" class="add-link hide-from-toc">4</h3></td>
            <td><code>bearing</code></td>
            <td>
                <code><a class='link' href='#Bearing'>Bearing</a></code>
            </td>
            <td><p>Bearings. Optional.</p>
</td>
        </tr>
        <tr id="Location.timestamp_gps_utc_msec">
<td><h3 id="Location.timestamp_gps_utc_msec" class="add-link hide-from-toc">5</h3></td>
            <td><code>timestamp_gps_utc_msec</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>GPS time at which last position fix was taken.
Optional.</p>
</td>
        </tr>
</table>

### Speed  {#Speed data-text="Speed"}


*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=40)*
<p>Speed with accuracy.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Speed.speed_meters_per_sec">
<td><h3 id="Speed.speed_meters_per_sec" class="add-link hide-from-toc">1</h3></td>
            <td><code>speed_meters_per_sec</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Speed at the time of calculating location.
Required.</p>
</td>
        </tr>
        <tr id="Speed.speed_accuracy_meters_per_sec">
<td><h3 id="Speed.speed_accuracy_meters_per_sec" class="add-link hide-from-toc">2</h3></td>
            <td><code>speed_accuracy_meters_per_sec</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>Estimated speed accuracy in meters per second.
Optional.</p>
</td>
        </tr>
</table>



## **BITS**

### Capabilities [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Capabilities data-text="Capabilities"}
Type: <code>uint32</code>

*Defined in [fuchsia.location.gnss.types/gnss_types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.location.gnss.types/gnss_types.fidl;l=109)*
<p>Bit masks indicating capabilities that are supported by platform and engine.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Capabilities.CAPABILITY_SCHEDULING">
<td><h3 id="Capabilities.CAPABILITY_SCHEDULING" class="add-link hide-from-toc">CAPABILITY_SCHEDULING</h3></td>
            <td>1</td>
            <td><p>Capability bit mask indicating that GNSS supports scheduling fixes.</p>
</td>
        </tr>
        <tr id="Capabilities.CAPABILITY_MSB">
<td><h3 id="Capabilities.CAPABILITY_MSB" class="add-link hide-from-toc">CAPABILITY_MSB</h3></td>
            <td>2</td>
            <td><p>Capability bit mask indicating that GNSS supports Mobile Station-Based
AGNSS mode.</p>
</td>
        </tr>
        <tr id="Capabilities.CAPABILITY_MSA">
<td><h3 id="Capabilities.CAPABILITY_MSA" class="add-link hide-from-toc">CAPABILITY_MSA</h3></td>
            <td>4</td>
            <td><p>Capability bit mask indicating that GNSS supports Mobile Station-Assisted
AGNSS mode.</p>
</td>
        </tr>
        <tr id="Capabilities.CAPABILITY_SINGLE_SHOT">
<td><h3 id="Capabilities.CAPABILITY_SINGLE_SHOT" class="add-link hide-from-toc">CAPABILITY_SINGLE_SHOT</h3></td>
            <td>8</td>
            <td><p>Capability bit mask indicating that GNSS supports single-shot fixes.</p>
</td>
        </tr>
</table>


