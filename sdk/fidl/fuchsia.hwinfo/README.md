<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hwinfo



## **PROTOCOLS**

## Board {#Board}
*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=68)*

<p>Board provides an interface to retrieve hardware-specific information.</p>


### GetInfo {#Board.GetInfo}



#### Request {#Board.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Board.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BoardInfo'>BoardInfo</a></code>
            </td>
        </tr></table>

## Device {#Device}
*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=52)*

<p>Device provides an interface to retrieve device-specific properties.</p>


### GetInfo {#Device.GetInfo}



#### Request {#Device.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Device.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
        </tr></table>

## Product {#Product}
*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=60)*

<p>Product provides an interface to retrieve product-specific properties.</p>


### GetInfo {#Product.GetInfo}



#### Request {#Product.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Product.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ProductInfo'>ProductInfo</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### Architecture [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Architecture}
Type: <code>uint32</code>

*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Architecture.X64">
            <td><code>X64</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Architecture.ARM64">
            <td><code>ARM64</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### BoardInfo  {#BoardInfo data-text="BoardInfo"}


*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=44)*

<p>Collection of properties that are common among a set of devices based on
hardware type</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BoardInfo.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="BoardInfo.revision">
            <td>2</td>
            <td><code>revision</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="BoardInfo.cpu_architecture">
            <td>3</td>
            <td><code>cpu_architecture</code></td>
            <td>
                <code><a class='link' href='#Architecture'>Architecture</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DeviceInfo  {#DeviceInfo data-text="DeviceInfo"}


*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=15)*

<p>Collection of properties that is unique per device.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="DeviceInfo.serial_number">
            <td>1</td>
            <td><code>serial_number</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceInfo.is_retail_demo">
            <td>2</td>
            <td><code>is_retail_demo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="DeviceInfo.retail_sku">
            <td>3</td>
            <td><code>retail_sku</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr></table>

### ProductInfo  {#ProductInfo data-text="ProductInfo"}


*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=23)*

<p>Collection of properties that is shared with other devices within the same
product line.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ProductInfo.sku">
            <td>1</td>
            <td><code>sku</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.language">
            <td>2</td>
            <td><code>language</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.regulatory_domain">
            <td>3</td>
            <td><code>regulatory_domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#RegulatoryDomain'>RegulatoryDomain</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.locale_list">
            <td>4</td>
            <td><code>locale_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#LocaleId'>LocaleId</a>&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.name">
            <td>5</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.model">
            <td>6</td>
            <td><code>model</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.manufacturer">
            <td>7</td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.build_date">
            <td>8</td>
            <td><code>build_date</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.build_name">
            <td>9</td>
            <td><code>build_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.colorway">
            <td>10</td>
            <td><code>colorway</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.display">
            <td>11</td>
            <td><code>display</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.memory">
            <td>12</td>
            <td><code>memory</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.nand_storage">
            <td>13</td>
            <td><code>nand_storage</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.emmc_storage">
            <td>14</td>
            <td><code>emmc_storage</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.microphone">
            <td>15</td>
            <td><code>microphone</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr><tr id="ProductInfo.audio_amplifier">
            <td>16</td>
            <td><code>audio_amplifier</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_VALUE_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hwinfo/hwinfo.fidl;l=7">MAX_VALUE_SIZE</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



