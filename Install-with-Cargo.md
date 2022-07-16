# Requirements
* *`rust` toolchain* installed. [Check this page](https://github.com/BiagioFesta/i3-autolayout/wiki/Obtaining-Rust-Toolchain).

# Install
Open a terminal and run the following command:
```
cargo install i3-autolayout
```

# Run the Service
To run the service when i3 is started, just append the following statement in the i3 configuration file (i.e. `~/.config/i3/config`):
```
exec --no-startup-id i3-autolayout
```
