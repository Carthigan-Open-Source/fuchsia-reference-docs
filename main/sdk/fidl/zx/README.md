<link rel="stylesheet" href="../style.css" />

[TOC]
# zx

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>




## **ENUMS**

### ObjType [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ObjType data-text="ObjType"}
Type: <code>uint32</code>

*Defined in [zx/zx_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=66)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ObjType.NONE">
<td><h3 id="ObjType.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.PROCESS">
<td><h3 id="ObjType.PROCESS" class="add-link hide-from-toc">PROCESS</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.THREAD">
<td><h3 id="ObjType.THREAD" class="add-link hide-from-toc">THREAD</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.VMO">
<td><h3 id="ObjType.VMO" class="add-link hide-from-toc">VMO</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.CHANNEL">
<td><h3 id="ObjType.CHANNEL" class="add-link hide-from-toc">CHANNEL</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.EVENT">
<td><h3 id="ObjType.EVENT" class="add-link hide-from-toc">EVENT</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.PORT">
<td><h3 id="ObjType.PORT" class="add-link hide-from-toc">PORT</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.INTERRUPT">
<td><h3 id="ObjType.INTERRUPT" class="add-link hide-from-toc">INTERRUPT</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.PCI_DEVICE">
<td><h3 id="ObjType.PCI_DEVICE" class="add-link hide-from-toc">PCI_DEVICE</h3></td>
            <td><code>11</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.LOG">
<td><h3 id="ObjType.LOG" class="add-link hide-from-toc">LOG</h3></td>
            <td><code>12</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.SOCKET">
<td><h3 id="ObjType.SOCKET" class="add-link hide-from-toc">SOCKET</h3></td>
            <td><code>14</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.RESOURCE">
<td><h3 id="ObjType.RESOURCE" class="add-link hide-from-toc">RESOURCE</h3></td>
            <td><code>15</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.EVENTPAIR">
<td><h3 id="ObjType.EVENTPAIR" class="add-link hide-from-toc">EVENTPAIR</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.JOB">
<td><h3 id="ObjType.JOB" class="add-link hide-from-toc">JOB</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.VMAR">
<td><h3 id="ObjType.VMAR" class="add-link hide-from-toc">VMAR</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.FIFO">
<td><h3 id="ObjType.FIFO" class="add-link hide-from-toc">FIFO</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.GUEST">
<td><h3 id="ObjType.GUEST" class="add-link hide-from-toc">GUEST</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.VCPU">
<td><h3 id="ObjType.VCPU" class="add-link hide-from-toc">VCPU</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.TIMER">
<td><h3 id="ObjType.TIMER" class="add-link hide-from-toc">TIMER</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.IOMMU">
<td><h3 id="ObjType.IOMMU" class="add-link hide-from-toc">IOMMU</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.BTI">
<td><h3 id="ObjType.BTI" class="add-link hide-from-toc">BTI</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.PROFILE">
<td><h3 id="ObjType.PROFILE" class="add-link hide-from-toc">PROFILE</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.PMT">
<td><h3 id="ObjType.PMT" class="add-link hide-from-toc">PMT</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.SUSPEND_TOKEN">
<td><h3 id="ObjType.SUSPEND_TOKEN" class="add-link hide-from-toc">SUSPEND_TOKEN</h3></td>
            <td><code>27</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.PAGER">
<td><h3 id="ObjType.PAGER" class="add-link hide-from-toc">PAGER</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.EXCEPTION">
<td><h3 id="ObjType.EXCEPTION" class="add-link hide-from-toc">EXCEPTION</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.CLOCK">
<td><h3 id="ObjType.CLOCK" class="add-link hide-from-toc">CLOCK</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.STREAM">
<td><h3 id="ObjType.STREAM" class="add-link hide-from-toc">STREAM</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.MSI">
<td><h3 id="ObjType.MSI" class="add-link hide-from-toc">MSI</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.IOB">
<td><h3 id="ObjType.IOB" class="add-link hide-from-toc">IOB</h3></td>
            <td><code>33</code></td>
            <td></td>
        </tr>
        <tr id="ObjType.COUNTER">
