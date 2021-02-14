# Docker Container
> https://hub.docker.com/r/rhasspy/rhasspy

Manually run Rhasspy Docker Container:
```
docker run -d -p 12101:12101 \
      --name rhasspy \
      --restart unless-stopped \
      -v "$HOME/.config/rhasspy/profiles:/profiles" \
      -v "/etc/localtime:/etc/localtime:ro" \
      --device /dev/snd:/dev/snd \
      rhasspy/rhasspy \
      --user-profiles /profiles \
      --profile en
```

# Install ReSpeaker
1. Check if devices are available : ´aplay --list-devices´
```
   **** Liste der Hardware-Geräte (PLAYBACK) ****
   Karte 0: Headphones [bcm2835 Headphones], Gerät 0: bcm2835 Headphones [bcm2835 Headphones]
     Sub-Geräte: 8/8
     Sub-Gerät #0: subdevice #0
     Sub-Gerät #1: subdevice #1
     Sub-Gerät #2: subdevice #2
     Sub-Gerät #3: subdevice #3
     Sub-Gerät #4: subdevice #4
     Sub-Gerät #5: subdevice #5
     Sub-Gerät #6: subdevice #6
     Sub-Gerät #7: subdevice #7
```

2. Check, if recorder is avbailable: `arecord --list-devices`
```
   **** Liste der Hardware-Geräte (CAPTURE) ****
```


ReSpeaker Installation:
https://wiki.keyestudio.com/Ks0314_keyestudio_ReSpeaker_2-Mic_Pi_HAT_V1.0
https://www.youtube.com/watch?v=aUos6bSJ1Vg
https://www.amazon.de/gp/product/B07H3T8SQY/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1


