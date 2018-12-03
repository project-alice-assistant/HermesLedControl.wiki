If you want to create your own patterns, you can easily edit `/ledPatterns/CustomLedPattern.py` and start SLC by adding the argument `--pattern=custom`

If you are really proud of your pattern and think the worl should be using it, well, contact me and we'll see if you publish it under your name :)

Making a custom led pattern is not that hard. You can check how the Alexa/Google/Kiboost patterns are made. On important thing is to never call a superclass function directly from the pattern file!

This is forbidden:
```
self.setLed([0, 0, 0, 0])
```

This is what you should do:
```
self._controller.setLed([0, 0, 0, 0])
```

A led pattern basically is an image we display. Image your leds being pixels. First you `setLed()` according to what you want. Once it's set, you display that image with `self._controller.show()` that will actually light on/off the leds as you've set them