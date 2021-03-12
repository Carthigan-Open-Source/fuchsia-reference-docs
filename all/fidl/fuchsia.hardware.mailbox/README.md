[TOC]

# fuchsia.hardware.mailbox


## **PROTOCOLS**

## Mailbox {#Mailbox}
*Defined in [fuchsia.hardware.mailbox/mailbox.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mailbox/mailbox.banjo;l=31)*


### SendCommand {#fuchsia.hardware.mailbox/Mailbox.SendCommand}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code><a class='link' href='#MailboxChannel'>MailboxChannel</a></code>
            </td>
        </tr><tr>
            <td><code>mdata</code></td>
            <td>
                <code><a class='link' href='#MailboxDataBuf'>MailboxDataBuf</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### MailboxChannel {#MailboxChannel}
*Defined in [fuchsia.hardware.mailbox/mailbox.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mailbox/mailbox.banjo;l=25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MailboxChannel.mailbox">
            <td><code>mailbox</code></td>
            <td>
                <code><a class='link' href='#MailboxType'>MailboxType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MailboxChannel.rx">
            <td><code>rx</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MailboxDataBuf {#MailboxDataBuf}
*Defined in [fuchsia.hardware.mailbox/mailbox.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mailbox/mailbox.banjo;l=20)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MailboxDataBuf.cmd">
            <td><code>cmd</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MailboxDataBuf.tx">
            <td><code>tx</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### MailboxType {#MailboxType}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.mailbox/mailbox.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.mailbox/mailbox.banjo;l=10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MailboxType.SCP_SECURE_MAILBOX">
            <td><code>SCP_SECURE_MAILBOX</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="MailboxType.SCP_NS_LOW_PRIORITY_MAILBOX">
            <td><code>SCP_NS_LOW_PRIORITY_MAILBOX</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MailboxType.SCP_NS_HIGH_PRIORITY_MAILBOX">
            <td><code>SCP_NS_HIGH_PRIORITY_MAILBOX</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="MailboxType.AP_SECURE_MAILBOX">
            <td><code>AP_SECURE_MAILBOX</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="MailboxType.AP_NS_LOW_PRIORITY_MAILBOX">
            <td><code>AP_NS_LOW_PRIORITY_MAILBOX</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="MailboxType.AP_NS_HIGH_PRIORITY_MAILBOX">
            <td><code>AP_NS_HIGH_PRIORITY_MAILBOX</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="MailboxType.INVALID_MAILBOX">
            <td><code>INVALID_MAILBOX</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>











