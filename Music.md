Music for a screen is set on transition, entering a mansion door, dying, or hitting an orb with an oak stake. The music function is at the RAM address `07:C118`. Passing a specific value as the accumulator into that function sets the music that will be played for a particular scene.

A naive example code to start the Dracula Fight music would be:

```
STA #$4D
JSR $C118
```

Song | Accumulator 
-----|------------
Town | 0x39
Night | 0x41
Mansion | 0x45
Orb | 0x2F
Start Screen | 0x55
Castlevania | 0x49
Dracula Flame | 0x32
Dracula Fight | 0x4D
Ending | 0x59
Dracula Rising | 0x06




(source sl3DZ on discord)

from 1FBC4 to 1FBCF there is DPCM Sample setup

$1FBC4    0E 7F F3 17

$1FBC8    0F 00 F0 0B

$1FBCC    0F 00 F9 0A



First byte is sample rate (00 - 0F)

controls the DAC on the DPCM channel

Third byte is place where sample is (00 - FF) [00 is $1FC00]

Fourth byte is size (00 - FF) 

==================
	CV2 US Music location
		by sl3DZ
==================

Messenger of Darkness:
	Sq1:
		[1EA1 - 1F02]
	Sq2:
		[1F03 - 1F349]
	Tri:
		[1F4A - 1F7E]
	Noise&DPCM:
		[1F7F - 1F9E]

Silence of the Daylight:
	Sq1:
		[E16 - F0F]
	Sq2:
		[F10 - 1076]
	Tri:
		[1077 - 116A]
	Noise&DPCM:
		[116B - 1209]

Bloody Tears (Day theme):
	Sq1:
		[1215 - 1307]
	Sq2:
		[1308 - 14DF]
	Tri:
		[14E0 - 15DF]
	Noise&DPCM:
		[15E0 - 167C]
		
		
Monster Dance (Night theme):
	Sq1:
		[27D2 - 28B8]
	Sq2:
		[28B9 - 29CB]
	Tri:
		[29CC - 2A7A]
	Noise&DPCM:
		[2A7B - 2ACD]
		
Dwelling of the Doom (Mansion):
	Sq1:
		[23EC - 251C]
	Sq2:
		[251D - 268B]
	Tri:
		[268C - 274F]
	Noise&DPCM:
		[2740 - 27D1]
		
Within These Castle Walls:
	Sq1:
		[2081 - 215C]
	Sq2:
		[215D - 222C]
	Tri:
		[222D - 226C]
	Noise&DPCM:
		[226D - 2298]
		
Final Boss:
	Sq1:
		[00 - 3E]
	Sq2:
		[40 - C9]
	Tri:
		[CA - 103]
	Noise&DPCM:
		[104 - 139]
		
Requiem:
	Sq1:
		[733 - 818]
	Sq2:
		[819 - 973]
	Tri:
		[974 - AFA]
	Noise&DPCM:
		[AFB - B39]
		
Samples:
	Bass Drum - [1FC00 - 1FCB0][177 bytes]
	Snare - [1FCC0 - 1FE30][369 bytes]
	Simon - [1FE40 - 1FEE0][161 bytes]
