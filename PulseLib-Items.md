## Pre-word

Unlike entities or blockentities, *items in Minecraft only have a single instance per type*, which means PulseLib animations for items must be handled differently.

While entities and blockentities can manage animations directly, items need to sync with their corresponding animatable state.

> Make sure to carefully follow the examples below to understand these differences

## Steps to Create a PulseLib Item

Creating a PulseLib animatable item involves five main steps:
1. [Creating your Blockbench Model](https://github.com/ArcAnc/PulseLib/wiki/Basic)
2. [Creating your Model Data](https://github.com/ArcAnc/PulseLib/wiki/ModelData)
3. Creating your item display json
4. Creating your item class
5. Creating and registering the item renderer

> Steps #1 and #2 will not be covered on this page, instead visit their respective links for info. This page will focus on steps #3, #4, and #5

## The Item Class

<details>
<summary>Quick Summary</summary>

1. Implement [PItemAnimatable](https://github.com/ArcAnc/PulseLib/blob/1.21.1/src/main/java/com/arcanc/pulselib/content/animatable/PItemAnimatable.java)
2. Override `getAnimationManager()`, `registerAnimationControllers()` and `registerClientExtension`
3. Instantiate a new `PAnimationManager` via `PLibHelper.createManager(this)` at the top of your item class and return it in `getAnimationManager`.
4. Add animation controllers in `registerAnimationControllers`
5. Reference your renderer in `registerClientExtension`

</details>

### Steps to set up a PulseLib item class:

1. Implement `PItemAnimatable` – this interface marks the item as animatable and integrates it with PulseLib systems.
2. Create a `PAnimationManager` instance for your item to track its animation state:

```java
private final PAnimationManager<TestBlockItem> animationManager = PLibHelper.createManager(this);
```

3. Override `getAnimationManager()` – return the cached manager instance.
4. Override `registerAnimationControllers()` – define all animations for your item.
5. Override `registerClientExtension()` – this is how the item tells the client to use your custom renderer.

## The Item Display Json

Items in Minecraft require a display JSON file in:

```
assets/<modid>/models/item
```

This file controls rotation, scale, and position when rendering. For PulseLib items, the JSON signals the game to use PulseLib rendering instead of vanilla.

### Example item display json

```json
{
  "parent": "builtin/entity"
}
```

> The `builtin/entity` parent enables PulseLib to render the item as a fully animatable object.

## The Renderer

Item renderers in PulseLib require a bit more setup than block or entity renderers.

1. Create a class that extends `PItemRenderer`.
2. Pass in your `PModelData` along with render context:

```java
    public class ExampleItemRenderer extends PItemRenderer<ExampleItem> 
    {
        public ExampleItemRenderer(PModelData modelData, BlockEntityRenderDispatcher blockEntityRenderDispatcher, EntityModelSet entityModelSet)
        {
            super(modelData, PRenderTypes.RenderTypeProvider :: trianglesSolid, blockEntityRenderDispatcher, entityModelSet);
        }
    }
```

> [!CAUTION]
> PulseLib using triangles for renderer, not quad as vanilla and custom [vertex format](https://github.com/ArcAnc/PulseLib/blob/3a7d2855e2ce10c4f0454c722e11e479534e22b8/src/main/java/com/arcanc/pulselib/util/PRenderTypes.java#L147). That's means you can't use vanilla `RenderType`. You can use already present [render types](https://github.com/ArcAnc/PulseLib/blob/3a7d2855e2ce10c4f0454c722e11e479534e22b8/src/main/java/com/arcanc/pulselib/util/PRenderTypes.java#L29) or create your own render type.

## Registering the Renderer

PulseLib implements a dynamic render retrieval system for items. To register your item renderer:

1.Override `registerClientExtension()`.
2. Return a new instance of `IClientItemExtensions`, with your custom renderer cached inside.

```java
@Override
public IClientItemExtensions registerClientExtension()
{
    return new IClientItemExtensions()
    {
        private final TestBlockItemRenderer renderer = new TestBlockItemRenderer(
                          new DefaultItemModelData.DefaultItemModelDataBuilder(Database.rl("test_block")).
                              addTexture(Database.rl("circle")).
                              addTexture(Database.rl("pyramid")).
                              build(),
                          RenderHelper.mc().getBlockEntityRenderDispatcher(),
                          RenderHelper.mc().getEntityModels());
        @Override
        public @NotNull TestBlockItemRenderer getCustomRenderer()
        {
            return this.renderer;
        };
}
```

# Example Item Class

```java
public class TestBlockItem extends BlockItem implements PItemAnimatable<TestBlockItem>
{
	private final PRawAnimation idle = PRawAnimation.begin().
			thenLoop("idle").
			build();
	
	public TestBlockItem(Block block, Properties properties)
	{
		super(block, properties);
	}
	
	@Override
	public @NotNull PAnimationManager<TestBlockItem> getAnimationManager(AnimManagerKey key)
	{
		return SingletonAnimationManager.getManager(key, this);
	}
	
	@Override
	public void registerAnimationControllers(PAnimationManager.@NotNull PAnimationRegistrar<TestBlockItem> registrar)
	{
		registrar.add(() -> state ->
		{
			state.controller().play(this.idle);
			return ControllerState.PLAY;
		}));
	}
	
	@Override
	public IClientItemExtensions registerClientExtension()
	{
		return new IClientItemExtensions()
		{
			private final TestBlockItemRenderer renderer = new TestBlockItemRenderer
					(
							new DefaultItemModelData.DefaultItemModelDataBuilder(ResourceLocation.fromNamespaceAndPath("example_mod", "test_block")).
									addTexture(ResourceLocation.fromNamespaceAndPath("example_mod", "circle")).
									addTexture(ResourceLocation.fromNamespaceAndPath("example_mod", "pyramid")).
									build(),
							RenderHelper.mc().getBlockEntityRenderDispatcher(),
							RenderHelper.mc().getEntityModels()
					);
			@Override
			public @NotNull TestBlockItemRenderer getCustomRenderer()
			{
				return this.renderer;
			}
		};
	}
}
```
