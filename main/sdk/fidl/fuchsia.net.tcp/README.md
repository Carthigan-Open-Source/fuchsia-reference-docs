<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.net.tcp

<p>TCP types used across multiple FIDL endpoints.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 29</span></div>




## **ENUMS**

### CongestionControlState [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CongestionControlState data-text="CongestionControlState"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.tcp/tcp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tcp/tcp.fidl;l=11)*
<p>TCP congestion control state machine state.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CongestionControlState.OPEN">
<td><h3 id="CongestionControlState.OPEN" class="add-link hide-from-toc">OPEN</h3></td>
            <td><code>0</code></td>
            <td><p>No indication of duplicate ACKs or loss. Everything is fine.</p>
</td>
        </tr>
        <tr id="CongestionControlState.DISORDER">
<td><h3 id="CongestionControlState.DISORDER" class="add-link hide-from-toc">DISORDER</h3></td>
            <td><code>1</code></td>
            <td><p>Received SACK blocks duplicate ACKs, assumed to be due to packet loss
or reordering.</p>
</td>
        </tr>
        <tr id="CongestionControlState.CONGESTION_WINDOW_REDUCED">
<td><h3 id="CongestionControlState.CONGESTION_WINDOW_REDUCED" class="add-link hide-from-toc">CONGESTION_WINDOW_REDUCED</h3></td>
            <td><code>2</code></td>
            <td><p>Sending rate reduced due to congestion signal. This is either an ECN or
local queue overrun.</p>
</td>
        </tr>
        <tr id="CongestionControlState.RECOVERY">
<td><h3 id="CongestionControlState.RECOVERY" class="add-link hide-from-toc">RECOVERY</h3></td>
            <td><code>3</code></td>
            <td><p>Sender has entered either fast recovery (after seeing enough duplicate
ACKs) or SACK-based recovery</p>
</td>
        </tr>
        <tr id="CongestionControlState.LOSS">
<td><h3 id="CongestionControlState.LOSS" class="add-link hide-from-toc">LOSS</h3></td>
            <td><code>4</code></td>
            <td><p>Sender hit RTO and entered slow start. Exits when all retransmitted
packets have been ACKed.</p>
</td>
        </tr>
</table>

### State [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#State data-text="State"}
Type: <code>uint32</code>

*Defined in [fuchsia.net.tcp/tcp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tcp/tcp.fidl;l=30)*
<p>TCP state machine state.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="State.ESTABLISHED">
<td><h3 id="State.ESTABLISHED" class="add-link hide-from-toc">ESTABLISHED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="State.SYN_SENT">
<td><h3 id="State.SYN_SENT" class="add-link hide-from-toc">SYN_SENT</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="State.SYN_RECV">
<td><h3 id="State.SYN_RECV" class="add-link hide-from-toc">SYN_RECV</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="State.FIN_WAIT1">
<td><h3 id="State.FIN_WAIT1" class="add-link hide-from-toc">FIN_WAIT1</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="State.FIN_WAIT2">
<td><h3 id="State.FIN_WAIT2" class="add-link hide-from-toc">FIN_WAIT2</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="State.TIME_WAIT">
<td><h3 id="State.TIME_WAIT" class="add-link hide-from-toc">TIME_WAIT</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="State.CLOSE">
<td><h3 id="State.CLOSE" class="add-link hide-from-toc">CLOSE</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="State.CLOSE_WAIT">
<td><h3 id="State.CLOSE_WAIT" class="add-link hide-from-toc">CLOSE_WAIT</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="State.LAST_ACK">
<td><h3 id="State.LAST_ACK" class="add-link hide-from-toc">LAST_ACK</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="State.LISTEN">
<td><h3 id="State.LISTEN" class="add-link hide-from-toc">LISTEN</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="State.CLOSING">
<td><h3 id="State.CLOSING" class="add-link hide-from-toc">CLOSING</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### Info  {#Info data-text="Info"}


