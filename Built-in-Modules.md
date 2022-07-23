The BundleBD package includes some built in modules for commonly needed functionality like styles, settings, etc. **None of the modules are required or bundled with plugins by default** (except for [`Styles`](#styles), which is needed when the bundler automatically loads styles. If you don't want styles to be automatically loaded and the Styles module bundled, see [here](Getting-Started#advanced-options)). The modules can be imported and bundled just like any other file.

# Settings

**Simple utilities for managing and using a plugin's settings.**

```js
import Settings from "bundlebd/settings";
```

### `Settings.setDefaults()`

Sets the default settings. Should be run on plugin start if desired. Takes an object of default settings as a parameter.

```ts
static setDefaults(settings: Record<string, any>): void
```

### `Settings.get()`

Gets the value of a setting, or a value set by [`Settings.setDefaults`](#settingssetdefaults) if the setting does not exist. Takes as parameters the key of the setting, and optionally a default value, which will override a default value set by [`Settings.setDefaults`](#settingssetdefaults) (Useful if `setDefaults` is never used). Returns the value of the setting.

```ts
static get(key: string, defaultValue?: any): any
```

### `Settings.set()`

Sets and saves the value of a setting. Takes the key of the setting and the new value as parameters.

```ts
static set(key: string, value: any): void
```

### `Settings.addListener()`

Adds a listener that runs when a setting is changed. Takes a callback function with optional key and value arguments (for the key of the changed setting and its new value) to run when a setting is changed. Returns a function to remove the listener.

```ts
static addListener(callback: (key?: string, value?: any) => void): () => void
```

### `Settings.clearListeners()`

Removes all listeners. Used for cleanup from [`Settings.addListener`](#settingsaddlistener). Should be run at plugin stop if any listeners were added and not removed.

```ts
static clearListeners(): void
```

### `Settings.useSettingState()`

A [React hook](https://reactjs.org/docs/hooks-intro.html) that gets a setting as a stateful variable. Takes the same parameters as [`Settings.get`](#settingsget).

```ts
static useSettingState(key: string, defaultValue?: any): any
```

## Example

An example of the Settings module in action.

```js
import Settings from "bundlebd/settings";

export default class Plugin {
    start() {
        // Sets the default settings.
        Settings.setDefaults({ color: "red", checked: true });

        // Gets the value of the 'color' setting. Since no value is saved, returns the default of 'red'.
        const red = Settings.get("color");

        // Gets the value of the 'color' setting. Since no value is saved, and a defaultValue parameter is passed, returns 'blue'.
        const blue = Settings.get("color", "blue");

        // Sets the value of the 'color' setting to 'green' and saves it to the plugin's config file.
        Settings.set("color", "green");

        // Gets the value of the 'color' setting. Since a value is saved, returns 'green'.
        // Since a value is now saved to the plugin's config file, even when the plugin is restarted, each variable will be set to saved value of 'green'.
        const green = Settings.get("color");

        // Will log when any setting is changed and what its new value is.
        const remove = Settings.addListener((key, value) => {
            console.log(`${key} changed to ${value}!`);
        });

        // This would the previously added listener.
        // remove();
    }

    stop() {
        // Removes all listeners. Always be sure to remove listeners when the plugin is stopped if you've added any.
        Settings.clearListeners();
    }
}
```

### `Settings.useSettingState` Example

```jsx
export default function MyComponent(props) {
    // Now whenever the value of the 'color' setting changes, the component will be updated.
    const color = Settings.useSettingState("color", "red");

    return <div style={{ color }}>This text is colored!</div>;
}
```

# Strings

**Utilities for handling localization and strings.**

```js
import Strings from "bundlebd/strings";
```

### `Strings.setDefaultLocale()`

Sets the locale used as the fallback when strings for Discord's selected locale are not defined (defaults to `en-US` when `setDefaultLocale` is not used). Takes a code for one of Discord's supported locales as a parameter.

```ts
static setDefaultLocale(locale: string): void
```

### `Strings.initialize()`

Initializes [`Strings`](#strings) with the given locales object. Should be run on plugin start. Takes as a parameter an object containing an object of strings for each locale.

```ts
static initialize(locales: { [locale: string]: Record<string, string> }): void
```

### `Strings.get()`

Gets a string from Discord's selected locale (or default locale set by [`Strings.setDefaultLocale`](#stringssetdefaultlocale) if the string is not defined). Takes as a parameter the key of the desired string and returns the string.

```ts
static get(key: string): string
```

### `Strings.unsubscribe()`

Unsubscribes from Discord's locale changes. Used to clean up from [`Strings.initialize`](#stringsinitialize). Should be run on plugin stop.

```ts
static unsubscribe(): void
```

## Example

An example of the Strings module in action.

```js
import Strings from "bundlebd/strings";

const locales = {
    "en-US": {
        HELLO: "Hello",
        HELLO_WORLD: "Hello world!"
    },
    de: {
        HELLO: "Hallo"
    }
};

export default class Plugin {
    start() {
        // Sets the default locale to 'en-US'. It already is by default, but this is just to demonstrate usage of the method.
        Strings.setDefaultLocale("en-US");

        // Initializes Strings with the locales object.
        Strings.initialize(locales);

        // Gets the string at key 'HELLO' for Discord's selected locale (Let's say its English for now). So it will return 'Hello'.
        let hello = Strings.get("HELLO");

        // Now let's say the user changes their locale to German...

        // It will return 'Hallo' since the string is defined for the selected locale.
        hello = Strings.get("HELLO");

        // Since there is no string for the key 'HELLO_WORLD' for German, it will return the string for the key 'HELLO_WORLD' for the default locale, or in this case, English. So it will return 'Hello world!'.
        hello = Strings.get("HELLO_WORLD");
    }

    stop() {
        // Unsubscribes from locale changes for cleanup.
        Strings.unsubscribe();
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

import Strings from "bundlebd/strings";
import locales from "./locales.json";

export default class Plugin {
    start() {
        Strings.initialize(locales);
    }

    stop() {
        Strings.unsubscribe();
    }
}
```

# Styles

**Utilities for managing and injecting styles. Will be included by default in any plugin that automatically loads a stylesheet.**

```js
import Styles from "bundlebd/styles";
```

### `Styles.inject()`

Injects styles from all imported stylesheets. Should be run on plugin start.

```ts
static inject(): void
```

### `Styles.add()`

Adds and injects a string of CSS. Useful for adding styles dynamically or styles not included in imported stylesheets. Should be run after [`Styles.inject`](#stylesinject). Takes a string of CSS to add.

```ts
static add(css: string): void
```

### `Styles.remove()`

Removes a string of CSS that was added with [`Styles.add`](#stylesadd). Takes as a parameter the string of CSS to remove.

```ts
static remove(css: string): void
```

### `Styles.clear()`

Clears all CSS and stylesheets that were previously injected. Should be run on plugin stop.

```ts
static clear(): void
```

## Example

An example of the Styles module in action.

```js
import "./index.css";
import Styles from "bundlebd/styles";

export default class Plugin {
    start() {
        // Injects all automatically loaded stylesheets (any imported stylesheets without an 'ignoreLoad' comment).
        // In this case will inject the contents of 'index.css' (as long as it does not have 'ignoreLoad').
        Styles.inject();

        // Adds the given string along with previously injected CSS (the imported stylesheets).
        Styles.add(".blue { color: blue; }");

        const css = "div { color: red; }";

        // Adds the css string along with previously injected CSS.
        // If we kept adding different strings, all of them would be added on to the injected styles.
        Styles.add(css);

        // Removes the 'css' string that was previously added (but keeps everythig else).
        Styles.remove(css);

        // Now that we removed the 'css' string, the only styles currently injected are the contents of 'index.css' and '.blue { color: blue; }'.
    }

    stop() {
        // Clears all injected styles.
        Styles.clear();
    }
}
```