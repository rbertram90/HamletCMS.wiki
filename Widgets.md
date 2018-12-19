Widgets are panels can be placed in pre-defined sections within a blog template. Widgets can list posts, users, contain hard-coded text or just about any content you could think of. The position of widgets are controlled through the settings UI, the list of widgets available to insert into the page are dynamic and can be turned on and off.

Currently the widget data is saved in a JSON file under each blog directory (`widgets.json`). This is an array with elements keyed by section with nested each widget underneath keyed by type. This currently is a very simple data storage method!

Example widget JSON:

    "custom-html": {
        "heading": "Hello world",
        "content": "Test content"
    }

Here the widget is of type `custom-html` and has variables `heading` and `content`.

Note this process is likely to change as widgets are now being reviewed!

## Creating custom widgets

### Config
