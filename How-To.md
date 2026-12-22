[Support overview](https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/wiki)

## Guides by node

| Node | What do you want to do? |
| --- | --- |
| Alexa Echo | [Choose an Echo at runtime and turn Do Not Disturb on or off](#set-do-not-disturb-on-different-echos-with-one-node) |

## Set Do Not Disturb on different Echos with one node

Set the action once in **Alexa Echo**. Send [one message per device][2] to choose which Echo to control and whether to turn Do Not Disturb on or off.

### Configure the Alexa Echo node

1. In the [node settings][1], select your **Account** and set **Select** to **Do not disturb**.
2. If **Device** shows a dropdown, click the list icon to its right. Choose `msg` as the input type and enter `payload.device`.
3. For **Enabled**, choose `msg` and enter `payload.enabled`.

Enter both paths without the `msg.` prefix. Use a single [device name or serial number][3], not an array.

### Try it without code

Connect an **Inject** node directly to **Alexa Echo**. Set `msg.payload` to type **JSON** and paste this object, replacing `Kitchen` with the name of your Echo:

```json
{"device": "Kitchen", "enabled": true}
```

Deploy the flow and click the **Inject** button. Check that Do Not Disturb is on for that Echo. To turn it off, change `true` to `false`, deploy and inject again. Use booleans, not strings like `"false"`.

### Choose the Echo in a Function node

If your flow supplies the device name or serial number in `msg.topic` and a boolean in `msg.payload`, wire a **Function** node to the same **Alexa Echo** node. Use this code to build the payload:

```js
msg.payload = {
    device: msg.topic,
    enabled: msg.payload
};
return msg;
```

For example, send `"Bedroom"` in `msg.topic` and `false` in `msg.payload` to turn off Do Not Disturb on the Bedroom Echo without changing the Kitchen Echo.

<!--
Sources:
-->
[1]: https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/blob/5.1.2/nodes/alexa-remote-echo.html#L1025-L1046 "Alexa Echo editor"
[2]: https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/blob/5.1.2/nodes/alexa-remote-echo.js#L96-L98 "Do Not Disturb message format"
[3]: https://github.com/fkhr79/node-red-contrib-alexa-remote2-applestrudel/blob/5.1.2/lib/alexa-remote-ext.js#L721-L727 "Echo device lookup"
