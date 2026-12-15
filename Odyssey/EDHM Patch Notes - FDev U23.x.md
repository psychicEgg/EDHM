## EDHM v23.00 for Elite Dangerous v4.5.0.1 Patch Notes

### -- Fixed for Elite Dangerous v4.5.0.1 (Law & Disorder Update) --<br><br>

**EDHM v23.00:**
- First Fix for FDev U4.5.0.1 (Law & Disorder) Update
  - Fix Lot of Textures and Shaders
  - Adjust the Status Lights, Fuel Bar, and FSD Cooldown mod to match the new size of this Panel
  - With the SRV and Nomad, the Dividing Line below the Fuel Bar is no longer partially contaminated by the Fuel Bar's Color *(a very old bug)*
  - Most of the Orange Crime Level Icons *(Right of the HUD, Galmap,...)* use the EDHM theme's XML Matrix
    - Exception for the Crime Level Icons located next to the Destination Target Circles, which use the Color of the associated Circle
  - The Eye Icon on the Radar during a Scan by a Neutral Ship uses the Color `Radar - Scanned by Target` *(xyzw196)*, for other Target types the Original Color remains in use
  - The Purple Elements remain linked to the `Red Protection` *(x5)*, just as before
  - Fix Data Points while in SRV

The priority of this fix was to restore as much as possible of what was already present in EDHM, I took the opportunity to add some of the new elements to EDHM, but I didn't set aside the time to explore all the new content in this update, therefore some of these new elements may change in a future version of EDHM.

With this update, FDev changed the format of some textures to a better quality format, but made this the most destructive update for EDHM that I have seen so far.

Note that some textures did not appreciate the format change and now display these artifacts ingame, such as near Celestial Bodies in the System Map. This is a problem with the Original Game, a Ticket has been opened regarding this: [https://issues.frontierstore.net/issue-detail/94653](https://issues.frontierstore.net/issue-detail/94653)

Furthermore, since the update, the small panel in the bottom right, which displays Fuel and Status Lights, appears distorted/flattened, a Ticket has also been opened to ask FDev to fix the problem: [https://issues.frontierstore.net/issue-detail/94651](https://issues.frontierstore.net/issue-detail/94651)

I tried to repair as many textures as possible, but some cannot be displayed ingame at the moment *(like the burning stations on the Galmap)*, and even though I did my best, I inevitably missed some, so please feel free to report them to me by sending me a screenshot.

Some PowerPlay mission icons will always appear orange, it’s impossible to complete them all at once, as we have to wait for the weekly maintenance for them to change. These icons will be added over time, bit by bit. If you know how to extract these textures, please feel free to send them directly to me so that I can add them to EDHM.

---

I want to keep a record of this update, so here are a few statistics:

Regarding the shaders used by EDHM *(without 3PMods)*:
- 45 (out of 92) shaders used by EDHM have been processed, including:
  - 6 (out of 19) shaders that are used but not modded
  - 39 (out of 73) modded EDHM shaders, consisting of:
    - 1 new modded shader added to EDHM
    - 9 existing modded shaders that have been modified
    - 29 modded shaders that have been replaced
Half of the EDHM shaders have been modified as a result of this update.

Regarding the textures used by EDHM:
- 228 (out of 475) textures used by EDHM have been corrected, representing 48% of the textures used by EDHM.

-------------------------------------------------------------------------

FDev have made many changes with Vanguards Update, so if you notice any remaining orange elements after the update, please let me know where they are and send me a screenshot in the [EDHM Discord](https://discord.gg/KTYgJegfYw)

I recommend you join us on the [EDHM Discord](https://discord.gg/KTYgJegfYw) where you can find the latest updates, new player-created themes, and general support.

Fly Safe !

o7
