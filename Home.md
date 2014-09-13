Rendera is an open-source painting package, with an emphasis on photo restoration, but also works well for other artistic requirements.

Features:<br>
-Clone with any paint tool or blending mode, with mirror and edge-wrapping options.<br>
-Interactive offset always at hand for seamless texture work.
-Basic crop tool.
-Photographic filters for restoration projects.

Paint Modes:
-Solid: hard-edge brushstrokes.
-Coarse: soft edge, fast algorithm, good for cloning.
-Fine: soft edge, slow algorithm, better for artwork.
-Watercolor: tries to simulate watercolor.
-Chalk: tries to simulate chalk.

Blending modes:
-Normal: regular RGB blending.
-Darken: subtractive blending, mixes like ink or paint.
-Lighten: additive blending, for light sources etc.
-Colorize: remembers the gray value so you can re-color an image any number of times with no degradation.
-Alpha Add: paint on the alpha channel.
-Alpha Subtract: erase from from the alpha channel.
-Smooth: smooth all channels, including alpha.
-Smooth (Color Only): smooth but preserve gray value, for smoothing edges in your colorized images.

Filters:
-Normalize - stretches RGB to minimum and maximum values.
-Equalize - does the above but with equal spacing.
-Value Stretch - equalize, but preserve overall color-cast of image.
-Saturate - equalize saturation (sometimes helps restore color).
-Rotate Hue - for making fine adjustments to hue, can preserve the gray value also.
-Invert - invert RGB channels.
-Restore - try to restore an old faded photograph, especially where a bad color-cast is present.
-Correction Matrix - corrects uneven dye fading in old faded photographs.
-Remove Dust - for scanned images, play with values until you remove the dust without blurring the image.
-Colorize - for making monochromatic images (sepia tones, etc).
-Apply Palette - convert image to use only colors in the palette.

File Support:
-PNG - 32-bit, saves alpha channel.
-TGA - 32-bit, saves alpha channel.
-BMP - 24-bit, does not save alpha channel.
-JPG - 24-bit, does not save alpha channel.

Keyboard Controls:
-Shift+Click: set clone target (will show crosshair when cloning is enabled).
-Cursor Keys: move around image.
-Escape: cancels current operation if it's taking too long.
