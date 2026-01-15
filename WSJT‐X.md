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