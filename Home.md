Welcome to the svyBlockUI wiki!

# Introduction
svyBlockUI is a simple service to block the UI either with a message and/or a spinner. The service can be used to let the user know that a certain operation may take a while for example.

The UI is blocked by an overlay that prevents the user from clicking anywhere in the background while the UI is blocked. The services provides 11 different spinners and the possibility to update the message during a process

Here is a screenshot of a blocked UI with message and the "Tree bounce" spinner.

![Screenshot](https://github.com/Servoy/svyBlockUI/wiki/images/image_01.png)

Table of contents
* [svyBlockUI properties](#svyblockui-properties)
* [svyBlockUI API](#svyblockui-api)

# svyBlockUI properties

The service has the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| spinnerBgColor | String | null | Color for most of the available spinners (it does not work for "Circle", "Cube grid", "Fading circle" and "Folding cube") |
| overlayColor | String | #ffffff | The color of the overlay (default is white) |
| overlayOpacity | Number | 0.5 | The opacity of the overlay (default is 50%) |
| messageStyleClass | String | null | Style class of the message container; if set, properties from that style class are applied. |
| spinner | String | null | The name of the spinner to show; one of "Rotating plane", "Double bounce", "Wave", "Wandering cubes", "Pulse", "Chasing dots", "Three bounce", "Circle", "Cube grid", "Fading circle", "Folding cube" |

# svyBlockUI API

| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| [show](#show) | message:String | | Adds an add-on text to the component. |
| [stop](#stop) | | | Adds an add-on button to the component. |
| [setMessage](#setMessage) | message:String | | Removes all buttons from the component. |