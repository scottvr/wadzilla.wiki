Welcome to the wadzilla wiki!

## Why?

That seems a silly question, doesn’t it? I mean, because as I understand it, our goal is to have Doom run on every machine. 

## But Really, Why?

This tool does not need any explanation to nerds above a certain age, and I actually assumed the general public would understand its necessity but as it turns out, the first person I told what I was up to was unaware and would have thought me completely insane did she not understand my love for creating ludicrous things, precisely because they are ludicrous, so she chalked it up to that. So.. Here I will attempt to explain some things, likely in an incoherent manner but the facts will be true, so that the non-nerdy masses and younguns might understand the why and wherefore.

## blah history

Zork and Doom: Parallel Legends in Gaming History
Both Zork and Doom stand as towering landmarks in the evolution of computer gaming, each leaving an indelible mark on the industry. Beyond their individual achievements, these games share remarkable similarities in their hackability, design principles, and the vibrant communities that have continued to celebrate and expand upon their legacies.

Foundations of Hackability
From the very beginning, both Zork and Doom were designed in ways that invited players to delve deeper into their inner workings, fostering a culture of hacking and modification.

Zork: Developed in the late 1970s by MIT students, Zork was one of the first text-based adventure games. Written in MDL, a LISP-like language, Zork's source code was relatively accessible to those with programming knowledge. The game's structure, with its room-based exploration and intricate puzzles, inspired many to create their own adventure games, laying the groundwork for interactive fiction as a genre.

Doom: Released in 1993 by id Software, Doom revolutionized the gaming world with its fast-paced, first-person shooter gameplay. Crucially, the game's creators designed it with a modular architecture, separating the core engine from the game data stored in WAD files. This design decision made it easy for players to modify levels, textures, and gameplay mechanics. Doom's source code was eventually released, cementing its status as a platform for endless experimentation and customization.

Design Principles
Both games exhibited innovative design principles that not only captivated players but also encouraged them to explore and modify the games themselves.

Zork: With its rich storytelling and complex puzzles, Zork emphasized exploration and imagination. The game's text-based interface allowed for intricate descriptions and interactions, creating a deeply immersive experience. The open-ended nature of Zork's design invited players to think creatively and critically, qualities that translated well into the creation of custom content and new adventures.

Doom: Doom's design focused on visceral, fast-paced action and atmospheric environments. Its use of 3D graphics (albeit with 2D sprites) and dynamic lighting set new standards for immersion. The simplicity and flexibility of Doom's level design tools empowered a generation of players to create custom maps and mods, leading to a thriving ecosystem of user-generated content that extended the game's lifespan far beyond its initial release.

Community and Ecosystem
The communities that developed around Zork and Doom have played a crucial role in keeping these games relevant and beloved even decades after their release.

Zork: The interactive fiction community, inspired by Zork and its contemporaries, has remained active and vibrant. Enthusiasts and hobbyists continue to create new text adventures, often using tools like Inform and TADS. Annual competitions like the Interactive Fiction Competition (IFComp) showcase the ongoing creativity and innovation within this niche yet passionate community.

Doom: Doom's community is legendary for its dedication and productivity. From the early days of modding tools like DEU and DCK to modern editors like GZDoom Builder, the tools for creating custom content have evolved alongside the community's skills. The release of source ports and continuous development of mods, total conversions, and even entirely new games built on the Doom engine are testaments to the game's enduring appeal. Events like Doomworld's Cacowards celebrate the best of community-created content each year.

Ongoing Vintage Tech Nostalgia
Both Zork and Doom benefit from a wave of vintage tech nostalgia, as new generations of gamers and developers rediscover these classics and appreciate their historical significance.

Zork: Modern interpreters and emulators make it easy to play Zork on contemporary devices. The game's influence is seen in modern interactive fiction and narrative-driven games, where the emphasis on storytelling and player choice remains paramount.

