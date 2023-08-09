## For Mod Developers
All The Trims uses a Dynamic Trim Renderer to render any armour trim (including vanilla or trims implemented by other mods/datapacks)

If your armour does not use the Fabric Armour Rendering API then it is already compatible with this mod and you can stop reading, however, if your armour does use it, or any other custom armour renderer, then you will need to add support for this mod.
<br>
<br>
### Gradle:
```gradle
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}
```
```gradle
dependencies {
    modImplementation("maven.modrinth:allthetrims:<version>")
}
```
You can find the most recent version [here](https://modrinth.com/mod/allthetrims/versions).
<br>*Only versions* `>=2.1.3` *support this.*
<br>
<br>
### Rendering:
Inside your armour render you will need to use the `DynamicTrimRenderer` to render the trim as All The Trims splits the dynamic trim texture in 8 to allow for dynamic palettes.

Here is an example implementation with Fabric's Armour Renderer:
```java
ArmorRenderer renderer = (matrices, vertexConsumer, stack, entity, slot, light, original) -> {
    ...
    ArmorTrim.getTrim(entity.getWorld().getRegistryManager(), stack).ifPresent(trim -> {
        if(FabricLoader.getInstance().isModLoaded("allthetrims") {
            // don't call directly, reference via some compat class to prevent NoClassDefFoundError in prod
            DynamicTrimRenderer.renderTrim(armorMaterial, matrices, vertexConsumer, light, trim, model, slot == EquipmentSlot.LEGS)
        } else {
            // render the trim normally
        }
    })
    ...
}
```
Or if you don't want to bother with your own trim renderer you can omit the check for the mod and depend on All The Trims in your `fabric.mod.json` or `mod.toml`

## IMPORTANT
**If your model does not have the same resolution as the vanilla armour models, your armour trims will not render correctly.**