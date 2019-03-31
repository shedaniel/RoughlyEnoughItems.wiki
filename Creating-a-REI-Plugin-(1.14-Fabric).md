### Add this into your build.gradle
```
repositories {
    maven { url "https://tehnut.info/maven/" }
    maven { url "https://minecraft.curseforge.com/api/maven"}
}
dependencies {
    compile "blue.endless:jankson:1.1.0"
    modCompile "cloth:Cloth:0.1.5.16"
    modCompile 'roughly-enough-items:RoughlyEnoughItems:2.5.1.75'
    
    //For your plugin to get loaded
    modCompile "info.tehnut.pluginloader:plugin-loader:1.14-1.0.6-8"
}
```
### Create a folder in the resource folder named "plugins"
### Create a file called `roughlyenoughitems.plugin.json` in the plugins folder
View [default plugin here](https://github.com/shedaniel/RoughlyEnoughItems/blob/1.14/src/main/resources/plugins/roughlyenoughitems.plugin.json).
The class should be implementing the IRecipePlugin class. One mod can contain multiple plugins.

### Coding the IRecipePlugin class
Override `registerPluginCategories` to register categories by 
```java
RecipeHelper.registerCategory(IRecipeCategory);
```
Override `registerRecipes` to register actual recipes by
```java
RecipeHelper.registerRecipe(Identifier of the category, IRecipeDisplay);
```
Override `registerSpeedCraft` to change the Speed Craft settings<br>
**Remove the `+` button by:** `RecipeHelper.registerSpeedCraftButtonArea(Identifier of the category, null);`<br>
**Change the `+` button dimension by:** `RecipeHelper.registerSpeedCraftButtonArea(Identifier of the category, Provider of the dimension);`

And I really can't demo other methods, you can view [REI Default](https://github.com/shedaniel/RoughlyEnoughItems/blob/1.14/src/main/java/me/shedaniel/rei/plugin/DefaultPlugin.java) and [REI Addons](https://github.com/shedaniel/REIAddons/blob/master/src/main/java/me/shedaniel/reiaddons/AddonsPlugin.java) to copy it :)
