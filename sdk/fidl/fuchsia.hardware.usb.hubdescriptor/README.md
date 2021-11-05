<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.usb.hubdescriptor





## **STRUCTS**

### Usb2Payload  {#Usb2Payload data-text="Usb2Payload"}
*Defined in [fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=46)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Usb2Payload.device_removable">
            <td><code>device_removable</code></td>
            <td>
                <code>uint8[4]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Usb2Payload.port_pwr_ctrl_mask">
            <td><code>port_pwr_ctrl_mask</code></td>
            <td>
                <code>uint8[4]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Usb3Payload  {#Usb3Payload data-text="Usb3Payload"}
*Defined in [fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=53)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Usb3Payload.b_hub_hdr_dec_lat">
            <td><code>b_hub_hdr_dec_lat</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Usb3Payload.w_hub_delay">
            <td><code>w_hub_delay</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Usb3Payload.device_removable">
            <td><code>device_removable</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UsbHubDescriptor  {#UsbHubDescriptor data-text="UsbHubDescriptor"}
*Defined in [fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=67)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbHubDescriptor.b_desc_length">
            <td><code>b_desc_length</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbHubDescriptor.b_descriptor_type">
            <td><code>b_descriptor_type</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbHubDescriptor.b_nbr_ports">
            <td><code>b_nbr_ports</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbHubDescriptor.w_hub_characteristics">
            <td><code>w_hub_characteristics</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbHubDescriptor.b_power_on2_pwr_good">
            <td><code>b_power_on2_pwr_good</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbHubDescriptor.b_hub_contr_current">
            <td><code>b_hub_contr_current</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbHubDescriptor.payload">
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#UsbHubDescriptorPayload'>UsbHubDescriptorPayload</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### UsbPortStatus  {#UsbPortStatus data-text="UsbPortStatus"}
*Defined in [fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=79)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UsbPortStatus.w_port_status">
            <td><code>w_port_status</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="UsbPortStatus.w_port_change">
            <td><code>w_port_change</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### UsbHubDescriptorPayload [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#UsbHubDescriptorPayload data-text="UsbHubDescriptorPayload"}
*Defined in [fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=60)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="UsbHubDescriptorPayload.hs">
            <td>1</td>
            <td><code>hs</code></td>
            <td>
                <code><a class='link' href='#Usb2Payload'>Usb2Payload</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UsbHubDescriptorPayload.ss">
            <td>2</td>
            <td><code>ss</code></td>
            <td>
                <code><a class='link' href='#Usb3Payload'>Usb3Payload</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="USB_C_BH_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=102">USB_C_BH_PORT_RESET</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_CONFIG_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=104">USB_C_PORT_CONFIG_ERROR</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=97">USB_C_PORT_CONNECTION</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=98">USB_C_PORT_ENABLE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_HIGH_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=107">USB_C_PORT_HIGH_SPEED</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_INDICATOR_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=109">USB_C_PORT_INDICATOR_CONTROL</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_LINK_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=103">USB_C_PORT_LINK_STATE</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_LOW_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=106">USB_C_PORT_LOW_SPEED</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=100">USB_C_PORT_OVER_CURRENT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=105">USB_C_PORT_POWER</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=101">USB_C_PORT_RESET</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=99">USB_C_PORT_SUSPEND</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_C_PORT_TEST_MODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=108">USB_C_PORT_TEST_MODE</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_BH_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=40">USB_FEATURE_BH_PORT_RESET</a></td>
            <td>
                    <code>28</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_BH_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=41">USB_FEATURE_C_BH_PORT_RESET</a></td>
            <td>
                    <code>29</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_HUB_LOCAL_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=18">USB_FEATURE_C_HUB_LOCAL_POWER</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_HUB_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=19">USB_FEATURE_C_HUB_OVER_CURRENT</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_PORT_CONFIG_ERROR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=38">USB_FEATURE_C_PORT_CONFIG_ERROR</a></td>
            <td>
                    <code>26</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=28">USB_FEATURE_C_PORT_CONNECTION</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=29">USB_FEATURE_C_PORT_ENABLE</a></td>
            <td>
                    <code>17</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_PORT_LINK_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=37">USB_FEATURE_C_PORT_LINK_STATE</a></td>
            <td>
                    <code>25</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=31">USB_FEATURE_C_PORT_OVER_CURRENT</a></td>
            <td>
                    <code>19</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=32">USB_FEATURE_C_PORT_RESET</a></td>
            <td>
                    <code>20</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_C_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=30">USB_FEATURE_C_PORT_SUSPEND</a></td>
            <td>
                    <code>18</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_FORCE_LINKPM_ACCEPT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=42">USB_FEATURE_FORCE_LINKPM_ACCEPT</a></td>
            <td>
                    <code>30</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=20">USB_FEATURE_PORT_CONNECTION</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=21">USB_FEATURE_PORT_ENABLE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_INDICATOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=34">USB_FEATURE_PORT_INDICATOR</a></td>
            <td>
                    <code>22</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_LINK_STATE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=25">USB_FEATURE_PORT_LINK_STATE</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_LOW_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=27">USB_FEATURE_PORT_LOW_SPEED</a></td>
            <td>
                    <code>9</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=23">USB_FEATURE_PORT_OVER_CURRENT</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=26">USB_FEATURE_PORT_POWER</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_REMOTE_WAKE_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=39">USB_FEATURE_PORT_REMOTE_WAKE_MASK</a></td>
            <td>
                    <code>27</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=24">USB_FEATURE_PORT_RESET</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=22">USB_FEATURE_PORT_SUSPEND</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_TEST">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=33">USB_FEATURE_PORT_TEST</a></td>
            <td>
                    <code>21</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_U1_TIMEOUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=35">USB_FEATURE_PORT_U1_TIMEOUT</a></td>
            <td>
                    <code>23</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_FEATURE_PORT_U2_TIMEOUT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=36">USB_FEATURE_PORT_U2_TIMEOUT</a></td>
            <td>
                    <code>24</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_HUB_DESC_TYPE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=14">USB_HUB_DESC_TYPE</a></td>
            <td>
                    <code>41</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_HUB_DESC_TYPE_SS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=15">USB_HUB_DESC_TYPE_SS</a></td>
            <td>
                    <code>42</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_HUB_SET_DEPTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=11">USB_HUB_SET_DEPTH</a></td>
            <td>
                    <code>12</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_CONNECTION">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=85">USB_PORT_CONNECTION</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_ENABLE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=86">USB_PORT_ENABLE</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_HIGH_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=92">USB_PORT_HIGH_SPEED</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_INDICATOR_CONTROL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=94">USB_PORT_INDICATOR_CONTROL</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_LOW_SPEED">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=91">USB_PORT_LOW_SPEED</a></td>
            <td>
                    <code>512</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_OVER_CURRENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=88">USB_PORT_OVER_CURRENT</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_POWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=90">USB_PORT_POWER</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_RESET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=89">USB_PORT_RESET</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=87">USB_PORT_SUSPEND</a></td>
            <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_PORT_TEST_MODE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=93">USB_PORT_TEST_MODE</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_RECIP_HUB">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=7">USB_RECIP_HUB</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="USB_RECIP_PORT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.usb.hubdescriptor/hub-descriptor.fidl;l=8">USB_RECIP_PORT</a></td>
            <td>
                    <code>35</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



