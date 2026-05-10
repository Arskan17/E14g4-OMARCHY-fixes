# Disable WirePlumber Node Suspension
WirePlumber (PipeWire's session manager) suspends idle audio devices by default. We need to tell it to keep the audio output awake.

(Note: WirePlumber recently updated to version 0.5+, which completely changed its configuration format. The steps below use the new, current format).

- Create a directory for custom WirePlumber user configs

```Bash
mkdir -p ~/.config/wireplumber/wireplumber.conf.d/
```

- Create and open a new configuration file

```Bash
   nvim ~/.config/wireplumber/wireplumber.conf.d/51-disable-suspension.conf
```

Paste the following text. This tells WirePlumber to set the suspend timeout to 0 (disabled) for all ALSA outputs (speakers, headphone jack, etc...).

```SPAJSON
monitor.alsa.rules = [
     {
       matches = [
         {
           node.name = "~alsa_output.*"
         }
       ]
       actions = {
         update-props = {
           session.suspend-timeout-seconds = 0
         }
       }
     }
   ]
```

Restart WirePlumber and PipeWire to apply the changes
```Bash
   systemctl --user restart wireplumber pipewire pipewire-pulse
```