Doom: Doom is famously ported to every conceivable platform, from smartwatches to thermostats, showcasing the game's flexibility and the community's ingenuity. This "Doom on everything" ethos highlights both a technical challenge and a cultural phenomenon, celebrating the game's legacy in a playful, accessible way.

Conclusion
Zork and Doom, while vastly different in gameplay and era, share a profound legacy of hackability, innovative design, and community-driven evolution. Their histories are intertwined with the broader story of computer gaming, illustrating how passionate communities can extend the life and impact of games far beyond their original scope. As landmarks of gaming history, they continue to inspire and engage, proving that the spirit of exploration and creativity they embodied is as relevant today as it was at their inception.

I read an article about ZIL, from which I paste a snippet below:
```
The first version of Zork was MDL Zork. This is what Tim Anderson, Marc Blank, Bruce Daniels, and Dave Lebling wrote as MIT hackers around 1977 to 1979. MDL, the MIT Design Language, was a Lisp-like functional language created at MIT. MDL ran on the PDP-10, so that's where this ur-Zork ran.

Zork was ported to Fortran by Bob Supnik in 1980, and then to C. These versions, generally known as "mainframe Zork" (or "Dungeon") circulated among DEC user groups, wasted years of mainframe user time, and -- along with "mainframe Colossal Cave" -- changed the lives of many. (Including me, age 9 or so.)

At the same time, those MIT hackers formed a company and set out to... well, to make business software, if you look at those early plans. But they figured they'd first make a quick buck by porting Zork to home computers. However, MDL programs couldn't possibly run on an Apple 2 or a TRS-80. So the Infocom folks sat down and designed the Z-machine.

I'm not going to go through this story in depth. For that, I recommend Jimmy Maher's overview at the Digital Antiquarian. Here's the quickie: Infocom would write a game in ZIL, or "Zork Implementation Language" -- a high-level language derived from MDL. A compiler called ZILCH would then compile the game into a binary format.

The binary format, Z-code, was a program for an imaginary computer called the Z-machine. (Today we would say "virtual machine".) Nobody intended to build a Z-machine. But they could write a program that emulated the Z-machine. This program, called ZIP, was compact enough to run on a 16-bit home computer. So Infocom could distribute ZIP and the Z-code file on a floppy disk (or cassette tape!) and thus sell a playable game.
```
Can you update your write-up on the shared history and legacy of Zork and Doom to have a heavy focus on the topics touched on in the snippet I pasted above?
ChatGPT
Certainly! Here's an updated write-up that incorporates the historical context and details from the provided snippet, focusing on the shared history and legacy of Zork and Doom with an emphasis on their hackability, design, and the community and ecosystem around them.

Zork and Doom: Parallel Legends in Gaming History
Both Zork and Doom stand as towering landmarks in the evolution of computer gaming, each leaving an indelible mark on the industry. Beyond their individual achievements, these games share remarkable similarities in their hackability, design principles, and the vibrant communities that have continued to celebrate and expand upon their legacies.

Foundations of Hackability
From the very beginning, both Zork and Doom were designed in ways that invited players to delve deeper into their inner workings, fostering a culture of hacking and modification.

Zork: The first version of Zork, known as MDL Zork, was developed by MIT hackers Tim Anderson, Marc Blank, Bruce Daniels, and Dave Lebling between 1977 and 1979. Written in MDL (MIT Design Language), a Lisp-like functional language created at MIT, MDL Zork ran on the PDP-10. Zork's transition from MDL to other programming languages (Fortran and later C) by Bob Supnik in 1980 enabled it to spread widely among DEC user groups as "mainframe Zork" or "Dungeon". This portability and the game's engaging nature led to widespread hacking and modification by users, laying the groundwork for interactive fiction as a genre.

Doom: Released in 1993 by id Software, Doom revolutionized the gaming world with its fast-paced, first-person shooter gameplay. The game's modular architecture, separating the core engine from the game data stored in WAD files, made it easy for players to modify levels, textures, and gameplay mechanics. Doom's source code was eventually released, cementing its status as a platform for endless experimentation and customization.

