<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.ieee80211





## **STRUCTS**

### CSsid  {#CSsid data-text="CSsid"}
*Defined in [fuchsia.wlan.ieee80211/constants.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=18)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CSsid.len">
            <td><code>len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CSsid.data">
            <td><code>data</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CipherSuiteType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CipherSuiteType}
Type: <code>uint32</code>

*Defined in [fuchsia.wlan.ieee80211/rsn.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/rsn.fidl;l=8)*

<p>IEEE Std 802.11-2016, 9.4.2.25.2</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CipherSuiteType.USE_GROUP">
            <td><code>USE_GROUP</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.WEP_40">
            <td><code>WEP_40</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.TKIP">
            <td><code>TKIP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.RESERVED_3">
            <td><code>RESERVED_3</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.CCMP_128">
            <td><code>CCMP_128</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.WEP_104">
            <td><code>WEP_104</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.BIP_CMAC_128">
            <td><code>BIP_CMAC_128</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.GROUP_ADDRESSED_NOT_ALLOWED">
            <td><code>GROUP_ADDRESSED_NOT_ALLOWED</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.GCMP_128">
            <td><code>GCMP_128</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.GCMP_256">
            <td><code>GCMP_256</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.CCMP_256">
            <td><code>CCMP_256</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.BIP_GMAC_128">
            <td><code>BIP_GMAC_128</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.BIP_GMAC_256">
            <td><code>BIP_GMAC_256</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.BIP_CMAC_256">
            <td><code>BIP_CMAC_256</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="CipherSuiteType.RESERVED_14_TO_255">
            <td><code>RESERVED_14_TO_255</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr></table>

### ReasonCode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ReasonCode}
Type: <code>uint16</code>

*Defined in [fuchsia.wlan.ieee80211/reason_code.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/reason_code.fidl;l=8)*

<p>802.11 reason codes.  These values are common throughout the standard.
IEEE Std 802.11-2016, 9.4.1.7, Table 9-45</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ReasonCode.RESERVED_0">
            <td><code>RESERVED_0</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.UNSPECIFIED_REASON">
            <td><code>UNSPECIFIED_REASON</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.INVALID_AUTHENTICATION">
            <td><code>INVALID_AUTHENTICATION</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.LEAVING_NETWORK_DEAUTH">
            <td><code>LEAVING_NETWORK_DEAUTH</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INACTIVITY">
            <td><code>REASON_INACTIVITY</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.NO_MORE_STAS">
            <td><code>NO_MORE_STAS</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.INVALID_CLASS2_FRAME">
            <td><code>INVALID_CLASS2_FRAME</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.INVALID_CLASS3_FRAME">
            <td><code>INVALID_CLASS3_FRAME</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.LEAVING_NETWORK_DISASSOC">
            <td><code>LEAVING_NETWORK_DISASSOC</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.NOT_AUTHENTICATED">
            <td><code>NOT_AUTHENTICATED</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.UNACCEPTABLE_POWER_CAPABILITY">
            <td><code>UNACCEPTABLE_POWER_CAPABILITY</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.UNACCEPTABLE_SUPPORTED_CHANNELS">
            <td><code>UNACCEPTABLE_SUPPORTED_CHANNELS</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.BSS_TRANSITION_DISASSOC">
            <td><code>BSS_TRANSITION_DISASSOC</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_ELEMENT">
            <td><code>REASON_INVALID_ELEMENT</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MIC_FAILURE">
            <td><code>MIC_FAILURE</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.FOURWAY_HANDSHAKE_TIMEOUT">
            <td><code>FOURWAY_HANDSHAKE_TIMEOUT</code></td>
            <td><code>15</code></td>
            <td><p>15 is named &quot;4WAY_HANDSHAKE_TIMEOUT&quot; in 802.11-2016.</p>

