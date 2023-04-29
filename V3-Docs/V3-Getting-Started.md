# Installation

To install BundleBD, simply create a new folder, open it in [VSCode](https://code.visualstudio.com/) or your preferred editor/terminal, and run:

```
npm i bundlebd -D
```

# Basics

First make sure you read the [BetterDiscord Plugin Docs](https://docs.betterdiscord.app/plugins/) and know at least the basics of making plugins.

## Basic Usage

By default, the bundler will look in the `src` directory for the plugin's files. Create a new `src` folder, and inside of it create an `index.js` file, exporting a simple BetterDiscord Plugin without the meta. For example:

```js
// src/index.js

export default class MyAmazingPlugin {
	start() {
		console.log("Plugin started");
	}

	stop() {
		console.log("Plugin stopped");
	}
}
```

Now you can run...

```
npx bundlebd
```

...in the terminal to bundle the plugin. The bundler will, by default, place the bundled plugin in the `dist` folder, creating it if necessary.

## Basic Configuration

Now that you have your bundled plugin, you might want to configure it beyond the defaults. The default name _'Plugin'_ doesn't sound very appealing or descriptive.

Luckily, customizing the plugin's name is easy.

To start, create a `plugin.json` file in the same folder as your plugin's main file. So in our example, the file would be in `src`. In this configuration file, you can add information about the plugin, like it's name:

```jsonc
// src/plugin.json

{
	"name": "MyAmazingPlugin"
}
```

The name in the plugin configuration will also be stripped of any whitespace and used as the bundled plugin's filename.

In the `plugin.json` file, you can specify more meta information about your plugin as well. For example, the contents of the file might look like:

```jsonc
// src/plugin.json

{
	"name": "MyAmazingPlugin",
	"author": "Neodymium",
	"description": "A plugin that does absolutely nothing",
	"version": "1.0.0"
}
```

Now when you bundle your plugin, the bundler will detect the configuration file and use its information instead of the defaults. For all configuration options, see [Plugin Configuration](Configuration#plugin-configuration).

## Multiple Files/Modules

Of course, the real appeal of using a bundler is the ability to bundle multiple modules into one plugin file. To use multiple files/modules, just use Javascript's [module syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules). As an example, let's say there are two files in the `src` folder with the following contents:

```js
// src/index.js

import { helloWorld } from "./utils";

export default class MyAmazingPlugin {
	start() {
		helloWorld();
	}

	stop() {
		console.log("Plugin stopped");
	}
}
```

```js
// src/utils.js

export function helloWorld() {
	console.log("Hello world!");
}
```

Now, when the bundler sees that the plugin's main file imports from `utils.js`, it will bundle it into the plugin.

# Using [Typescript](https://www.typescriptlang.org/)

Using Typescript is very simple. Just include a Typescript file in your plugin, and the bundler will automatically transpile it for you. For example, the following will result in a plugin similar to the previous example, with no additional configuration:

```ts
// src/index.ts

import { hello } from "./utils";

export default class MyAmazingPlugin {
	start() {
		let message: string;
		message = hello("Neodymium");
		console.log(message);
	}

	stop() {
		console.log("Plugin stopped");
	}
}
```

```ts
// src/utils.ts

export function hello(name: string): string {
	return `Hello ${name}!`;
}
```

## Typings

To resolve issues with typings for BdApi, Zlibrary, and more, see [here](FAQ#2-why-are-typingsautocomplete-not-working).

# Using [JSX](https://reactjs.org/docs/introducing-jsx.html)

Just like Typescript, JSX is very easy to use. Just include some JSX elements in your code, and the bundler will automatically transpile them into `React.createElement` calls. For example:

```jsx
// src/index.jsx

export default class MyAmazingPlugin {
	start() {
		const element = <div className="class">Hello World!</div>;
		console.log(element);
	}

	stop() {
		console.log("Plugin stopped");
	}
}
```

## With Typescript

Using JSX alongside Typescript is still simple, but requires some additional thought.

First, if you use JSX in Typescript, make sure the file has a `.tsx` extension. Not doing so will result in errors, and the plugin will not bundle successfully.

Additionally, you may get a warning along the lines of:

```
'React' refers to a UMD global, but the current file is a module. Consider adding an import instead.
```

You can safely ignore this warning, as the bundler will include a reference to Discord's React instance in the bundled plugin. However, there are two ways to get rid of it. The first is to include...

```js
import React from "react";
```

...at the top of your file. The second is to create a `tsconfig.json` file in your project's root directory with the following contents:

```json
{
	"compilerOptions": {
		"jsx": "react-jsx"
	}
}
```

See [Typescript Configuration](Configuration#typescript-configuration) for more recommended TSConfig options.

# Using BdApi

Utilizing functions and utilities from BdApi is easy, just import them from `betterdiscord`. BundleBD will also automatically create a bound BdApi instance with the plugin's name, so there's no need to use callers or IDs!

```js
// src/index.js
import { Webpack } from "betterdiscord";

export default class MyAmazingPlugin {
	start() {
		const UserPopoutBody = Webpack.getModule((m) => m.default?.displayName === "UserPopoutBody");
		console.log(UserPopoutBody);
	}

	stop() {}
}
```

_(Note: The `BdApi` global is also still available)_

The bundler includes typings/autocomplete for BdApi. If they are not being detected in Typescript, see [here](FAQ#2-why-are-typingsautocomplete-not-working).

_Thanks to [Zerthox](https://github.com/Zerthox/betterdiscord-types) for the BdApi typings!_

# Using Stylesheets

As should be expected by this point, stylesheets are also easy to use. Importing a stylesheet will give you a string of the stylesheet's [processed](#imports-and-urls) CSS, which you can then inject like normal CSS. Local @imports and URLs included in imported stylesheets will also be bundled with the plugin.

```js
// src/index.js

import styles from "./index.css";
import { DOM } from "betterdiscord";

export default class MyAmazingPlugin {
	start() {
		DOM.addStyle(styles);
		console.log("Plugin started");
	}

	stop() {
		DOM.removeStyle();
		console.log("Plugin stopped");
	}
}
```

BundleBD also supports CSS preprocessors like [Sass](https://sass-lang.com/) and [Less](http://lesscss.org/). Just import a file with the appropriate extension, and the bundler will automatically transpile it for you.

## What Are CSS Modules?

A great feature included with the bundler is the ability to use CSS modules. You might already be familiar with them, but if not, here's a quick scenario:

Let's say two plugins inject styles, and both include the same class. This will result in conflicts between the two plugins, and the styling might not work as intended. You could change all the class names in the plugins to be unique, or you could use CSS modules instead.

When importing CSS modules, the bundler will take the normal stylesheet like this:

```css
.class {
	color: red;
}
```

And turn it into something like this:

```css
.Plugin-index-class {
	color: red;
}
```

This makes conflicts much less likely. CSS modules have many more use cases and features, but they won't be covered here. For more info see [here](https://github.com/css-modules/css-modules).

## Using CSS Modules

Using CSS modules is very similar to using regular stylesheets:

The bundler will treat any files with the extension `.module.css`, `.module.scss`, `.module.sass`, etc. as CSS modules.

The one difference is that the imported CSS module will export an object with the original classes as keys to get the processed classes. It will also export a `css` variable with a string of the processed CSS.

```css
/* src/index.module.css */

.redText {
	color: red;
}
```

```js
// src/index.jsx

import styleModule, { css } from "./index.module.css";
import { DOM } from "betterdiscord";

export default class MyAmazingPlugin {
	start() {
		DOM.addStyle(css);

		// Now the content of the element will be red!
		const element = <div className={styleModule.redText}>Hello World!</div>;
		console.log("Plugin started");
	}

	stop() {
		DOM.removeStyle();
		console.log("Plugin stopped");
	}
}
```

## Importing Multiple Stylesheets

Often, it will be required to import multiple stylesheets, or import stylesheets in multiple files. BundleBD has a simple tool to deal with this: the `styles` module.

Importing from `styles` will give you a function that returns a string containing the processed contents of all of the imported stylesheets from every file in your plugin.

_(Note: If you're only using the `styles` module to inject your stylesheets, you don't need to import anything from a stylesheet or import `css` from a CSS module, as seen in the example.)_

```js
// src/component.jsx

// There's no need to import 'css' here, since the contents will be included when importing from styles
import styleModule from "./component.module.css";

export default function MyComponent() {
	return <div className={styleModule.class}>Hello World</div>;
}
```

```js
// src/index.jsx

import styles from "styles";
import { DOM } from "betterdiscord";
// There's no need to import a value here, since the contents will be included when importing from styles
import "./index.css";
import MyComponent from "./component.jsx";

export default class MyAmazingPlugin {
	start() {
		// 'styles' will return the contents of both index.css and component.module.css
		DOM.addStyle(styles());

		const element = <MyComponent />;
		console.log("Plugin started");
	}

	stop() {
		DOM.removeStyle();
		console.log("Plugin stopped");
	}
}
```

The bundler includes typings/autocomplete for the `styles` module, CSS modules, and stylesheets. If they are not being detected in Typescript, see [here](FAQ#2-why-are-typingsautocomplete-not-working).

# [ZeresPluginLibrary](https://github.com/rauenzi/BDPluginLibrary) Support

**_(Note: Developers are advised to start moving away from using ZLibrary. Since much of its functionality is being brought over to BdApi, and the things that are missing (settings, changelogs, etc.) are planned to be added relatively soon, it is recommended to use BdApi instead.)_**

The bundler can easily bundle plugins that use Zlibrary. All you need to do is set `zlibrary` to true in your plugin's `plugin.json` file:

```jsonc
// src/plugin.json

{
	"name": "MyAmazingPlugin",
	"author": "Neodymium",
	"description": "A plugin that does absolutely nothing",
	"version": "1.0.0",
	"zlibrary": true
}
```

For more in-depth ZeresPluginLibrary configuration, you can also set the `zlibrary` property to an object. See [here](Configuration#zlibrary) for more info.

## Usage

Using the library in your plugin itself is very simple as well, just import the library from `zlibrary` and the base Plugin class from `zlibrary/plugin` and use them as you would normally.

```js
// src/index.js

import Plugin from "zlibrary/plugin";
import { DiscordModules } from "zlibrary";

export default class MyAmazingPlugin extends Plugin {
	onStart() {
		const { UserStore } = DiscordModules;
		console.log(UserStore.getCurrentUser());
	}

	onStop() {
		console.log("Plugin stopped");
	}
}
```

## Warnings

When bundling, BundleBD will warn you if you import the library without setting the config option to true, which would prevent your plugin from working properly.

## Typings

BundleBD includes typings/autocomplete for ZLibrary. If they are not being detected in Typescript, see [here](FAQ#2-why-are-typingsautocomplete-not-working).

# Other File Types

## JSON Files

Using JSON files is pretty simple as well. Just import the file like normal, and you can access the object stored in it:

```jsonc
// src/strings.json

{
	"hello": "Hello World!",
	"goodbye": "Bye Bye!"
}
```

```js
//src/index.js

import strings from "./strings.json";

export default class MyAmazingPlugin {
	start() {
		console.log(strings.hello); // Will log 'Hello World!'
	}

	stop() {
		console.log(strings.goodbye); // Will log 'Bye Bye!'
	}
}
```

To make sure you have type validation and autocomplete for JSON files in Typescript, see [here](Configuration#typescript-configuration), and confirm you have `resolveJsonModule` set to true.

## Text Files

Plain old text files are also supported, and can be imported as strings:

src/message.txt:

```txt
Hello World!
```

```js
//src/index.js

import message from "./message.txt";

export default class MyAmazingPlugin {
	start() {
		console.log(message); // Will log 'Hello World!'
	}

	stop() {}
}
```

## Images

PNG, JPG, and JPEG images are supported as well, and can be imported as Base64 data urls:

```js
//src/index.jsx

import image from "./image.png";

export default class MyAmazingPlugin {
	start() {
		const image = <img src={image} />;
	}

	stop() {}
}
```

This behavior also applies within CSS files:

```css
/* src/index.css */

.class {
	background-image: url(./image.png);
}
```

## SVGs

SVGs are treated a little differently than normal images. Importing an SVG in a Javascript or Typescript file will, by default, also give you a Base64 data url:

```js
//src/index.jsx

import url from "./icon.svg";

export default class MyAmazingPlugin {
	start() {
		const image = <img src={url} />;
	}

	stop() {}
}
```

However, you can also import a React Component to use with JSX by importing `Component` from the svg:

```jsx
//src/index.jsx

import { Component as Icon } from "./icon.svg";

export default class MyAmazingPlugin {
	start() {
		const svg = <Icon width="18" height="18" />;
	}

	stop() {}
}
```
