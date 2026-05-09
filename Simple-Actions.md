## Simple Actions
`Gio.SimpleAction` is GObject's mechanism for exposing named, invokable operations on a widget or application. They are similar to signals, but feature different options and use cases. They integrate with GTK's action system, meaning they can be triggered from items and keyboard shortcuts without needing access to the source object.

## Background - Simple Actions in Plain GJS
In plain GJS, setting up Simple Actions on a widget requires some manual wiring.
```ts
class MyWdiget extends Gtk.Box {
	static {
		GObject.registerClass({ GTypeName: "MyWidget" }, this)
	}

	readonly #save_action = new Gio.SimpleAction({ name: "save" })
	readonly #open_action = new Gio.SimpleAction({ name: "open", parameter_type: new GLib.VariantType("s") })

	constructor(params?: Partial<Gtk.Box.ConstructorParams>) {
		super(params)
		const group = new Gio.SimpleActionGroup()

		this.#save_action.connect("activate", () => this.#on_save())
		group.add_action(this.#save_action)

		this.#open_action.connect("activate", () => this.#on_open())
		group.add_action(this.#open_action)

		this.insert_action_group(group)
	}

	#on_save(): void {
		print("saving!")
	}

	#on_open(action: Gio.SimpleAction, path: GLib.Variant<"s">): void {
		print("opening:", path)
	}
}
```
Every action requires manual instantiation, connection, and the action group itself needs to be created and inserted manually as well.

## The GObjectify Way
```ts
@GClass()
class MyWidget extends from(Gtk.Box, {
	save: SimpleAction(),
	open: SimpleAction({ parameter_type: new GLib.VariantType("s") }),
}) {
	@OnSimpleAction("save")
	#on_save(): void {
		print("saving!")
	}

	@OnSimpleAction("open")
	#on_open(action: Gio.SimpleAction, path: GLib.Variant<"s">): void {
		print("opening", path)
	}
}
```
GObjectify creates and inserts the action group, creates each action and adds them to the group, and through the use of `OnSimpleAction`, connects the action's `"activate"` signal to the method. Also, each action is available on the instance by name (example: `this.save` is the save SimpleAction).

## Connecting Handlers with `@OnSimpleAction`
The method decorator `@OnSimpleAction` connects a method to the specified action's `"activate"` signal. The decorator accepts the name of the action field on the class. Multiple may be stacked upon a method to connect it to multiple actions.
```ts
@OnSimpleAction("save")
#on_save(): void { ... }

// With a parameter (for actions defined with)
@OnSimpleAction("open")
#on_open(action: Gio.SimpleAction, path: GLib.Variant<"s">): void { ... }
```
An action handling method may accept the action, and a variant as parameters.

## Keyboard Shortcuts (Accelerators)
On subclasses of GtkApplication, Simple Actions may optionally have accelerators, which allows them to be activated with keyboard shortcuts. GObjectify allows these to specified.
```ts
@GClass()
export class MyApp extends from(Gtk.Application, {
	save: SimpleAction({ accels: ["<Control>s"] }),
	open: SimpleAction({ accels: ["<Control>o"] }),
}) { ... }
```
The `save` and `open` actions can be globally activated by pressing the corresponding keyboard shortcut. The string format for the `accels` array follows the `gtk_accelerator_parse` format used in `gtk_application_set_accels_for_action`.

## Where Actions are Registered
GObjectify automatically determines where to register actions based on the class being extended:
- `Gtk.Widget` -> actions go into a `Gio.SimpleActionGroup` inserted into the instance
- `Gtk.ApplicationWindow` -> actions are added directly to the window instance
- `Gtk.Application` -> actions are added directly to the application instance, and accelerators are registered
