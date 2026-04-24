<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.driver

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>



## **STRUCTS**

### WlanWmmAccessCategoryParameters  {#WlanWmmAccessCategoryParameters data-text="WlanWmmAccessCategoryParameters"}
*Defined in [fuchsia.wlan.driver/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.driver/types.fidl;l=64)*
<p>WFA WMM v1.2, 2.2.2</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanWmmAccessCategoryParameters.ecw_min">
            <td><code>ecw_min</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Lower bound of contention window in exponential form
<code>cw_min = 2^(ecw_min) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.ecw_max">
            <td><code>ecw_max</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Upper bound of contention window in exponential form
<code>cw_max = 2^(ecw_max) - 1</code>. The unit for contention window is &quot;slot time&quot;, which
is different for each standard (e.g. 9 microseconds, 13 microseconds, etc.)</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.aifsn">
            <td><code>aifsn</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Arbitration Interframe Spacing Number (control wait time between sending each frame)</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.txop_limit">
            <td><code>txop_limit</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>TXOP limit in unit of 32 microseconds</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmAccessCategoryParameters.acm">
            <td><code>acm</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether admission control is mandatory</p>
</td>
            <td>No default</td>
        </tr>
</table>

### WlanWmmParameters  {#WlanWmmParameters data-text="WlanWmmParameters"}
*Defined in [fuchsia.wlan.driver/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.driver/types.fidl;l=82)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WlanWmmParameters.apsd">
            <td><code>apsd</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_be_params">
            <td><code>ac_be_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_bk_params">
            <td><code>ac_bk_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_vi_params">
            <td><code>ac_vi_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WlanWmmParameters.ac_vo_params">
            <td><code>ac_vo_params</code></td>
            <td>
                <code><a class='link' href='#WlanWmmAccessCategoryParameters'>WlanWmmAccessCategoryParameters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### WlanProtection [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanProtection data-text="WlanProtection"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.driver/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.driver/types.fidl;l=20)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanProtection.NONE">
<td><h3 id="WlanProtection.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.RX">
<td><h3 id="WlanProtection.RX" class="add-link hide-from-toc">RX</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.TX">
<td><h3 id="WlanProtection.TX" class="add-link hide-from-toc">TX</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="WlanProtection.RX_TX">
<td><h3 id="WlanProtection.RX_TX" class="add-link hide-from-toc">RX_TX</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
</table>

### WlanSoftmacHardwareCapabilityBit [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#WlanSoftmacHardwareCapabilityBit data-text="WlanSoftmacHardwareCapabilityBit"}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.driver/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.driver/types.fidl;l=92)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SHORT_PREAMBLE">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SHORT_PREAMBLE" class="add-link hide-from-toc">SHORT_PREAMBLE</h3></td>
            <td><code>32</code></td>
            <td><p>Short packet preamble.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SPECTRUM_MGMT">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SPECTRUM_MGMT" class="add-link hide-from-toc">SPECTRUM_MGMT</h3></td>
            <td><code>256</code></td>
            <td><p>Spectrum management.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.QOS">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.QOS" class="add-link hide-from-toc">QOS</h3></td>
            <td><code>512</code></td>
            <td></td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SHORT_SLOT_TIME">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SHORT_SLOT_TIME" class="add-link hide-from-toc">SHORT_SLOT_TIME</h3></td>
            <td><code>1024</code></td>
            <td><p>Short slot times after packet collision.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.RADIO_MSMT">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.RADIO_MSMT" class="add-link hide-from-toc">RADIO_MSMT</h3></td>
            <td><code>4096</code></td>
            <td><p>Radio measurement.</p>
</td>
        </tr>
        <tr id="WlanSoftmacHardwareCapabilityBit.SIMULTANEOUS_CLIENT_AP">
<td><h3 id="WlanSoftmacHardwareCapabilityBit.SIMULTANEOUS_CLIENT_AP" class="add-link hide-from-toc">SIMULTANEOUS_CLIENT_AP</h3></td>
            <td><code>65536</code></td>
            <td><p>Supports simutaneous client-ap use</p>
</td>
        </tr>
</table>


## **TABLES**

