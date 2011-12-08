# Customize DaumEditor

## Configuration Object

The configuration object is just plain old javascript object to customize your editor instance. You can set the values on your own before initializing a editor, and then pass it to the editor constructor.

* Usage
```javascript
var config = {
   // set the values in javascript object literal
};

EditorJSLoader.ready(function(Editor) {
    var editor = new Editor(config);
});
```

### Configuration Builder

_TODO introduce `EditorConfigBuilder`_

## Details

### Sidebar > Attachbox
* Key: `config.sidebar.attachbox.show`
* Description: Setting the Attachbox's Visibility
* Type: `boolean`
* Defaults: `false`
* Example
```javascript
{
    sidebar: {
        attachbox: {
            show: true
        }
    }
}
```

