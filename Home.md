It Runs Doom." "Zork?" "Yes." Wadzilla converts Doom WAD files into ZIL text format suitable for compilation to an Infocom-style game, because Doom on Everything.

# What?
Wadzilla is a tool used to convert DOOM WAD files to ZIL text output to facilitate playing DOOM on an Infocom Z-Machine. That is, to play DOOM in Zork. 

[Important update: current status and FAQ](https://github.com/scottvr/wadzilla/wiki/Current-status-and-FAQ)

# Why?

That seems a silly question, doesn’t it? I mean, because as I understand it, our goal is to have Doom run on every machine. 

# But Really, Why?

This tool does not need any explanation to certain nerds above a certain age, but I realize now that it was a myopic viewpoint from which I incorrectly assumed that the necessity, utility, and purpose of Wadzilla was obvious. 

The first person I told what I was up to  would have thought me completely insane did she not understand my love for creating ludicrous things precisely because they are ludicrous, but as such she chalked it up to that.  

This caused me to understand that not everyone will know why the goal this project sets out to achieve so obviously needs to be achieved. So.. Here I will attempt to explain some things,so that the non-nerdy masses and younguns might understand the why and wherefore.

# History and such

Both Zork and Doom stand as towering landmarks in the evolution of computer gaming, each leaving an indelible mark on the industry. Beyond their individual achievements, these games share similarities in their hackability, design principles, and the  communities that have continued to celebrate and expand upon their legacies.

## Architecture
The first version of Zork, known as MDL Zork, was developed by MIT hackers Tim Anderson, Marc Blank, Bruce Daniels, and Dave Lebling between 1977 and 1979. Written in MDL (MIT Design Language), a Lisp-like functional language created at MIT, MDL Zork ran on the PDP-10. Zork's transition from MDL to other programming languages (Fortran and later C) by Bob Supnik in 1980 enabled it to spread widely among DEC user groups as "mainframe Zork" or "Dungeon". This portability and the game's engaging nature led to widespread hacking and modification by users, laying the groundwork for interactive fiction as a genre.

As Infocom transitioned Zork to home computers, they faced significant technical challenges. MDL programs couldn't run on early home computers like the Apple II or TRS-80. Thus, the Infocom team designed the Z-machine, a virtual machine for which they wrote a high-level language called ZIL (Zork Implementation Language). Games written in ZIL were compiled into Z-code, which could be interpreted by the Z-machine emulator, ZIP, on 16-bit home computers. This clever use of a virtual machine allowed Zork and other Infocom games to be highly portable and easily modifiable.

__The author of Zilch has a terrific and detailed technical write up on ZIL and the Infocom compiler and Z-machine architecture here: https://github.com/ZoBoRf/ZILCH-How-to__

Released in 1993 by id Software, Doom revolutionized the gaming world with its fast-paced, first-person shooter gameplay. The game's modular architecture, separating the core engine from the game data stored in WAD files, made it easy for players to modify levels, textures, and gameplay mechanics. Doom's source code was eventually released, cementing its status as a platform for endless experimentation and customization.

__These documents provide some technical details from back in the day:__

https://doomwiki.org/wiki/WAD

https://doomwiki.org/wiki/DeHackEd

__Additionally, id eventually released the full source code to the Doom engine: https://github.com/id-Software/DOOM__

Doom's design focused on visceral, fast-paced action and atmospheric environments. Its use of 3D graphics (albeit with 2D sprites) and dynamic lighting set new standards for immersion. The simplicity and flexibility of Doom's level design tools empowered a generation of players to create custom maps and mods, leading to a thriving ecosystem of user-generated content that extended the game's lifespan far beyond its initial release.

__Some Doom level editors are listed here: https://zdoom.org/wiki/Editing_tools#Level_editors__

## Community
The communities that developed around Zork and Doom have played a crucial role in keeping these games relevant and beloved even decades after their release.

The interactive fiction community, inspired by Zork and its contemporaries, has remained active and vibrant. Enthusiasts and hobbyists continue to create new text adventures, often using tools like Inform and TADS. Annual competitions like the Interactive Fiction Competition (IFComp) showcase the ongoing creativity and innovation within this niche yet passionate community.

Doom's community is legendary for its dedication and productivity. From the early days of modding tools like DEU and DCK to modern editors like GZDoom Builder, the tools for creating custom content have evolved alongside the community's skills. The release of source ports and continuous development of mods, total conversions, and even entirely new games built on the Doom engine are testaments to the game's enduring appeal. Events like Doomworld's Cacowards celebrate the best of community-created content each year.

## Hacking
Modern interpreters and emulators make it possible to play Zork on contemporary devices. The game's influence is seen in modern interactive fiction and narrative-driven games, where the emphasis on storytelling and player choice remains paramount.

Doom is famously ported to every conceivable platform, from smartwatches to thermostats, showcasing the game's flexibility and the community's ingenuity. This "Doom on everything" ethos highlights both a technical challenge and a cultural phenomenon, celebrating the game's legacy in a playful, accessible way.

## Conclusion
Zork and Doom, while vastly different in gameplay and era, share a profound legacy of hackability, innovative design, and community-driven evolution. As milestones of gaming history, they continue to inspire and engage, proving that the spirit of exploration and creativity they embodied is as relevant today as it was at their inception.

It is in this spirit of Exploration, Hacking, and Community that Wadzilla was created.  
