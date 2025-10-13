<table>
  <tbody>
    <tr>
      <th>Address(es)</th>
      <th>Description</th>
      <th>Details</th>
    </tr>
    <tr>
      <td>0018</td>
      <td>Game State</td>
      <td>
        <ul>
          <li>0x00 - Black screen</li>
          <li>0x01 - Start screen</li>
          <li>0x04 - immediately follows state 0x0F when game is starting</li>
          <li>0x05 - main gameplay state, immediately follows state 0x04</li>
          <li>0x06 - after death, returns to 0x05</li>
          <li>0x07 - continue screen</li>
          <li>0x08 - game start/password screen, also password entry screen</li>
          <li>0x0A - game ending screens</li>
          <li>0x0E - after ending screen, just before transitioning back to start screen, followed by 0x00, then 0x01</li>
          <li>0x0F - pressed start on game start screen</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>001C</td>
      <td>Currently loaded memory bank</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0022</td>
      <td>Length of PPU instruction(s) to execute from the $700-$7FF range</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0026</td>
      <td>Gameplay State</td>
      <td>
        <ul>
          <li>0x00 - Game Active</li>
          <li>0x01 - Inventory (start)</li>
          <li>0x02 - Pause (select)</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>002E</td>
      <td>Random(ish) value</td>
      <td>value is AND #$01 to determine odd or even for heart drop.</td>
    </tr>
    <tr>
      <td>0030</td>
      <td>objset, which determines which section of the map loads, as well as which pattern table loads for the enemies and NPCs</td>
      <td><ul>
          <li>0x00 - Town</li>
          <li>0x01 - Mansion</li>
          <li>0x02 - Woods 1</li>
          <li>0x03 - Woods 2</li>
          <li>0x04 - Graveyard</li>
          <li>0x05 - Castlevania</li>
        </ul></td>
    </tr>
    <tr>
      <td>0031</td>
      <td>Lives</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0033</td>
      <td>Index of selected inventory section</td>
      <td>
        <ul>
          <li>0x00 - Quest items (Dracula parts and crystal)</li>
          <li>0x01 - Weapons, laurels, and garlic</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>003D</td>
      <td>Map Value 1</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>003E</td>
      <td>Map Value 2</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0037</td>
      <td>D-Pad Pushing</td>
      <td>
        <ul>
          <li>0x00 - Idle</li>
          <li>0x01 - Left</li>
          <li>0xFF - Right</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>0046</td>
      <td>Experience: 99XX</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0047</td>
      <td>Experience: XX99</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0048</td>
      <td>Hearts: 99XX</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0049</td>
      <td>Hearts: XX99</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>004A</td>
      <td>Weapon Bit Flag</td>
      <td>
        <ul>
          <li>0x01 - Dagger</li>
          <li>0x02 - Silver Dagger</li>
          <li>0x04 - Golden Knife</li>
          <li>0x08 - Holy Water</li>
          <li>0x10 - Diamond</li>
          <li>0x20 - Sacred Flame</li>
          <li>0x40 - Oak Stake</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>004C</td>
      <td>Laurels</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>004D</td>
      <td>Garlic</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>004E</td>
      <td>Area prior to entering a door</td>
      <td>saves value at $50</td>
    </tr>
    <tr>
      <td>004F</td>
      <td>Index of quest item selected in inventory</td>
      <td>
        <ul>
          <li>01 - Rib</li>
          <li>02 - Heart</li>
          <li>03 - Eyeball</li>
          <li>04 - Nail</li>
          <li>05 - Ring</li>
          <li>06 - Crystal</li>
        </ul>
      </td>
    </tr>
 <tr>
      <td>0050</td>
      <td>Current Area</td>
      <td>&nbsp;</td>
    </tr>
 <tr>
      <td>0051</td>
      <td>Current Submap goes negative when transitioning screens to the left</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0053</td>
      <td>Simon x position relative to map (low byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0054</td>
      <td>Simon x position relative to map (high byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0056</td>
      <td>Simon y position relative to map (low byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0057</td>
      <td>Simon y position relative to map (high byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0058</td>
      <td>Map X Chunk</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0059</td>
      <td>Map X Position</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>005E</td>
      <td>Temp variable for low byte of nametable position</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>005F</td>
      <td>Temp variable for high byte of nametable position</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>006A</td>
      <td>Simon Y Position</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>006D</td>
      <td>Simon X Delta</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0077</td>
      <td>Dialog writing text row</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0078</td>
      <td>Dialog writing text column</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>007B</td>
      <td>Dialog text timeout until next letter.</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>007C</td>
      <td>Dialog text memory offset</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>007D</td>
      <td>Dialog starting column</td>
      <td>
        <ul>
          <li>Also the dialog timeout to automatically disappear</li>
          <li>Also the option highlighted for Yes/No questions.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>007F</td>
      <td>
        <ul>
          <li>Actor identifier, used in conjunction with objset, area, and submap to get unique id</li>
          <li>Offset for dialog text pointer</li>
        </ul>
      </td>
      <td><pre> 07:EEA4:A5 7F     LDA $007F = #$38
 07:EEA6:0A        ASL
 07:EEA7:AA        TAX
 07:EEA8:BD 82 8B  LDA $8B82,X @ $8BF2 = #$BF
 07:EEAB:85 00     STA $0000 = #$BF
 07:EEAD:BD 83 8B  LDA $8B83,X @ $8BF3 = #$92
 07:EEB0:85 01     STA $0001 = #$92</pre>
where $92BF points to dialog text in memory</td>
    </tr>
    <tr>
      <td>0080</td>
      <td>Current Hit Points</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0081</td>
      <td>Maximum Hit Points</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0082</td>
      <td>Sun flag (0=Day, 1=Night)</td>
      <td>MAY NOT BE ACCURATE</td>
    </tr>
    <tr>
      <td>0083</td>
      <td>Game Time (Days)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0084</td>
      <td>Game Time (Seconds)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0085</td>
      <td>Game Time (Minutes)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0086</td>
      <td>Game Time (Hours) (6-17 Day time, 18-5 Night time)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0087</td>
      <td>Counter for day/night palette shift.</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0088</td>
      <td>Counter for day/night palette shift.</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>008B</td>
      <td>Level</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0090</td>
      <td>Index of selected weapon in inventory</td>
      <td>
        <ul>
          <li>01 - Dagger</li>
          <li>02 - Silver Knife</li>
          <li>03 - Golden Knife</li>
          <li>04 - Holy Water</li>
          <li>05 - Diamond</li>
          <li>06 - Sacred Flame</li>
          <li>07 - Oak Stake</li>
          <li>08 - Laurels</li>
          <li>09 - Garlic</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>0091</td>
      <td>Inventory Bit Flag</td>
      <td>
        <ul>
          <li>01 - Rib</li>
          <li>02 - Heart</li>
          <li>03 - Eye</li>
          <li>04 - Nail</li>
          <li>05 - Ring</li>
          <li>06 - White Crystal</li>
          <li>07 - Blue Crystal</li>
          <li>6+7 - Red Crystal</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>0092</td>
      <td>Carry Items Bit Flag</td>
      <td>
        <ul>
          <li>01 - Silk Bag</li>
          <li>02 - Magic Cross</li>
          <li>03 - Laurels</li>
          <li>04 - Garlic</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>00AE</td>
      <td>Pulse sound effect enable (0 or 1)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00AF</td>
      <td>Noise sound effect enable (0 or 1)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00B4</td>
      <td>Pulse sound effect id</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00B5</td>
      <td>Noise sound effect id</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00BA</td>
      <td>Pulse sound effect pointer (low byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00BB</td>
      <td>Noise sound effect pointer (low byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00C0</td>
      <td>Pulse sound effect pointer (high byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00C1</td>
      <td>Noise sound effect pointer (high byte)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00C6</td>
      <td>Pulse sound effect enable (0 or 1)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00C7</td>
      <td>Noise sound effect enable (0 or 1)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00F1</td>
      <td>Gamepad input mask</td>
      <td>
        <ul>
          <li>00 - no input</li>
          <li>01 - right</li>
          <li>02 - left</li>
          <li>04 - down</li>
          <li>08 - up</li>
          <li>10 - start button</li>
          <li>20 - select button</li>
          <li>40 - B button</li>
          <li>80 - A button</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>00FC</td>
      <td>PPU_SCROLL (y-axis)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00FD</td>
      <td>PPU_SCROLL (x-axis)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00FE</td>
      <td>PPU_MASK</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>00FF</td>
      <td>PPU_CONTROL</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0110-0150</td>
      <td>Music</td>
      <td>&nbsp;</td>
    </tr>
<tr>
      <td>0194</td>
      <td>marks room as drainable and sets 0195</td>
      <td>&nbsp;</td>
    </tr>

<tr>
      <td>0195</td>
      <td>marks room as drainable and sets to 0 when drained</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0197</td>
      <td>Laurels effect countdown (laurels active if value greater than 0)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0200-02FF</td>
      <td>OAM RAM</td>
      <td><a href="https://wiki.nesdev.com/w/index.php/PPU_OAM">PPU OAM explanation on nesdev.com</a></td>
    </tr>
    <tr>
      <td>0300</td>
      <td>Simon Sprite Frame</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0303-0305</td>
      <td>Weapon Frame</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0306-030B</td>
      <td>Object Frame</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0318-031D</td>
      <td>Object Palette</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0324</td>
      <td>Simon Y Pos on Screen</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0327-0329</td>
      <td>Weapon Y</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>032A-032F</td>
      <td>Object Y</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0336</td>
      <td>Simon Jumping Work (Y subpixel for floor drops)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0339-033B</td>
      <td>Weapon Work 1?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>033C</td>
      <td>Object Work ?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0348</td>
      <td>Simon X Pos on Screen</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>034B-034D</td>
      <td>Weapon X</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>034E-0353</td>
      <td>Object X</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0360</td>
      <td>Object Work?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>036C</td>
      <td>Simon Y Delta</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>036F-0371</td>
      <td>Weapon Y Delta (Signed)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0372-0377</td>
      <td>Object Y Delta (Signed)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>037E</td>
      <td>Object Work ?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0381-0383</td>
      <td>Weapon Work 2?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0384</td>
      <td>Object Work?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0393-0395</td>
      <td>Weapon X Delta (Signed)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0396-039B</td>
      <td>Object X Delta (Signed)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>03B5</td>
      <td>When not zero, trigger simon whipping animation</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
    <td>03B7-03B9</td>
      <td>Weapon Index (See List)</td>
      <td><UL><LI>01 dagger</LI>
<LI>02 silver knife</LI>
<LI>03 gold knife</LI>
<LI>04 holy water</LI>
<LI>05 diamond</LI>
<LI>06 sacred flame</LI>
<LI>07 oak stake</LI>
<LI>09 garlic</LI>
</ul>
</td>
    </tr>
    <tr>
      <td>03BA-03BF</td>
      <td>Object Index (See List)</td>
      <td><UL>
<LI>01 bat</LI><LI>
02 leech</LI><LI>
03 skeleton</LI><LI>
04 fishmen</LI><LI>
05 spearknight</LI><LI>
06 lizardman</LI><LI>
07 water splash</LI><LI>
08 eyeball</LI><LI>
09 zigzag bat  </LI><LI>
0A medusa head</LI><LI>
0D bone thrower</LI><LI>
0E Spider</LI><LI>
0F Gargoyle</LI><LI>
10 skull</LI><LI>
11 mansion bat</LI><LI>
12 wolf</LI><LI>
13 werewolf</LI><LI>
14 jumping zombie? </LI><LI>
15 mudman</LI><LI>
16 grabber</LI><LI>
17 zombie</LI><LI>
18 swamp ghoul? </LI><LI>
1B Eagle</LI><LI>
1C tornado? </LI><LI>
1D fire ghoul</LI><LI>
1F mansion blob</LI><LI>
30 fireball</LI><LI>
31 fireball? </LI><LI>
32 flamedude fireball</LI><LI>
33 spider web</LI><LI>
34 block?</LI><LI>
35 block?</LI><LI>
37 small heart</LI><LI>
38 Dead Hand</LI><LI>
39 Ghost</LI><LI>
3A Mummy</LI><LI>
3B Harpy</LI><LI>
3E Rock</LI><LI>
3F flower</LI><LI>
40 leech</LI><LI>
41 blob</LI><LI>
42 camilla</LI><LI>
44 death</LI><LI>
45 camilla tear (going down)</li>
</ul></td>
    </tr>
    <tr>
      <td>03D8</td>
      <td>Simon Action</td>
      <td>
        <ul>
          <li>00 - Idle</li>
          <li>01 - Walking</li>
          <li>02 - Jumping</li>
          <li>03 - Crouching</li>
          <li>04 - Attacking</li>
          <li>05 - Floor Drop (Walking + Attacking bits)</li>
          <li>06 - Damage Boosting</li>
          <li>09 - On Stairs (Standing Still)</li>
          <li>0A - On Stairs (2nd frame of moving animation)</li>
          <li>80 - Dead (First frame)</li>
          <li>81 - Dead (Flying into air)</li>
          <li>82 - Dead (Lying on ground)</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>03DB-03DD</td>
      <td>Weapon Flags</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0402-0407</td>
      <td>Object Frame</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>040E</td>
      <td>Movement flag? (00</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0420</td>
      <td>Simon Sprite Mirroring</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0423-0425</td>
      <td>Weapon Sprite Mirroring</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0426-042B</td>
      <td>Object Sprite Mirroring</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0434</td>
      <td>Whip</td>
      <td>
        <ul>
          <li>00 - Leather Whip</li>
          <li>01 - Thorn Whip</li>
          <li>02 - Chain Whip</li>
          <li>03 - Morning Star</li>
          <li>04 - Flame Whip</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>0445</td>
      <td>Whip State</td>
      <td>
        <ul>
          <li>00 - Idle</li>
          <li>01 - Back</li>
          <li>02 - Middle</li>
          <li>03 - Forward</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>0446</td>
      <td>Jumping Flag</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0447-0449</td>
      <td>Weapon Flags</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>044A</td>
      <td>Object Work?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0457</td>
      <td>Delay between next whip.</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0458</td>
      <td>Simon x position relative to map prior to entering a door (low byte)</td>
      <td>saves the value at $53</td>
    </tr>
    <tr>
      <td>045C</td>
      <td>Object Work?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>046A</td>
      <td>Simon x position relative to map prior to entering a door (high byte)</td>
      <td>saves the value at $54</td>
    </tr>
    <tr>
      <td>046E</td>
      <td>Object Work?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>047A</td>
      <td>Post-ending screen transition state</td>
      <td>
        <ul>
          <li>0x01 - ending text on screen</li>
          <li>0x02 - Simon and text disappear</li>
          <li>0x03 - Dracula's grave begins to rumble</li>
          <li>0x04 - Dracula's hand starts rising from grave</li>
          <li>0x07 - Dracula's hand rests on top of grave</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>047C</td>
      <td>
        <ul>
          <li>Simon y position relative to map prior to entering a door (low byte)</li>
          <li>Countdown until next screen transition after final ending text (leading to Dracula rising)</li>
        </ul>
      </td>
      <td>When used for y position, it saves the value at $56</td>
    </tr>
    <tr>
      <td>047D</td>
      <td>Y position of current ending text character</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>047F</td>
      <td>X position of current ending text character</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0480</td>
      <td>Countdown until next character on ending screen</td>
      <td>
        <ul>
          <li>??? between each character</li>
          <li>0x35 between each line of text</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>0482</td>
      <td>Countdown until next ending screen</td>
      <td>0x40 frames between screens</td>
    </tr>
    <tr>
      <td>048E</td>
      <td>Simon y position relative to map prior to entering a door (high byte)</td>
      <td>saves the value at $57</td>
    </tr>
    <tr>
      <td>04A0</td>
      <td>Simon x position on screen prior to entering a door</td>
      <td>saves the value at $348</td>
    </tr>
    <tr>
      <td>04B2</td>
      <td>Simon y position on screen prior to entering a door</td>
      <td>saves the value at $324</td>
    </tr>
    <tr>
      <td>04C2</td>
      <td>Set at 1 when up is pressed, set to 0 when down is pressed.</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>04C5-04C7</td>
      <td>Weapon State</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>04C8-04CD</td>
      <td>Object Hit Points / OR</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>04DA</td>
      <td>Object Work?</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>04EA</td>
      <td>countdown for draining lake</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>04F8</td>
      <td>Invulnerable Timeout</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>0700-07FF</td>
      <td>PPU Instructions (See PPU Instruction format)</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>C185</td>
      <td>Address of subroutine responsible for bank switching</td>
      <td>Set value $1C to the number of the bank then execute a JSR at the given address. If you want to set $1C based on the accumulator, subtract 2 from the RAM address, which will in turn set $1C to the value of the accumulator.</td>
    </tr>
    <tr>
      <td>8BE2</td>
      <td>Whip damage (leather)</td>
      <td>0x01</td>
    </tr>
    <tr>
      <td>8BE3</td>
      <td>Whip damage (thorn)</td>
      <td>0x02</td>
    </tr>
    <tr>
      <td>8BE4</td>
      <td>Whip damage (chain)</td>
      <td>0x04</td>
    </tr>
    <tr>
      <td>8BE5</td>
      <td>Whip damage (morning star)</td>
      <td>0x08</td>
    </tr>
    <tr>
      <td>8BE6</td>
      <td>Whip damage (flame)</td>
      <td>0x0F</td>
    </tr>
  </tbody>
</table>