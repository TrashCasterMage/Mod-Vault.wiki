# researches_gui_styles.json

This config is much simpler than any of the other ones you need to edit. Empty, it looks like this:
```json
{
  "styles": {

  }
}
```

The "styles" item consists of a list of pairs of "Research Name" to styles. Say that you declared a research named "Decorator" in your researches.json, and you wanted to put it into the Research Menu. You would do so with the following entry:
```json
"Decorator": {
  "x": 0,
  "y": 0,
  "frameType": "RECTANGULAR",
  "texture": "decorator"
}
```

Here, x and y are the coordinates on the screen. 50 is a comfortable distance away from other researches, as a place to start (i.e. if you made another research after this one, you could give it x 50 and y 0, and it would be to the right of Decorator). frameType can be either "RECTANGULAR" or "STAR", with star being a bit more visually interesting, and potentially a good way to draw attention to important researches. Finally, texture is the name of the .png texture file in the resource pack you're using (see the resource pack section for more info). This string should match your texture exactly, so if your texture is "minecraft_fun.png", then your texture entry should be "minecraft_fun".