# Advanced Rocketry 2.2.0

**Minecraft:** 1.12.2  
**Path:** `EntityRocket` `RECIEVENBT`  
**Class:** `zmaster587.advancedRocketry.entity.EntityRocket`  
**Status:** static

## Original handler

```java
public void useNetworkData(EntityPlayer player, Side side, byte id, NBTTagCompound nbt) {
    if (id != 3) {
        if (id == PacketType.RECIEVENBT.ordinal()) {
            this.func_70037_a(nbt);
            this.initFromBounds();
        }
        ...
    }
}
```

`func_70037_a` is `readFromNBT`.

The same packet id is also used when the server answers `REQUESTNBT` and sends rocket NBT to the player. On the receive path, the server still applies that NBT to the entity.

## What the server does not check

When `RECIEVENBT` arrives, the server:

- does not reject the packet because it came from a client
- does not require the player to be a rider
- does not require distance or permission
- writes the client NBT into the rocket, including storage contents

## Impact

A client can replace rocket NBT, including items stored in the rocket structure.

## Fix

Treat `RECIEVENBT` as server-to-client only.  
If the server receives it, drop the packet.  
Rocket inventory must stay on the server copy of `StorageChunk`.
