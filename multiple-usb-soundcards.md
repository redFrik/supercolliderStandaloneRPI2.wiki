how to use two usb cards to get 4 channel sound output

* `aplay -l`
* `export DISPLAY=:0.0`
* `jackd -P75 -dalsa -dhw:1 -p1024 -n3 -s -r44100 &`
* `alsa_out -j "myusb2" -d hw:2 -p1024 -n3 -r44100 &`
* `jack_lsp`
* `cd supercolliderStandaloneRPI2`
* `./sclang -a -l sclang.yaml`
* `s.options.numOutputBusChannels= 4`
* `s.boot`
* `"jack_connect SuperCollider:out_3 myusb2:playback_1 &".unixCmd`
* `"jack_connect SuperCollider:out_4 myusb2:playback_2 &".unixCmd`
* `a= Pbind(\degree, Pseq([0, 1, 2, 3], inf), \amp, 0.5, \out, Pseq([0, 1, 2, 3], inf)).play`
* `a.stop`
