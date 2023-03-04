The BundleBD package includes an optional library with tools for commonly needed functionality like settings, strings, etc. **None of the modules in the library are required or bundled with plugins by default.** The modules can be imported and bundled just like any other file.

# Logger

A logger to write messages, warnings, and errors to the console labeled with the plugin's name. Contains `log`, `warn`, and `error` methods.

# createSettings

Creates a new `Settings` object with the given default settings to help manage settings for your plugin.

```js
import { createSettings } from "bundlebd";
```

```ts
function createSettings(defaultSettings: SettingsObject): Settings;
```

## Settings

The returned `Settings` object will contain properties for all of the settings supplied in the `defaultSettings` parameter of `createSettings`, as well as the following methods:

### `addListener`

Adds a listener that runs when a setting is changed. Takes a callback function with optional key and value arguments (for the key of the changed setting and its new value) to run when a setting is changed. Returns a function to remove the listener.

```ts
addListener(listener: Listener): () => void
```

### `clearListeners`

Removes all listeners. Used for cleanup from [`addListener`](#addlistener). Should be run at plugin stop if any listeners were added and not removed.

```ts
clearListeners(): void
```

### `useSettingsState`

A [React hook](https://reactjs.org/docs/hooks-intro.html) that gets the settings object as a stateful variable.

```ts
useSettingsState(): SettingsObject
```

## SettingsKey

A type that represents the keys of a `Settings` object (optionally only those with values of a given type). The type parameters are the type of the `Settings` object, and optionally, a type that the values of the settings must have.

```ts
export type SettingsKey<S, T = any>
```

### Example

```ts
const Settings = createSettings({ foo: "bar", baz: 1 });

type Setting = SettingsKey<typeof Settings>; // "foo" | "baz"

type StringSetting = SettingsKey<typeof Settings, string>; // "foo"
```

## Example Usage

An example of `createSettings` in action.

```js
import { createSettings } from "bundlebd";

export default class Plugin {
	// Creates a new Settings object with the given default settings
	Settings = createSettings({ color: "red", checked: true });

	start() {
		// Gets the value of the 'color' setting. Since no value is saved, returns the default of 'red'.
		const red = this.Settings.color;

		// Sets the value of the 'color' setting to 'green' and saves it to the plugin's config file.
		this.Settings.color = "green";

		// Gets the value of the 'color' setting. Since a value is saved, returns 'green'.
		// Since a value is now saved to the plugin's config file, even when the plugin is restarted, each variable will be set to saved value of 'green'.
		const green = this.Settings.color;

		// Will log when any setting is changed and what its new value is.
		const remove = this.Settings.addListener((key, value) => {
			console.log(`${key} changed to ${value}!`);
		});

		// This would remove the previously added listener.
		// remove();
	}

	stop() {
		// Removes all listeners. Always be sure to remove listeners when the plugin is stopped if you've added any.
		this.Settings.clearListeners();
	}
}
```

### `useSettingState` Example

```jsx
export default function MyComponent(props) {
	// Now whenever the value of the 'color' setting changes, the component will be updated.
	const { color } = Settings.useSettingsState();

	return <div style={{ color }}>This text is colored!</div>;
}
```

# createStrings

Creates a new `Strings` object with the given strings and default locale to help manage strings and locale changes.

```js
import { createStrings } from "bundlebd";
```

```ts
function createStrings(locales: LocalesObject, defaultLocale: LocaleCode): Strings;
```

## Strings

The returned `Strings` object will contain properties for all of the strings for the key corresponding to the current locale in the `locales` parameter of `createStrings`, as well as the following methods:

### `subscribe`

Subscribes to Discord's locale changes. Should be run on plugin start.

```ts
subscribe(): void
```

### `unsubscribe`

Unsubscribes from Discord's locale changes. Should be run on plugin stop.

```ts
unsubscribe(): void
```

## Example Usage

An example of the `createStrings` in action.

```js
import { createStrings } from "bundlebd";

const locales = {
	"en-US": {
		HELLO: "Hello",
		HELLO_WORLD: "Hello world!",
	},
	de: {
		HELLO: "Hallo",
	},
};

export default class Plugin {
	// Creates a new Strings object with the given locales and sets the default locale to 'en-US'.
	Strings = createStrings(locales, "en-US");

	start() {
		// Subscribes to locale changes.
		this.Strings.subscribe();

		// Gets the string at key 'HELLO' for Discord's selected locale (Let's say its English for now). So it will return 'Hello'.
		let hello = this.Strings.HELLO;

		// Now let's say the user changes their locale to German...

		// It will return 'Hallo' since the string is defined for the selected locale.
		hello = this.Strings.HELLO;

		// Since there is no string for the key 'HELLO_WORLD' for German, it will return the string for the key 'HELLO_WORLD' for the default locale, or in this case, English. So it will return 'Hello world!'.
		hello = this.Strings.HELLO_WORLD;
	}

	stop() {
		// Unsubscribes from locale changes for cleanup.
		this.Strings.unsubscribe();
	}
}
```

If you want, you can also import the locales object from a JSON file:

```jsonc
// src/locales.json

{
	"en-US": {
		"HELLO": "Hello",
		"HELLO_WORLD": "Hello world!"
	},
	"de": {
		"HELLO": "Hallo"
	}
}
```

```js
// src/index.js

import { createStrings } from "bundlebd";
import locales from "./locales.json";

export default class Plugin {
	Strings = createStrings(locales);

	start() {
		this.Strings.subscribe();
	}

	stop() {
		this.Strings.unsubscribe();
	}
}
```

# WebpackUtils

A collection of helpful filters and utilities for finding Webpack modules in Discord.

### `store`

Generates a Webpack filter to get a Flux store by its name.

```ts
store(name: string): Filter
```

### `byId`

Generates a Webpack filter to get a module by its Webpack id.

```ts
byId(id: string): Filter
```

### `byValues`

Generates a Webpack filter to get a module with property values that satisfy a set of filters.

```ts
byValues(...filters: Filter[]): Filter
```

### `getModuleWithKey`

Finds a module with a property value that satisfies a filter, as well as the key of that property. Useful for patching.

```ts
getModuleWithKey(filter: Filter): [any, string]
```

### `expectModule`

Finds a module using a filter function, and handles the error if the module is not found. Takes a function to use to filter modules, and an options object containing options for the module search and error handling. Returns the found module or a fallback if defined and the module cannot be found.

The options object takes all options for a normal `getModule` query as well as:

-   `name`: The name of the module (for error logging)
-   `fatal`: Whether or not to stop plugin execution when the module is not found
-   `fallback`: A fallback value to use when the module is not found
-   `onError`: A callback function that is run when the module is not found

```ts
expectModule<T>(filter: Filter, options?: ExpectModuleOptions<T>): T
```
