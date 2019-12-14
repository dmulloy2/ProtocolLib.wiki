Now that you have ProtocolLib added to your project, it's time to start actually working with it. The ProtocolManager is your primary entry point to ProtocolLib. It can be accessed like this:

```java
import com.comphenix.protocol.ProtocolManager;
import com.comphenix.protocol.ProtocolLibrary;

@Override
public void onEnable() {
    ProtocolManager manager = ProtocolLibrary.getProtocolManager();
    manager.addPacketListener(...);
}
```

***

The main methods you will be working with in the ProtocolManager are:
* `addPacketListener(PacketListener)`
  * Tells ProtocolLib to listen for a given set of packets. See
* `createPacket(PacketType)`
* `sendServerPacket(Player, PacketContainer)`

***

More advanced methods can be found in the JavaDocs:
* http://ci.dmulloy2.net/job/ProtocolLib/javadoc/com/comphenix/protocol/ProtocolManager.html
* http://ci.dmulloy2.net/job/ProtocolLib/javadoc/com/comphenix/protocol/PacketStream.html (PacketStream is the superclass of ProtocolManager) 