aplay -l
arecord -l

sudo modprobe snd-aloop
cat /proc/asound/cards
arecord -l

cp ~/.asoundrc ~/.asoundrc.backup

pcm.intel_mix {
    type dmix
    ipc_key 1024
    slave {
        pcm "hw:Intel,0"
        rate 48000
        channels 2
    }
}

pcm.loop_mix {
    type dmix
    ipc_key 1025
    slave {
        pcm "hw:Loopback,0"
        rate 48000
        channels 2
    }
}

pcm.recorddup_raw {
    type route
    slave {
        pcm {
            type multi
            slaves.a.pcm "intel_mix"
            slaves.a.channels 2
            slaves.b.pcm "loop_mix"
            slaves.b.channels 2
            bindings.0 { slave a; channel 0; }
            bindings.1 { slave a; channel 1; }
            bindings.2 { slave b; channel 0; }
            bindings.3 { slave b; channel 1; }
        }
        channels 4
    }
    ttable.0.0 1
    ttable.1.1 1
    ttable.0.2 1
    ttable.1.3 1
}

pcm.recorddup {
    type plug
    slave.pcm "recorddup_raw"
}

pcm.!default {
    type plug
    slave.pcm "recorddup"
}


The last block makes ALSA’s default output use the duplicate route. Restart apps that were already open so they reopen their audio device. If the physical output reports “Device or resource busy,” close apps using audio and retry. You can test the physical output with speaker-test -D intel_mix -c 2 -t sine, then test both destinations with speaker-test -D recorddup -c 2 -t sine.

ffmpeg \
  -f x11grab -framerate 30 -video_size WIDTHxHEIGHT -i :0.0 \
  -f alsa -i hw:Loopback,1,0 \
  -c:v libx264 -preset veryfast -c:a aac output.mkv
