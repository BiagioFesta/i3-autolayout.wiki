# Rustup
In order to install `i3-autolayout` you will need a *rust toolchain*.

To obtain a rust toolchain (if you don't have it already), you can just use [`rustup` installer](https://rustup.rs/).

## Check Toolchain

Check you have `cargo` binary correctly available in your system. Run the following command in a terminal:
```
which cargo > /dev/null 2>&1 && echo "Cargo installed: OK" || echo "Cargo NOT installed: FAILURE"
```

If everything correctly works, you should see the following output: `Cargo installed: OK`
