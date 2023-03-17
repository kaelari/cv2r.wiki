These notes are horribly random and probably not useful for anything

Higher submap is always to the right... does going right always increment it if maps are the same?
0051 is added to going right and subtracted going left. changing this value allows you to skip screens... this implies submap is calculated rather than set by a value somewhere

seems to store one frame off and not used for anything. read breakpoint never hit anything
186 = 53  simon x position (low)
187 = 54  simon x position (high)
188 = 56  simon y position (low)
189 = 57  simon y position (high)
18A = 348  simon x pos on screen
18B = 324  simon y pos on screen
18C = 30   objset
18D = 50  area
18E = 51  submap




jova wood: $A23E (0x00A24E)
01FA13   = unknown byte what does it do? 
01FA14   = jova left side destination objset
01FA15   = jova left side destination area

3 bytes first byte is weird, second is objset and third is map, where is submap? 
not sure what these do
first byte is if statement: 
FF  - default? 

FA  - alba church glitchworld
    -   FA 04 04 took me to ondol
    -   FA 04 03 took me to alba

FB  - FB 02 07  took me to right side of aljiba, huh? from left side of jova
    - FB 02 01 took me to camilla cemetery from right side of jova
    - FB 00 00 took me to LEFT side of jova second floor from left side of jova
    - FB 03 01 took me to alba
    - FB 03 00 took me to LEFT side of alba top floor (from left of jova)
    - FB 04 00 took me to top left of ondol (from left of jova)
It seems that FB takes area # and the second byte becomes some sort of indicator of where to appear? maybe anything other than 0 is normal spawn? forcing into a city

    
FC  - glitch worlds aplenty. these are used by veros possibly indicate lower entrance. but glitch world when coming from other places... Pushes the destination down one screen. if not possible glitch world. for example veros is one screen high, so coming out of it will be one screen from the top, to come out on the bottom we use this to push down one screen. 





FF 02 01 = dennis woods


FF 02 07   = default
FF 02 03   = aljiba woods 02-03-03
    

02 02 FF 02 00  = left of aljiba 02-02-00
02 00 FF 02 00  = left of veros  02-00-03
02 08 FF 02 00  = left of yomi 02-08-02
03 02           = left of alba 03-02-01


$51 flips if you enter from the right


01FA07  right side of jova
FF 02 00 3A   default 02-00-00
FF 02 01 3A   jump to denis woods 02-01-00




A6B0   left of aljiba going right

Marsh (02,07,02) Right Side: A186 (FF 00 00)
Jova:(00,00,00) right side 01FA15 (FF 02 00) left side 01FA12 (FF 02 07)
Jova Woods: (02,00,00) Right Side: ???? Left Side: A15B (FF 00 00)

Veros Woods Part 2: (02,00,03) Right Side: Left Side: 
    Bottom: A1B5 (FF 00 01)
Veros:(00, 01, 00) Right Side:866D(FC 02 03)  Left Side: 866A (FC 02 00)
Dabi's path 1:   Left lower A6E3 (FF 00 01)

Aljiba Woods4: (02, 02, 00) Right side: A6B0 (FF 00 02)
Aljiba: (00, 02,00) Left Side: 01FAD5 (FF 02 02) Right Side 01FAD8(FF 03 00)
Camilla Cemetery (03 00 00) Left Side: B385 (FF 00 02)

Ferryman left (02 07 00): Left Side: A183 (FF 00 03)
Alba  (00 03 00): Right Side: 1FA20 (FF 02 07) Left Side: 1FA1D (FF 03 02)
Sadam Woods 1: Left Side: B39D (00 00 04) Right Side: B3A0 (FF 00 03) 

Sadam Wood 3:(03 04 00) Left Side: B3AA (FF 00 04)
Ondol: (00 04 00 )  Right Side 8678 (FF 03 04) Left Side: 8675 (FF 04 01)
Jam Wasteland: (04 01 01) Right side: AE8F (FF 00 04)

wicked ditch right side: AE9C (FF 00 05)
Doina (00 05 00) Left Side: 1FAE0: (FF 04 02)  Right Side 1FAE3 (FF 02 08)
"go north" Left Side: A192(FF 00 05)


Yomi (00 06 00) Left Side: FADB(FC 02 08) RIGHT Side: FADE(FF 04 03)


Dennis Woods: (02,01,00) Right Side: A172 Left Side: A16D 


From left: A170 (FF 01 01)
Berkley Mansion Front Door:(01,01,00) Left Side:8D4D (FF 02 01) Right Side: 8D50 (FF 02 04)
Height change offset: A1C6
From Right: A6C9 (FF 01 01)







set breakpoint on write: 
0050 - search for transition code a few lines up
0089 - search to find height change a few lines up



Wall Locations
to wall jova right: 
847E 33918  31
848E		41
849E		51

Rover Wall:
8846
884E 
8856
885E



veros map locations from cursed: 
8347 8577 8537 837f
8396   23
839E   31
83A6   39
8eAE	47

jova map locations from cursed:
8497 85AF 8577 8507
83B7 82D7 861F 845F 