### JoinBssRequest  {#JoinBssRequest data-text="JoinBssRequest"}


*Defined in [fuchsia.wlan.driver/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.driver/types.fidl;l=12)*
<p>Input parameters for a join request. This definition is shared between softmac.fidl
and wlantap.fidl.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="JoinBssRequest.bssid">
<td><h3 id="JoinBssRequest.bssid" class="add-link hide-from-toc">1</h3></td>
            <td><code>bssid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="JoinBssRequest.bss_type">
<td><h3 id="JoinBssRequest.bss_type" class="add-link hide-from-toc">2</h3></td>
            <td><code>bss_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#BssType'>BssType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="JoinBssRequest.remote">
<td><h3 id="JoinBssRequest.remote" class="add-link hide-from-toc">3</h3></td>
            <td><code>remote</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="JoinBssRequest.beacon_period">
<td><h3 id="JoinBssRequest.beacon_period" class="add-link hide-from-toc">4</h3></td>
            <td><code>beacon_period</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
</table>

### WlanKeyConfig  {#WlanKeyConfig data-text="WlanKeyConfig"}


*Defined in [fuchsia.wlan.driver/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.driver/types.fidl;l=28)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WlanKeyConfig.protection">
<td><h3 id="WlanKeyConfig.protection" class="add-link hide-from-toc">1</h3></td>
            <td><code>protection</code></td>
            <td>
                <code><a class='link' href='#WlanProtection'>WlanProtection</a></code>
            </td>
            <td><p>Which path to protect: None, TX, RX, or TX and RX.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.cipher_oui">
<td><h3 id="WlanKeyConfig.cipher_oui" class="add-link hide-from-toc">2</h3></td>
            <td><code>cipher_oui</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;3&gt;</code>
            </td>
            <td><p>IEEE Cipher suite selector.
See IEEE Std 802.11-2016, 9.4.2.25.2, Table 9-131
Optional. If not specified, it's assumed that this is the IEEE OUI.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.cipher_type">
<td><h3 id="WlanKeyConfig.cipher_type" class="add-link hide-from-toc">3</h3></td>
            <td><code>cipher_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#CipherSuiteType'>CipherSuiteType</a></code>
            </td>
            <td><p>The cipher type.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.key_type">
<td><h3 id="WlanKeyConfig.key_type" class="add-link hide-from-toc">4</h3></td>
            <td><code>key_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#KeyType'>KeyType</a></code>
            </td>
            <td><p>Whether this key is a pairwise, group or peer key.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.peer_addr">
<td><h3 id="WlanKeyConfig.peer_addr" class="add-link hide-from-toc">5</h3></td>
            <td><code>peer_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td><p>The peer MAC address for pairwise and peer keys.
For group keys this value is always the broadcast address.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.key_idx">
<td><h3 id="WlanKeyConfig.key_idx" class="add-link hide-from-toc">6</h3></td>
            <td><code>key_idx</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Index for rotating keys, e.g. group keys.
This value is always 0 for key types which aren't rotating, e.g. pairwise keys.
Required.</p>
<p>TODO(https://fxbug.dev/301104836): This is a uint8, but SetKeyDescriptor in MLME FIDL and
DeleteKeysDescriptor in Fullmac FIDL use a uint16 for key_id/key_idx. We should consider
making all these use the same type.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.key">
<td><h3 id="WlanKeyConfig.key" class="add-link hide-from-toc">7</h3></td>
            <td><code>key</code></td>
            <td>
                <code>vector&lt;uint8&gt;:32</code>
            </td>
            <td><p>They key's actual bytes.
Required.</p>
</td>
        </tr>
        <tr id="WlanKeyConfig.rsc">
<td><h3 id="WlanKeyConfig.rsc" class="add-link hide-from-toc">8</h3></td>
            <td><code>rsc</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Receive Sequence Counter for group keys only.
In all other cases the RSC will be 0.
Optional.</p>
</td>
        </tr>
</table>





## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="WlanSoftmacHardwareCapability">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.driver/types.fidl;l=117">WlanSoftmacHardwareCapability</a></td>
            <td>
                <code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>
