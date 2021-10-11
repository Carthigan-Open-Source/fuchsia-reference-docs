<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.common.security





## **STRUCTS**

### Authentication  {#Authentication data-text="Authentication"}
*Defined in [fuchsia.wlan.common.security/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common.security/security.fidl;l=64)*

<p>Pairs credentials with a particular security protocol. This type requires
validation, as <code>Protocol</code> and <code>Credentials</code> may disagree. FIDL APIs that use
this type generally restrict authentication to <code>protocol</code>.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Authentication.protocol">
            <td><code>protocol</code></td>
            <td>
                <code><a class='link' href='#Protocol'>Protocol</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Authentication.credentials">
            <td><code>credentials</code></td>
            <td>
                <code><a class='link' href='#Credentials'>Credentials</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### WepCredentials  {#WepCredentials data-text="WepCredentials"}
*Defined in [fuchsia.wlan.common.security/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common.security/security.fidl;l=11)*

<p>WEP credentials.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="WepCredentials.key">
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>Unencoded WEP key.</p>
<p>This field is always a binary key; ASCII hexadecimal encoding should not
be used here.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Protocol [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Protocol}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.common.security/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common.security/security.fidl;l=47)*

<p>WLAN security protocols.</p>
<p>WPA protocols are additionally enumerated by their authentication suite
(i.e., Personal vs. Enterprise).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Protocol.OPEN">
            <td><code>OPEN</code></td>
            <td><code>1</code></td>
            <td><p>Open network security.</p>
<p>This indicates that no security protocol or suite is used by a WLAN; it
is not to be confused with &quot;open authentication&quot;.</p>

</td>
        </tr><tr id="Protocol.WEP">
            <td><code>WEP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Protocol.WPA1">
            <td><code>WPA1</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Protocol.WPA2_PERSONAL">
            <td><code>WPA2_PERSONAL</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="Protocol.WPA2_ENTERPRISE">
            <td><code>WPA2_ENTERPRISE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="Protocol.WPA3_PERSONAL">
            <td><code>WPA3_PERSONAL</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="Protocol.WPA3_ENTERPRISE">
            <td><code>WPA3_ENTERPRISE</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Credentials [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Credentials data-text="Credentials"}
*Defined in [fuchsia.wlan.common.security/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common.security/security.fidl;l=38)*

<p>Credentials used to authenticate with a WLAN.</p>
<p>The variants of this union describe the credentials supported by a protocol
or protocol suite (i.e., WEP and WPA).</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Credentials.wep">
            <td>1</td>
            <td><code>wep</code></td>
            <td>
                <code><a class='link' href='#WepCredentials'>WepCredentials</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Credentials.wpa">
            <td>2</td>
            <td><code>wpa</code></td>
            <td>
                <code><a class='link' href='#WpaCredentials'>WpaCredentials</a></code>
            </td>
            <td>
</td>
        </tr></table>

### WpaCredentials [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#WpaCredentials data-text="WpaCredentials"}
*Defined in [fuchsia.wlan.common.security/security.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.common.security/security.fidl;l=20)*

<p>WPA credentials.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="WpaCredentials.psk">
            <td>1</td>
            <td><code>psk</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td><p>Unencoded pre-shared key (PSK).</p>
<p>This field is always a binary PSK; ASCII hexadecimal encoding should not
be used here.</p>

</td>
        </tr><tr id="WpaCredentials.passphrase">
            <td>2</td>
            <td><code>passphrase</code></td>
            <td>
                <code>vector&lt;uint8&gt;[63]</code>
            </td>
            <td><p>UTF-8 encoded passphrase.</p>
<p>This field is expected to use UTF-8 or compatible encoding. This is more
permissive than the passphrase to PSK mapping specified in IEEE Std
802.11-2016 Appendix J.4, but UTF-8 is typically used in practice.</p>

</td>
        </tr></table>