</td>
        </tr><tr id="ReasonCode.GK_HANDSHAKE_TIMEOUT">
            <td><code>GK_HANDSHAKE_TIMEOUT</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.HANDSHAKE_ELEMENT_MISMATCH">
            <td><code>HANDSHAKE_ELEMENT_MISMATCH</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_GROUP_CIPHER">
            <td><code>REASON_INVALID_GROUP_CIPHER</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_PAIRWISE_CIPHER">
            <td><code>REASON_INVALID_PAIRWISE_CIPHER</code></td>
            <td><code>19</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_AKMP">
            <td><code>REASON_INVALID_AKMP</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.UNSUPPORTED_RSNE_VERSION">
            <td><code>UNSUPPORTED_RSNE_VERSION</code></td>
            <td><code>21</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.INVALID_RSNE_CAPABILITIES">
            <td><code>INVALID_RSNE_CAPABILITIES</code></td>
            <td><code>22</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.IEEE802_1_X_AUTH_FAILED">
            <td><code>IEEE802_1_X_AUTH_FAILED</code></td>
            <td><code>23</code></td>
            <td><p>23 is named &quot;802_1_X_AUTH_FAILED&quot; in 802.11-2016.</p>

</td>
        </tr><tr id="ReasonCode.REASON_CIPHER_OUT_OF_POLICY">
            <td><code>REASON_CIPHER_OUT_OF_POLICY</code></td>
            <td><code>24</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.TDLS_PEER_UNREACHABLE">
            <td><code>TDLS_PEER_UNREACHABLE</code></td>
            <td><code>25</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.TDLS_UNSPECIFIED_REASON">
            <td><code>TDLS_UNSPECIFIED_REASON</code></td>
            <td><code>26</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.SSP_REQUESTED_DISASSOC">
            <td><code>SSP_REQUESTED_DISASSOC</code></td>
            <td><code>27</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.NO_SSP_ROAMING_AGREEMENT">
            <td><code>NO_SSP_ROAMING_AGREEMENT</code></td>
            <td><code>28</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.BAD_CIPHER_OR_AKM">
            <td><code>BAD_CIPHER_OR_AKM</code></td>
            <td><code>29</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.NOT_AUTHORIZED_THIS_LOCATION">
            <td><code>NOT_AUTHORIZED_THIS_LOCATION</code></td>
            <td><code>30</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.SERVICE_CHANGE_PRECLUDES_TS">
            <td><code>SERVICE_CHANGE_PRECLUDES_TS</code></td>
            <td><code>31</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.UNSPECIFIED_QOS_REASON">
            <td><code>UNSPECIFIED_QOS_REASON</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.NOT_ENOUGH_BANDWIDTH">
            <td><code>NOT_ENOUGH_BANDWIDTH</code></td>
            <td><code>33</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MISSING_ACKS">
            <td><code>MISSING_ACKS</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.EXCEEDED_TXOP">
            <td><code>EXCEEDED_TXOP</code></td>
            <td><code>35</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.STA_LEAVING">
            <td><code>STA_LEAVING</code></td>
            <td><code>36</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.END_TS_BA_DLS">
            <td><code>END_TS_BA_DLS</code></td>
            <td><code>37</code></td>
            <td><p>37 is assigned to multiple names &quot;END_TS&quot;, &quot;END_BA&quot;, and &quot;END_DLS&quot; in 802.11-2016.</p>

</td>
        </tr><tr id="ReasonCode.UNKNOWN_TS_BA">
            <td><code>UNKNOWN_TS_BA</code></td>
            <td><code>38</code></td>
            <td><p>38 is assigned to multiple names &quot;UNKNOWN_TS&quot; and &quot;UNKNOWN_BA&quot; in 802.11-2016.</p>

