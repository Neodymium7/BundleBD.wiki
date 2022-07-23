# BundleBD

A simple bundler for BetterDiscord plugins. Uses Webpack to bundle plugins composed of multiple files/modules. Allows for the use of Typescript, JSX, CSS and Sass files, and more.

## Contents

### [Getting Started](#getting-started-1)

-   [Installation](#installation)
-   [Basics](#basics)
-   [Using Typescript](#using-typescript)
-   [Using JSX](#using-jsx)
-   [The meta Object](#the-meta-object)
-   [Using BdApi](#using-bdapi)
-   [Using Stylesheets](#using-stylesheets)
-   [ZeresPluginLibrary Support](#zerespluginlibrary-support)
-   [Other File Types](#other-file-types)

### [Command Arguments](#command-arguments-1)

-   [Plugin Name](#plugin-name)
-   [Development Mode](#development-mode)
-   [npm Scripts](#npm-scripts)

### [Configuration](#configuration-1)

-   [Bundler Configuration](#bundler-configuration)
-   [Plugin Configuration](#plugin-configuration)
-   [Typescript Configuration](#typescript-configuration)

### [Built-in Modules](#built-in-modules-1)

-   [Settings](#settings)
-   [Strings](#strings)
-   [Styles](#styles)

### [FAQ](#faq-1)

1.  [What?! Another Discord plugin bundler/builder/transpiler?](#1-what-another-discord-plugin-bundlerbuildertranspiler-arent-there-a-few-of-those-already)
2.  [Why are typings/autocomplete not working?](#2-why-are-typingsautocomplete-not-working)
3.  [I have a feature/change suggestion or bug to report, what should I do?](#3-i-have-a-featurechange-suggestion-or-bug-to-report-what-should-i-do)
4.  [Why are there not any built in Discord Module references?](#4-why-are-there-not-any-built-in-discord-module-references)