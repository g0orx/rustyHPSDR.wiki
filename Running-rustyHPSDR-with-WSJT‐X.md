# Audio Devices

You can use a real audio device for the connections between rustyHPSDR and WSJT-X.  However, it is easy to implement a couple of virtual audio devices with PipeWire that can be used.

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

# Configure rustyHPSDR

## Enable CAT

Click on the CAT button on the main screen so that it is highlighted.

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/rustyHPSDR_CAT.png">

## Enable Local Audio Output for the receiver

### Click on the **Configure** button and select the **Receiver** tab

Click on the **Enable Local Output Device** checkbox and select **default**

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/rustyHPSDR_config_receiver.png">

## Enable **Local Mic Input Device**

### Click on the **Configure** button and select the **Microphone** tab

Click on the **Enable Local Mic Input Device** checkbox and select **default**

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/rustyHPSDR_config_microphone.png">

### Click on **OK**

# Configure WSJT-X

## Click on **File** and the click on **Settings ...**

## Select the **Radio** tab

### Select **Kenwood TS-2000** for the **Rig**

### Enter **127.0.0.1:19001** for the **Serial Port**

### The **Baud Rate** can be any setting as it is not used

### Select CAT for the PTT Method

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/wsjtx_settings_radio.png">

## Select the **Audio** tab

## Select **default** and **Mono** for both **Input** and **Output**

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/wsjtx_settings_audio.png">
 

# Configure pavucontrol

## Select the **Playback** tab

## Click on **Tune** on WSJT-X

### Select **Virtual Audio 1** for **PipeWire ALSA [rustyHPSDR]**

### Select **Virtual Audio 2** for **PipeWire ALSA [wsjtx]**

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/pavucontrol_wsjtx_output.png">

## Click on **Tune** on WSJT-X to turn off transmitting

## Select the **Recording** tab

### Select **Monitor of Virtual Audio 2** for **PipeWire ALSA [rustyHPSDR]**

### Select **Monitor of Virtual Audio 1** for **PipeWire ALSA [wsjtx]**

<img src="https://github.com/g0orx/rustyHPSDR/blob/main/images/pavucontrol_rusty_input.png">
