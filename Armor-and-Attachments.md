The attachment system is for cases where you do not want to replace the whole entity renderer. A player, zombie, cow, or custom living entity can keep its normal vanilla renderer, while PulseLib draws extra animated model parts on top of selected `ModelPart` anchors.

This is especially useful for custom armor, tails, backpacks, masks, equipment on arms, or other accessories. The system can also hide vanilla armor for a slot and render first-person arm attachments.

Important classes:

* [`PulseLivingDefinition`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseLivingDefinition.java)
* [`PulseLivingAttachment`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseLivingAttachment.java)
* [`PulseLivingAttachments`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseLivingAttachments.java)
* [`PulseArmorDefinition`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorDefinition.java)
* [`PulseArmorAttachment`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorAttachment.java)
* [`PulseArmorModels`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorModels.java)
* [`PLivingAttachmentLayer`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PLivingAttachmentLayer.java)
* [`PHumanoidAttachmentLayer`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PHumanoidAttachmentLayer.java)

PulseLib registers render layers for players and living entities automatically through [`PLibArmorHandler`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PLibArmorHandler.java).

## Armor item example

Armor is the most direct use case: register a definition from the item constructor, say which vanilla slot owns it, and map PulseLib bones to humanoid anchors.

```java
public class ExampleHelmetItem extends ArmorItem {
    public ExampleHelmetItem(Holder<ArmorMaterial> material, Properties properties) {
        super(material, Type.HELMET, properties);

        PulseArmorModels.register(this, new PulseArmorDefinition(
                new PModelData.Builder(
                        ResourceLocation.fromNamespaceAndPath("examplemod", "armor/example_helmet"),
                        "entity").build(),
                EquipmentSlot.HEAD,
                List.of(PulseArmorAttachment.builder(
                                EquipmentSlot.HEAD,
                                PulseHumanoidAnchors.HEAD,
                                "helmet")
                        .scale(1.0f)
                        .build()),
                true));
    }
}
```

For glTF this model path resolves to:

```text
assets/examplemod/glmodels/entity/armor/example_helmet.glb
```

`hideVanilla = true` makes [`PulseArmorClientExtensions`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorClientExtensions.java) return an empty armor model for that armor slot. Use it when the PulseLib model fully replaces the vanilla armor layer.

## General attachment item

Attachments are not limited to armor slots. A held item can render a tail, an amulet can render on the body, or a global definition can render on an entity even without a specific item stack.

```java
public class TailItem extends Item {
    public TailItem(Properties properties) {
        super(properties);

        PulseLivingAttachments.register(this, new PulseLivingDefinition(
                new PModelData.Builder(
                        ResourceLocation.fromNamespaceAndPath("examplemod", "attachment/tail"),
                        "entity").build(),
                PulseLivingAttachmentSource.hand(),
                List.of(PulseLivingAttachment.builder(PulseHumanoidAnchors.BODY, "tail")
                        .offset(0.0f, -0.2f, 0.4f)
                        .rotation(90.0f, 0.0f, 0.0f)
                        .scale(1.0f)
                        .build())));
    }
}
```

`PulseLivingAttachmentSource` controls when a definition renders. This keeps the definition reusable: the same model can render only in a hand, only in a slot, or only when an entity predicate passes.

```java
PulseLivingAttachmentSource.anyEquipmentSlot();
PulseLivingAttachmentSource.equipmentSlot(EquipmentSlot.HEAD);
PulseLivingAttachmentSource.hand();
PulseLivingAttachmentSource.entityPredicate(entity -> entity.isCrouching());
PulseLivingAttachmentSource.equipmentSlotPredicate(EquipmentSlot.CHEST, entity -> entity.isAlive());
```

## Humanoid anchors

Built-in anchors from [`PulseHumanoidAnchors`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseHumanoidAnchors.java):

* `HEAD`
* `HAT`
* `BODY`
* `RIGHT_ARM`
* `LEFT_ARM`
* `RIGHT_LEG`
* `LEFT_LEG`

## Custom anchors

Register anchors for custom vanilla `EntityModel` classes through [`PulseAttachmentAnchorResolvers`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseAttachmentAnchorResolvers.java):

```java
public static final PulseAttachmentAnchor SHELL =
        PulseAttachmentAnchor.of(ResourceLocation.fromNamespaceAndPath("examplemod", "shell"));

public static void registerAnchors() {
    PulseAttachmentAnchorResolvers.register(MyEntityModel.class, SHELL,
            (entity, model) -> ((MyEntityModel<?>) model).shell);
}
```

## Animated attachments

`PulseLivingDefinition` can supply standalone controllers. This is useful when the attachment is not itself an item/entity/block entity implementing `PAnimatable`.

```java
PulseLivingDefinition.ControllerProvider provider = (entity, stack, model, partialTick) -> {
    PAnimationController<MyAttachmentAnimatable> controller =
            new PAnimationController<>("idle", state -> {
                state.controller().play(IDLE);
                return ControllerState.PLAY;
            });

    controller.tick(MY_ATTACHMENT_ANIMATABLE, 1, model);
    return List.of(controller);
};
```

For real items, cache controllers per entity or stack instead of creating a new controller every frame.