Design Principles
Both games exhibited innovative design principles that not only captivated players but also encouraged them to explore and modify the games themselves.

Zork: As Infocom transitioned Zork to home computers, they faced significant technical challenges. MDL programs couldn't run on early home computers like the Apple II or TRS-80. Thus, the Infocom team designed the Z-machine, a virtual machine for which they wrote a high-level language called ZIL (Zork Implementation Language). Games written in ZIL were compiled into Z-code, which could be interpreted by the Z-machine emulator, ZIP, on 16-bit home computers. This clever use of a virtual machine allowed Zork and other Infocom games to be highly portable and easily modifiable.

Doom: Doom's design focused on visceral, fast-paced action and atmospheric environments. Its use of 3D graphics (albeit with 2D sprites) and dynamic lighting set new standards for immersion. The simplicity and flexibility of Doom's level design tools empowered a generation of players to create custom maps and mods, leading to a thriving ecosystem of user-generated content that extended the game's lifespan far beyond its initial release.

Community and Ecosystem
The communities that developed around Zork and Doom have played a crucial role in keeping these games relevant and beloved even decades after their release.

Zork: The interactive fiction community, inspired by Zork and its contemporaries, has remained active and vibrant. Enthusiasts and hobbyists continue to create new text adventures, often using tools like Inform and TADS. Annual competitions like the Interactive Fiction Competition (IFComp) showcase the ongoing creativity and innovation within this niche yet passionate community.

Doom: Doom's community is legendary for its dedication and productivity. From the early days of modding tools like DEU and DCK to modern editors like GZDoom Builder, the tools for creating custom content have evolved alongside the community's skills. The release of source ports and continuous development of mods, total conversions, and even entirely new games built on the Doom engine are testaments to the game's enduring appeal. Events like Doomworld's Cacowards celebrate the best of community-created content each year.

Ongoing Vintage Tech Nostalgia
Both Zork and Doom benefit from a wave of vintage tech nostalgia, as new generations of gamers and developers rediscover these classics and appreciate their historical significance.

Zork: Modern interpreters and emulators make it easy to play Zork on contemporary devices. The game's influence is seen in modern interactive fiction and narrative-driven games, where the emphasis on storytelling and player choice remains paramount.

Doom: Doom is famously ported to every conceivable platform, from smartwatches to thermostats, showcasing the game's flexibility and the community's ingenuity. This "Doom on everything" ethos highlights both a technical challenge and a cultural phenomenon, celebrating the game's legacy in a playful, accessible way.

Conclusion
Zork and Doom, while vastly different in gameplay and era, share a profound legacy of hackability, innovative design, and community-driven evolution. Their histories are intertwined with the broader story of computer gaming, illustrating how passionate communities can extend the life and impact of games far beyond their original scope. As landmarks of gaming history, they continue to inspire and engage, proving that the spirit of exploration and creativity they embodied is as relevant today as it was at their inception.

Now let's rewrite that with a bit more of the spirit of "It runs Doom", connected by the shared legacy as you have described, and tailor it for a heavily nerd-centric technical audience.
ChatGPT
Certainly! Here's a rewrite tailored for a heavily nerd-centric technical audience, emphasizing the shared legacy and the "It runs Doom" spirit:

Zork and Doom: The Eternal Nexus of Gaming and Hackability
For those who live and breathe code, Zork and Doom are not just games—they are monuments in the cathedral of computer science. Each is a testament to the pioneering spirit of their creators and the thriving ecosystems they spawned. While they hail from different eras and genres, Zork and Doom share an unbreakable bond in their hackability, design innovation, and the fervent communities that celebrate them. In the spirit of "It runs Doom," let's explore how these two titans of gaming are united in the annals of nerd history.

The Genesis of Hackability
From their inception, Zork and Doom were crafted with an ethos of hackability that resonated with the hacker culture of their times.

