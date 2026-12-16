<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wlan.stats

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### AntennaId  {#AntennaId data-text="AntennaId"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=39)*
<p>Identifier for antenna.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="AntennaId.freq">
            <td><code>freq</code></td>
            <td>
                <code><a class='link' href='#AntennaFreq'>AntennaFreq</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="AntennaId.index">
            <td><code>index</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>0 indexed antenna number of freq.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### HistBucket  {#HistBucket data-text="HistBucket"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=10)*
<p>Histogram bucket.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HistBucket.bucket_index">
            <td><code>bucket_index</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Index into a lookup table for each histogram type. The lookup table for each type is
described below in the comments for each type.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="HistBucket.num_samples">
            <td><code>num_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The count of samples in the bucket.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### NoiseFloorHistogram  {#NoiseFloorHistogram data-text="NoiseFloorHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=53)*
<p>Histogram for noise floor samples.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="NoiseFloorHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="NoiseFloorHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="NoiseFloorHistogram.noise_floor_samples">
            <td><code>noise_floor_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;:255</code>
            </td>
            <td><p>Sparse histogram of noise floor of current channel in dBm. Each sample's bucket_index is an
index into this list of dBm values: [-255, -254, ... -1]. For example, if
noise_floor_samples contains a HistBucket with bucket_index = 165 and num_samples = 50, that
means there were 50 frames counted that had a noise floor of -90 dBm.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="NoiseFloorHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RssiHistogram  {#RssiHistogram data-text="RssiHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=101)*
<p>Histogram for received signal strength indicator (RSSI).</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RssiHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="RssiHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RssiHistogram.rssi_samples">
            <td><code>rssi_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;:255</code>
            </td>
            <td><p>Sparse histogram of RSSI of AP in dBm. Each sample's bucket_index is an index
into this list of dBm values: [-255, -254, ... -1]. For example, if rssi_samples
contains a HistBucket with bucket_index = 225 and num_samples = 50, that means
there were 50 frames counted that had a signal level of -30 dBm.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RssiHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### RxRateIndexHistogram  {#RxRateIndexHistogram data-text="RxRateIndexHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=67)*
<p>Histogram for received data rate.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="RxRateIndexHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="RxRateIndexHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="RxRateIndexHistogram.rx_rate_index_samples">
            <td><code>rx_rate_index_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;:196</code>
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
        </tr>
        <tr id="RxRateIndexHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SnrHistogram  {#SnrHistogram data-text="SnrHistogram"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=115)*
<p>Histogram for signal to noise ratio (SNR).</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="SnrHistogram.hist_scope">
            <td><code>hist_scope</code></td>
            <td>
                <code><a class='link' href='#HistScope'>HistScope</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="SnrHistogram.antenna_id">
            <td><code>antenna_id</code></td>
            <td>
                <code><a class='link' href='#AntennaId'>AntennaId</a>?</code>
            </td>
            <td><p>If hist_scope is PER_ANTENNA, antenna_id must be provided.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SnrHistogram.snr_samples">
            <td><code>snr_samples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistBucket'>HistBucket</a>&gt;:256</code>
            </td>
            <td><p>Sparse histogram of signal to noise ratio in dB. Each sample's bucket_index is an index
into this list of dB values: [0, 1, ... 255]. For example, if snr_samples contains a
HistBucket with value = 60 and num_samples = 50, that means there were 50 frames
counted that had a SNR of 60 dB.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="SnrHistogram.invalid_samples">
            <td><code>invalid_samples</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Count of invalid samples encountered, if any.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### UnnamedCounter  {#UnnamedCounter data-text="UnnamedCounter"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=133)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UnnamedCounter.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UnnamedCounter.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UnnamedGauge  {#UnnamedGauge data-text="UnnamedGauge"}
*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=138)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="UnnamedGauge.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="UnnamedGauge.value">
            <td><code>value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### AntennaFreq [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#AntennaFreq data-text="AntennaFreq"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=31)*