</td>
        </tr><tr id="ReasonCode.TIMEOUT">
            <td><code>TIMEOUT</code></td>
            <td><code>39</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.PEERKEY_MISMATCH">
            <td><code>PEERKEY_MISMATCH</code></td>
            <td><code>45</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.PEER_INITIATED">
            <td><code>PEER_INITIATED</code></td>
            <td><code>46</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.AP_INITIATED">
            <td><code>AP_INITIATED</code></td>
            <td><code>47</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_FT_ACTION_FRAME_COUNT">
            <td><code>REASON_INVALID_FT_ACTION_FRAME_COUNT</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_PMKID">
            <td><code>REASON_INVALID_PMKID</code></td>
            <td><code>49</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_MDE">
            <td><code>REASON_INVALID_MDE</code></td>
            <td><code>50</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.REASON_INVALID_FTE">
            <td><code>REASON_INVALID_FTE</code></td>
            <td><code>51</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_PEERING_CANCELED">
            <td><code>MESH_PEERING_CANCELED</code></td>
            <td><code>52</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_MAX_PEERS">
            <td><code>MESH_MAX_PEERS</code></td>
            <td><code>53</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_CONFIGURATION_POLICY_VIOLATION">
            <td><code>MESH_CONFIGURATION_POLICY_VIOLATION</code></td>
            <td><code>54</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_CLOSE_RCVD">
            <td><code>MESH_CLOSE_RCVD</code></td>
            <td><code>55</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_MAX_RETRIES">
            <td><code>MESH_MAX_RETRIES</code></td>
            <td><code>56</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_CONFIRM_TIMEOUT">
            <td><code>MESH_CONFIRM_TIMEOUT</code></td>
            <td><code>57</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_INVALID_GTK">
            <td><code>MESH_INVALID_GTK</code></td>
            <td><code>58</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_INCONSISTENT_PARAMETERS">
            <td><code>MESH_INCONSISTENT_PARAMETERS</code></td>
            <td><code>59</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_INVALID_SECURITY_CAPABILITY">
            <td><code>MESH_INVALID_SECURITY_CAPABILITY</code></td>
            <td><code>60</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_PATH_ERROR_NO_PROXY_INFORMATION">
            <td><code>MESH_PATH_ERROR_NO_PROXY_INFORMATION</code></td>
            <td><code>61</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_PATH_ERROR_NO_FORWARDING_INFORMATION">
            <td><code>MESH_PATH_ERROR_NO_FORWARDING_INFORMATION</code></td>
            <td><code>62</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_PATH_ERROR_DESTINATION_UNREACHABLE">
            <td><code>MESH_PATH_ERROR_DESTINATION_UNREACHABLE</code></td>
            <td><code>63</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MAC_ADDRESS_ALREADY_EXISTS_IN_MBSS">
            <td><code>MAC_ADDRESS_ALREADY_EXISTS_IN_MBSS</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_CHANNEL_SWITCH_REGULATORY_REQUIREMENTS">
            <td><code>MESH_CHANNEL_SWITCH_REGULATORY_REQUIREMENTS</code></td>
            <td><code>65</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MESH_CHANNEL_SWITCH_UNSPECIFIED">
            <td><code>MESH_CHANNEL_SWITCH_UNSPECIFIED</code></td>
            <td><code>66</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.RESERVED_67_TO_127">
            <td><code>RESERVED_67_TO_127</code></td>
            <td><code>67</code></td>
            <td>
</td>
        </tr><tr id="ReasonCode.MLME_LINK_FAILED">
            <td><code>MLME_LINK_FAILED</code></td>
            <td><code>128</code></td>
            <td><h2>Reserved values we will use for our own purposes.</h2>
<p>MLME lost the link, usually caused by loss of signal with the AP.</p>

</td>
        </tr><tr id="ReasonCode.FW_RX_STALLED">
            <td><code>FW_RX_STALLED</code></td>
            <td><code>129</code></td>
            <td><p>Driver detected a lack of rx frames.</p>

</td>
        </tr><tr id="ReasonCode.RESERVED_130_TO_65535">
            <td><code>RESERVED_130_TO_65535</code></td>
            <td><code>130</code></td>
            <td>
