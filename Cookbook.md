This page will show a few examples of how to do some cool things with Swish plugins by providing real examples.

> :warning: These recipes expect that you have configured a directory for Swish to pick up plugins from.  
> See [[Configuration]] for more information about setting this up if you haven't already.

# Recipes

## Make a web request and return the result

In this example we will build a plugin to query "WTF Is My IP" to find our external IP Address.

### Install packages

In a terminal, from your plugin directory, run the following:

```bash
npm install node-fetch@2
```

Notes:
* The reason we include the `@2` is to install version 2 of node-fetch. This is the last major version to support CommonJS modules.
* If you're experienced and want to use another package like `axios`, feel free to do that. You just have to make a few minor changes.

### Write your plugin

Create a new file in your plugin directory. Paste the following and save the file:
```js
const fetch = require('node-fetch');

module.exports = {
    name: 'WTF Is My IP',
    description: 'Retrieves your external IP',
    id: 'wtf-is-my-ip',
    author: 'thealternator89',
    swishVersion: '1.0.0',
    icon: 'router',
    group: 'Web',
    process: async (args) => {
        const response = await fetch('https://www.wtfismyip.com/text');
        return response.text();
    }
}
```

You can now launch the WTF Is My IP plugin in Swish and get your external IP address.

## Hold State

Swish plugin modules _(from `v1.1.0`)_ can contain multiple plugins inside a single file. This means we can easily share state between them.  
We're going to take advantage of this to write a module which exposes 2 plugins, one to save the contents given, and one to return the saved contents. - With Swish-Clip this could be a simple clipboard storage solution.

Since this only stores the value in memory, it will only work from Swish-Clip and Swish-Gui - so we will also restrict it to those apps.

We don't need to install any node modules for this.

```js
let contents;

module.exports=[{
    name: 'Store Value',
    description: 'Stores the current value',
    id: 'storage-store-value',
    author: 'thealternator89',
    swishVersion: '1.1.0',
    group: 'Storage',
    usableFrom: ['clip', 'gui'],
    process: async (args) => {
        contents = args.textContent;
        return {
            message: {
                text: `Stored value: ${contents}`,
                status: 'success'
            }
        }
    }
}, {
    name: 'Retrieve Value',
    description: 'Retrieves the stored value',
    id: 'storage-retrieve-value',
    author: 'thealternator89',
    swishVersion: '1.1.0',
    group: 'Storage',
    usableFrom: ['clip', 'gui'],
    process: async (_args) => {
        return contents ?? '';
    }
}];
```

## Hide multiple builtin plugins

One feature of Swish is that you can override a builtin plugin if you don't like how it works. Another feature is that you can hide plugins; This is useful for other purposes, but it can be used to hide plugins you don't use, freeing up UI real estate.

In this recipe, we're going to hide a bunch of builtin plugins all at once.

```js
const pluginsToHide = [
    'base64-decode-json',
    'base64-decode',
    'base64-encode',
    'decode-jet',
    'reverse-lines',
    'reverse-string',
    'rot13-cypher'
];

module.exports = pluginsToHide.map((plugin) => ({
    id: plugin,
    swishVersion: '1.0.0',
    hidden: true
}));
```

The above plugin module holds an array of plugin ids which we want to hide, we then use the `Array.map` function to build a minimum object for each plugin.