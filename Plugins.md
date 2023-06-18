It's incredibly easy to extend the functionality of Swish with your own custom plugins.

Swish will automatically pick up any plugins in a directory you specify - see the [[Configuration]] page for information about specifying a directory you will store your plugins in.

# Building a Swish Plugin

Swish plugins are standard commonjs modules. You can build them in vanilla javascript or use something like TypeScript (all the built-in plugins are built with TypeScript). Your module should export an object with the following shape:

```typescript
interface PluginDefinition {
  name: string;
  id?: string;
  description: string;
  author: string;
  tags?: string[];
  icon?: string;
  swishVersion?: string;
  hidden?: boolean;
  input?: {
    type?: 'text' | 'form',
    fields?: [
        {
            key: string,
            label: string,
            type: 'text' | 'number' | 'select' | 'checkbox' | 'label' | 'date',
            heading?: boolean,
            opts?: string[],
            default?: string | number | boolean
        }
    ],
    includeEditor?: boolean,
    editorPosition?: 'top' | 'bottom'
    syntax?: string
  },
  process: (args: PluginArgument) => Promise<string>;
}
```

Properties:
- **`name`**: Your plugin name which is displayed in the UI. This should be short and obvious.
- **`id`**: _(optional)_ Your plugin ID. If not provided, your plugin's filename _(excluding the `.js`)_ is used.
- **`description`**: A longer description of your plugin.
- **`author`**: Your name.
- **`tags`**: Words to help filtering your plugin. See below for ideas for what you can put here.
- **`icon`**: The icon to use in Swish beside your plugin.  
   Swish contains [Material Design Icons](https://material.io/resources/icons/?style=baseline). Select an icon and use the name of it here.
- **`swishVersion`**: _(optional)_ The version of Swish-Base which your plugin targets.  
  Swish will only load plugins which target the current major version, and the current or a previous minor version.
- **`hidden`**: _(optional, defaults to `false`)_ Whether this plugin should be hidden.
  This is useful for hiding inbuilt plugins by defining a plugin which has the same ID but is marked as hidden.
- **`input`**: _(optional)_ Configuration for the input of the plugin
  - **`type`**: _(optional)_ The type of input - defaults to `text`
  - **`syntax`**: _(optional)_ The syntax of the input text. Only used if the `type` is `text` or `includeEditor` is `true`. Defaults to plain text.
  - **`includeEditor`**: _(optional)_ Whether to also include the editor along with your form (only considered if the type is `form`)
  - **`editorPosition`**: _(optional)_ The position of the editor in relation to the form (`top` or `bottom`). Defaults to `bottom` if not specified.
  - **`fields`**: _(optional)_ Form fields to display. Required if the type is `form`.
    - **`key`**: The unique key for the field. This is used as the key for the value when passed to your plugin.
    - **`label`**: The label for the field
    - **`type`**: The type of field to use. Options are `label` (a label without any input), `text`, `number`, `checkbox`, `select` and `date`
    - **`heading`**: _(optional)_ If the field `type` is `label`, this determines whether the label is a heading or not (only for display)
    - **`opts`**: _(optional)_ The options which are available for the `select` type field
    - **`default`**: _(optional)_ The default value to show on the field
- **`process`**: The function which is invoked to process data. See below for how this works.

## `process` Function

The `process` function in your plugin is where the magic happens!

You will be passed data matching the following shape:

```typescript
interface PluginArgument {
  textContent: string;
  formContent: Record<string, any>;
  runPlugin(
    pluginId: string,
    data: PluginArgument | string,
    type: 'default' | 'system' | 'user'
  );
}
```

- **`textContent`**: The text content to process
- **`formContent`**: The content of the form
- **`runPlugin`**: Pass some data to another plugin to run.
  This helps simplify your plugin by offloading some work to another plugin rather than reimplementing it.

## Forms

Sometimes plain text is a bit to vague for your plugin, or you may want to provide options for how to handle certain things. Forms are here for this.

### Getting the data from your form:

If you have some form fields (note that the rest of the config has been stripped out):

```js
{
    //...
    fields: [
        {
            key: 'fieldA',
            type: 'text',
            label: 'First field',
        },
        {
            key: 'fieldB',
            type: 'text',
            label: 'Second field',
        }
    ]
    //...
}
```

The `args` passed to your plugin will be:

```js
{
    //...
    formContent: {
        fieldA: '', // The content of 'First field'
        fieldB: ''  // The content of 'Second field'
    }
    //...
}
```

#### Field types

* **`label`**: A label. This won't be included in your `formContent`.
* **`text`**: Text field
* **`number`**: Number field. If the user doesn't provide a value, you will receive `NaN`
* **`date`**: A date. You will receive ISO 8601 date (YYYY-MM-DD)
* **`checkbox`**: A checkbox.
* **`select`**: A dropdown selection. Provide `opts` for the options. You will receive the full text of the selected dropdown item

## Returning a result

Your plugin must return a promise which resolves to either a string or object.
If you return a string, the result is considered as plain text output.

```typescript
interface PluginResult {
  text?: string;
  html?: string;
  markdown?: string;
  render?: 'text' | 'html' | 'markdown' | 'message';
  syntax?: string;
  message?: {
    text: string;
    status: 'info' | 'warn' | 'error' | 'success';
  };
  data?: Record<string, any>;
}
```

- **`text`**, **`html`** and **`markdown`**: The resulting text for the plugin execution
- **`render`**: Which output format which should be rendered by default (note that all provided text outputs will be available to view).  
  You can also pass `message` to render the message _as_ the output rather than separately. This will replace all other output (`text`, `html` and `markdown`)
- **`syntax`**: The syntax to render the `text` output as
- **`message`**:
  - **`text`**: Text of the message to display to the user
  - **`status`**: The status of the message - used to colour the message.
- **`data`**: Structured data which can be used by another plugin.  
  **NOTE: `data` must be serializable. You cannot pass functions, promises or objects containing circular references.**

Note that no part of the object is _required_, but you should at least return either `text` or the `message`.  
This is useful to allow you to build a plugin which provides feedback on the input without modifying the text.

## Providing feedback to the user

### Error handling

If your plugin experiences any issues which cannot be resolved, you should reject the promise with an error. If you write this as an async/await function, you can just `throw` an error to reject the promise. The message property of the thrown error object is used to display the problem to the user, so be as specific as you can about what has gone wrong.

### Progress/Status updates to the user

Swish provides two functions in the global namespace to allow you to keep the user informed of what is going on if your plugin takes time to work.

#### Progress Update

To display a simple progress bar to the user, call `progressUpdate` passing a percentage value to be displayed.
This value may be an integer or floating-point, but **must** be in the range `0 < X < 100` (where "X" is the value passed). If the passed value is outside the range, it will be coerced into this range.

#### Status Update

If your plugin does its work in multiple phases, and you would like to keep the user informed of the stage it's at, use the `statusUpdate` function and pass any string to be displayed to the user.

# Helpful Information

## A note on Line Endings

When data is passed to your plugin, Swish will convert any line endings to `LF` (`\n`).
Swish will automatically convert the line endings in the result to match the input. The line endings used by your plugin will not be preserved.

## NPM Packages

Your plugin doesn't have to do everything on its own. You can use external NPM packages - install any packages you need in your plugins directory, and they can be used with your plugin.

## Preventing a JS file being loaded as a plugin

If you prefix the filename of a JS file in the plugins directory with an underscore, Swish will ignore it.
This is useful for having common code in, for example, a `_util.js` file.

## Building on top of other plugins

One cool feature of Swish is that you don't have to keep reinventing the wheel when you want to 

The arguments passed to your plugin includes a `runPlugin` function. If you call this, Swish will run the specified plugin with the data provided and returns a promise which will resolve to the result.

Example usage:

```js
const result = await args.runPlugin('noop', args.textContent);
```

### A note about plugin selection

By default, if there is both an inbuilt and a user plugin with the ID specified in the `runPlugin` function call, Swish will use the **inbuilt** plugin - :warning: Note that this is the opposite of the standard behaviour of Swish. 

This is for a couple of reasons:
1. If you bring in an external plugin, it will still work as expected even if you've overridden the behaviour of an inbuilt plugin it depends on
2. You can write a plugin to override an inbuilt plugin, and build on top of whatever the existing plugin does, by pre- or post-processing the data.

If you want to explicitly use your own version of a plugin rather than the inbuilt one, you can pass an optional 3rd argument to the `runPlugin` function, e.g.:

```js
return args.runPlugin('noop', args.textContent, 'user');
```

# Limitations

## Performance Considerations

Swish currently loads all plugins synchronously on launch. If your plugin does a lot of work outside of the `process` function, you can easily increase the amount of time it takes for Swish to launch.

## Malicious Plugins

Because of how JavaScript and CommonJS modules work within Node, plugins aren't sandboxed, and can be doing things even when you don't explicitly run them. If you have a JS file in your plugins directory it could be doing anything at any time that Swish is running. If you want to bring a plugin in, make sure you understand what it is doing.