</td>
        </tr></table>

### StatusCode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#StatusCode}
Type: <code>uint16</code>

*Defined in [fuchsia.wlan.ieee80211/status_code.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/status_code.fidl;l=10)*

<p>802.11 status codes.  These values are common throughout the standard.
IEEE Std 802.11-2016, 9.4.1.9, Table 9-46</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="StatusCode.SUCCESS">
            <td><code>SUCCESS</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REFUSED_REASON_UNSPECIFIED">
            <td><code>REFUSED_REASON_UNSPECIFIED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.TDLS_REJECTED_ALTERNATIVE_PROVIDED">
            <td><code>TDLS_REJECTED_ALTERNATIVE_PROVIDED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.TDLS_REJECTED">
            <td><code>TDLS_REJECTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.SECURITY_DISABLED">
            <td><code>SECURITY_DISABLED</code></td>
            <td><code>5</code></td>
            <td><p>4 reserved.</p>

</td>
        </tr><tr id="StatusCode.UNACCEPTABLE_LIFETIME">
            <td><code>UNACCEPTABLE_LIFETIME</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.NOT_IN_SAME_BSS">
            <td><code>NOT_IN_SAME_BSS</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REFUSED_CAPABILITIES_MISMATCH">
            <td><code>REFUSED_CAPABILITIES_MISMATCH</code></td>
            <td><code>10</code></td>
            <td><p>8-9 reserved.</p>

</td>
        </tr><tr id="StatusCode.DENIED_NO_ASSOCIATION_EXISTS">
            <td><code>DENIED_NO_ASSOCIATION_EXISTS</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_OTHER_REASON">
            <td><code>DENIED_OTHER_REASON</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.UNSUPPORTED_AUTH_ALGORITHM">
            <td><code>UNSUPPORTED_AUTH_ALGORITHM</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.TRANSACTION_SEQUENCE_ERROR">
            <td><code>TRANSACTION_SEQUENCE_ERROR</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.CHALLENGE_FAILURE">
            <td><code>CHALLENGE_FAILURE</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_SEQUENCE_TIMEOUT">
            <td><code>REJECTED_SEQUENCE_TIMEOUT</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_NO_MORE_STAS">
            <td><code>DENIED_NO_MORE_STAS</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REFUSED_BASIC_RATES_MISMATCH">
            <td><code>REFUSED_BASIC_RATES_MISMATCH</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_NO_SHORT_PREAMBLE_SUPPORT">
            <td><code>DENIED_NO_SHORT_PREAMBLE_SUPPORT</code></td>
            <td><code>19</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_SPECTRUM_MANAGEMENT_REQUIRED">
            <td><code>REJECTED_SPECTRUM_MANAGEMENT_REQUIRED</code></td>
            <td><code>22</code></td>
            <td><p>20-21 reserved.</p>

</td>
        </tr><tr id="StatusCode.REJECTED_BAD_POWER_CAPABILITY">
            <td><code>REJECTED_BAD_POWER_CAPABILITY</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_BAD_SUPPORTED_CHANNELS">
            <td><code>REJECTED_BAD_SUPPORTED_CHANNELS</code></td>
            <td><code>24</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_NO_SHORT_SLOT_TIME_SUPPORT">
            <td><code>DENIED_NO_SHORT_SLOT_TIME_SUPPORT</code></td>
            <td><code>25</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_NO_HT_SUPPORT">
            <td><code>DENIED_NO_HT_SUPPORT</code></td>
            <td><code>27</code></td>
            <td><p>26 reserved.</p>

