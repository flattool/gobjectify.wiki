## Signals
GObject signals allow for a GObject to broadcast that something happened, which may be reacted to outside of the GObject.

## Background - Signals in Plain GJS
Declaring custom signals in plain GJS requires manual configuration within the `GObject.registerClass` call, and results in un-typed, raw-string-based signals at runtime.
```ts
class MyBox extends Box {
	static {
		GObject.registerClass({
			GTypeName: "MyBox",
			Signals: {
				"item-selected": {
					param_types: [Gtk.ListItem.$gtype, GObject.TYPE_DOUBLE],
				},
				"selection-cleared": {},
			},
		}, this)
	}

	select_item(index: number): void {
		// pretend we have a `get_list_item` method
		const item: Gtk.ListItem = this.get_list_item(index)
		this.emit("item-selected", item, index)
	}

	clear_selection(): void {
		// pretend we have a selection object
		this.selection.clear()
		this.emit("selection-cleared")
	}
}

const mb = new MyBox()

// No typing for arguments. `item` and `index` are both `any`
mb.connect("item-selected", (box, item, index) => {
	print(`Item selected at index: ${index}`)
})

// No in-editor / compile-time error for a typo of a signal name
//             v  Missing 'e'
mb.connect("selction-cleared", () => {
	print("Selection was cleared!")
})

// No in-editor / compile-time error for missing values
mb.emit("item-selected")
```
Every user-provided signal is untyped, and does not show up in GJS's signal list when using GIR typing. There's no compile-time error for incorrect argument types or misstyped signal names.

## The GObjectify Way
```ts
@GClass()
class MyBox extends from(Gtk.Box, {
	item_selected: Signal([Gtk.ListItem, Number]),
	selection_cleared: Signal(),
}) {
	select_item(index: number): void {
		// pretend we have a `get_list_item` method
		const item: Gtk.ListItem = this.get_list_item(index)
		this.$emit("item-selected", item, index)
	}

	clear_selection(): void {
		// pretend we have a selection object
		this.selection.clear()
		this.$emit("selection-cleared")
	}
}

const mb = new MyBox()

// Fully typed. `item` is Gtk.ListItem, and `index` is number
// As a bonus, you get autocomplete for custom signal names
mb.$connect("item-selected", (box, item, index) => {
	print(`Item selected at index: ${index}`)
})

// Error! "selction-cleared" is not a signal name upon the MyBox class
mb.$connect("selction-cleared", () => {
	print("Selection was cleared!")
})

// Error! Expecting 3 arguments, only 1 provided
mb.$emit("item-selected")
```
The `Signal` descriptor function used alone will result in a void signal with no emitted values. To declare that a signal has emitted values, provide JS-classes, or GObject.GTypes to the signal.

GObjectify's `$connect`, `$connect_after`, `$connect_async`, and `$emit` functions all know what signals are on which classes and subclasses, and know what arguments their types are required, allowing for signal handling to be fully type-safe.

## Signal Arguments
Signals can "take" arguments, which will be the values that must be passed when the signal emits. In GObjectify, declare what type these values are is done by using JS classes, and/or GObject.GTypes.
```ts
clicked: Signal()
// $connect("clicked", (_obj) => {})
// $emit("clicked")

name_changed: Signal([String])
// $connect("name-changed", (_obj, new_name: string) => {})
// $emit("name-changed", "Jennifer")

// This allows for user-made JS classes!
count_updated: Signal([GObject.TYPE_INT, MyCountInfo])
// $connect("count-updated", (_obj, count: number, map: MyCountInfo))
// $emit("count-updated", 24, new MyCountInfo(24))
```

Here's a handy guide as to what JS Classes result in what kind of signal argument

Class                | GObject GType             | TS Type
-------------------- | ------------------------- | ----------------------------------
`Boolean`            | `GObject.TYPE_BOOLEAN`    | `boolean`
`String`             | `GObject.TYPE_STRING`     | `string`
`Number`             | `GObject.TYPE_DOUBLE`     | `number`
`Object`             | `GObject.TYPE_JSOBJECT`   | `object`
`GObject.TYPE_*`     | That GType                | The underlying type for that GType
GObject Subclass     | The `$gtype` of the class | Ths instance type of the class
Non GObject JS Class | `GObject.TYPE_JSOBJECT`   | Ths instance type of the class

## New Signal Methods 
GObjectify provides four new methods for interacting with GObject signals.

### `$connect`, `$connect_after`, `$emit`
These all behave identically to their GJS counterparts, even being directly set as them at runtime, but they provide added typing information respective of built-in signals, and subclass `from`-provided signals.

### `$connect_async(resolve_signal, reject_signal?)`
This method is different than the other three. It has the same type safety as `$connect` and `$connect_after`, but instead of returning a number, it returns a promise of an array of the emitted values. The promise resolves when the `resolve_signal` is emitted, and rejects when the `reject_signal` is emitted.

It does not have a GJS counterpart, and instead is provided with its own behavior, added into the `GObject.Object` prototype.

An async signal connection allows for fire-and-forget reactivity to events. Instead of connecting to all emissions of a signal and running the connected function multiple times, an async connection only reacts to one signal emission. The best way to understand the relation is to see an example:
```ts
async function ask_to_continue(): Promise<void> {
	const dialog = new Adw.AlertDialog({ heading: "Trash File?" })
	dialog.add_response("cancel": "Cancel")
	dialog.add_response("continue", "Continue")
	dialog.present()
	const [response] = await dialog.$connect_async("response")
	if (response === "continue") {
		trash_file()
	}
}
```
In this function, it shows a dialog to the user and awaits their response. `dialog.$connect_async("response")` returns a `Promise<[string]>` (the values that the signal emits), and the function waits for for it to resolve. When the user chooses a response, the dialog emits the response signal with the response ID (a string), and the promise resolves with that response ID. The ID is checked, and the file is trashed accordingly.

The resulting array does *not* include the object the connection was made on, since the object is already available.

Note that `$connect_async` is only allowed for use with signals that have no return (void). This is the overwhelming majority of signals, so the restriction doesn't leave much to worry about.

## Why New Methods?
At this point, you might be wondering why GObjectify adds three new methods that behave identically to the base GJS signal methods. The answer is due to compatibility and TypeScript's limitations.

The built-in signal methods cannot be made more type-safe, due to their reliance on `any` and wide `string` typing. Attempting to narrow these types proved too intrusive to the delicate balance of GJS and TS's type system. Also, compatibility with classic GJS signals was a priority. Having both `$connect` and `connect` (and the others) allows for correct typing when desired, and fallback typing when required.

## Connecting Handlers with `@OnSignal`
The method decorator `@OnSignal` connects a method to the specified signal on the class.

The decorator requires the connected method's arguments to match that of the specified signal's emitted value types, and requires the method to return the same type that the signal expects.

```ts
@OnSignal("activated")
#on_activated(): void {
	this.grab_focus()
	this.selected = true
}

@OnSignal("user-added")
#on_user_added(user: User): void {
	print(`User with name: ${user.name} has been added!`)
}
```

The signal will be connected to the method per-instance, and the connection occurs in the constructor after `super()`.

The resulting method will *not* receive the object emitting the signal, as that object is the instance of the class itself (`this`).
