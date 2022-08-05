## Categories, modules, settings
To make a ClickGUI, you need to first describe the structure of your utility mod in a way that PanelStudio can comprehend. For that purpose, PanelStudio has certain interfaces to abstract this structure.

PanelStudio models the client structure as a hierarchy. At the top of the hierarchy is the `IClient` interface. All lower nodes implement the interface `ILabeled`, which represent an object with a name, optional description, which is either visible or invisible at any given time (this means any category, module, and setting can be hidden from the GUI at any point).

`IClient` itself is essentially a list of `ICategory` implementations. `ICategory` is an `ILabeled` with a list of `IModule` implementations. Utility mods typically implement module categories as an enum. A way this could be implemented would be:
```java
public enum Category implements ICategory {
	COMBAT("Combat"),EXPLOITS("Exploits"),HUD("HUD"),MISCELLANEOUS("Miscellaneous"),MOVEMENT("Movement"),OTHER("Other"),RENDER("Render"),WORLD("World");
	public final String displayName;
	public final List<Module> modules=new ArrayList<Module>();
	
	private Category (String displayName) {
		this.displayName=displayName;
	}

	@Override
	public String getDisplayName() {
		return displayName;
	}

	@Override
	public Stream<IModule> getModules() {
		return modules.stream().map(module->module);
	}
}
```
```java
public class Client implements IClient {
	@Override
	public Stream<ICategory> getCategories() {
		return Arrays.stream(Category.values());
	}
}
```

A module consists of a list of `ISetting` implementations. There exist multiple kinds of settings:
* `IBooleanSetting`: an on/off toggle.
* `IColorSetting`: an arbitrary color (with optional alpha and rainbow setting, and a choice whether to use RGB or HSB).
  * `hasAlpha`: controls whether the user can control alpha channel.
  * `hasRainbow`: control whether the user can toggle the rainbow option (not to be confused with `getRainbow`/`setRainbow`, which checks/controls whether the user actually enabled the rainbow).
  * `hasHSBModel`: controls whether the setting should be set via RGB or HSB.
  * `getColor` returns the current color setting ignoring rainbows, while `setColor` returns the current color setting including rainbow (if enabled).
* `IEnumSetting`: may be one of multiple pre-determined finite named options (useful for different "modes" of operation).
* `IKeybindSetting`: used to select a key from the user's keyboard.
* `INumberSetting`: may be a number (either an integer, or a decimal number with a given number of decimal places) within a predetermined range.
  * `getMaximumValue`/`getMinimumValue` defines the range of allowed values (inclusively).
  * `getPrecision` gives the amount of decimal places.
* `IStringSetting`: an arbitrary string of characters (e.g. for text boxes).

Some or all of those settings might correspond to a kind of setting in your setting system. Your setting classes should implement one of those interfaces (or if you do not want to pollute your setting system create a separate helper class that implements this interface an refers to an instance of a setting in your setting system). In many utlity mods, keybinds are a special, so you may want to create a `IKeybindSetting` (whose implementation might be a inner class or anonymous class) field in your `Module` class, with the keybind setting for your mod.

`IModule` has a method `getSettings`, which returns a stream of settings associated with that module. Each setting may also have sub-settings under it, which can be specified via the method `getSubSettings` (which by default returns `null`, i.e. no sub settings). Once you have specified the structure of your GUI this way, you can now turn to implementing the GUI itself.