<p>Antenna frequency.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="AntennaFreq.ANTENNA_2_G">
<td><h3 id="AntennaFreq.ANTENNA_2_G" class="add-link hide-from-toc">ANTENNA_2_G</h3></td>
            <td><code>1</code></td>
            <td><p>2.4 GHz.</p>
</td>
        </tr>
        <tr id="AntennaFreq.ANTENNA_5_G">
<td><h3 id="AntennaFreq.ANTENNA_5_G" class="add-link hide-from-toc">ANTENNA_5_G</h3></td>
            <td><code>2</code></td>
            <td><p>5 GHz.</p>
</td>
        </tr>
</table>

### GaugeStatistic [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GaugeStatistic data-text="GaugeStatistic"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=193)*
<p>Statistics supported by the Gauge type.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GaugeStatistic.MIN">
<td><h3 id="GaugeStatistic.MIN" class="add-link hide-from-toc">MIN</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="GaugeStatistic.MAX">
<td><h3 id="GaugeStatistic.MAX" class="add-link hide-from-toc">MAX</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="GaugeStatistic.SUM">
<td><h3 id="GaugeStatistic.SUM" class="add-link hide-from-toc">SUM</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="GaugeStatistic.LAST">
<td><h3 id="GaugeStatistic.LAST" class="add-link hide-from-toc">LAST</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="GaugeStatistic.MEAN">
<td><h3 id="GaugeStatistic.MEAN" class="add-link hide-from-toc">MEAN</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
</table>

### HistScope [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#HistScope data-text="HistScope"}
Type: <code>uint8</code>

*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=47)*
<p>The scope of the histogram, e.g. if the histogram contains data for the entire station, or has
data for just a single antenna.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="HistScope.STATION">
<td><h3 id="HistScope.STATION" class="add-link hide-from-toc">STATION</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="HistScope.PER_ANTENNA">
<td><h3 id="HistScope.PER_ANTENNA" class="add-link hide-from-toc">PER_ANTENNA</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### ConnectionSignalReport  {#ConnectionSignalReport data-text="ConnectionSignalReport"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=239)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionSignalReport.primary">
<td><h3 id="ConnectionSignalReport.primary" class="add-link hide-from-toc">1</h3></td>
            <td><code>primary</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelNumber'>ChannelNumber</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionSignalReport.tx_rate_500kbps">
<td><h3 id="ConnectionSignalReport.tx_rate_500kbps" class="add-link hide-from-toc">2</h3></td>
            <td><code>tx_rate_500kbps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionSignalReport.rssi_dbm">
<td><h3 id="ConnectionSignalReport.rssi_dbm" class="add-link hide-from-toc">3</h3></td>
            <td><code>rssi_dbm</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionSignalReport.snr_db">
<td><h3 id="ConnectionSignalReport.snr_db" class="add-link hide-from-toc">4</h3></td>
            <td><code>snr_db</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionSignalReport.bandwidth">
<td><h3 id="ConnectionSignalReport.bandwidth" class="add-link hide-from-toc">5</h3></td>
            <td><code>bandwidth</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelBandwidth'>ChannelBandwidth</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionSignalReport.vht_secondary_80_channel">
<td><h3 id="ConnectionSignalReport.vht_secondary_80_channel" class="add-link hide-from-toc">6</h3></td>
            <td><code>vht_secondary_80_channel</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#ChannelNumber'>ChannelNumber</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionSignalReport.rx_rate_500kbps">
<td><h3 id="ConnectionSignalReport.rx_rate_500kbps" class="add-link hide-from-toc">7</h3></td>
            <td><code>rx_rate_500kbps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Rx rate in units of 500 kbit/s, which are the units used for
Supported Rates in IEEE Std 802.11-2024 9.4.2.3.</p>
<p>Optional. If not set, the Rx rate is unknown (e.g. idle or unsupported).</p>
</td>
        </tr>
