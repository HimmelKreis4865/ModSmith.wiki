# UI Styling Basics

ModSmith allows you to build custom inventories without using JsonUI.

## Setup
First step is creating a custom inventory:
```php
use himmelkreis4865\ModSmith\inventory\CustomInventory;
use himmelkreis4865\ModSmith\inventory\RootPanel;

class MyFirstInventory extends CustomInventory {

	public static function getName(): string {
		return "my_first_inventory";
	}

	public static function build(): RootPanel {
		$root = new RootPanel();
		return $root;
	}
}
```
All starts by extending the `CustomInventory` Class. This abstract inventory base requires to to create 2 methods:
* `getName()` this is the name used in the resource pack, representing the namespace of the UI file. It will NOT be visibile ingame and should only be lowercase letters or underscore (regex: `[a-z_]+`) 
* `build()` this is the point where the inventory is built. The RootPanel allows you to modify the inventory structure and is the point where you add all the components to the inventory. Components can be images, texts, slots, progress bars and much more!

## Component Basics
Components are UI elements that can be drawn on top of the chest.
Components can be Images, Texts, Slots, Grids, Progressbars or a Scrollpanel.
All components have some default properties:
* `offset` Changes the offset of the component, this is can be seen as "add [offset] to current position". Negative values will go in the opposite direction. 
* `size` Changes the size of the component, this might not be operating the way it should (images - aspect ratio on/off, slots - use their ItemTemplate instead)
* `anchor` Changes the alignment of the component, there are a set of possible values that can for example center your component or put it in the top right corner. Default is the top left corner
* `children` An optional list of all components that are children of a component, can be used to put multiple components over each other (removed from 
`ScrollPanel` because only one component can be assigned as content - wrap with `Panel` in this case)
* `layer` Changes the layer of a component, the higher the number the further forward it is
* `name` A custom, internal, name that can be used to get components by name from the RootPanel - not visible ingame

## Adding Slots
Every Inventory needs at least one slot:
There are two ways to add slots to the inventory, either using single slots or grids

### Slot
This adds a single slot to the inventory:
```php
public static function build(): RootPanel {
	$root = new RootPanel();
        $root->add(new Slot(0)); // first slot
        $root->add(new Slot(1, offset: new Dimension(20, 0))); // second slot
	return $root;
}
```
The first parameter is required and describes the slot index. If this is the first slot use `0`, otherwise increment this by 1 for each slot.

### Grid
Another way to simply add more slots in a grid:
```php
public static function build(): RootPanel {
	$root = new RootPanel(new Dimension());
	$root->add(new Grid(new Dimension(7, 2)));
	return $root;
}
```
The first parameter is required and represents the grid dimensions (x, y). This can be any number in theory, though it will overflow on some devices at given sizes.

### Slot & Grid
You can also use both: **One** grid and some slots.
The order is very important though: the grid must be the very first, the slots afterwards:
(Only the order where components are added is important, the order in the UI does not matter)
```php
public static function build(): RootPanel {
	$root = new RootPanel(new Dimension());
	$root->add(new Grid(new Dimension(7, 2))); // 14 slots from 0-13
        $root->add(new Slot(14, offset: new Dimension(0, 40)));
        $root->add(new Slot(15, offset: new Dimension(20, 40)));
	return $root;
}
```


## 🚧 Under construction 🚧
