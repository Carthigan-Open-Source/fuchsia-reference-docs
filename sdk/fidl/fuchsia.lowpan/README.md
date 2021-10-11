<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.lowpan





## **STRUCTS**

### BeaconInfo  {#BeaconInfo data-text="BeaconInfo"}
*Defined in [fuchsia.lowpan/beacon_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/beacon_info.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BeaconInfo.identity">
            <td><code>identity</code></td>
            <td>
                <code><a class='link' href='#Identity'>Identity</a></code>
            </td>
            <td><p>The identity of the network being advertised by
this beacon.</p>

</td>
            <td>No default</td>
        </tr><tr id="BeaconInfo.rssi">
            <td><code>rssi</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>RSSI of the beacon, measured in dBm.
If unspecified, set to -128 (<code>RSSI_UNSPECIFIED</code>).</p>

</td>
            <td>No default</td>
        </tr><tr id="BeaconInfo.lqi">
            <td><code>lqi</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Link Quality Index (LQI) of the beacon.</p>
<ul>
<li>A value of 0 (<code>LQI_UNSPECIFIED</code>) indicates that the LQI
was not set.</li>
<li>A value of 1 indicates the worst possible
quality where the decoded beacon is still valid.</li>
<li>A value of 255 indicates the best possible
quality that can be recognized by the radio
hardware.</li>
<li>Values 2-254 are intended to represent relative
quality levels evenly distributed between the
worst and best, with lower values always
indicating a worse quality than higher values.</li>
</ul>

</td>
            <td>No default</td>
        </tr><tr id="BeaconInfo.address">
            <td><code>address</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16]</code>
            </td>
            <td><p>The MAC address associated with this beacon.</p>

</td>
            <td>No default</td>
        </tr><tr id="BeaconInfo.flags">
            <td><code>flags</code></td>
            <td>
                <code>vector&lt;int32&gt;[32]</code>
            </td>
            <td><p>A collection of integers representing any