</td>
        </tr><tr id="StatusCode.R0KH_UNREACHABLE">
            <td><code>R0KH_UNREACHABLE</code></td>
            <td><code>28</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_PCO_TIME_NOT_SUPPORTED">
            <td><code>DENIED_PCO_TIME_NOT_SUPPORTED</code></td>
            <td><code>29</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REFUSED_TEMPORARILY">
            <td><code>REFUSED_TEMPORARILY</code></td>
            <td><code>30</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.ROBUST_MANAGEMENT_POLICY_VIOLATION">
            <td><code>ROBUST_MANAGEMENT_POLICY_VIOLATION</code></td>
            <td><code>31</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.UNSPECIFIED_QOS_FAILURE">
            <td><code>UNSPECIFIED_QOS_FAILURE</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_INSUFFICIENT_BANDWIDTH">
            <td><code>DENIED_INSUFFICIENT_BANDWIDTH</code></td>
            <td><code>33</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_POOR_CHANNEL_CONDITIONS">
            <td><code>DENIED_POOR_CHANNEL_CONDITIONS</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_QOS_NOT_SUPPORTED">
            <td><code>DENIED_QOS_NOT_SUPPORTED</code></td>
            <td><code>35</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REQUEST_DECLINED">
            <td><code>REQUEST_DECLINED</code></td>
            <td><code>37</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.INVALID_PARAMETERS">
            <td><code>INVALID_PARAMETERS</code></td>
            <td><code>38</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_WITH_SUGGESTED_CHANGES">
            <td><code>REJECTED_WITH_SUGGESTED_CHANGES</code></td>
            <td><code>39</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_ELEMENT">
            <td><code>STATUS_INVALID_ELEMENT</code></td>
            <td><code>40</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_GROUP_CIPHER">
            <td><code>STATUS_INVALID_GROUP_CIPHER</code></td>
            <td><code>41</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_PAIRWISE_CIPHER">
            <td><code>STATUS_INVALID_PAIRWISE_CIPHER</code></td>
            <td><code>42</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_AKMP">
            <td><code>STATUS_INVALID_AKMP</code></td>
            <td><code>43</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.UNSUPPORTED_RSNE_VERSION">
            <td><code>UNSUPPORTED_RSNE_VERSION</code></td>
            <td><code>44</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.INVALID_RSNE_CAPABILITIES">
            <td><code>INVALID_RSNE_CAPABILITIES</code></td>
            <td><code>45</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_CIPHER_OUT_OF_POLICY">
            <td><code>STATUS_CIPHER_OUT_OF_POLICY</code></td>
            <td><code>46</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_FOR_DELAY_PERIOD">
            <td><code>REJECTED_FOR_DELAY_PERIOD</code></td>
            <td><code>47</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DLS_NOT_ALLOWED">
            <td><code>DLS_NOT_ALLOWED</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.NOT_PRESENT">
            <td><code>NOT_PRESENT</code></td>
            <td><code>49</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.NOT_QOS_STA">
            <td><code>NOT_QOS_STA</code></td>
            <td><code>50</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_LISTEN_INTERVAL_TOO_LARGE">
            <td><code>DENIED_LISTEN_INTERVAL_TOO_LARGE</code></td>
            <td><code>51</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_FT_ACTION_FRAME_COUNT">
            <td><code>STATUS_INVALID_FT_ACTION_FRAME_COUNT</code></td>
            <td><code>52</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_PMKID">
            <td><code>STATUS_INVALID_PMKID</code></td>
            <td><code>53</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_MDE">
            <td><code>STATUS_INVALID_MDE</code></td>
            <td><code>54</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.STATUS_INVALID_FTE">
            <td><code>STATUS_INVALID_FTE</code></td>
            <td><code>55</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REQUESTED_TCLAS_NOT_SUPPORTED_BY_AP">
            <td><code>REQUESTED_TCLAS_NOT_SUPPORTED_BY_AP</code></td>
            <td><code>56</code></td>
            <td><p>56 is assigned to &quot;REQUESTED_TCLAS_NOT_SUPPORTED_BY_AP&quot; in 802.11-2016, duplicate with 80.
Name below is as listed in the 802.11 Assigned Numbers Authority database.</p>

