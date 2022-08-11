# Requirements

* [i3wm](https://i3wm.org/): of course.
  * If using Wayland [sway](https://swaywm.org/) is an i3 alternative and it should be compatible with this service.
* [Rust](https://www.rust-lang.org/) toolchain: for compiling this code base. [Check this page](https://github.com/BiagioFesta/i3-autolayout/wiki/Obtaining-Rust-Toolchain).
  
# Compiling

* Clone the repository:
```
git clone --branch latest-release https://github.com/BiagioFesta/i3-autolayout.git
```

* Check out the project directory:
```
cd i3-autolayout
```

* Build the project:
```
cargo build --release
```

# Install
What you essentially need is just the binary of the service. 

By default, the binary can be found in the project sub-directory `target/release/i3-autolayout` (no additional dependencies should be needed). 

You can copy it in a convenient place within your filesystem and run it as daemon (e.g., run at i3 startup with the `exec` command in your i3 configuration).

If you want, you can find a simple bash script in the project which installs the binary beside a systemd service unit file.

You need to specify the prefix where the binary and the systemd unit will be placed. For example:

```
sudo ./install.sh --prefix /usr
```

# Run the Service

If you have installed the systemd service unit, you can start the service within your i3 configuration.

Reload the list of installed units:
```
systemctl daemon-reload
```

Append the following statement to your i3 configuration file (i.e. `~/.config/i3/config`):
```
exec_always --no-startup-id systemctl start i3-autolayout
```
