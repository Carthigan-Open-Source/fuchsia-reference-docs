<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.stats





## **STRUCTS**

### AntennaId  {#AntennaId data-text="AntennaId"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=69)*

<p>Identifier for antenna.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AntennaId.freq">
            <td><code>freq</code></td>
            <td>
                <code><a class='link' href='#AntennaFreq'>AntennaFreq</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AntennaId.index">
            <td><code>index</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>0 indexed antenna number of freq.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ApMlmeStats  {#ApMlmeStats data-text="ApMlmeStats"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=182)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ApMlmeStats.not_used">
            <td><code>not_used</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ClientMlmeStats  {#ClientMlmeStats data-text="ClientMlmeStats"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=164)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ClientMlmeStats.svc_msg">
            <td><code>svc_msg</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.data_frame">
            <td><code>data_frame</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.mgmt_frame">
            <td><code>mgmt_frame</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.tx_frame">
            <td><code>tx_frame</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.rx_frame">
            <td><code>rx_frame</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.assoc_data_rssi">
            <td><code>assoc_data_rssi</code></td>
            <td>
                <code><a class='link' href='#RssiStats'>RssiStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.beacon_rssi">
            <td><code>beacon_rssi</code></td>
            <td>
                <code><a class='link' href='#RssiStats'>RssiStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.noise_floor_histograms">
            <td><code>noise_floor_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NoiseFloorHistogram'>NoiseFloorHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Noise floor histogram(s).</p>

</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.rssi_histograms">
            <td><code>rssi_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RssiHistogram'>RssiHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Received signal strength indicator (RSSI) histogram(s).</p>

</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.rx_rate_index_histograms">
            <td><code>rx_rate_index_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RxRateIndexHistogram'>RxRateIndexHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Received rate index histogram(s).</p>

</td>
            <td>No default</td>
        </tr><tr id="ClientMlmeStats.snr_histograms">
            <td><code>snr_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SnrHistogram'>SnrHistogram</a>&gt;[8]</code>
            </td>
            <td><p>Signal to noise ratio (SNR) histogram(s).</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Counter  {#Counter data-text="Counter"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=6)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Counter.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Counter.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DispatcherStats  {#DispatcherStats data-text="DispatcherStats"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=21)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DispatcherStats.any_packet">
            <td><code>any_packet</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DispatcherStats.mgmt_frame">
            <td><code>mgmt_frame</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DispatcherStats.ctrl_frame">
            <td><code>ctrl_frame</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DispatcherStats.data_frame">
            <td><code>data_frame</code></td>
            <td>
                <code><a class='link' href='#PacketCounter'>PacketCounter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### HistBucket  {#HistBucket data-text="HistBucket"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=40)*

<p>Histogram bucket.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="HistBucket.bucket_index">
            <td><code>bucket_index</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Index into a lookup table for each histogram type. The lookup table for each type is
described below in the comments for each type.</p>

</td>
            <td>No default</td>
        </tr><tr id="HistBucket.num_samples">
            <td><code>num_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The count of samples in the bucket.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### IfaceStats  {#IfaceStats data-text="IfaceStats"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=193)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IfaceStats.dispatcher_stats">
            <td><code>dispatcher_stats</code></td>
            <td>
                <code><a class='link' href='#DispatcherStats'>DispatcherStats</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="IfaceStats.mlme_stats">
            <td><code>mlme_stats</code></td>
            <td>
                <code><a class='link' href='#MlmeStats'>MlmeStats</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NoiseFloorHistogram  {#NoiseFloorHistogram data-text="NoiseFloorHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=83)*

<p>Histogram for noise floor samples.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NoiseFloorHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NoiseFloorHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="NoiseFloorHistogram.noise_floor_samples">
            <td><code>noise_floor_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;[255]</code>
            </td>
            <td><p>Sparse histogram of noise floor of current channel in dBm. Each sample's bucket_index is an
index into this list of dBm values: [-255, -254, ... -1]. For example, if
noise_floor_samples contains a HistBucket with bucket_index = 165 and num_samples = 50, that
means there were 50 frames counted that had a noise floor of -90 dBm.</p>

</td>
            <td>No default</td>
        </tr><tr id="NoiseFloorHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>0</td>
        </tr>
</table>

### PacketCounter  {#PacketCounter data-text="PacketCounter"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=11)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PacketCounter.in">
            <td><code>in</code></td>
            <td>
                <code><a class='link' href='#Counter'>Counter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PacketCounter.out">
            <td><code>out</code></td>
            <td>
                <code><a class='link' href='#Counter'>Counter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PacketCounter.drop">
            <td><code>drop</code></td>
            <td>
                <code><a class='link' href='#Counter'>Counter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PacketCounter.in_bytes">
            <td><code>in_bytes</code></td>
            <td>
                <code><a class='link' href='#Counter'>Counter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PacketCounter.out_bytes">
            <td><code>out_bytes</code></td>
            <td>
                <code><a class='link' href='#Counter'>Counter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PacketCounter.drop_bytes">
            <td><code>drop_bytes</code></td>
            <td>
                <code><a class='link' href='#Counter'>Counter</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RssiHistogram  {#RssiHistogram data-text="RssiHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=131)*

<p>Histogram for received signal strength indicator (RSSI).</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RssiHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RssiHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="RssiHistogram.rssi_samples">
            <td><code>rssi_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;[255]</code>
            </td>
            <td><p>Sparse histogram of RSSI of AP in dBm. Each sample's bucket_index is an index
into this list of dBm values: [-255, -254, ... -1]. For example, if rssi_samples
contains a HistBucket with bucket_index = 225 and num_samples = 50, that means
there were 50 frames counted that had a signal level of -30 dBm.</p>

</td>
            <td>No default</td>
        </tr><tr id="RssiHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>0</td>
        </tr>
</table>

### RssiStats  {#RssiStats data-text="RssiStats"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=33)*

<p>RssiStats count the occurrence of the RSSIs.
RSSI value r's occurrence is counted in the bin[-r],
where r is defined in [-128, 0] in dBm.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RssiStats.hist">
            <td><code>hist</code></td>
            <td>
                <code>vector&lt;uint64&gt;[129]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RxRateIndexHistogram  {#RxRateIndexHistogram data-text="RxRateIndexHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=97)*

<p>Histogram for received data rate.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RxRateIndexHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RxRateIndexHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="RxRateIndexHistogram.rx_rate_index_samples">
            <td><code>rx_rate_index_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;[196]</code>
            </td>
            <td><p>Sparse histogram of count of received frames for each rate. Each sample's bucket_index is an
index into this lookup table:
0-3: B-MCS 0-3
4-11: G-MCS 0-7
12-27: N-MCS 0-15 (BW20)
28-43: N-MCS 0-15 (BW40)
44-59: N-MCS 0-15 (BW20:SGI)
60-75: N-MCS 0-15 (BW40:SGI)
76-85: AC-MCS 0-9 (VHT:BW20:NSS1)
86-95: AC-MCS 0-9 (VHT:BW20:NSS2)
96-105: AC-MCS 0-9 (VHT:BW40:NSS1)
106-115: AC-MCS 0-9 (VHT:BW40:NSS2)
116-125: AC-MCS 0-9 (VHT:BW80:NSS1)
126-135: AC-MCS 0-9 (VHT:BW80:NSS2)
136-145: AC-MCS 0-9 (VHT:BW20:NSS1:SGI)
146-155: AC-MCS 0-9 (VHT:BW20:NSS2:SGI)
156-165: AC-MCS 0-9 (VHT:BW40:NSS1:SGI)
166-175: AC-MCS 0-9 (VHT:BW40:NSS2:SGI)
176-185: AC-MCS 0-9 (VHT:BW80:NSS1:SGI)
186-195: AC-MCS 0-9 (VHT:BW80:NSS2:SGI)</p>
<p>For example, if rx_rate_index_samples contains a HistBucket with bucket_index = 75
and num_samples = 50, that means there were 50 frames counted that had a rate corresponding
to N-MCS 15 (BW40:SGI).</p>

</td>
            <td>No default</td>
        </tr><tr id="RxRateIndexHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>0</td>
        </tr>
</table>

### SnrHistogram  {#SnrHistogram data-text="SnrHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=145)*

<p>Histogram for signal to noise ratio (SNR).</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SnrHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SnrHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>

</td>
            <td>No default</td>
        </tr><tr id="SnrHistogram.snr_samples">
            <td><code>snr_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;[256]</code>
            </td>
            <td><p>Sparse histogram of signal to noise ratio in dB. Each sample's bucket_index is an index
into this list of dB values: [0, 1, ... 255]. For example, if snr_samples contains a
HistBucket with value = 60 and num_samples = 50, that means there were 50 frames
counted that had a SNR of 60 dB.</p>

</td>
            <td>No default</td>
        </tr><tr id="SnrHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AntennaFreq [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AntennaFreq}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=61)*

<p>Antenna frequency.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AntennaFreq.ANTENNA_2_G">
            <td><code>ANTENNA_2_G</code></td>
            <td><code>1</code></td>
            <td><p>2.4 GHz.</p>

</td>
        </tr><tr id="AntennaFreq.ANTENNA_5_G">
            <td><code>ANTENNA_5_G</code></td>
            <td><code>2</code></td>
            <td><p>5 GHz.</p>

</td>
        </tr></table>

### HistScope [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HistScope}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=77)*

<p>The scope of the histogram, e.g. if the histogram contains data for the entire station, or has
data for just a single antenna.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HistScope.STATION">
            <td><code>STATION</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="HistScope.PER_ANTENNA">
            <td><code>PER_ANTENNA</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### MlmeStats [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MlmeStats data-text="MlmeStats"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=188)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MlmeStats.client_mlme_stats">
            <td>1</td>
            <td><code>client_mlme_stats</code></td>
            <td>
                <code><a class='link' href='#ClientMlmeStats'>ClientMlmeStats</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MlmeStats.ap_mlme_stats">
            <td>2</td>
            <td><code>ap_mlme_stats</code></td>
            <td>
                <code><a class='link' href='#ApMlmeStats'>ApMlmeStats</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_HISTOGRAMS_PER_TYPE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=161">MAX_HISTOGRAMS_PER_TYPE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>For each histogram type (e.g. RSSI), there can be multiple histograms up to this limit. For
example, an interface might have 1 histogram for station-wide RSSI, but also 1 for each of the
antennas used by the interface.</p>

</td>
        </tr>
    <tr id="MAX_NOISE_FLOOR_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=52">MAX_NOISE_FLOOR_SAMPLES</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>All histograms have a fixed number of buckets. To save space, each histogram type
uses a vector to hold only non-empty buckets (a sparse histogram), with these constants as the
max size of each vector.
Noise floor values range from -255 to -1 dBm.</p>

</td>
        </tr>
    <tr id="MAX_RSSI_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=56">MAX_RSSI_SAMPLES</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>RSSI values range from -255 to -1 dBm.</p>

</td>
        </tr>
    <tr id="MAX_RX_RATE_INDEX_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=54">MAX_RX_RATE_INDEX_SAMPLES</a></td>
            <td>
                    <code>196</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Size of RxRateIndexHistogram lookup table (see comments in RxRateIndexHistogram).</p>

</td>
        </tr>
    <tr id="MAX_SNR_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=58">MAX_SNR_SAMPLES</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>SNR values range from 0 to 255 dB.</p>

</td>
        </tr>
    <tr id="RSSI_BINS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=28">RSSI_BINS</a></td>
            <td>
                    <code>129</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



