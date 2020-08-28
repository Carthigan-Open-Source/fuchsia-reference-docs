[TOC]

# fuchsia.hwinfo


## **PROTOCOLS**

## Board {#Board}
*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hwinfo/hwinfo.fidl#59)*

<p>Board provides an interface to retrieve hardware-specific information.</p>

### GetInfo {#fuchsia.hwinfo/Board.GetInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BoardInfo'>BoardInfo</a></code>
            </td>
        </tr></table>

## Device {#Device}
*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hwinfo/hwinfo.fidl#47)*

<p>Device provides an interface to retrieve device-specific properties.</p>

### GetInfo {#fuchsia.hwinfo/Device.GetInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#DeviceInfo'>DeviceInfo</a></code>
            </td>
        </tr></table>

## Product {#Product}
*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hwinfo/hwinfo.fidl#53)*

<p>Product provides an interface to retrieve product-specific properties.</p>

### GetInfo {#fuchsia.hwinfo/Product.GetInfo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ProductInfo'>ProductInfo</a></code>
            </td>
        </tr></table>



## **STRUCTS**





## **TABLES**

### BoardInfo {#BoardInfo}


*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hwinfo/hwinfo.fidl#40)*

<p>Collection of properties that are common among a set of devices based on
hardware type</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>revision</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### DeviceInfo {#DeviceInfo}


*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hwinfo/hwinfo.fidl#11)*

<p>Collection of properties that is unique per device.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>serial_number</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>is_retail_demo</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>retail_sku</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr></table>

### ProductInfo {#ProductInfo}


*Defined in [fuchsia.hwinfo/hwinfo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hwinfo/hwinfo.fidl#19)*

<p>Collection of properties that is shared with other devices within the same
product line.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>sku</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>language</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code>regulatory_domain</code></td>
            <td>
                <code><a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#RegulatoryDomain'>RegulatoryDomain</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code>locale_list</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.intl/'>fuchsia.intl</a>/<a class='link' href='../fuchsia.intl/#LocaleId'>LocaleId</a>&gt;</code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>6</td>
            <td><code>model</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>7</td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>8</td>
            <td><code>build_date</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td>9</td>
            <td><code>build_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>10</td>
            <td><code>colorway</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>11</td>
            <td><code>display</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>12</td>
            <td><code>memory</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>13</td>
            <td><code>nand_storage</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>14</td>
            <td><code>emmc_storage</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>15</td>
            <td><code>microphone</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr><tr>
            <td>16</td>
            <td><code>audio_amplifier</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td></td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_VALUE_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hwinfo/hwinfo.fidl#8">MAX_VALUE_SIZE</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