*Defined in [fuchsia.net.tcp/tcp.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.net.tcp/tcp.fidl;l=45)*
<p>TCP protocol state.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Info.state">
<td><h3 id="Info.state" class="add-link hide-from-toc">1</h3></td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
            <td><p>The current state of the TCP state machine.</p>
</td>
        </tr>
        <tr id="Info.ca_state">
<td><h3 id="Info.ca_state" class="add-link hide-from-toc">2</h3></td>
            <td><code>ca_state</code></td>
            <td>
                <code><a class='link' href='#CongestionControlState'>CongestionControlState</a></code>
            </td>
            <td><p>The current state of the TCP congention avoidance state machine.</p>
</td>
        </tr>
        <tr id="Info.rto_usec">
<td><h3 id="Info.rto_usec" class="add-link hide-from-toc">11</h3></td>
            <td><code>rto_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The current RTO value in microseconds.</p>
</td>
        </tr>
        <tr id="Info.tcpi_snd_mss">
<td><h3 id="Info.tcpi_snd_mss" class="add-link hide-from-toc">13</h3></td>
            <td><code>tcpi_snd_mss</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum segment size (MSS) this endpoint can send.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Info.tcpi_rcv_mss">
<td><h3 id="Info.tcpi_rcv_mss" class="add-link hide-from-toc">14</h3></td>
            <td><code>tcpi_rcv_mss</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The maximum segment size (MSS) this endpoint can receive.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
        <tr id="Info.tcpi_last_data_sent_msec">
<td><h3 id="Info.tcpi_last_data_sent_msec" class="add-link hide-from-toc">20</h3></td>
            <td><code>tcpi_last_data_sent_msec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Time since data was last sent on the connection in milliseconds.</p>
</td>
        </tr>
        <tr id="Info.tcpi_last_ack_recv_msec">
<td><h3 id="Info.tcpi_last_ack_recv_msec" class="add-link hide-from-toc">23</h3></td>
            <td><code>tcpi_last_ack_recv_msec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Time since the most recent ACK was received in milliseconds.</p>
</td>
        </tr>
        <tr id="Info.rtt_usec">
<td><h3 id="Info.rtt_usec" class="add-link hide-from-toc">26</h3></td>
            <td><code>rtt_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The estimated smoothed roundtrip time in microseconds.</p>
</td>
        </tr>
        <tr id="Info.rtt_var_usec">
<td><h3 id="Info.rtt_var_usec" class="add-link hide-from-toc">27</h3></td>
            <td><code>rtt_var_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The smoothed mean deviation of the roundtrip time in microseconds.</p>
</td>
        </tr>
        <tr id="Info.snd_ssthresh">
<td><h3 id="Info.snd_ssthresh" class="add-link hide-from-toc">28</h3></td>
            <td><code>snd_ssthresh</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The sending slow start threshold in segments.</p>
</td>
        </tr>
        <tr id="Info.snd_cwnd">
<td><h3 id="Info.snd_cwnd" class="add-link hide-from-toc">29</h3></td>
            <td><code>snd_cwnd</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The current sending congestion window in segments.</p>
</td>
        </tr>
        <tr id="Info.tcpi_total_retrans">
<td><h3 id="Info.tcpi_total_retrans" class="add-link hide-from-toc">34</h3></td>
            <td><code>tcpi_total_retrans</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The total number of retransmission events.</p>
</td>
        </tr>
        <tr id="Info.tcpi_segs_out">
<td><h3 id="Info.tcpi_segs_out" class="add-link hide-from-toc">39</h3></td>
            <td><code>tcpi_segs_out</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total number of segments transmitted.</p>
</td>
        </tr>
        <tr id="Info.tcpi_segs_in">
<td><h3 id="Info.tcpi_segs_in" class="add-link hide-from-toc">40</h3></td>
            <td><code>tcpi_segs_in</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total number of segments received.</p>
</td>
        </tr>
        <tr id="Info.reorder_seen">
<td><h3 id="Info.reorder_seen" class="add-link hide-from-toc">54</h3></td>
            <td><code>reorder_seen</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the connection thinks it has ever seen reordering.</p>
</td>
        </tr>
</table>




