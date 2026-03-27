PulseLib binds all texture to own atlas, to let animated textures work. But, thanks Mojang, textures can't be added to atlas at runtime. To handle it was added workaround with custom event called [CustomEvents.PLibRegisterTextureEvent](https://github.com/ArcAnc/PulseLib/blob/7a7b1e1a697d761e5c438b3105b22c118b6c314b/src/main/java/com/arcanc/pulselib/content/event/CustomEvents.java#L21) To use it, just subscribe to [Mod Event Bus](https://docs.neoforged.net/docs/concepts/events) and add all your textures will be added to atlas.

Textures have to be added accordingly to `textures` folder and without extension. So, if you texture placed in:
`example_mod:textures/block/example_block/0.png` right path in code will be: `block/example_block/0`

Somewhere in renderer class:
```java
    private static final ResourceLocation TEXTURE = ResourceLocation.fromNamespaceAndPath("example_mod", "block/catcher/0");

    public static void registerTextures(final CustomEvents.PLibRegisterTextureEvent event)
    {
        event.addTextureLocation(TEXTURE);
    }
```