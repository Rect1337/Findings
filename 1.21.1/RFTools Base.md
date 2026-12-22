# RFTools Base 6.0.10

**Minecraft:** 1.21.1  
**Packet:** `rftoolsbase:synchanditem`  
**Class:** `mcjty.rftoolsbase.modules.filter.network.PacketSyncHandItem`  
**Status:** static

## Original handler

```java
protected boolean isValidItem(ItemStack itemStack) {
    return itemStack.getItem() instanceof FilterModuleItem
        || itemStack.getItem() instanceof TabletItem;
}

public void handle(IPayloadContext ctx) {
    ctx.enqueueWork(() -> {
        Player player = ctx.player();
        ItemStack heldItem = player.getItemInHand(InteractionHand.MAIN_HAND);
        if (heldItem.isEmpty()) {
            return;
        }
        if (!this.isValidItem(heldItem)) {
            return;
        }
        if (!this.isValidItem(this.stack)) {
            return;
        }
        player.setItemInHand(InteractionHand.MAIN_HAND, this.stack);
    });
}
```

## What the server does not check

The handler only checks that both the held item and the packet item are a filter module or a tablet.  
It then replaces the held stack with the stack from the packet.

It does not check:

- that `this.stack` is the same item instance the server already has
- count
- data components
- tablet slot contents

## Impact

A client can change the held filter or tablet to another stack of the same item type, including count and stored contents.

## Fix

Keep the server stack as the source of truth.  
Accept from the client only the fields the GUI is allowed to edit, then write those fields onto the server copy.  
Reject count and component changes that the server did not produce.
