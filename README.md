# LG TV Remote

A remote control for LG webOS TVs that runs in a phone's browser. One HTML file, with no app to install and no server on the home network.

- Arrows, OK, Back, Home, volume, channels, mute and power off
- Three app buttons: GL Player, Vidistan and YouTube. Hold one to pick any other app on the TV
- **Type**: write on the phone's keyboard and the text appears on the TV
- Finds the TV by itself, and finds it again when its address changes

## Use it

1. Put these files on any web server that serves plain `http://`.
2. On a phone on the same Wi-Fi as the TV, open the page and tap **Connect to the TV**.
3. Choose **Accept** on the TV. This is needed once.

On an iPhone, add the page to the Home Screen before connecting, because the Home Screen copy keeps its own settings.

The page must be opened over `http://`. Browsers do not let an `https://` page talk to a TV on the home network.

To try it on a computer:

```sh
python3 -m http.server 8000
```

If the TV is not found, add its address to the link: `?ip=192.168.1.20`.

## App buttons

The YouTube button opens TV Tube if the TV has it, and the normal YouTube app if not.

To change a button, hold it for a second and pick an app from the list. The choice is saved on that phone, so every phone can have its own buttons with the same link. **Use the usual app** undoes it.

## Typing

**Type** appears when the TV shows its own keyboard, or when GL Player or Vidistan is open. Those two apps receive the text as launch parameters:

```json
{ "phoneText": "music", "phoneGo": true }
```

`phoneGo` is `true` when Search is tapped. An app that is already open gets them in the `webOSRelaunch` event.

## Limits

- It cannot turn the TV on.
- It works only on the same network as the TV.
