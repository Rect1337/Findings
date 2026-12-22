# Recurrent Complex 1.4.8.5

**Minecraft:** 1.12.2  
**Packet:** `PacketWorldData`  
**Class:** `ivorius.reccomplex.network.PacketWorldDataHandler`  
**Status:** static

## Original handler

```java
public void processServer(PacketWorldData message, MessageContext ctx, WorldServer world) {
    BlockPos origin = message.source;
    BlockArea area = new BlockArea(
        message.capturePoint1.func_177971_a((Vec3i)origin),
        message.capturePoint2.func_177971_a((Vec3i)origin));
    IvWorldData worldData = IvWorldData.capture((World)world, (BlockArea)area, (boolean)true);
    worldData.tileEntities.removeIf(te ->
        TileEntity.func_190200_a((World)world, (NBTTagCompound)te) instanceof TileEntityBlockScript);
    PacketWorldData packet = new PacketWorldData(
        worldData.createTagCompound(), origin,
        message.capturePoint1, message.capturePoint2);
    RecurrentComplex.network.sendTo((IMessage)packet, ctx.getServerHandler().field_147369_b);
    if (message.worldData != null) {
        GenericStructure structure = new GenericStructure();
        structure.worldDataCompound = message.worldData;
        new StructureGenerator<GenericStructure.InstanceData>(structure)
            .world(world)
            .lowerCoord(message.capturePoint1.func_177971_a((Vec3i)origin))
            .generationPredicate(p -> !p.equals((Object)origin))
            .generate();
    }
}
```

`PacketWorldData.fromBytes` reads `worldData` from the client buffer with `ByteBufUtils.readTag`.

## What the server does not check

If `message.worldData` is not null, the server builds a structure from that NBT and pastes it into the world at the client coordinates.

It does not check:

- operator / creative permission
- that the player is editing a world script
- that the pasted blocks and tile entities came from a previous server capture
- distance or claim protection

## Impact

A client can paste arbitrary blocks and tile entities, including inventories, into the world.

## Fix

Reject client `worldData` unless the sender has structure-edit permission.  
Prefer a server-side capture token: the client may request a swap, the server pastes only data it captured itself.
