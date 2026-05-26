# Can I Make Changes While way-displays Is Running?

Yes! You can make immedatie changes by:

Changing your `cfg.yaml` and writing it. See [Configuration: cfg.yaml](./Configuration#cfgyaml)

or

Using `way-displays --set`, `--toggle` and `--delete` commands. See [Configuration: Command Line](./Configuration#command-line) for syntax and examples.

# What Is Preferred Mode?

Displays advertise their available modes when plugged in. Some displays specify a mode as "preferred".

The preferred mode is usually the highest resolution/refresh available and it's a good default. You shouldn't need to tweak this.

In some cases the preferred mode is a horrid "compatibility" mode e.g. `1024x768@60Hz`. You could fix this by setting `MODE` to `MAX` for that display.

# On Scale And Blurring

When using a display scale that is not a whole number, the result will not be a pixel perfect rendition of the unscaled content. There are no fractional pixels so there will be rounding and thus some blurring.

[wl_fixed_t](https://wayland.freedesktop.org/docs/html/apb.html), used by the wlr-output-management protocol, uses scales in multiples of 1/256.
Meanwhile, the fractional-scale-v1 protocol deals with scales in multiples of 1/120, and there are observed differences in behavior between compositors, see #138.
Thus we round scales to be multiples of 1/8, because gcd(256, 120) = 8.

# My Display Doesn't Support VRR
You can remove the annoying `HDMI-A-1: Cannot enable VRR, display or compositor may not support it.` messages by disabling VRR for the display.

Add your display to [VRR_OFF](Configuration#vrr_off)

This will also result in a slightly faster startup.

# X11 Applications And Games Are Blurry

XWayland applications are rendered at logical size and then scaled. This is [blocked on wlroots support](https://gitlab.freedesktop.org/wlroots/wlroots/-/merge_requests/2064)

Workarounds:
* Temporarily disable scaling via `way-displays -s SCALING off`
* [Using Gamescope To Fix X11 Applications and Games](./Recipes#using-gamescope-for-x11-applications-and-games)

# Can I use way-displays with [Hpyrland](https://hyprland.org/)?

[Hpyrland](https://hyprland.org/) already provides all the features of `way-displays`. It may function, however it is explicitly not supported and you will likely experience problems. Please do not raise issues.

Known issues:
* way-displays scale will be continually overwritten resulting in contention and high CPU usage
  * set `debug:disable_scale_checks = true` in your `hyprland.conf` to avoid this
* Message spam due to delayed updates following changes
* Hard crash: double free or corruption on zombie virtual displays, notably grimblast, see [#209](https://github.com/alex-courtis/way-displays/issues/209)