<td><h3 id="ObjType.COUNTER" class="add-link hide-from-toc">COUNTER</h3></td>
            <td><code>34</code></td>
            <td></td>
        </tr>
</table>




## **BITS**

### Rights [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Rights data-text="Rights"}
Type: <code>uint32</code>

*Defined in [zx/rights.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=7)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Rights.DUPLICATE">
<td><h3 id="Rights.DUPLICATE" class="add-link hide-from-toc">DUPLICATE</h3></td>
            <td>1</td>
            <td></td>
        </tr>
        <tr id="Rights.TRANSFER">
<td><h3 id="Rights.TRANSFER" class="add-link hide-from-toc">TRANSFER</h3></td>
            <td>2</td>
            <td></td>
        </tr>
        <tr id="Rights.READ">
<td><h3 id="Rights.READ" class="add-link hide-from-toc">READ</h3></td>
            <td>4</td>
            <td></td>
        </tr>
        <tr id="Rights.WRITE">
<td><h3 id="Rights.WRITE" class="add-link hide-from-toc">WRITE</h3></td>
            <td>8</td>
            <td></td>
        </tr>
        <tr id="Rights.EXECUTE">
<td><h3 id="Rights.EXECUTE" class="add-link hide-from-toc">EXECUTE</h3></td>
            <td>16</td>
            <td></td>
        </tr>
        <tr id="Rights.MAP">
<td><h3 id="Rights.MAP" class="add-link hide-from-toc">MAP</h3></td>
            <td>32</td>
            <td></td>
        </tr>
        <tr id="Rights.GET_PROPERTY">
<td><h3 id="Rights.GET_PROPERTY" class="add-link hide-from-toc">GET_PROPERTY</h3></td>
            <td>64</td>
            <td></td>
        </tr>
        <tr id="Rights.SET_PROPERTY">
<td><h3 id="Rights.SET_PROPERTY" class="add-link hide-from-toc">SET_PROPERTY</h3></td>
            <td>128</td>
            <td></td>
        </tr>
        <tr id="Rights.ENUMERATE">
<td><h3 id="Rights.ENUMERATE" class="add-link hide-from-toc">ENUMERATE</h3></td>
            <td>256</td>
            <td></td>
        </tr>
        <tr id="Rights.DESTROY">
<td><h3 id="Rights.DESTROY" class="add-link hide-from-toc">DESTROY</h3></td>
            <td>512</td>
            <td></td>
        </tr>
        <tr id="Rights.SET_POLICY">
<td><h3 id="Rights.SET_POLICY" class="add-link hide-from-toc">SET_POLICY</h3></td>
            <td>1024</td>
            <td></td>
        </tr>
        <tr id="Rights.GET_POLICY">
<td><h3 id="Rights.GET_POLICY" class="add-link hide-from-toc">GET_POLICY</h3></td>
            <td>2048</td>
            <td></td>
        </tr>
        <tr id="Rights.SIGNAL">
<td><h3 id="Rights.SIGNAL" class="add-link hide-from-toc">SIGNAL</h3></td>
            <td>4096</td>
            <td></td>
        </tr>
        <tr id="Rights.SIGNAL_PEER">
<td><h3 id="Rights.SIGNAL_PEER" class="add-link hide-from-toc">SIGNAL_PEER</h3></td>
            <td>8192</td>
            <td></td>
        </tr>
        <tr id="Rights.WAIT">
<td><h3 id="Rights.WAIT" class="add-link hide-from-toc">WAIT</h3></td>
            <td>16384</td>
            <td></td>
        </tr>
        <tr id="Rights.INSPECT">
<td><h3 id="Rights.INSPECT" class="add-link hide-from-toc">INSPECT</h3></td>
            <td>32768</td>
            <td></td>
        </tr>
        <tr id="Rights.MANAGE_JOB">
<td><h3 id="Rights.MANAGE_JOB" class="add-link hide-from-toc">MANAGE_JOB</h3></td>
            <td>65536</td>
            <td></td>
        </tr>
        <tr id="Rights.MANAGE_PROCESS">
<td><h3 id="Rights.MANAGE_PROCESS" class="add-link hide-from-toc">MANAGE_PROCESS</h3></td>
            <td>131072</td>
            <td></td>
        </tr>
        <tr id="Rights.MANAGE_THREAD">
