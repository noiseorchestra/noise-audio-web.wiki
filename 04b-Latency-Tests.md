## London <-> Surrey*

[[images/stratford-surrey.png]]

Round trip: 57 miles

EE ADSL Broadband \
Ethernet \
Upload speed: 980kbps \
Download speed: 2.32mbps

RPi 4 dummy soundcard

| jacktrip settings client | server queue | stream size |latency |
| --- | --- | --- | --- |
| 48kHz 256pps q4 mono | q4 | 937kbps | 42.667 ms |

*This was the only setting which produced good audio quality. Anything in stereo returned audio which was tuned down by a semitone and pretty doomy. Anything at 128pps had regular glitches. This would seem to be because all higher settings require more upload bandwidth than this network can provide. This has become our benchmark for "bad ISP".*

## Manchester <-> Surrey*

[[images/manchester_surrey_manchester.png]]

Round trip: 434 miles

Virgin ADSL Broadband \
Ethernet \
Upload speed: 9.9mbps \
Download speed: 73mbps

RPi 4 dummy soundcard

| jacktrip settings client | server queue | stream size |latency |
| --- | --- | --- | --- |
| 48kHz 256pps q4 mono | q4 | 937kbps | 48.000 ms |
| 48kHz 128pps q4 mono | q6 | 1.099mbps | 37.334 ms |
| 48kHz 64pps q4 mono | q20 | 1.422mbps | 41.333 ms |
| 48kHz 256pps q4 stereo | q4 | 1.63mbps | 58.667 ms |
| 48kHz 128pps q8 stereo | q6 | 1.717mbps | 45.333 ms |

## London <-> Surrey*

[[images/stratford-surrey.png]]

Round trip: 57 miles

EE 4G Router \
Ethernet \
Upload speed: ???kbps \
Download speed: ???mbps

RPi 4 dummy soundcard

| jacktrip settings client | server queue | stream size |latency |
| --- | --- | --- | --- |
| 48kHz 256pps q12 mono | q8 | 937kbps | 117.333 ms |
| 48kHz 128pps q28 mono | q16 | 1.099mbps | 125.333 ms |
| 48kHz 256pps q12 stereo | q8 | 1.63mbps | 122.667 ms |
| 48kHz 128pps q28 stereo | q16 | 1.717mbps | 128.000 ms |

## LAN soundcard tests

RPi + audio interface <-> RPi + dummy sound-card \
Round trip: 0 miles

Local Area Network \
Ethernet \
Upload speed: ???kbps \
Download speed: ???mbps

RPi 4 + pisound \
RPi 4 + hifiberry DAC + ADC

*[all tests run with queue value of 2]*

| client device | jacktrip settings | stream size | latency |
| --- | --- | --- | --- |
| RPi 4 + pisound | 48kHz 256pps q2 mono | 937kbps | 21.334 ms |
| RPi 4 + pisound | 48kHz 128pps q2 mono | 1.099mbps | 13.333 ms |
| RPi 4 + pisound | 48kHz 64pps q2 mono | 1.422mbps | 6.667 ms |
| RPi 4 + pisound | 48kHz 32pps q2 mono | 2.066mbps | 3.333 ms |
| RPi 4 + hifiberry DAC + ADC | 48kHz 256pps q2 mono | 937kbps | 16.000 ms |
| RPi 4 + hifiberry DAC + ADC | 48kHz 128pps q2 mono | 1.099mbps | 8.000 ms |
| RPi 4 + hifiberry DAC + ADC | 48kHz 64pps q2 mono | 1.422mbps | 4.000 ms |
| RPi 4 + hifiberry DAC + ADC | 48kHz 32pps q2 mono | 2.066mbps | 2.667 ms |
| RPi 4 + pisound | 96kHz 256pps q2 mono | 1.717mbps | 8.000 ms |
| RPi 4 + pisound | 96kHz 128pps q2 mono | 2.189mbps | 5.333 ms |
| RPi 4 + pisound | 96kHz 64pps q2 mono | 2.836mbps | 3.333 ms |
| RPi 4 + pisound | 96kHz 32pps q2 mono | 2.976mbps | 1.667 ms |
| RPi 4 + hifiberry DAC + ADC | 96kHz 256pps q2 mono | 1.717mbps | 10.667 ms |
| RPi 4 + hifiberry DAC + ADC | 96kHz 128pps q2 mono | 2.189mbps | 6.667 ms |
| RPi 4 + hifiberry DAC + ADC | 96kHz 64pps q2 mono | 2.836mbps | 2.667 ms |
| RPi 4 + hifiberry DAC + ADC | 96kHz 32pps q2 mono | 2.976mbps | 1.333 ms |

*the reason all these trips go to Surrey is that the server running our jacktrip hub is there....