Welcome to the rev76 wiki!

Please note: It is a development version and must be used with caution.


## Hiding a Widget

In the root folder, there is a file called revconfig.json.
use ``` 'enable' : false``` to turn a widget off. Restart the app.

```
{
  "Widgets": [
    {
      "Name": "TyreWidgetEx",
      "FPS": 10,
      "X": 3990,
      "Y": 916,
      "Width": 190,
      "Height": 265,
      "Enable": true
    },
    {
      "Name": "PurpleWidget",
      "FPS": 2,
      "X": 3086,
      "Y": 929,
      "Width": 370,
      "Height": 230,
      "Enable": true
    },
    {
      "Name": "Rev76Widget",
      "FPS": 10,
      "X": 100,
      "Y": 400,
      "Width": 84,
      "Height": 84,
      "Enable": true
    }
}
```