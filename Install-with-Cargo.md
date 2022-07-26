# Requirements
* [i3wm](https://i3wm.org/): of course.
  * If using Wayland [sway](https://swaywm.org/) is an i3 alternative and it should be compatible with this service.
* [Rust](https://www.rust-lang.org/) toolchain: for compiling this code base. [Check this page](https://github.com/BiagioFesta/i3-autolayout/wiki/Obtaining-Rust-Toolchain).

# Install
Open a terminal and run the following command:
```
cargo install i3-autolayout
```

This command will just install the binary in the *cargo user* directory (generally, `~/.cargo/bin/i3-autolayout`). 

The cargo directory is already in `$PATH`, so you should be already able to directly call the binary; 
try `i3-autolayout --version`.

# Run the Service
To run the service when i3 starts, just append the following statement in your i3 configuration file (generally, `~/.config/i3/config`):
```
exec_always --no-startup-id i3-autolayout autolayout
```

# Uninstall
You can easily uninstall the binary by opening a terminal and run the following command:
```
cargo uninstall i3-autolayout
```