</table>

### ConnectionStats  {#ConnectionStats data-text="ConnectionStats"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=164)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ConnectionStats.connection_id">
<td><h3 id="ConnectionStats.connection_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>connection_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>ID of the current connection. Used by WLAN telemetry to determine whether
the current counters and the previous counters belong to the same connection.
If the counters belong to two different connections, telemetry will not diff
between them as it assumes that the driver/firmware has reset the counter
in between.</p>
<p>The driver should set a new connection ID after a successful connection,
reconnection, or roaming attempt, as it's expected that the connection-
related counters would reset on a new connection.</p>
</td>
        </tr>
        <tr id="ConnectionStats.driver_specific_counters">
<td><h3 id="ConnectionStats.driver_specific_counters" class="add-link hide-from-toc">2</h3></td>
            <td><code>driver_specific_counters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UnnamedCounter'>UnnamedCounter</a>&gt;:127</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionStats.driver_specific_gauges">
<td><h3 id="ConnectionStats.driver_specific_gauges" class="add-link hide-from-toc">3</h3></td>
            <td><code>driver_specific_gauges</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UnnamedGauge'>UnnamedGauge</a>&gt;:127</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionStats.rx_unicast_total">
<td><h3 id="ConnectionStats.rx_unicast_total" class="add-link hide-from-toc">4</h3></td>
            <td><code>rx_unicast_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionStats.rx_unicast_drop">
<td><h3 id="ConnectionStats.rx_unicast_drop" class="add-link hide-from-toc">5</h3></td>
            <td><code>rx_unicast_drop</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionStats.rx_multicast">
<td><h3 id="ConnectionStats.rx_multicast" class="add-link hide-from-toc">6</h3></td>
            <td><code>rx_multicast</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionStats.tx_total">
<td><h3 id="ConnectionStats.tx_total" class="add-link hide-from-toc">7</h3></td>
            <td><code>tx_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionStats.tx_drop">
<td><h3 id="ConnectionStats.tx_drop" class="add-link hide-from-toc">8</h3></td>
            <td><code>tx_drop</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="ConnectionStats.wme">
<td><h3 id="ConnectionStats.wme" class="add-link hide-from-toc">9</h3></td>
            <td><code>wme</code></td>
            <td>
                <code><a class='link' href='#WmePacketStats'>WmePacketStats</a></code>
            </td>
            <td></td>
        </tr>
</table>

### IfaceHistogramStats  {#IfaceHistogramStats data-text="IfaceHistogramStats"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=222)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IfaceHistogramStats.noise_floor_histograms">
<td><h3 id="IfaceHistogramStats.noise_floor_histograms" class="add-link hide-from-toc">1</h3></td>
            <td><code>noise_floor_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NoiseFloorHistogram'>NoiseFloorHistogram</a>&gt;:8</code>
            </td>
            <td><p>Noise floor histogram(s).</p>
</td>
        </tr>
        <tr id="IfaceHistogramStats.rssi_histograms">
<td><h3 id="IfaceHistogramStats.rssi_histograms" class="add-link hide-from-toc">2</h3></td>
            <td><code>rssi_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RssiHistogram'>RssiHistogram</a>&gt;:8</code>
            </td>
            <td><p>Received signal strength indicator (RSSI) histogram(s).</p>
</td>
        </tr>
        <tr id="IfaceHistogramStats.rx_rate_index_histograms">
<td><h3 id="IfaceHistogramStats.rx_rate_index_histograms" class="add-link hide-from-toc">3</h3></td>
            <td><code>rx_rate_index_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RxRateIndexHistogram'>RxRateIndexHistogram</a>&gt;:8</code>
            </td>
            <td><p>Received rate index histogram(s).</p>
</td>
        </tr>
        <tr id="IfaceHistogramStats.snr_histograms">
