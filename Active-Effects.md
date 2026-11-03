Gear, Weapons and Armour can now have Active Effects added to them.   These can only be edited by the GM, but players can see a "read only" view.

<img width="770" height="571" alt="image" src="https://github.com/user-attachments/assets/acd9cd85-3ff0-4746-bd4a-8544e52d8de3" />

The image above shows the GM view of the tab.

The buttons at the top (e.g. STR, CON) will, when clicked, add the relevant effect to the item.  You can then select Add or Subtract and a value to set the effect - the resulting stat or attribute will be modified when the item is carried (or worn in the case of armour).   You can modify the effect or delete it using the trash icons.

You can also manually edit the effect by clicking the button(s) at the bottom under the "Manually edit the active effects" title - a new window will pop up.

<img width="869" height="782" alt="image" src="https://github.com/user-attachments/assets/0c575ffe-99f7-43f5-8c14-e786fe68cba5" />

<img width="869" height="782" alt="image" src="https://github.com/user-attachments/assets/0c575ffe-99f7-43f5-8c14-e786fe68cba5" />

This is standard Foundry functionality - you can change details, set durations and change the effects (you can add customised effects here rather than just using the pre-defined defaults).  

If you do add customised effects only add/subtract options are actually implemented.

**BRPIDs** - if you manually enter the an Attribute key in the format "system.brpidFlagItems." followed by the BRPID and ".system.effects" you can change the skills, magic and psychic ability scores with an Active Effect - there are three examples below

system.brpidFlagItems.**i.skill.jump**.system.effects

system.brpidFlagItems.**i.magic.blast**.system.effects

system.brpidFlagItems.**i.psychic.cryokinesis**.system.effects


As mentioned above the players get a brief read-only view of the effects on the item
![image](https://github.com/user-attachments/assets/89735015-1710-446b-a7ca-cd88a7356e65)


You can also see what Active Effects are on a character on the [Effects Tab](Effects-Tab) of the character sheet.
 
**PLEASE NOTE Active Effects work for unlinked actors due to a temporary fix in this system - but when Foundry update the code we may temporarily see duplicate effects until we remove the fix**