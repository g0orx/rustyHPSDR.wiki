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