82D7   - 33495    + 224
83B7   - 33719    + 168
845F   - 33,887   + 56
8497   - 33,943   + 112
8507   - 34,055   + 112
8577   - 34,167   + 56
85AF   - 34,223   + 112
861F   - 34,335



misc things i don't know what mean

008E = ??
002C == ??

037E == let me fall through the floor. may be relevant to floor drops? 
03d8 == stops tornado, probably does other things too


008F something to do with loading where to go
CD42  move to new scren function? 
01FA96 width of jova
01FA97 height of jova
A23D  height of belasco marsh 
A7A3  ? height of belasco marsh something with screen scrolling
FA86

AEB9  == height change from jam wasteland going right!!!!!!!!!!!!!!!!
A1C5  == height change from belasco marsh going right
A6F1  == aljiba woods height change
1FB34 == right of veros height change?
B3C0  == left of alba height change
a1ca
FB34  == aljiba going right height change
AEBA  == doina going right height change
A1C6  == left of berkley height change


A1BA

AE8C  tornado dest? 
3A1  left movement of tornado?
03b3 tornado start movement? 
1d092 !!!!!!!!!!!!!!!!!!!!!!!



1E75A  where 58 is set

AF47 ?










87AA   = berkley load
87AE   = rover load


87D5
8792
3c87
924a
873c


CF87

879E   -> 87DF
F7FD -> 8792  +0x0C = 879E
f7fd -> 879A = 87cf


96A7 BRAHMS BE ROVER BYTE set to 3 to be rover, 2 for normal
8D71  berkley mansion
9267  rover be rover byte
88F3  laruba be rover byte
9A79  bodley be rover byte


1d141   going into veros from left hieght offset (hard coded?)



1d114   going left out of veros height offset (hard coded? or FC value)


86c1   right from veros height adjust? with FF flag


exits set to FF
1d141 set to 01 (default FF)
1d114 set to 01 (default 01)
86c1 set to FF (default FE)
A1CA set to 01 (default 00)

86c1 set to FF (was FE)

rover:
exit is still fc:
a6F8 == 01 



all nes ram locations:
9B92  - glitch laruba actor locations
0304  - actual load location
		cycles through 4 bytes and tries again if not equal to FF or $003B
		
9BF7
b592? 		

01:803f  load actor data

5ba3  getting set to 03 should be 0A




a6d6 - FA 00 03 goes from 02 05 to 02 03? 
a6DC - 00 00 05 goes from 02 03  to 02 05



a6f5

finding pointers to height data.

F7AB + Y  (OBJSET * 2)  goes into 0 and 1  (8657)
(area * 2) + reference from 0 and 1 goes into 2 and 3 
this reference goes into 4 and 5 (86F0)





accumulator set to 2
sound jump
get value from 30, current objset 
shift left (double)
put into Y
(1F7BB)F7AB + y into 0
(1F7BC)F7AC + y into 1  (873C)
load map from 50 
shift left to double
transfer to Y
load from reference in 0 and 1, + Y    (8750)
inc Y
load from reference in 0 and 1, + Y    (8751)     (9A5C)

(9a6C)

objset 0 offset: F7AB (1F7BB) -> 8042
	area 0: (JOVA) (8052)  -> 1FA0F ->	1FA4D  	-> FF
					8042 -> F9FF -> FA3D ->  FF
	area 1: (VEROS) (8054) -> 8667 -> 	86C0 	-> 69
					8044 -> 8657  -> 86b0  -> 0
	area 2: (Aljiba) (8056) -> 1FAF2 -> 1FB34  	-> FF
					8046 -> FAC2  -> FB24 -> FF
	area 3: (ALBA) (8058) ->  1FA1A -> 1FA4C	-> FE
					8048 -> FA0A -> FA3C -> FE
	area 4: (ONDOL) (805A) -> 8672 -> 86C1		-> FE
					804A -> 8662 -> 86B1 -> FE
	area 5: (Doina) (805C) -> 1FADD -> 100E2 	-> 6A ?
					804c -> FACD -> 80D2 -> 0
	area 6: (yomi) (805E) -> 1FAE8 -> 100E2 		-> 6A ? 
					804E -> FAD8 -> 80D2 -> 0
					
	#do these not work? perhaps because they are moving differently
	area 7: (church) 8050
	area 8: (thorn whip) 8052 -> FA15 -> 80D2 + FF -> 01
	area 9: (holy water) 8054 (8064) -> FA15 -> 80D2 -> 00
	area 10: (veros dagger)(8066)-> 866D(1067D) -> 7894  -> 00
	area 13: (aljiba old lady) (806B) -> EEFA -> 7F85	-> 00
	area 14: (Laurel vendor) (806D) -> 45C1 -> 
