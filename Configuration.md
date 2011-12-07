# Customize DaumEditor

## Configuration Object

The configuration object is just plain old javascript object to customize DaumEditor. You can set the values on your own, and then pass it to the editor constructor.

* Usage
```javascript
var config = {
   // set the values in javascript object literal notation
};
EditorJSLoader.ready(function(Editor) {
    var editor = new Editor(config);
});
```

### Configuration Builder

_TODO introduce `EditorConfigBuilder`_

## Details

### Setting the Attachbox's Visibility
* Key : `config.sidebar.attachbox.show`
* Type : `boolean`
* Defaults : `false`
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

