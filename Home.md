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

# Running rustyHPSDR with WSJT-X

You can use a real audio device for the connections between rustyHPSDR and WSJT-X.  However, it is easy to implement a couple of wirtual audio devices with PipeWire that can be used.

## Create a local config directory (if it doesn't exist)
<pre>
mkdir -p ~/.config/pipewire/pipewire.conf.d/
</pre>

## create the config file
<pre>
nano ~/.config/pipewire/pipewire.conf.d/virtual-sinks.conf
</pre>

### insert the following text
<pre>
context.modules = [
    { name = libpipewire-module-loopback
        args = {
            node.description = "Virtual Audio 1"
            capture.props = {
                node.name = "v_sink_1"
                media.class = "Audio/Sink"
                audio.position = [ FL FR ]
            }
            playback.props = {
                node.name = "v_source_1"
                node.passive = true
            }
        }
    }
    { name = libpipewire-module-loopback
        args = {
            node.description = "Virtual Audio 2"
            capture.props = {
                node.name = "v_sink_2"
                media.class = "Audio/Sink"
                audio.position = [ FL FR ]
            }
            playback.props = {
                node.name = "v_source_2"
                node.passive = true
            }
        }
    }
]
</pre>

### Save the file and exit the editor

##Restart PipeWire
<pre>
systemctl --user restart pipewire
</pre>

##pavuccontrol
You should now see 2 new devices.

###Output Devices tab:
<pre>
Virtual Audio 1
Virtual Audio 2
</pre>
###Input Devices tab:
<pre>
Monitor of Virtual Audio 1
Monitor of Virtual Audio 2
</pre>

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/pavucontrol_output.png">

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/pavucontrol_input.png">