<link rel="stylesheet" href="../style.css" />

[TOC]

# zx







## **ENUMS**

### obj_type [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#obj_type}
Type: <code>uint32</code>

*Defined in [zx/zx_common.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=59)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="obj_type.NONE">
            <td><code>NONE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="obj_type.PROCESS">
            <td><code>PROCESS</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="obj_type.THREAD">
            <td><code>THREAD</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="obj_type.VMO">
            <td><code>VMO</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="obj_type.CHANNEL">
            <td><code>CHANNEL</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="obj_type.EVENT">
            <td><code>EVENT</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="obj_type.PORT">
            <td><code>PORT</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="obj_type.INTERRUPT">
            <td><code>INTERRUPT</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="obj_type.PCI_DEVICE">
            <td><code>PCI_DEVICE</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="obj_type.LOG">
            <td><code>LOG</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="obj_type.SOCKET">
            <td><code>SOCKET</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="obj_type.RESOURCE">
            <td><code>RESOURCE</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="obj_type.EVENTPAIR">
            <td><code>EVENTPAIR</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="obj_type.JOB">
            <td><code>JOB</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="obj_type.VMAR">
            <td><code>VMAR</code></td>
            <td><code>18</code></td>
            <td>
</td>
        </tr><tr id="obj_type.FIFO">
            <td><code>FIFO</code></td>
            <td><code>19</code></td>
            <td>
</td>
        </tr><tr id="obj_type.GUEST">
            <td><code>GUEST</code></td>
            <td><code>20</code></td>
            <td>
</td>
        </tr><tr id="obj_type.VCPU">
            <td><code>VCPU</code></td>
            <td><code>21</code></td>
            <td>
</td>
        </tr><tr id="obj_type.TIMER">
            <td><code>TIMER</code></td>
            <td><code>22</code></td>
            <td>
</td>
        </tr><tr id="obj_type.IOMMU">
            <td><code>IOMMU</code></td>
            <td><code>23</code></td>
            <td>
</td>
        </tr><tr id="obj_type.BTI">
            <td><code>BTI</code></td>
            <td><code>24</code></td>
            <td>
</td>
        </tr><tr id="obj_type.PROFILE">
            <td><code>PROFILE</code></td>
            <td><code>25</code></td>
            <td>
</td>
        </tr><tr id="obj_type.PMT">
            <td><code>PMT</code></td>
            <td><code>26</code></td>
            <td>
</td>
        </tr><tr id="obj_type.SUSPEND_TOKEN">
            <td><code>SUSPEND_TOKEN</code></td>
            <td><code>27</code></td>
            <td>
</td>
        </tr><tr id="obj_type.PAGER">
            <td><code>PAGER</code></td>
            <td><code>28</code></td>
            <td>
</td>
        </tr><tr id="obj_type.EXCEPTION">
            <td><code>EXCEPTION</code></td>
            <td><code>29</code></td>
            <td>
</td>
        </tr><tr id="obj_type.CLOCK">
            <td><code>CLOCK</code></td>
            <td><code>30</code></td>
            <td>
</td>
        </tr><tr id="obj_type.STREAM">
            <td><code>STREAM</code></td>
            <td><code>31</code></td>
            <td>
</td>
        </tr><tr id="obj_type.MSI_ALLOCATION">
            <td><code>MSI_ALLOCATION</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="obj_type.MSI_INTERRUPT">
            <td><code>MSI_INTERRUPT</code></td>
            <td><code>33</code></td>
            <td>
</td>
        </tr></table>







## **BITS**

### rights [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#rights}
Type: <code>uint32</code>

