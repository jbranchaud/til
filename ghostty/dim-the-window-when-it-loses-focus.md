# Dim The Window When It Loses Focus

I've traditionally been a single monitor user. However, my current setup has two
monitors side-by-side. Primary task windows, like the terminal (ghostty), are
right in front of me on the primary monitor. Notes, chat, and other secondary
windows are what I usually have on the second monitor off to my right.

Every once in a while I start typing a terminal command, but don't see any text
appear. Meanwhile I've entered `gst` (`git status`) into my notes app. I thought
the focus was on the terminal just because it's in front of me on my main
monitor.

I wanted a better signal, so I looked into whether ghostty with its fancy shader
technology could dim itself when it loses focus.

I already had a shader that animates the movement of the cursor wired up in
`~/.config/ghostty/config`.

```conf
# Config (~/.config/ghostty/config):
# enable cursor animation
custom-shader = "~/.config/ghostty/shaders/cursor.glsl"
# dim + desaturate window when unfocused
custom-shader = "~/.config/ghostty/shaders/unfocused-dim.glsl"
custom-shader-animation = true
```

Shaders run in order, effectively stacking. So if I include multiple, then all
will be applied to the terminal one after another. The second shader references
the following
[`glsl`](https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/GLSL_Shaders)
file.

```glsl
# Shader (~/.config/ghostty/shaders/unfocused-dim.glsl):
const float DESATURATE = 0.7;
const float BRIGHTNESS = 0.55;

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec4 color = texture(iChannel0, fragCoord / iResolution.xy);
    if (iFocus == 0) {
        float gray = dot(color.rgb, vec3(0.299, 0.587, 0.114));
        color.rgb = mix(color.rgb, vec3(gray), DESATURATE) * BRIGHTNESS;
    }
    fragColor = color;
}
```

This file defines a couple constants and then has a _main_ function that gets
executed for every pixel on the screen. It grabs the `color` of the pixel and
then if the ghostty window is not focused (`iFocus == 0`) that pixel color gets
transformed in two ways. First, it figures out the grayscale equivalent of the
color using this specialized vector that accounts for the differences in how
red, green, and blue translate to gray. Then it both desaturates the color 70%
of the way toward that gray and darkens the screen with a 55% brightness
multiplier.

I'm finding this to be super effective. It's very clear now when my ghostty
window is not in focus, yet it still looks nice.
