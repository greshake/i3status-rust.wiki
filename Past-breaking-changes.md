`i3status-rs` is very much still in development, so breaking changes before a 1.0.0 release will occur. Following are guides on how to update your configurations to match breaking changes.

## Battery block changed (2017-09-14)

The battery block now uses the device name (*usually* BAT0) instead of the number after 'BAT'. This makes the block compatible with device names not starting with 'BAT'. To see your battery device(s) execute `ls /sys/class/power_supply`

## Configuration changed (2017-06-11)

Recently, the configuration has been changed:

* Switched from JSON to TOML
* Inlined the themes and icons configurations into the new main configuration
* Removed the command-line arguments `--theme` and `--icons`

Update your configuration to match the structure of the current [`example_config.toml`](https://github.com/greshake/i3status-rust/blob/master/example_config.toml):

```toml
theme = "solarized-dark"
icons = "awesome"

[[block]]
block = "disk_space"
path = "/"
alias = "/"
info_type = "available"
unit = "GB"
interval = 20

[[block]]
block = "memory"
display_type = "memory"
format_mem = "{Mup}%"
format_swap = "{SUp}%"

[[block]]
block = "cpu"
interval = 1

[[block]]
block = "load"
interval = 1
format = "{1m}"

[[block]]
block = "sound"

[[block]]
block = "time"
interval = 60
format = "%a %d/%m %R"
```

Things to note:

* Every `[[block]]` has to contain a `block`-field to identify the block to create
* Both `theme` and `icons` can be defined as tables, see [`example_theme.toml`](https://github.com/greshake/i3status-rust/blob/master/example_theme.toml) and [`example_icon.toml`](https://github.com/greshake/i3status-rust/blob/master/example_icon.toml)