*Defined in [zx/rights.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="rights.DUPLICATE">
            <td>DUPLICATE</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="rights.TRANSFER">
            <td>TRANSFER</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="rights.READ">
            <td>READ</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="rights.WRITE">
            <td>WRITE</td>
            <td>8</td>
            <td>
</td>
        </tr><tr id="rights.EXECUTE">
            <td>EXECUTE</td>
            <td>16</td>
            <td>
</td>
        </tr><tr id="rights.MAP">
            <td>MAP</td>
            <td>32</td>
            <td>
</td>
        </tr><tr id="rights.GET_PROPERTY">
            <td>GET_PROPERTY</td>
            <td>64</td>
            <td>
</td>
        </tr><tr id="rights.SET_PROPERTY">
            <td>SET_PROPERTY</td>
            <td>128</td>
            <td>
</td>
        </tr><tr id="rights.ENUMERATE">
            <td>ENUMERATE</td>
            <td>256</td>
            <td>
</td>
        </tr><tr id="rights.DESTROY">
            <td>DESTROY</td>
            <td>512</td>
            <td>
</td>
        </tr><tr id="rights.SET_POLICY">
            <td>SET_POLICY</td>
            <td>1024</td>
            <td>
</td>
        </tr><tr id="rights.GET_POLICY">
            <td>GET_POLICY</td>
            <td>2048</td>
            <td>
</td>
        </tr><tr id="rights.SIGNAL">
            <td>SIGNAL</td>
            <td>4096</td>
            <td>
</td>
        </tr><tr id="rights.SIGNAL_PEER">
            <td>SIGNAL_PEER</td>
            <td>8192</td>
            <td>
</td>
        </tr><tr id="rights.WAIT">
            <td>WAIT</td>
            <td>16384</td>
            <td>
</td>
        </tr><tr id="rights.INSPECT">
            <td>INSPECT</td>
            <td>32768</td>
            <td>
</td>
        </tr><tr id="rights.MANAGE_JOB">
            <td>MANAGE_JOB</td>
            <td>65536</td>
            <td>
</td>
        </tr><tr id="rights.MANAGE_PROCESS">
            <td>MANAGE_PROCESS</td>
            <td>131072</td>
            <td>
</td>
        </tr><tr id="rights.MANAGE_THREAD">
            <td>MANAGE_THREAD</td>
            <td>262144</td>
            <td>
</td>
        </tr><tr id="rights.APPLY_PROFILE">
            <td>APPLY_PROFILE</td>
            <td>524288</td>
            <td>
</td>
        </tr><tr id="rights.MANAGE_SOCKET">
            <td>MANAGE_SOCKET</td>
            <td>1048576</td>
            <td>
</td>
        </tr><tr id="rights.SAME_RIGHTS">
            <td>SAME_RIGHTS</td>
            <td>2147483648</td>
            <td>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="CHANNEL_MAX_MSG_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=54">CHANNEL_MAX_MSG_BYTES</a></td>
            <td>
                    <code>65536</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="CHANNEL_MAX_MSG_HANDLES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=55">CHANNEL_MAX_MSG_HANDLES</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="DEFAULT_CHANNEL_RIGHTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=39">DEFAULT_CHANNEL_RIGHTS</a></td>
            
            <td>
</td>
        </tr>
    <tr id="DEFAULT_EVENT_RIGHTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=41">DEFAULT_EVENT_RIGHTS</a></td>
            
            <td>
</td>
        </tr>
    <tr id="MAX_CPUS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=57">MAX_CPUS</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=56">MAX_NAME_LEN</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="RIGHTS_BASIC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=34">RIGHTS_BASIC</a></td>
            
            <td>
</td>
        </tr>
    <tr id="RIGHTS_IO">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=35">RIGHTS_IO</a></td>
            
            <td>
</td>
        </tr>
    <tr id="RIGHTS_POLICY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=37">RIGHTS_POLICY</a></td>
            
            <td>
</td>
        </tr>
    <tr id="RIGHTS_PROPERTY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/rights.fidl;l=36">RIGHTS_PROPERTY</a></td>
            
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="duration">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=22">duration</a></td>
            <td>
                <code>int64</code></td>
            <td>
</td>
        </tr><tr id="gpaddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=40">gpaddr</a></td>
            <td>
                <code>uint64</code></td>
            <td>
</td>
        </tr><tr id="koid">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=28">koid</a></td>
            <td>
                <code>uint64</code></td>
            <td>
</td>
        </tr><tr id="off">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=43">off</a></td>
            <td>
                <code>uint64</code></td>
            <td>
</td>
        </tr><tr id="paddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=34">paddr</a></td>
            <td>
                <code>uint64</code></td>
            <td>
</td>
        </tr><tr id="paddr32">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=37">paddr32</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr><tr id="procarg">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=46">procarg</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr><tr id="signals">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=49">signals</a></td>
            <td>
                <code>uint32</code></td>
            <td>
</td>
        </tr><tr id="status">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=15">status</a></td>
            <td>
                <code>int32</code></td>
            <td>
</td>
        </tr><tr id="ticks">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=25">ticks</a></td>
            <td>
                <code>int64</code></td>
            <td>
</td>
        </tr><tr id="time">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=19">time</a></td>
            <td>
                <code>int64</code></td>
            <td>
</td>
        </tr><tr id="vaddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:zircon/vdso/zx_common.fidl;l=31">vaddr</a></td>
            <td>
                <code>uint64</code></td>
            <td>
</td>
        </tr></table>

