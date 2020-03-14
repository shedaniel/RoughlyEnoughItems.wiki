### Add this into your build.gradle
```
repositories {
dependencies {
    modCompile "me.shedaniel:RoughlyEnoughItems:3.6.4"
}
```
### Add your plugin into fabric.mod.json
Example: 
```
"entrypoints": {
    "rei_plugins_v0": [
      "me.shedaniel.rei.plugin.DefaultPlugin"
    ]
},
```
### Coding the REIPluginEntry class
Override `getPluginIdentifier()`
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
