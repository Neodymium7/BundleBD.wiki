The `bundlebd` command takes two possible arguments, but neither is required. The arguments can be given in any order.

# Plugin Name

The first argument is the name of the plugin you want to bundle. Its main purpose is to parse the strings given in the [Bundler Configuration's](Configuration#bundler-configuration) properties. However, if the [Plugin Configuration's](Configuration#plugin-configuration) meta does not contain a name property, the plugin name argument will be used instead. The Plugin Name should not contain any spaces. Defaults to `Plugin`.

## Usage

```
npx bundlebd MyAmazingPlugin
```

# Development Mode

The second argument is whether or not to enable Development Mode. Development Mode will be enabled if the command is passed the argument `--development` or `-D`. When Development Mode is enabled, the bundler will watch for changes and bundle the plugin when they occur, as well as copy the bundled plugin to BetterDiscord's plugins folder using the [Bundler Configuration's](Configuration#bundler-configuration) [bdPath](Configuration#bdpath) property. If you don't want the plugin to be copied to BetterDiscord's plugins folder, you can set [bdPath](Configuration#bdpath) to `none`.

## Usage

```
npx bundlebd --development
```

**OR**

```
npx bundlebd -D
```

## Usage With Plugin Name

```
npx bundlebd MyAmazingPlugin --development
```

**OR**

```
npx bundlebd --development MyAmazingPlugin
```

**_Note: --development can be replaced with -D in the above examples as well._**

# npm Scripts

If you don't want to type out the command every time, you can create scripts in your package.json file to run instead. For example you can add:

```jsonc
// package.json

{
    // ... Rest of your package.json file ...

    "scripts": {
        "build": "bundlebd",
        "dev": "bundlebd --development"
    }
}
```

And now you can use `npm run build PluginName` and `npm run dev PluginName` instead.

If you only have one plugin you want to bundle, you can also include the Plugin Name in the script:

```jsonc
// package.json

{
    // ... Rest of your package.json file ...

    "scripts": {
        "build": "bundlebd PluginName",
        "dev": "bundlebd --development PluginName"
    }
}
```

Now just run `npm run build` or `npm run dev` to bundle your plugin.