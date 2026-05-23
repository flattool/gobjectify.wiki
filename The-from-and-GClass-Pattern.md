Every GObjectify class is build using two pieces working together: the `from` function and the `GClass` decorator.

## Background - Subclassing in Plain GJS
In plain GJS, creating a GObject subclass requires calling `GObject.registerClass` manually. Here is an example of a counter widget. It has a `count` numeric property, buttons that increment and decrement the count, and a label that displays the count.

```ts
export class MyCounter extends Gtk.Box {
	static {
		GObject.registerClass({
			GTypeName: "MyCounter",
			Template: "resource:///org/example/ui/my_counter.ui",
			InternalChildren: [
				"count_label",
				"increment_button",
				"decrement_button"
			],
			Properties: {
				"count": GObject.ParamSpec.double(
					"count", "", "",
					GObject.ParamSpec.READWRITE | GObject.ParamSpec.CONSTRUCT,
					0, 100, 0,
				),
			},
		}, this)
	}

	declare count: number
	declare _count_label: Gtk.Label
	declare _increment_button: Gtk.Button
	declare _decrement_button: Gtk.Button

	constructor(params?: Partial<Gtk.Box.ConstructorParams>) {
		super(params)
		this.#update_count()
		this.connect("notify::count", () => this.#update_count())
		this._increment_button.connect("clicked", () => this.count += 1)
		this._decrement_button.connect("clicked", () => this.count -= 1)
	}

	#update_count_label(): void {
		this._count_label.label = `${this.count}`
	}
}
```

This works, but features unsafe `declare` members, a GTypeName which must be kept in sync manually, repeated use of property and children names, and the property declaration is very verbose for the small concept it represents. As a cherry on top, GJS does not enforce the minimum (0) and maximum (100) for the count property. All in all, it is very easy to get wrong and cause an error.

## The GObjecify Way
The following is the exact same widget subclass, but defined using GObjectify's API.
```ts
@GClass({ template: "resource:///org/example/ui/my_counter.ui" })
export class MyCounter extends from(Gtk.Box, {
	count: Property.readwrite.double(0, { min: 0, max: 100 }),
	_count_label: Child<Gtk.Label>(),
	_increment_button: Child<Gtk.Button>(),
	_decrement_button: Child<Gtk.Button>(),
}) {
	constructor(params?: typeof MyCount.$params) {
		super(params)
		this._increment_button.$connect("clicked", () => this.count += 1)
		this._decrement_button.$connect("clicked", () => this.count -= 1)
	}

	@WatchProp("count")
	#update_count_label(): void {
		this._count_label.label = `${this.count}`
	}
}
```

The GTypeName is gotten from the class name, properties and template children are all wired up, and the `#update_count_label` method will be ran on init, and for each time the count changes. The subclass knows what properties and children it has via the `from` function, and its all type-safe. No repetition means no chances to write something wrong and get frustrating runtime errors.

## Overriding the Constructor
The constructor of a GObject subclass has a very specific signature that can be tricky to work with, especially if you want to use your subclass in UI templates. Due to this, GObjectify provides a handy type-only static field `$params` on subclasses made with `from()`.
```ts
@GClass()
export class MyBox extends from(Gtk.Box, {
	title: Property.readwrite.string(),
	show_details: Property.readwrite.bool(),
}) {
	// The $params type is used here to type the constructor arguments
	constructor(params?: typeof MyBox.$params) {
		super(params)
		// Declared properties are known to be part of the params object, available in the constructor!
		print(params?.title, params?.show_details)
	}
}
```

## Why Two Pieces?
You might wonder why `from` and `@GClass` are separated instead of one unified decorator. The reason is TypeScript.

`from` returns a typed abstract class. Its type information is known to TypeScript, which allows your actual subclass to know its properties, constructor parameters, template children, etc, and what the types are for them. The `GClass` decorator is responsible for the runtime registering of the subclass, and it also works on adding in getter and setters for properties to ensure numeric values are clamped properly, and to ensure that `undefined` will never reach the GObject C layer.

## Inlining vs Saving `from`
You can either inline the `from()` call to the extends clause of your subclass, or you can save it to a variable and then extend from that variable.
```ts
// Inlined, the most common pattern
@GClass()
export MyBox extends from(Gtk.Box, {
	count: Property.readwrite.double(),
}) {
	// ...
}

// Saved to a variable, only needed if you'd like to reference the base elsewhere
const Base = from(Gtk.Box, {
	count: Property.readwrite.double(),
})
@GClass()
export MyBox extends Base {
	// ...
}
```
Both are equivalent, but the inlined form is cleaner and what you'll see throughout the rest of these docs. There is rarely a time where accessing the abstract `from` base is helpful, as it purely contains metadata for GObject and the type system for subclassing.

At runtime, the abstract `from` base is entirely removed from the inheritance chain, making `MyBox` directly extend `Gtk.Box`.

## Other `GClass` Options
The `GClass` decorator accepts a multitude of extra options
```ts
@GClass({
	template: "resouse:///path/to/template.ui", // UI template resource path
	css_name: "my-name", // Custom CSS Name different than that of the subclass's name
	manual_gtype_name: "MyOtherBox", // Override the GType name that is, by default, the subclass's name
	manual_properties: { ... }, // Addition properties not in `from()`, that GObjectify won't know about. These are declared exactly like in plain GJS
	manual_internal_children: [...], // Addition children not in `from()`, that GObjectify won't know about. These are declared exactly like in plain GJS
})
```
In most cases you only need `template`, if anything at all.