<td><h3 id="IfaceHistogramStats.snr_histograms" class="add-link hide-from-toc">4</h3></td>
            <td><code>snr_histograms</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SnrHistogram'>SnrHistogram</a>&gt;:8</code>
            </td>
            <td><p>Signal to noise ratio (SNR) histogram(s).</p>
</td>
        </tr>
</table>

### IfaceStats  {#IfaceStats data-text="IfaceStats"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=143)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="IfaceStats.connection_stats">
<td><h3 id="IfaceStats.connection_stats" class="add-link hide-from-toc">1</h3></td>
            <td><code>connection_stats</code></td>
            <td>
                <code><a class='link' href='#ConnectionStats'>ConnectionStats</a></code>
            </td>
            <td><p>Stats related to the current connection. May not be set if the client is not connected.</p>
</td>
        </tr>
        <tr id="IfaceStats.driver_specific_counters">
<td><h3 id="IfaceStats.driver_specific_counters" class="add-link hide-from-toc">2</h3></td>
            <td><code>driver_specific_counters</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UnnamedCounter'>UnnamedCounter</a>&gt;:127</code>
            </td>
            <td></td>
        </tr>
        <tr id="IfaceStats.driver_specific_gauges">
<td><h3 id="IfaceStats.driver_specific_gauges" class="add-link hide-from-toc">3</h3></td>
            <td><code>driver_specific_gauges</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#UnnamedGauge'>UnnamedGauge</a>&gt;:127</code>
            </td>
            <td></td>
        </tr>
</table>

### InspectCounterConfig  {#InspectCounterConfig data-text="InspectCounterConfig"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=187)*
<p>Config to associate a driver-specific counter ID with a counter name that is
to be used in Inspect.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectCounterConfig.counter_id">
<td><h3 id="InspectCounterConfig.counter_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>counter_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="InspectCounterConfig.counter_name">
<td><h3 id="InspectCounterConfig.counter_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>counter_name</code></td>
            <td>
                <code>string:127</code>
            </td>
            <td></td>
        </tr>
</table>

### InspectGaugeConfig  {#InspectGaugeConfig data-text="InspectGaugeConfig"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=203)*
<p>Config to associate a driver-specific gauge ID with a gauge name that is
to be used in Inspect.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InspectGaugeConfig.gauge_id">
<td><h3 id="InspectGaugeConfig.gauge_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>gauge_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
        </tr>
        <tr id="InspectGaugeConfig.gauge_name">
<td><h3 id="InspectGaugeConfig.gauge_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>gauge_name</code></td>
            <td>
                <code>string:127</code>
            </td>
            <td></td>
        </tr>
        <tr id="InspectGaugeConfig.statistics">
<td><h3 id="InspectGaugeConfig.statistics" class="add-link hide-from-toc">3</h3></td>
            <td><code>statistics</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#GaugeStatistic'>GaugeStatistic</a>&gt;:5</code>
            </td>
            <td><p>An Inspect time series would be created per statistic.</p>
</td>
        </tr>
</table>

### PacketStats  {#PacketStats data-text="PacketStats"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=150)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketStats.rx">
<td><h3 id="PacketStats.rx" class="add-link hide-from-toc">1</h3></td>
            <td><code>rx</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStats.tx">
<td><h3 id="PacketStats.tx" class="add-link hide-from-toc">2</h3></td>
            <td><code>tx</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStats.tx_drop">
<td><h3 id="PacketStats.tx_drop" class="add-link hide-from-toc">3</h3></td>
            <td><code>tx_drop</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
        <tr id="PacketStats.tx_retries">
<td><h3 id="PacketStats.tx_retries" class="add-link hide-from-toc">4</h3></td>
            <td><code>tx_retries</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr>
</table>

