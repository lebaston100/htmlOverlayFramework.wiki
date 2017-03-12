`sendCommand(command, content);`

Sends a command to all connected controller and clients(e.g. feedback from the client to the controller)
* **command**: Any 4-digit content, numbers preferred.
* **content**: The content to send.

***

`changeElementContent(id, newContent);`

Changes the content of the object(e.g. changing a text in a div or span)
* **id**: The id of the element to change
* **newContent**: The new content to change to (html tags supported)

***

`showContent(id);`

Shows the selected object if previously hidden with ´hideContent`
* **id**: The id of the object to show

***

`hideContent(id);`

Hides the selected object
* **id**: The id of the object to hide

***

`playMedia(id);`

Starts playback of `<audio>` and `<video>` tags
* **id**: The id of the `<audio>` or `<video>` object

***

`pauseMedia(id);`

Pauses playback of `<audio>` and `<video>` tags
* **id**: The id of the `<audio>` or `<video>` object