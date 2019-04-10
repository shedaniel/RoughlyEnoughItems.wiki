### Add this into your build.gradle
```
repositories {
    maven { url "https://minecraft.curseforge.com/api/maven"}
}
dependencies {
    modCompile 'roughly-enough-items:RoughlyEnoughItems:2.7.1.84'
    modCompile "net.fabricmc:fabric:0.2.6.121"
    compile "blue.endless:jankson:1.1.0"
    modCompile "cloth:Cloth:0.3.1.23"
    modCompile "cloth-config:ClothConfig:0.1.1.5"
}
```
### Add `"roughlyenoughitems:plugins"` into fabric.mod.json
Example: 
```
"roughlyenoughitems:plugins": [
      {
        "id": "addons_plugin",
        "class": "me.shedaniel.reiaddons.AddonsPlugin"
      }
]
```
Optionally, you can add `namespace` or it will just use your modid.
### Coding the REIPlugin class
Override `registerPluginCategories` to register categories by 
```java
registerCategory(IRecipeCategory);
```
Override `registerRecipeDisplays` to register actual recipes by
```java
registerDisplay(Identifier of the category, RecipeDisplay);
```
Override `registerOthers` to change the other settings<br>
**Change the `+` button dimension to Bottom Right by:** `registerDefaultSpeedCraftButtonArea(Identifier of the category);`

**Change the `+` button dimension by:** `registerSpeedCraftFunctional(Identifier of the category, Provider of the dimension);`

**Change visibility of a display by:** `registerRecipeVisibilityHandler`

And I really can't demo other methods, you can view [REI Default](https://github.com/shedaniel/RoughlyEnoughItems/blob/1.14/src/main/java/me/shedaniel/rei/plugin/DefaultPlugin.java) and [REI Addons](https://github.com/shedaniel/REIAddons/blob/master/src/main/java/me/shedaniel/reiaddons/AddonsPlugin.java) to copy it :)
