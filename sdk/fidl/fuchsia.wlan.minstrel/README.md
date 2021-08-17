<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.wlan.minstrel





## **STRUCTS**

### Peer  {#Peer data-text="Peer"}
*Defined in [fuchsia.wlan.minstrel/wlan_minstrel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.minstrel/wlan_minstrel.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Peer.mac_addr">
            <td><code>mac_addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.wlan.ieee80211/'>fuchsia.wlan.ieee80211</a>/<a class='link' href='../fuchsia.wlan.ieee80211/#MacAddr'>MacAddr</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Peer.max_tp">
            <td><code>max_tp</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Peer.max_probability">
            <td><code>max_probability</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Peer.basic_highest">
            <td><code>basic_highest</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Peer.basic_max_probability">
            <td><code>basic_max_probability</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Peer.probes">
            <td><code>probes</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Peer.entries">
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StatsEntry'>StatsEntry</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Peers  {#Peers data-text="Peers"}
*Defined in [fuchsia.wlan.minstrel/wlan_minstrel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.minstrel/wlan_minstrel.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Peers.peers">
            <td><code>peers</code></td>
            <td>
                <code>vector&lt;array&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StatsEntry  {#StatsEntry data-text="StatsEntry"}
*Defined in [fuchsia.wlan.minstrel/wlan_minstrel.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wlan.minstrel/wlan_minstrel.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StatsEntry.tx_vector_idx">
            <td><code>tx_vector_idx</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.tx_vec_desc">
            <td><code>tx_vec_desc</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.success_cur">
            <td><code>success_cur</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.attempts_cur">
            <td><code>attempts_cur</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.probability">
            <td><code>probability</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.cur_tp">
            <td><code>cur_tp</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.success_total">
            <td><code>success_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.attempts_total">
            <td><code>attempts_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.probes_total">
            <td><code>probes_total</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StatsEntry.probe_cycles_skipped">
            <td><code>probe_cycles_skipped</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













