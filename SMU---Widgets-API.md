## ShareMeUp Widgets

ShareMeUp Widgets (availables from version 1.1.0) are generated from file *dist/js/sharemeup.js* and are based on our plugin.<br>
On this page you can find some documentation about widgets usage.

## Widgets API

```html
<script src="cdnlink/js/sharemeup.js"></script>
```

### Options

| Name | Values | Default | Description |
| ----------- | ------ | ------- | ----------- |
| **async** | true/false | true | *using this option you can choose if you want widget loaded on window load or on document ready* |
| **size** | "small", "medium", "large" | "medium" | *the icons size*<br> **this option is deprecated from version 1.1.0 and will be completely removed from the next main release** |
| **iconSize** | "small", "medium", "large" | "medium" | *the icons size* |
| **style** | "default", "hexagon", "rounded" | "default" | *the icons style*<br> **this option is deprecated from version 1.1.0 and will be completely removed from the next main release** |
| **iconStyle** | "default", "hexagon", "rounded" | "default" | *the icons style*|
| **widget** | false, "topBar", "bottomBar", "leftBar", "rightBar" | false | *share widget*|
| **widgetStyle** | "transparent", "black", "dark", "light", "white" | "light"| *share widget style*|
| **useCss** | true/false | true | *auto include ShareMeUp css*|