flags associated with this beacon, like
<code>BEACON_INFO_FLAG_CAN_ASSIST</code>.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Ipv6Subnet  {#Ipv6Subnet data-text="Ipv6Subnet"}
*Defined in [fuchsia.lowpan/misc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=26)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv6Subnet.addr">
            <td><code>addr</code></td>
            <td>
                <code><a class='link' href='../fuchsia.net/'>fuchsia.net</a>/<a class='link' href='../fuchsia.net/#Ipv6Address'>Ipv6Address</a></code>
            </td>
            <td><p>The IPv6 address of the subnet.</p>

</td>
            <td>No default</td>
        </tr><tr id="Ipv6Subnet.prefix_len">
            <td><code>prefix_len</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The length of the IPv6 prefix for the subnet.
Must be between 0 and 128, inclusive.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ProvisioningParams  {#ProvisioningParams data-text="ProvisioningParams"}
*Defined in [fuchsia.lowpan/provisioning_params.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/provisioning_params.fidl;l=6)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProvisioningParams.identity">
            <td><code>identity</code></td>
            <td>
                <code><a class='link' href='#Identity'>Identity</a></code>
            </td>
            <td><p>The identity of the network.</p>

</td>
            <td>No default</td>
        </tr><tr id="ProvisioningParams.credential">
            <td><code>credential</code></td>
            <td>
                <code><a class='link' href='#Credential'>Credential</a>?</code>
            </td>
            <td><p>The credential used to authenticate to
the network.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ConnectivityState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ConnectivityState}
Type: <code>int32</code>

*Defined in [fuchsia.lowpan/state.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/state.fidl;l=10)*

<p>LoWPAN Connectivity State</p>
<p>This enum describes the level of connectivity being provided
by a device.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ConnectivityState.INACTIVE">
            <td><code>INACTIVE</code></td>
            <td><code>1</code></td>
            <td><p>Inactive state.</p>
<p>In this state the device is unprovisioned and administratively
disabled (inactive).</p>
<p>This state can always be explicitly entered by calling <code>Leave</code>
followed by <code>SetActive(false)</code>.</p>

</td>
        </tr><tr id="ConnectivityState.READY">
            <td><code>READY</code></td>
            <td><code>2</code></td>
            <td><p>Ready state.</p>
<p>In this state the device is provisioned for a network, but is
administratively disabled (inactive).</p>
<p>This state can be directly entered with the following actions
based on the current connectivity state:</p>
<ul>
<li><code>INACTIVE</code>: by calling <code>ProvisionNetwork(...)</code>.</li>
<li><code>ATTACHING</code>, <code>ATTACHED</code>, <code>ISOLATED</code>, <code>COMMISSIONING</code>: by calling <code>SetActive(false)</code>.</li>
</ul>

</td>
        </tr><tr id="ConnectivityState.OFFLINE">
            <td><code>OFFLINE</code></td>
            <td><code>3</code></td>
            <td><p>Offline state.</p>
<p>In this state the device is administratively enabled (active)
but is not provisioned and thus has no network to attach to.</p>
<p>This state can be directly entered with the following actions
based on the current connectivity state:</p>
<ul>
<li><code>INACTIVE</code>: by calling <code>SetActive(true)</code>.</li>
<li><code>ATTACHING</code>, <code>ATTACHED</code>, <code>ISOLATED</code>, <code>COMMISSIONING</code>: by calling <code>Leave()</code>.</li>
</ul>

</td>
        </tr><tr id="ConnectivityState.ATTACHING">
            <td><code>ATTACHING</code></td>
            <td><code>4</code></td>
            <td><p>Attaching state.</p>
<p>In this state the device is administratively enabled
(active) and either provisioned for a network or shortly
about to become provisioned for a network.</p>
<p>The interface enters this state when it starts the process
of trying to find other nodes so that it can attach to any
pre-existing network fragment, or when it is in the process
of calculating the optimal values for unspecified parameters
when forming a new network.</p>
<p>This state can be directly entered with the following actions
based on the current connectivity state:</p>
<ul>
<li><code>READY</code>: by calling <code>SetActive(true)</code></li>
<li><code>OFFLINE</code>, <code>ATTACHING</code>, <code>ATTACHED</code>, <code>ISOLATED</code>, <code>COMMISSIONING</code>:
by calling <code>ProvisionNetwork(...)</code>, <code>FormNetwork(...)</code>, or <code>JoinNetwork(...)</code></li>
</ul>

</td>
        </tr><tr id="ConnectivityState.ATTACHED">
            <td><code>ATTACHED</code></td>
            <td><code>5</code></td>
            <td><p>Attached state.</p>
<p>In this state the device is both administratively enabled
(active) and provisioned for a network. The device is an
active participant on the network and can communicate with
peers.</p>
<p>This state usually implies that peers are available, but that
may not actually be the case due to current network conditions
or privacy-protecting measures.</p>
<p>This state cannot generally be entered directly, rather
the device will enter this state automatically from the
<code>ATTACHING</code> or <code>ISOLATED</code> states once connectivity has been
(re)established.</p>

</td>
        </tr><tr id="ConnectivityState.ISOLATED">
            <td><code>ISOLATED</code></td>
            <td><code>6</code></td>
            <td><p>Isolated state.</p>
<p>In this state the device is both administratively enabled
(active) and provisioned for a network. However, the device
has no connectivity because there are no peers in range on
the provisioned network.</p>
<p>Once peer devices on the same network come into range
the connectivity state will eventually switch back to
<code>ATTACHED</code>, indicating restored connectivity with at least
one peer.</p>
<p>This state cannot generally be entered directly, rather
the device may enter this state automatically from the
<code>ATTACHING</code> or <code>ATTACHED</code> states.</p>

</td>
        </tr><tr id="ConnectivityState.COMMISSIONING">
            <td><code>COMMISSIONING</code></td>
            <td><code>7</code></td>
            <td><p>Commissioning state.</p>
<p>Currently unused, but will later be used to
support in-band commissioning. It is usually appropriate
to consider this as a synonym for the <code>ATTACHING</code> state
except that the device remains unprovisioned.</p>

</td>
        </tr></table>

### Role [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Role}
Type: <code>int32</code>

*Defined in [fuchsia.lowpan/role.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/role.fidl;l=9)*

<p>LoWPAN Role Type.</p>
<p>This type describes the role a device can assume on a network.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Role.DETACHED">
            <td><code>DETACHED</code></td>
            <td><code>1</code></td>
            <td><p>Detached role. The interface is not
currently participating on the network,
either because it cannot find a parent</p>

</td>
        </tr><tr id="Role.END_DEVICE">
            <td><code>END_DEVICE</code></td>
            <td><code>2</code></td>
            <td><p>End-device role. End devices do not route
traffic on behalf of other nodes.</p>

</td>
        </tr><tr id="Role.ROUTER">
            <td><code>ROUTER</code></td>
            <td><code>3</code></td>
            <td><p>Router role. Routers help route traffic
around the mesh network.</p>
<p>Note that this role is independent of the
device being a &quot;border router&quot;.</p>
<p>Not all network types support this role.</p>

</td>
        </tr><tr id="Role.SLEEPY_END_DEVICE">
            <td><code>SLEEPY_END_DEVICE</code></td>
            <td><code>4</code></td>
            <td><p>Sleepy End-Device role.</p>
<p>End devices with this role are nominally asleep,
waking up periodically to check in with their
parent to see if there are packets destined for
them. Such devices are capable of extraordinarily
low power consumption, but packet latency can be
on the order of dozens of seconds(depending on how
the node is configured). Not all network types
support this role.</p>
<p>Not all network types support this role.</p>

</td>
        </tr><tr id="Role.SLEEPY_ROUTER">
            <td><code>SLEEPY_ROUTER</code></td>
            <td><code>5</code></td>
            <td><p>Sleepy-router role.</p>
<p>Routers with this role are nominally asleep,
waking up periodically to check in with
other routers and their children.</p>
<p>Not all network types support this role.</p>

</td>
        </tr><tr id="Role.LEADER">
            <td><code>LEADER</code></td>
            <td><code>6</code></td>
            <td><p>Leader role.</p>
<p>On Thread networks, for each partition/fragment
one router is designated as the &quot;leader&quot;, which
means that it is considered authoritative for
all network data. In most cases this role can be
considered as a synonym to Role::ROUTER.</p>
<p>Not all network types support this role.</p>

</td>
        </tr><tr id="Role.COORDINATOR">
            <td><code>COORDINATOR</code></td>
            <td><code>7</code></td>
            <td><p>Coordinator role.</p>
<p>Not all network types support this role.</p>

</td>
        </tr></table>



## **TABLES**

### ChannelInfo  {#ChannelInfo data-text="ChannelInfo"}


*Defined in [fuchsia.lowpan/channel_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/channel_info.fidl;l=6)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ChannelInfo.index">
            <td>1</td>
            <td><code>index</code></td>
            <td>
                <code><a class='link' href='#ChannelIndex'>ChannelIndex</a></code>
            </td>
            <td><p>The index used by the interface to identify
this channel.</p>

</td>
        </tr><tr id="ChannelInfo.id">
            <td>2</td>
            <td><code>id</code></td>
            <td>
                <code>string[16]</code>
            </td>
            <td><p>Human-readable identifier for channel.</p>
<p>For most network types, this is just
the string representation of the index.
However, some network types might have
non-integer ways of identifying specific
channels. This field allows the application
to display the name of the channel correctly
under such circumstances.</p>
<p>The allowed characters include:</p>
<ul>
<li>Dash (<code>-</code>), Underscore (<code>_</code>), Plus(<code>+</code>), Semicolon(<code>:</code>)</li>
<li>Numbers (<code>0</code>-<code>9</code>)</li>
<li>Letters (<code>a</code>-<code>z</code>, <code>A</code>-<code>Z</code>)</li>
</ul>

</td>
        </tr><tr id="ChannelInfo.max_transmit_power">
            <td>3</td>
            <td><code>max_transmit_power</code></td>
            <td>
                <code>int32</code>
            </td>
            <td><p>The maximum transmit power allowed on
this channel, in dBm.</p>

</td>
        </tr><tr id="ChannelInfo.spectrum_center_frequency">
            <td>4</td>
            <td><code>spectrum_center_frequency</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The center RF frequency of this channel, in Hz.</p>
<p>For example, 802.15.4 has the following values:</p>
<p>Channel | Center Frequency (Hz)
--------|----------------------
11      | 2,405,000,000
12      | 2,410,000,000
13      | 2,415,000,000
14      | 2,420,000,000
15      | 2,425,000,000
16      | 2,430,000,000
17      | 2,435,000,000
18      | 2,440,000,000
19      | 2,445,000,000
20      | 2,450,000,000
21      | 2,455,000,000
22      | 2,460,000,000
23      | 2,465,000,000
24      | 2,470,000,000
25      | 2,475,000,000
26      | 2,480,000,000</p>

</td>
        </tr><tr id="ChannelInfo.spectrum_bandwidth">
            <td>5</td>
            <td><code>spectrum_bandwidth</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The RF spectrum bandwidth used by this
channel where the power level is expected to
be higher than -20dBr, in Hz.</p>
<p>For example, 802.15.4 channels 11 thru 26 would
have the value 2,000,000 (2 MHz).</p>

</td>
        </tr><tr id="ChannelInfo.masked_by_regulatory_domain">
            <td>6</td>
            <td><code>masked_by_regulatory_domain</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates if this channel is masked by the
current regulatory domain and is thus unable
to be used.</p>

</td>
        </tr></table>

### Identity  {#Identity data-text="Identity"}


*Defined in [fuchsia.lowpan/identity.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/identity.fidl;l=6)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Identity.raw_name">
            <td>1</td>
            <td><code>raw_name</code></td>
            <td>
                <code>vector&lt;uint8&gt;[63]</code>
            </td>
            <td><p>The raw bytes for the network name.
This is typically a <a href="https://tools.ietf.org/html/rfc3454">StringPrep'd</a> UTF8 encoding.</p>
<p>Note that extra care must be taken when displaying
this value to users, since there are many ways
to make visually similar UTF8 strings that
have differing bytecode representations.</p>

</td>
        </tr><tr id="Identity.xpanid">
            <td>2</td>
            <td><code>xpanid</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>Extended PANID.</p>

</td>
        </tr><tr id="Identity.net_type">
            <td>3</td>
            <td><code>net_type</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>String identifying the type of network.</p>
<p>Well-known protocol ids are associated with
specific string values (like &quot;org.threadgroup.std.thread&quot;
or &quot;org.zigbee.std.zigbee-ip&quot;). For unknown protocol ids,
the string will map to something like
<code>fuchsia.lowpan.net_type.802.15.4.pid.XX</code>, where <code>XX</code> is
the value of the protocol id from a 802.14.5 beacon.
This field is optional when joining, forming, or provisioning.</p>

</td>
        </tr><tr id="Identity.channel">
            <td>4</td>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#ChannelIndex'>ChannelIndex</a></code>
            </td>
            <td><p>Channel Index.</p>

</td>
        </tr><tr id="Identity.panid">
            <td>5</td>
            <td><code>panid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>PANID for 802.14.5-based networks (or the equivalent).</p>

</td>
        </tr><tr id="Identity.mesh_local_prefix">
            <td>6</td>
            <td><code>mesh_local_prefix</code></td>
            <td>
                <code><a class='link' href='#Ipv6Prefix'>Ipv6Prefix</a></code>
            </td>
            <td><p>IPv6 Mesh-local prefix.</p>
<p>This parameter allows you to determine the mesh-local
IPv6 prefix for the current network, or to specify one
when provisioning the interface for a network or forming
a new network.</p>
<p>The prefix length is always 64 bits, so only the upper
64 bits of the value are used: the least significant bits
must be ignored when read and zero when set.</p>
<p>This field is ignored when supplied to <code>JoinNetwork()</code>.</p>

</td>
        </tr></table>

### JoinerCommissioningParams  {#JoinerCommissioningParams data-text="JoinerCommissioningParams"}


*Defined in [fuchsia.lowpan/joiner_commissioning_params.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/joiner_commissioning_params.fidl;l=17)*

<p>Parameters for joiner commissioning.</p>
<p>More information:
https://www.threadgroup.org/Portals/0/documents/support/CommissioningWhitePaper_658_2.pdf</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="JoinerCommissioningParams.pskd">
            <td>1</td>
            <td><code>pskd</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Commissioning PSKd. Required.</p>

</td>
        </tr><tr id="JoinerCommissioningParams.provisioning_url">
            <td>2</td>
            <td><code>provisioning_url</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>Provisioning URL. Optional.</p>

</td>
        </tr><tr id="JoinerCommissioningParams.vendor_name">
            <td>3</td>
            <td><code>vendor_name</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Vendor name. Optional.</p>

</td>
        </tr><tr id="JoinerCommissioningParams.vendor_model">
            <td>4</td>
            <td><code>vendor_model</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>Vendor model. Optional.</p>

</td>
        </tr><tr id="JoinerCommissioningParams.vendor_sw_version">
            <td>5</td>
            <td><code>vendor_sw_version</code></td>
            <td>
                <code>string[16]</code>
            </td>
            <td><p>Vendor Software Version. Optional.</p>

</td>
        </tr><tr id="JoinerCommissioningParams.vendor_data_string">
            <td>6</td>
            <td><code>vendor_data_string</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>Vendor data string. Optional.</p>

</td>
        </tr></table>



## **UNIONS**

### Credential [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Credential data-text="Credential"}
*Defined in [fuchsia.lowpan/credential.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/credential.fidl;l=13)*

<p>Describes a LoWPAN credential.</p>
<p>Currently only supports a symmetric master key,
but may be extended in the future to support other
types of credentials, such as passwords, PAKE
secrets, or a reference to a certificate/private-key
pair.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Credential.master_key">
            <td>1</td>
            <td><code>master_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;[32]</code>
            </td>
            <td><p>Describes a symmetric key credential.</p>
<p>The size of the symmetric key is defined by the
underlying network technology. For Thread this
is a 16-byte value.</p>
<p>Note that this value is not a password.</p>

</td>
        </tr></table>

### JoinParams [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#JoinParams data-text="JoinParams"}
*Defined in [fuchsia.lowpan/join_params.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/join_params.fidl;l=7)*

<p>Parameters for DeviceExtra::JoinNetwork command.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="JoinParams.provisioning_parameter">
            <td>1</td>
            <td><code>provisioning_parameter</code></td>
            <td>
                <code><a class='link' href='#ProvisioningParams'>ProvisioningParams</a></code>
            </td>
            <td><p>Attempts to find and join a known pre-existing network.</p>

</td>
        </tr><tr id="JoinParams.joiner_parameter">
            <td>2</td>
            <td><code>joiner_parameter</code></td>
            <td>
                <code><a class='link' href='#JoinerCommissioningParams'>JoinerCommissioningParams</a></code>
            </td>
            <td><p>Attempts to find and join an unknown pre-existing network
that is configured to accept and provision devices with
the given shared secret, or PSKd. This allows new devices to
join existing networks without knowing the credentials for
the specific network.</p>

</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BEACON_INFO_FLAG_CAN_ASSIST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/beacon_info.fidl;l=6">BEACON_INFO_FLAG_CAN_ASSIST</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="CHANNEL_UNSPECIFIED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=10">CHANNEL_UNSPECIFIED</a></td>
            <td>
                    <code>65535</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="LQI_UNSPECIFIED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=8">LQI_UNSPECIFIED</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_CHANNELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=12">MAX_CHANNELS</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NET_TYPE_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=13">MAX_NET_TYPE_LEN</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_PROVISION_URL_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/joiner_commissioning_params.fidl;l=6">MAX_PROVISION_URL_LEN</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VENDOR_DATA_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/joiner_commissioning_params.fidl;l=10">MAX_VENDOR_DATA_LEN</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VENDOR_MODEL_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/joiner_commissioning_params.fidl;l=8">MAX_VENDOR_MODEL_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VENDOR_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/joiner_commissioning_params.fidl;l=7">MAX_VENDOR_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_VENDOR_SW_VER_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/joiner_commissioning_params.fidl;l=9">MAX_VENDOR_SW_VER_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="NET_TYPE_RAW_6LOWPAN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=18">NET_TYPE_RAW_6LOWPAN</a></td>
            <td><code>fuchsia.lowpan.net_type.6lowpan</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    <tr id="NET_TYPE_THREAD_1_X">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=15">NET_TYPE_THREAD_1_X</a></td>
            <td><code>org.threadgroup.std.thread.1</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    <tr id="NET_TYPE_UNKNOWN_802_15_4_PID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=17">NET_TYPE_UNKNOWN_802_15_4_PID</a></td>
            <td><code>fuchsia.lowpan.net_type.802.15.4.pid</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    <tr id="NET_TYPE_ZIGBEE_IP_1_X">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=16">NET_TYPE_ZIGBEE_IP_1_X</a></td>
            <td><code>org.zigbee.std.zigbee-ip.1</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    <tr id="PSKD_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/joiner_commissioning_params.fidl;l=11">PSKD_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="RSSI_UNSPECIFIED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=9">RSSI_UNSPECIFIED</a></td>
            <td>
                    <code>-128</code>
                </td>
                <td><code>int8</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChannelIndex">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=22">ChannelIndex</a></td>
            <td>
                <code>uint16</code></td>
            <td>
</td>
        </tr><tr id="Ipv6Prefix">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=24">Ipv6Prefix</a></td>
            <td>
                <code>fuchsia.net/Ipv6Address</code></td>
            <td>
</td>
        </tr><tr id="NetworkType">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/misc.fidl;l=20">NetworkType</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_NET_TYPE_LEN'>MAX_NET_TYPE_LEN</a></code>]</td>
            <td>
</td>
        </tr></table>

