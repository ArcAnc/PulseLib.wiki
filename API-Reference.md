This page is a compact map of PulseLib public API. Classes marked internal in source are listed only when they explain the public behavior.

## Animatable

* [`PAnimatable<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/PAnimatable.java) - implemented by entities, block entities, items, and custom animatable objects.
* [`PItemAnimatable<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/PItemAnimatable.java) - item animatable with `registerClientExtension`.
* [`PAnimationManager<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/PAnimationManager.java) - owns controller factories, active controllers, bound model, and ticking.
* [`InstanceAnimationManager<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/instance/InstanceAnimationManager.java) - manager for entity/block-entity style instances.
* [`SingletonAnimationManager<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/singleton/SingletonAnimationManager.java) - keyed manager cache for singleton objects like items.
* [`AnimManagerKey`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/AnimManagerKey.java) - stable animation manager key from object, item stack, entity, or block entity.
* [`PAnimationController<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/PAnimationController.java) - state handler, active animation, timing, stage progression, and bone frame sampling.
* [`ControllerState`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/ControllerState.java) - `PLAY`, `PAUSE`, `STOP`.
* [`PLibAnimationTicker`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/PLibAnimationTicker.java) - client ticking hook for animation managers.

## Animation model

* [`PRawAnimation`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PRawAnimation.java) - builder for runtime animation stage sequences.
* [`PAnimationType`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PAnimationType.java) - `PLAY_ONCE`, `HOLD_LAST_FRAME`, `CYCLE`.
* [`PAnimation`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PAnimation.java) - parsed animation with length, bone channels, and events.
* [`PBoneAnimation`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PBoneAnimation.java) - channels for one bone.
* [`PAnimationChannel`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PAnimationChannel.java) - `POSITION`, `ROTATION`, `SCALE`.
* [`PKeyFrameChannel`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PKeyFrameChannel.java) - position, rotation, and scale keyframes.
* [`PInterpolationType`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PInterpolationType.java) - interpolation functions and registry.
* [`BoneFrame`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/BoneFrame.java) - sampled translation, rotation, scale.
* [`PAnimationEvent`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/animation/PAnimationEvent.java) - sealed sound/particle events.
* [`PAnimationEventDispatcher`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/animatable/PAnimationEventDispatcher.java) - client event dispatch and locator resolution.

## Model data and caches

* [`PModelData`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/modelData/PModelData.java) - renderer-facing model and texture mapping.
* [`DefaultBlockModelData`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/modelData/DefaultBlockModelData.java)
* [`DefaultItemModelData`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/modelData/DefaultItemModelData.java)
* [`DefaultEntityModelData`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/modelData/DefaultEntityModelData.java)
* [`DefaultEntityLayerModelData`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/modelData/DefaultEntityLayerModelData.java)
* [`PModel`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/PModel.java) - raw loaded model.
* [`PBone`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/PBone.java) and [`PMesh`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/PMesh.java) - raw bones and meshes.
* [`PBakedModel`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/baked/PBakedModel.java), [`PBakedBone`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/baked/PBakedBone.java), [`PBakedMesh`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/baked/PBakedMesh.java) - baked GPU-ready model representation.
* [`PModelCache`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/PModelCache.java) - model loader registry, client reload listener, baking, cache cleanup.

## Loading

* [`PModelLoader`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/data/PModelLoader.java) - model loader interface.
* [`PGltfModelLoader`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/data/PGltfModelLoader.java) and [`PGltfModelParser`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/data/PGltfModelParser.java)
* [`PGeckoModelLoader`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/data/PGeckoModelLoader.java) and [`PGeckoModelParser`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/data/PGeckoModelParser.java)
* [`PGltfAnimationEventSidecarParser`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/data/PGltfAnimationEventSidecarParser.java)
* [`PGeckoAnimationEventParser`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/data/PGeckoAnimationEventParser.java)

## Rendering

* [`PRenderer<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/PRenderer.java) - renderer contract.
* [`PBlockRenderer<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/PBlockRenderer.java)
* [`PItemRenderer<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/PItemRenderer.java)
* [`PEntityRenderer<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/PEntityRenderer.java)
* [`PEntityRenderLayer<T>`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/PEntityRenderLayer.java)
* [`PRenderTypes`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/PRenderTypes.java) - triangle render types, shaders, vertex format.
* [`PRenderQueue`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/renderer/PRenderQueue.java) - instanced render submission.

## Textures

* [`PTextureCache`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/PTextureCache.java) - runtime atlas registration and texture cache.
* [`RuntimeLoader`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/textures/atlas/RuntimeLoader.java) - atlas sprite source.
* [`PLibMetadata`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/model/textures/atlas/PLibMetadata.java) - `pulselib.emissive` texture metadata.
* [`CustomEvents.PLibRegisterTextureEvent`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/content/event/CustomEvents.java) - mod bus texture registration event.

## Armor and attachments

* [`PulseAttachmentAnchor`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseAttachmentAnchor.java)
* [`PulseAttachmentAnchorResolvers`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseAttachmentAnchorResolvers.java)
* [`PulseHumanoidAnchors`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseHumanoidAnchors.java)
* [`PulseLivingAttachmentSource`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseLivingAttachmentSource.java)
* [`PulseLivingAttachment`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseLivingAttachment.java)
* [`PulseHumanoidAttachment`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseHumanoidAttachment.java)
* [`PulseArmorAttachment`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorAttachment.java)
* [`PulseLivingDefinition`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseLivingDefinition.java)
* [`PulseHumanoidDefinition`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseHumanoidDefinition.java)
* [`PulseArmorDefinition`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorDefinition.java)
* [`PulseLivingAttachments`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseLivingAttachments.java)
* [`PulseHumanoidAttachments`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseHumanoidAttachments.java)
* [`PulseArmorModels`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorModels.java)
* [`PLivingAttachmentLayer`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PLivingAttachmentLayer.java)
* [`PHumanoidAttachmentLayer`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PHumanoidAttachmentLayer.java)
* [`PulseArmorClientExtensions`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/armor/PulseArmorClientExtensions.java)

## Helpers

* [`PLibHelper`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/helpers/PLibHelper.java) - manager creation and GUI model rendering.
* [`PLibRenderHelper`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/helpers/PLibRenderHelper.java) - `Minecraft.getInstance()` helper.
* [`PLibParserHelper`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/helpers/PLibParserHelper.java) - glTF accessor helpers.
* [`PLibDatabase`](https://github.com/ArcAnc/PulseLib/blob/master/src/main/java/com/arcanc/pulselib/util/PLibDatabase.java) - constants and `rl(String)`.