0, 0, 0 : 1F7BB->8052->1FA0F->1FA4D->FF
0, 1, 0 : 1F7BB->8054->8667->86C0->00
0, 2, 0 : 1F7BB->8056->1FAD2->1FB34->FF
0, 3, 0 : 1F7BB->8058->1FA1A->1FA4C->FE
0, 4, 0 : 1F7BB->805A->8672->86C1->FE
0, 5, 0 : 1F7BB->805C->1FADD->80E2->00
0, 6, 0 : 1F7BB->805E->1FAE8->80E2->00
0, 7, 0 : 1F7BB->8060->8010->80E2->00
0, 8, 0 : 1F7BB->8062->1FA25->80E2->00
0, 9, 0 : 1F7BB->8064->1FA25->80E2->00
0, 10, 0 : 1F7BB->8066->867D->80E2->00
0, 11, 0 : 1F7BB->8068->868A->80E2->00
0, 12, 0 : 1F7BB->806A->1FAF3->80E2->00
0, 13, 0 : 1F7BB->806C->1FAFE->80E2->00
0, 14, 0 : 1F7BB->806E->1FB0B->80E2->00
0, 15, 0 : 1F7BB->8070->1FA30->80E2->00
0, 16, 0 : 1F7BB->8072->1FA3D->80E2->00
0, 17, 0 : 1F7BB->8074->8695->80E2->00
0, 18, 0 : 1F7BB->8076->86A2->80E2->00
0, 19, 0 : 1F7BB->8078->86AD->80E2->00
0, 20, 0 : 1F7BB->807A->1FB18->80E2->00
0, 21, 0 : 1F7BB->807C->1FB23->80E2->00
0, 22, 0 : 1F7BB->807E->1FB18->80E2->00
0, 23, 0 : 1F7BB->8080->1FB18->80E2->00

objset 1 offset: (1F7BD) -> 873C
	Laruba(area 0): 1F7BD->874C->88D7->8902
	Berkely(area 1): 1F7BD->874E->8D4A->8D72
	Rover(Area 2): 1F7BD->8750->925A->9270
	Brahms (area 3): 1F7BD->8752->968B->96AC
	Bodley(area 4): 1F7BD->8754->9A61->9A7C
	
1, 0, 0 : 1F7BD->874C->88D7->8902->00
1, 1, 0 : 1F7BD->874E->8D4A->8D72->00
1, 2, 0 : 1F7BD->8750->925A->9270->00
1, 3, 0 : 1F7BD->8752->968B->96AC->00
1, 4, 0 : 1F7BD->8754->9A61->9A7C->00
1, 5, 0 : 1F7BD->8756->10->31F9->07   #doesn't exist?
1, 6, 0 : 1F7BD->8758->88E2->8903->01
1, 7, 0 : 1F7BD->875A->8D55->8D73->00
1, 8, 0 : 1F7BD->875C->924D->9270->00
1, 9, 0 : 1F7BD->875E->9696->96AC->00
1, 10, 0 : 1F7BD->8760->9A6C->9A7C->00	


objset 2 offset: F7AF (1F7BF) -> 9EE5
	Jova Woods(area 0): F7Af -> 9EE5 -> A149 -> A1B7 -> 00
					9EE5 -> A149 -> A1B7 -> 00
	Denis Woods(area 1): F7AF -> 9EE7 -> A15A -> A1B6 -> 0
	
	Dennis Woods (Area 4): F7Af -> 9EE5 + 8 -> A6B6 -> A6E2 -> 00
	
	belasco marsh (area 7): F7AF -> 9EE5 + 0E(area * 2) = 9EF3 -> A170 -> A1B3 + submap# -> 01
																		  A1B5 -> height adjust from right
2, 0, 0 : 1F7BF->9EF5->A159->A1C7->00
2, 1, 0 : 1F7BF->9EF7->A16A->A1C6->00
2, 2, 0 : 1F7BF->9EF9->A6AA->A6F1->01
2, 3, 0 : 1F7BF->9EFB->A6B5->A6F2->00
2, 4, 0 : 1F7BF->9EFD->A6C6->A6F2->00
2, 5, 0 : 1F7BF->9EFF->A6D3->A6F7->00
2, 6, 0 : 1F7BF->9F01->A175->A1C7->00
2, 7, 0 : 1F7BF->9F03->A180->A1C3->00
2, 8, 0 : 1F7BF->9F05->A18F->A1C7->00
2, 9, 0 : 1F7BF->9F07->A19E->A1C7->00																		  

objset 3 offset: (1F7C1) -> B280

3, 0, 0 : 1F7C1->B290->B382->B3BC->00
3, 1, 0 : 1F7C1->B292->B38F->B3BE->01
3, 2, 0 : 1F7C1->B294->B39A->B3BF->00
3, 3, 0 : 1F7C1->B296->B7D7->B7EF->00
3, 4, 0 : 1F7C1->B298->B3A7->B3C1->00



objset 4 offset: (1F7C3) -> AE64
4, 0, 0 : 1F7C3->AE74->AE7C->AEB5->00
4, 1, 0 : 1F7C3->AE76->AE89->AEB8->00
4, 2, 0 : 1F7C3->AE78->AE96->AEBA->00
4, 3, 0 : 1F7C3->AE7A->AEA1->AEBB->00


objset 5 offset: (1F7C5) -> BC56


