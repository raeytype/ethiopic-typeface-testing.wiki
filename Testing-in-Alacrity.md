Alacirty uses the `Menlo` typeface by default.  Note that [`Menlo`](https://en.wikipedia.org/wiki/Menlo_(typeface)) superceded the `Monaco` typeface (used by iTerm) in 2009, but was later superceded by `SF Mono` in 2015 as the default monospaced fonts on Mac.

## Documentation
Alacirty uses a [`.toml`](https://toml.io/en/v1.0.0) configuration. Documentation is online, Alacrity does not have a configuration interface.


## macOS

1. Create a configuration file under the path  `.config/alacritty/alacritty.toml`
2. Add the lines:
```
[font]
normal = { family = "Geez Mono", style = "Regular" }
```
3. If Alacirty is running, it will reload and apply the configuration file.  Otherwise, launch Alacrity.

## On Linux

Configuration should be the same as macOS.