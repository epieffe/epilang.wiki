## Standalone binaries
Download Epilang binaries from the [Releases](https://github.com/epieffe/epilang/releases) page, unzip and run the `epilang` executable file to start Epilang.

If you are on Linux or Mac OS it might be necessary to give execution permission to the `epilang` file:
```bash
chmod +x epilang
```

## Build from source
Even if binaries for your operating system or architecture are not available, it's very easy to build Epilang from source code using Rust's Cargo:
```bash
git clone https://github.com/epieffe/epilang
cd epilang
cargo build --release
```
Read the Epilang's [README](https://github.com/epieffe/epilang/tree/main#readme) on GitHub for more informations.