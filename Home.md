# rustyHPSDR

A Rust application that supports the OpenHPSDR network protocols 1 and 2.

![Screenshot](https://github.com/g0orx/rustyHPSDR/blob/main/images/discovery.png)

This is currently a work in progress and is being written to enable me to learn Rust.

I am using my Linux port of WDSP for which I used bindgen (https://github.com/mozilla/cbindgen) to take the C header file and create a Rust module with all function headers and constants (https://github.com/g0orx/rustyHPSDR/blob/main/src/wdsp/mod.rs).

<div align="center">Apache Labs ANAN-100D Running Protocol 1</div>

![Screenshot](https://github.com/g0orx/rustyHPSDR/blob/main/images/ANAN100D.png)

<div align="center">Apache Labs ANAN-8000DLE Running Protocol 2</div>

![Screenshot](https://github.com/g0orx/rustyHPSDR/blob/main/images/ANAN8000DLE.png)

<div align="center">Hermes Lite 2 Running Protocol 1</div>

![Screenshot](https://github.com/g0orx/rustyHPSDR/blob/main/images/HL2.png)

# Building rustyHPSDR

The latest source tree includes WDSP, libspecbleach and rnnoise which are compiled and linked as static libraries as part of the Cargo build process.

## Build pre-requisises
<pre>
sudo apt install -y build-essential curl git libfftw3-dev libgtk-4-dev libasound2-dev
</pre>

## install Rust
<pre>
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
</pre>

## Download and compile rustyHPSDR
<pre>
git clone https://github.com/g0orx/rustyHPSDR.git
cd rustyHPSDR
cargo clean
cargo build --release
</pre>

## Running rustyHPSDR
<pre>
./target/release/rustyHPSDR
</pre>

Note that the first time it is run it will create the FFTW3 Wisdom File, which may take several minutes to complete.

## Creating a debian package

### Install cargo-deb crate
<pre>
cargo install cargo-deb
</pre>

### Create the Debian package
<pre>
cargo deb
</pre>

### Install Debian package

#### x86-64 system
<pre>
dpkg -i target/debian/rustyhpsdr_0.1.0-1_amd64.deb
</pre>

#### Arm-64 system (Raspberry Pi 5)
<pre>
dpkg -i target/debian/rustyhpsdr_0.1.0-1_arm64.deb
</pre>
