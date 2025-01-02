# How to Add a Block Handler

Adding a block handler is straightforward. Follow these steps:

## Step 1: Create a Handler Function
You need to define a function to handle the block. The function must:
- Return a boolean.
- Take a `Block` as the first parameter.
- Take a `Player` as the second parameter.

Here’s an example:

```java
private static boolean handleMyBlock(Block block, Player player) {
    // Check if this block belongs to your blocks
    if (/* your condition */) {
        // Add your logic
        WITAPI.updateBar(yourInfo, player); 
        // `yourInfo` is the string shown on the boss bar.
        // `player` is the one received by the handler from the plugin.

        return true; // Block successfully handled
    }

    return false; // Not your block, skip it
}
```
## Step 2: Register the Handler
After creating your handler, register it using the following method:
```java
WITAPI.addBlockHandler(YourClass::handleMyBlock);
```
This will add your handler to the list of block handlers (at the bottom).

## Complete Example
Here’s an example of a fully implemented block handler:
(I use internal classes, so ignore those)
```java
public static boolean handleMTDisplay(Block block, Player player) {
    Device device = Device.getDevice(block.getLocation());
    Mover mover = Mover.getMover(block.getLocation());
    String deviceName = "";

    if (device != null || mover != null) {
        // Determine the device name
        if (mover != null) {
            deviceName = mtLang.getString("device.com.MT.xxxtrigger50xxx.Devices.Mover", "Mover");
        } else {
            deviceName = mtLang.getString("device." + device.getName(), device.getName());
        }

        // Build additional info strings
        StringBuilder MTBlockSInfo = new StringBuilder();
        StringBuilder MTBlockPInfo = new StringBuilder();
        StringBuilder info = new StringBuilder();

        for (Function<Block, String> func : Information.getSuffixMTBlocks()) {
            MTBlockSInfo.append(func.apply(block));
        }
        for (Function<Block, String> func : Information.getPrefixMTBlocks()) {
            MTBlockPInfo.append(func.apply(block));
        }

        // Combine info and update the boss bar
        info.append(MTBlockPInfo).append(deviceName).append(MTBlockSInfo);
        WAILAManager.setBar(player, info.toString());
        return true;
    }

    return false;
}
```
# How to Add an Entity Handler
Adding an entity handler follows the same principles. The key difference is that instead of a Block, the handler takes an Entity as the first parameter.

## Example Handler Function
```java
private static boolean handleMyEntity(Entity entity, Player player) {
    if (/* your condition */) {
        // Your logic here
        WITAPI.updateBar(yourInfo, player);
        return true; // Successfully handled the entity
    }

    return false; // Not your entity, skip it
}
```

## Registering the Entity Handler
Register the handler as follows:
```java
WITAPI.addEntityHandler(YourClass::handleMyEntity);
```

# How to remove a handler
Removing a handler is very easy and can be done any time after registering it. There are two seperate methods for Entity and Block Handlers respectively.

## Removing a Block Handler
Remove the handler as follows:
```java
WITAPI.removeBlockHandler(YourClass::HandlerFunc)
```

## Removing a Entity Handler
Remove the handler as follows:
```java
WITAPI.removeEntityHandler(YourClass::HandlerFunc)