### SignalReport  {#SignalReport data-text="SignalReport"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=233)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SignalReport.connection_signal_report">
<td><h3 id="SignalReport.connection_signal_report" class="add-link hide-from-toc">1</h3></td>
            <td><code>connection_signal_report</code></td>
            <td>
                <code><a class='link' href='#ConnectionSignalReport'>ConnectionSignalReport</a></code>
            </td>
            <td><p>Signal report related to the current connection.
May not be set if the client is not connected.</p>
</td>
        </tr>
</table>

### TelemetrySupport  {#TelemetrySupport data-text="TelemetrySupport"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=210)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="TelemetrySupport.inspect_counter_configs">
<td><h3 id="TelemetrySupport.inspect_counter_configs" class="add-link hide-from-toc">1</h3></td>
            <td><code>inspect_counter_configs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InspectCounterConfig'>InspectCounterConfig</a>&gt;:127</code>
            </td>
            <td><p>Specifies counters that should be logged into Inspect time series</p>
</td>
        </tr>
        <tr id="TelemetrySupport.inspect_gauge_configs">
<td><h3 id="TelemetrySupport.inspect_gauge_configs" class="add-link hide-from-toc">2</h3></td>
            <td><code>inspect_gauge_configs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InspectGaugeConfig'>InspectGaugeConfig</a>&gt;:127</code>
            </td>
            <td><p>Specifies gauges that should be logged into Inspect time series</p>
</td>
        </tr>
</table>

### WmePacketStats  {#WmePacketStats data-text="WmePacketStats"}


*Defined in [fuchsia.wlan.stats/wlan_stats.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=157)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="WmePacketStats.be">
<td><h3 id="WmePacketStats.be" class="add-link hide-from-toc">1</h3></td>
            <td><code>be</code></td>
            <td>
                <code><a class='link' href='#PacketStats'>PacketStats</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WmePacketStats.bk">
<td><h3 id="WmePacketStats.bk" class="add-link hide-from-toc">2</h3></td>
            <td><code>bk</code></td>
            <td>
                <code><a class='link' href='#PacketStats'>PacketStats</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WmePacketStats.vi">
<td><h3 id="WmePacketStats.vi" class="add-link hide-from-toc">3</h3></td>
            <td><code>vi</code></td>
            <td>
                <code><a class='link' href='#PacketStats'>PacketStats</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="WmePacketStats.vo">
<td><h3 id="WmePacketStats.vo" class="add-link hide-from-toc">4</h3></td>
            <td><code>vo</code></td>
            <td>
                <code><a class='link' href='#PacketStats'>PacketStats</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="GAUGE_STATISTIC_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=131">GAUGE_STATISTIC_MAX_LENGTH</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DRIVER_SPECIFIC_COUNTERS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=128">MAX_DRIVER_SPECIFIC_COUNTERS</a></td>
                <td>
                    <code>127</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_DRIVER_SPECIFIC_GAUGES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=129">MAX_DRIVER_SPECIFIC_GAUGES</a></td>
                <td>
                    <code>127</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="MAX_HISTOGRAMS_PER_TYPE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=220">MAX_HISTOGRAMS_PER_TYPE</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=22">MAX_NOISE_FLOOR_SAMPLES</a></td>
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
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=26">MAX_RSSI_SAMPLES</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>RSSI values range from -255 to -1 dBm.</p>
</td>
        </tr>
        <tr id="MAX_RX_RATE_INDEX_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=24">MAX_RX_RATE_INDEX_SAMPLES</a></td>
                <td>
                    <code>196</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Size of RxRateIndexHistogram lookup table (see comments in RxRateIndexHistogram).</p>
</td>
        </tr>
        <tr id="MAX_SNR_SAMPLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=28">MAX_SNR_SAMPLES</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>SNR values range from 0 to 255 dB.</p>
</td>
        </tr>
        <tr id="STAT_NAME_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.stats/wlan_stats.fidl;l=130">STAT_NAME_MAX_LENGTH</a></td>
                <td>
                    <code>127</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
</table>