<td><h3 id="Rights.MANAGE_THREAD" class="add-link hide-from-toc">MANAGE_THREAD</h3></td>
            <td>262144</td>
            <td></td>
        </tr>
        <tr id="Rights.APPLY_PROFILE">
<td><h3 id="Rights.APPLY_PROFILE" class="add-link hide-from-toc">APPLY_PROFILE</h3></td>
            <td>524288</td>
            <td></td>
        </tr>
        <tr id="Rights.MANAGE_SOCKET">
<td><h3 id="Rights.MANAGE_SOCKET" class="add-link hide-from-toc">MANAGE_SOCKET</h3></td>
            <td>1048576</td>
            <td></td>
        </tr>
        <tr id="Rights.OP_CHILDREN">
<td><h3 id="Rights.OP_CHILDREN" class="add-link hide-from-toc">OP_CHILDREN</h3></td>
            <td>2097152</td>
            <td></td>
        </tr>
        <tr id="Rights.RESIZE">
<td><h3 id="Rights.RESIZE" class="add-link hide-from-toc">RESIZE</h3></td>
            <td>4194304</td>
            <td></td>
        </tr>
        <tr id="Rights.ATTACH_VMO">
<td><h3 id="Rights.ATTACH_VMO" class="add-link hide-from-toc">ATTACH_VMO</h3></td>
            <td>8388608</td>
            <td></td>
        </tr>
        <tr id="Rights.MANAGE_VMO">
<td><h3 id="Rights.MANAGE_VMO" class="add-link hide-from-toc">MANAGE_VMO</h3></td>
            <td>16777216</td>
            <td></td>
        </tr>
        <tr id="Rights.SAME_RIGHTS">
<td><h3 id="Rights.SAME_RIGHTS" class="add-link hide-from-toc">SAME_RIGHTS</h3></td>
            <td>2147483648</td>
            <td></td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CHANNEL_MAX_MSG_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=60">CHANNEL_MAX_MSG_BYTES</a></td>
                <td>
                    <code>65536</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="CHANNEL_MAX_MSG_HANDLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=61">CHANNEL_MAX_MSG_HANDLES</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="DEFAULT_CHANNEL_RIGHTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=43">DEFAULT_CHANNEL_RIGHTS</a></td>
            <td></td>
        </tr>
        <tr id="DEFAULT_EVENT_RIGHTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=45">DEFAULT_EVENT_RIGHTS</a></td>
            <td></td>
        </tr>
        <tr id="IOB_MAX_REGIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=62">IOB_MAX_REGIONS</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="MAX_CPUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=64">MAX_CPUS</a></td>
                <td>
                    <code>512</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=63">MAX_NAME_LEN</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="RIGHTS_BASIC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=38">RIGHTS_BASIC</a></td>
            <td></td>
        </tr>
        <tr id="RIGHTS_IO">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=39">RIGHTS_IO</a></td>
            <td></td>
        </tr>
        <tr id="RIGHTS_POLICY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=41">RIGHTS_POLICY</a></td>
            <td></td>
        </tr>
        <tr id="RIGHTS_PROPERTY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=40">RIGHTS_PROPERTY</a></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Duration">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=41">Duration</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="DurationBoot">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=45">DurationBoot</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="DurationMono">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=43">DurationMono</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="InstantBoot">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=31">InstantBoot</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="InstantBootTicks">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=38">InstantBootTicks</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="InstantMono">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=29">InstantMono</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="InstantMonoTicks">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=36">InstantMonoTicks</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="Koid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=48">Koid</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="Off">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=51">Off</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr>
        <tr id="Result">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=18">Result</a></td>
            <td>
                <code>int32</code></td>
            <td></td>
        </tr>
        <tr id="Signals">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=55">Signals</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="Status">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=15">Status</a></td>
            <td>
                <code>int32</code></td>
            <td></td>
        </tr>
        <tr id="Ticks">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=34">Ticks</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
        <tr id="Time">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=27">Time</a></td>
            <td>
                <code>int64</code></td>
            <td></td>
        </tr>
</table>
