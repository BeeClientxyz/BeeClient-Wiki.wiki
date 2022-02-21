# How does it work?
It's simply. Plugin is sending CustomPayload packets using [ProtocolLib](https://github.com/dmulloy2/ProtocolLib) to client, then client reads it and executes functions related to specific message. Custom blocks, items or whatever else is sent in json using packet data.
Sending CustomPayload packets with ProtocolLib requires NMS PacketDataSerializer to send custom data.
Here's an example of sending packet.
```java
PacketContainer packet = new PacketContainer(PacketType.Play.Server.CUSTOM_PAYLOAD);
packet.getMinecraftKeys().write(0, new MinecraftKey("prefix", "key"));
packet.getModifier().write(1, new PacketDataSerializer(Unpooled.buffer()).a("Packet data! You can write here everything"));
try {
    ProtocolLibrary.getProtocolManager().sendServerPacket(player, packet);
} catch (InvocationTargetException e) {
    e.printStackTrace();
}
```
