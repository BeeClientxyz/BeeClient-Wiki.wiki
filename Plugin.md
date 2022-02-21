# How does it work?
It's simply. Plugin is sending CustomPayload packets using [ProtocolLib](https://github.com/dmulloy2/ProtocolLib) to client, then client reads it and executes functions related to specific message. Custom blocks, items or whatever else is sent in json using packet data. Sending CustomPayload packets with ProtocolLib requires NMS PacketDataSerializer to send custom data.<br>
Here's an example of sending packets:
```java
// Here we are creating new PacketContainer of CustomPayload packet
PacketContainer packet = new PacketContainer(PacketType.Play.Server.CUSTOM_PAYLOAD); 
// Then, we have to set MinecraftKey of that packet, you have to use lower case here
packet.getMinecraftKeys().write(0, new MinecraftKey("prefix", "key"));
// We also need to set packet data,
// function called 'a' returns PacketDataSerializer with changed string data.
// Packet data supports any case, and a lot of characters
packet.getModifier().write(1, new PacketDataSerializer(Unpooled.buffer()).a("Packet data! ✨"));
try {
    // And here, we are sending packet to player
    ProtocolLibrary.getProtocolManager().sendServerPacket(player, packet);
} catch (InvocationTargetException e) {
    e.printStackTrace();
}
```