</td>
        </tr><tr id="StatusCode.INSUFFICIENT_TCLAS_PROCESSING_RESOURCES">
            <td><code>INSUFFICIENT_TCLAS_PROCESSING_RESOURCES</code></td>
            <td><code>57</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.TRY_ANOTHER_BSS">
            <td><code>TRY_ANOTHER_BSS</code></td>
            <td><code>58</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.GAS_ADVERTISEMENT_PROTOCOL_NOT_SUPPORTED">
            <td><code>GAS_ADVERTISEMENT_PROTOCOL_NOT_SUPPORTED</code></td>
            <td><code>59</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.NO_OUTSTANDING_GAS_REQUEST">
            <td><code>NO_OUTSTANDING_GAS_REQUEST</code></td>
            <td><code>60</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.GAS_RESPONSE_NOT_RECEIVED_FROM_SERVER">
            <td><code>GAS_RESPONSE_NOT_RECEIVED_FROM_SERVER</code></td>
            <td><code>61</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.GAS_QUERY_TIMEOUT">
            <td><code>GAS_QUERY_TIMEOUT</code></td>
            <td><code>62</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.GAS_QUERY_RESPONSE_TOO_LARGE">
            <td><code>GAS_QUERY_RESPONSE_TOO_LARGE</code></td>
            <td><code>63</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_HOME_WITH_SUGGESTED_CHANGES">
            <td><code>REJECTED_HOME_WITH_SUGGESTED_CHANGES</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.SERVER_UNREACHABLE">
            <td><code>SERVER_UNREACHABLE</code></td>
            <td><code>65</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_FOR_SSP_PERMISSIONS">
            <td><code>REJECTED_FOR_SSP_PERMISSIONS</code></td>
            <td><code>67</code></td>
            <td><p>66 reserved.</p>

</td>
        </tr><tr id="StatusCode.REFUSED_UNAUTHENTICATED_ACCESS_NOT_SUPPORTED">
            <td><code>REFUSED_UNAUTHENTICATED_ACCESS_NOT_SUPPORTED</code></td>
            <td><code>68</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.INVALID_RSNE">
            <td><code>INVALID_RSNE</code></td>
            <td><code>72</code></td>
            <td><p>69-71 reserved.</p>

</td>
        </tr><tr id="StatusCode.U_APSD_COEXISTANCE_NOT_SUPPORTED">
            <td><code>U_APSD_COEXISTANCE_NOT_SUPPORTED</code></td>
            <td><code>73</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.U_APSD_COEX_MODE_NOT_SUPPORTED">
            <td><code>U_APSD_COEX_MODE_NOT_SUPPORTED</code></td>
            <td><code>74</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.BAD_INTERVAL_WITH_U_APSD_COEX">
            <td><code>BAD_INTERVAL_WITH_U_APSD_COEX</code></td>
            <td><code>75</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.ANTI_CLOGGING_TOKEN_REQUIRED">
            <td><code>ANTI_CLOGGING_TOKEN_REQUIRED</code></td>
            <td><code>76</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.UNSUPPORTED_FINITE_CYCLIC_GROUP">
            <td><code>UNSUPPORTED_FINITE_CYCLIC_GROUP</code></td>
            <td><code>77</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.CANNOT_FIND_ALTERNATIVE_TBTT">
            <td><code>CANNOT_FIND_ALTERNATIVE_TBTT</code></td>
            <td><code>78</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.TRANSMISSION_FAILURE">
            <td><code>TRANSMISSION_FAILURE</code></td>
            <td><code>79</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REQUESTED_TCLAS_NOT_SUPPORTED">
            <td><code>REQUESTED_TCLAS_NOT_SUPPORTED</code></td>
            <td><code>80</code></td>
            <td><p>See assignment for 56.</p>

