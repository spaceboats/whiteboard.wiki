## Hardware / low-level software

https://learn.adafruit.com/16x32-rgb-display-with-raspberry-pi-part-2

## Web API

Standard RESTful JSON API, with an index page (/) in HTML/JavaScript to help use the API from the web browser.

- `GET /` -- HTML/JavaScript "console"
- `GET /fonts` -- get list of usable fonts
- `GET /board` -- get current state of LED board
- `POST /board` -- send new state to the LED board