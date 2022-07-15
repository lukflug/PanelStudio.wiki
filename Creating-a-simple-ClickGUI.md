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

A module consists of a list of `ISetting` implementations.