</td>
        </tr><tr id="StatusCode.TCLAS_RESOURCES_EXHAUSTED">
            <td><code>TCLAS_RESOURCES_EXHAUSTED</code></td>
            <td><code>81</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_WITH_SUGGESTED_BSS_TRANSITION">
            <td><code>REJECTED_WITH_SUGGESTED_BSS_TRANSITION</code></td>
            <td><code>82</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECT_WITH_SCHEDULE">
            <td><code>REJECT_WITH_SCHEDULE</code></td>
            <td><code>83</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECT_NO_WAKEUP_SPECIFIED">
            <td><code>REJECT_NO_WAKEUP_SPECIFIED</code></td>
            <td><code>84</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.SUCCESS_POWER_SAVE_MODE">
            <td><code>SUCCESS_POWER_SAVE_MODE</code></td>
            <td><code>85</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.PENDING_ADMITTING_FST_SESSION">
            <td><code>PENDING_ADMITTING_FST_SESSION</code></td>
            <td><code>86</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.PERFORMING_FST_NOW">
            <td><code>PERFORMING_FST_NOW</code></td>
            <td><code>87</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.PENDING_GAP_IN_BA_WINDOW">
            <td><code>PENDING_GAP_IN_BA_WINDOW</code></td>
            <td><code>88</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECT_U_PID_SETTING">
            <td><code>REJECT_U_PID_SETTING</code></td>
            <td><code>89</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REFUSED_EXTERNAL_REASON">
            <td><code>REFUSED_EXTERNAL_REASON</code></td>
            <td><code>92</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REFUSED_AP_OUT_OF_MEMORY">
            <td><code>REFUSED_AP_OUT_OF_MEMORY</code></td>
            <td><code>93</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED">
            <td><code>REJECTED_EMERGENCY_SERVICES_NOT_SUPPORTED</code></td>
            <td><code>94</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.QUERY_RESPONSE_OUTSTANDING">
            <td><code>QUERY_RESPONSE_OUTSTANDING</code></td>
            <td><code>95</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.REJECT_DSE_BAND">
            <td><code>REJECT_DSE_BAND</code></td>
            <td><code>96</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.TCLAS_PROCESSING_TERMINATED">
            <td><code>TCLAS_PROCESSING_TERMINATED</code></td>
            <td><code>97</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.TS_SCHEDULE_CONFLICT">
            <td><code>TS_SCHEDULE_CONFLICT</code></td>
            <td><code>98</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_WITH_SUGGESTED_BAND_AND_CHANNEL">
            <td><code>DENIED_WITH_SUGGESTED_BAND_AND_CHANNEL</code></td>
            <td><code>99</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.MCCAOP_RESERVATION_CONFLICT">
            <td><code>MCCAOP_RESERVATION_CONFLICT</code></td>
            <td><code>100</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.MAF_LIMIT_EXCEEDED">
            <td><code>MAF_LIMIT_EXCEEDED</code></td>
            <td><code>101</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.MCCA_TRACK_LIMIT_EXCEEDED">
            <td><code>MCCA_TRACK_LIMIT_EXCEEDED</code></td>
            <td><code>102</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_DUE_TO_SPECTRUM_MANAGEMENT">
            <td><code>DENIED_DUE_TO_SPECTRUM_MANAGEMENT</code></td>
            <td><code>103</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.DENIED_VHT_NOT_SUPPORTED">
            <td><code>DENIED_VHT_NOT_SUPPORTED</code></td>
            <td><code>104</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.ENABLEMENT_DENIED">
            <td><code>ENABLEMENT_DENIED</code></td>
            <td><code>105</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.RESTRICTION_FROM_AUTHORIZED_GDB">
            <td><code>RESTRICTION_FROM_AUTHORIZED_GDB</code></td>
            <td><code>106</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.AUTHORIZATION_DEENABLED">
            <td><code>AUTHORIZATION_DEENABLED</code></td>
            <td><code>107</code></td>
            <td>
</td>
        </tr><tr id="StatusCode.JOIN_FAILURE">
            <td><code>JOIN_FAILURE</code></td>
            <td><code>256</code></td>
            <td><h2>Reserved values we will use for our own purposes.</h2>
