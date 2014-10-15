## Hardware / low-level software

https://learn.adafruit.com/16x32-rgb-display-with-raspberry-pi-part-2

## Web API

Standard RESTful JSON API, with an index page (/) in HTML/JavaScript to help use the API from the web browser.

- `GET /` -- HTML/JavaScript "console"
- `GET /board` -- get physical properties of the board (`{"height": 16, "width": 96, "refreshrate": 50}`)
- `GET /fonts` -- get list of usable fonts
- `GET /state` -- get current state of LED board
- `POST /state` -- send new state to the LED board (the POST data is an encoded JSON object as described below)

### Pixel IDs

The top-left pixel is `0`, and the pixel count increases by 1 from left to right. When the right edge of the board is reached, the next pixel is the leftmost pixel on the next line down.

If you have an x and y coordinate (`0 <= x < width && 0 <= y < height`), you can use the forumla `y * height + x` to get the pixel ID.

### Color values

Colors can be described to the API in a number of ways:

- A list of three integers between 0 and 255 (`[0, 34, 180]`)
- An integer value which represents the hexadecimal version (for instance, `0x0022b4` becomes `8884`)
- A string containing the hexademical color string (`"0022B4"`, case insensitive)
- A named color from [CSS Color Module Level 4](http://dev.w3.org/csswg/css-color/#named-colors) (`"black"`)

### Board states

At a high level, a state is a JSON object with a required `type` key and some other `type`-defined keys:

```json
{"type": "oneline", "data": "Hello, world!"}
```

You can include whatever arguments you want in the state, and those will be retained; so if you want to specify in the state who changed the board, you can do so:

```json
{"type": "oneline", "data": "HASKELL 4EVA", "user": "andygill"}
```

The following types will be accepted:

- `oneline`: One line of text, 16 pixels tall. `data` is required and is a string of text to display. `font` is optional and is a string name for a font to use. `background` is an optional background color.
- `twoline`: Two lines of text, each 8 pixels tall. `data` is required and is a list of two strings of text to display. `font` is optional and is a string name for a font to use. `background` is an optional background color.
- `png`: `data` is a required base64 string containing a PNG
- `bitmap`: `data` is an array of color codes for each pixel (see below).
- `partial`: `data` is an object of pixel locations as keys and color codes as values (see below). `background` is an optional background color for undefined pixels, which defaults to `"000000"`.
- `poll`: Poll a URL for a new (non-`poll`) state with a given interval. `url` is a required string from where to fetch the state. `interval` is a required number of milliseconds to wait to fetch the new state.

Some sample states, then:

- Display the two lines `43 to Daisy Hill` and `9 min and 15 min` in the default font:
```json
{"type": "twoline", "data": ["43 to Daisy Hill", "9 min and 15 min"]}
```
- Request `http://localhost:8080/conway` 5 times a second and use that state:
```json
{"type": "poll", "url": "http://localhost:8080/conway", "interval": 200}
```
- Color the entire board blue except the top-most, third-to-the-left pixel as 0x123456 (two ways of doing it):
```json
{"type": "bitmap", "data": [255, 255, "123456", 255 ... 255]}
{"type": "partial", "background": 255, "data": {"2": "123456"}}
```
- Set the board to a PNG:
```json
{"type": "png", "data": "iVBORw0KGgoAAAA..."}
```

### Overflow operation

- For `oneline` and `twoline`, text will be displayed starting from the left side of the board, and scroll to the left at 32 pixels per second (by default; set this with the `scrollspeed` option, which must be less than `refreshrate` from `/board`.). A gap of 24 pixels will go between the end of your string and the beginning of it scrolling again (by default; set this with the `scrollgap` option). The line of text will rest for 5000 milliseconds after scrolling before scrolling again (by default; set this with the `scrollstop` option).
- For `png`, `bitmap`, and `partial`, an image can only scroll in the x or y directions, not both. The same `scrollspeed`, `scrollgap`, and `scrollstop` options are available; use `background` to set the background color of the `scrollgap`. Use the `scrollaxis` option with values `"x"` or `"y"` to define which direction to scroll for pixel ID-based types, or for image types where the scrolling direction is ambiguous. (The default is `"x"` in this case.)