Zork: Born from the ivory towers of MIT in the late '70s, Zork was initially written in MDL, a Lisp-like language running on the PDP-10. As Tim Anderson, Marc Blank, Bruce Daniels, and Dave Lebling developed MDL Zork, they inadvertently laid the groundwork for future hackers. When Bob Supnik ported Zork to Fortran and then C in 1980, it spread like wildfire through DEC user groups as "mainframe Zork" or "Dungeon." This version became a rite of passage for many, encouraging modifications and spawning an entire genre of interactive fiction.

Doom: Fast forward to 1993, and id Software unleashed Doom—a game that didn't just run on your PC but begged to be torn apart and reassembled by its players. With its WAD files and the eventual release of its source code, Doom's architecture was a playground for modders. John Carmack's design ensured that even the most casual gamer could dip their toes into the deep waters of game development, forever cementing Doom's place in the annals of hacker culture.

Ingenious Design Principles
Both Zork and Doom introduced design paradigms that not only captivated audiences but also invited them to participate in the creative process.

Zork: Faced with the limitations of early home computers, the Infocom team created the Z-machine—a virtual machine that could run on the humble Apple II or TRS-80. Writing games in ZIL (Zork Implementation Language), which compiled into Z-code for the Z-machine, Infocom managed to make highly portable and modifiable games. This virtual machine concept was groundbreaking, allowing Zork to be played across various platforms and spawning a myriad of text adventures that followed.

Doom: Doom’s design was a masterclass in efficiency and immersion. Its pseudo-3D graphics and dynamic lighting set a new standard, while the simplicity of its level design tools made modding accessible to all. The WAD file format decoupled the game engine from its content, allowing players to create their own levels, textures, and even total conversions. Doom didn't just invite modification—it demanded it, creating a vibrant ecosystem of user-generated content that persists to this day.

The Thriving Ecosystem
The communities that grew around Zork and Doom are a testament to the enduring appeal of these games and their foundational role in gaming history.

Zork: The interactive fiction community has thrived for decades, inspired by Zork and its successors. Tools like Inform and TADS enable enthusiasts to craft their own text adventures, while events like the Interactive Fiction Competition (IFComp) showcase the genre's ongoing evolution. This community remains a bastion of creativity, continually pushing the boundaries of narrative and interactivity.

Doom: Doom's community is nothing short of legendary. From early map editors like DEU to modern tools like GZDoom Builder, the modding scene has only grown more sophisticated. Annual events like Doomworld’s Cacowards celebrate the best in community creations, highlighting how Doom remains a fertile ground for innovation and experimentation. The mantra "It runs Doom" has become a badge of honor, with the game being ported to everything from ATMs to oscilloscopes.

Nostalgia in the Modern Era
Both Zork and Doom have been embraced by a wave of vintage tech nostalgia, drawing new generations of gamers and developers into their rich histories.

Zork: Modern interpreters and emulators ensure that Zork can be played on today’s devices. Its influence is seen in contemporary interactive fiction and narrative-driven games, which continue to prioritize storytelling and player choice—core tenets that Zork helped define.

Doom: The phenomenon of porting Doom to every conceivable platform is a testament to its enduring legacy. Whether it’s running on a smart fridge or a graphing calculator, the challenge of making Doom run on unconventional hardware has become a rite of passage for tech enthusiasts. This playful yet technically impressive tradition keeps Doom at the forefront of gaming culture.

Conclusion
Zork and Doom, despite their differences in genre and era, share a profound legacy of hackability, innovative design, and community-driven evolution. They represent the pinnacle of what it means to engage deeply with a game—not just as a player, but as a creator, hacker, and enthusiast. In the spirit of "It runs Doom," these games remind us that the boundaries of gaming are only limited by our imagination and our willingness to explore the code that makes it all possible. As landmarks in the history of gaming, Zork and Doom continue to inspire and engage, proving that the hacker spirit they embody is timeless.