<p>Failure when joining the BSS.</p>

</td>
        </tr><tr id="StatusCode.SPURIOUS_DEAUTH_OR_DISASSOC">
            <td><code>SPURIOUS_DEAUTH_OR_DISASSOC</code></td>
            <td><code>257</code></td>
            <td><p>Authenticate or associate fails due to spurious deauth or diassoc.</p>

</td>
        </tr><tr id="StatusCode.CANCELED">
            <td><code>CANCELED</code></td>
            <td><code>258</code></td>
            <td><p>Connect attempt is canceled</p>

</td>
        </tr><tr id="StatusCode.ESTABLISH_RSNA_FAILURE">
            <td><code>ESTABLISH_RSNA_FAILURE</code></td>
            <td><code>259</code></td>
            <td><p>Failure establishing security association</p>

</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAC_ADDR_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=38">MAC_ADDR_LEN</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_MESH_ID_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=43">MAX_MESH_ID_BYTE_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.99</p>

</td>
        </tr>
    <tr id="MAX_MGMT_FRAME_MAC_HEADER_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=57">MAX_MGMT_FRAME_MAC_HEADER_BYTE_LEN</a></td>
            <td>
                    <code>28</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>IEEE Std 802.11-2016, 9.3.3.2</p>

</td>
        </tr>
    <tr id="MAX_MMPDU_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=47">MAX_MMPDU_BYTE_LEN</a></td>
            <td>
                    <code>2304</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>IEEE Std 802.11-2016, 9.2.4.7</p>

</td>
        </tr>
    <tr id="MAX_SSID_BYTE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=13">MAX_SSID_BYTE_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>IEEE Std 802.11-2016, 9.4.2.2
The maximum length of an SSID is 32 bytes, even when the SSID should be
interpreted using UTF-8 encoding (see Table 9-135). While every length in
the 802.11 standard is byte oriented, the word BYTE is included in the
name of this constant to emphasize the importance that it not be applied
to the length of a UTF-8 encoded string.</p>

</td>
        </tr>
    <tr id="MAX_UNIQUE_CHANNEL_NUMBERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=35">MAX_UNIQUE_CHANNEL_NUMBERS</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The limit on the number of channels in a list of unique channel numbers is 255
since a channel number in IEEE 802.11-2016 cannot exceed one octet and channel
numbers must be non-zero. See IEEE 802.11-2016 9.4.2.18 Supported Channels
element for an example element that assumes a channel number does not exceed
one octet.</p>

</td>
        </tr>
    <tr id="MAX_VHT_MPDU_BYTE_LEN_0">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=49">MAX_VHT_MPDU_BYTE_LEN_0</a></td>
            <td>
                    <code>3895</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VHT_MPDU_BYTE_LEN_1">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=51">MAX_VHT_MPDU_BYTE_LEN_1</a></td>
            <td>
                    <code>7991</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VHT_MPDU_BYTE_LEN_2">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=53">MAX_VHT_MPDU_BYTE_LEN_2</a></td>
            <td>
                    <code>11454</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="SSID_LIST_MAX">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=27">SSID_LIST_MAX</a></td>
            <td>
                    <code>84</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The limit on the number of SSIDs is 84 because an SSID List IE can contain no
more than 84 one byte SSIDs. (Specifying a zero byte SSID in an SSID List with
more than one SSID is valid but unnecessary since it is the wildcard SSID.)</p>

</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MacAddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=39">MacAddr</a></td>
            <td>
                <code>array</code>[<code><a class='link' href='#MAC_ADDR_LEN'>MAC_ADDR_LEN</a></code>]</td>
            <td>
</td>
        </tr><tr id="Ssid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.ieee80211/constants.fidl;l=14">Ssid</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_SSID_BYTE_LEN'>MAX_SSID_BYTE_LEN</a></code>]</td>
            <td>
</td>
        </tr></table>

