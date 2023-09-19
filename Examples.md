# Media Player

you can play video files using this thing
and image files too
and audio files too
useful for games(background music) but no one will ever make a game using this expect me Sooo.

## Creating a media player

```lua
require "gui"

local window = gui.create_window()
window.title = "Media Player Setup Demo"

local media = window:add_media_player()
media.file_name = "examplemedia.mp4"

gui.run()
```

## Playing the media

```lua
require "gui"

local window = gui.create_window()
window.title = "Media Player Demo"

local media = window:add_media_player()
media.file_name = "examplemedia.mp4"

local button = window:add_button()
button.x = 230
button.y = 210

function button:on_click()
    media:play()
end

gui.run()

```
