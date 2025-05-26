# rustyHPSDR

A Rust application that supports the OpenHPSDR network protocols 1 and 2.

![Screenshot](https://github.com/g0orx/rustyHPSDR/blob/main/images/screenshot1.png)

This is currently a work in progress and is being written to enable me to learn Rust.

I am using my Linux port of WDSP for which I used bindgen (https://github.com/mozilla/cbindgen) to take the C header file and create a Rust module with all function headers and constants (https://github.com/g0orx/rustyHPSDR/blob/main/src/wdsp/mod.rs).

So far I have a receiver working including CTUN (Click Tuning) and a Subrx.

![Screenshot](https://github.com/g0orx/rustyHPSDR/blob/main/images/screenshot2.png)

![Screenshot](https://github.com/g0orx/rustyHPSDR/blob/main/images/screenshot3.png)

Test Video

![Video](https://github.com/g0orx/rustyHPSDR/blob/main/images/video1.mp4)
<video src="https://github.com/g0orx/rustyHPSDR/blob/main/images/video1.mp4?dl=1" width="100%" height="100%" loop="loop" autoplay="autoplay"></video>
