So you want to design a focus tree for Legacy of Kattail? The following guide will explain our design philosophy, implementation methods, and general tips. Some of these are Elowiny's subjective opinion and will be marked as such. You do not have to follow everything to the letter.

# Design
## Design Philosophy
In terms of design philosophy, we aim to be similar to Equestria at War: light railroading through focuses, but no strict restrictions like TNO or TFR.

### Path Design
First, outline your overall paths, their length, and their goals. For exemple:
Kusnurk's democratic path has the goal of uniting and coring the Flusiobalkans.
Takicardie's path has the goal of beating Roqualia.

### Path Steps
Define "steps" for each path, the goals that you aim to accomplish in each step, and the approximate length for them. Multiple steps can overlap. For example...

Kusnurk's democratic path:
- Step 1 is stabilizing the country, the goal is to fix the political debuffs. Takes 2 years or so.
- Step 2 is securing the neighbors, the goal is to conquer the neighbors. 1 to 2 years.
- Step 3 is forming the Flusiobalkan Federation, the goal is to, well, form the Flusiobalkan Federation, with associated mechanics. 4 to 6 years.

For the Imperial Regency:
- Step 1 is industrial expansion, with the Dreiharije. The goal is to build up industry. 2 years or so.
- Step 2 is war preparation, with militarization and attacking Elowia. 4 years or so.
- Step 3 is war with the South, with attacking Purrlin and Catburg. A year.
- The tree splits at Step 4. It either becomes "Seizing Katown quickly" or "stabilizing the situation".
- Step 5 is uniting the Herzlands. 5 years or so.

### Path Gimmick
It is interesting for paths and their steps to have a "gimmick" - some sort of mechanic that the path interacts with during one or all of its steps, that may determine failure or branch out into other paths. The simplest form is some value that has to be kept at a certain level, or pushed to something else. It can also be a custom set of decisions, but try not to go too crazy. For Takicardie, that is the "Painting" mechanic where factories and equipment can be "painted" out of thin air. For the Regency, that is his Sanity mechanic, or his timer to conquer Katown. For Kusnurk, that is the management of the Flusiobalkan Federation. For vanilla, that would be the USA's Senate mechanic, or Stalin's paranoia. You don't need one such gimmick for EVERY step, though.

### Path Branching
The best way of determining paths is through concrete action, rather than just choosing between two focuses. For example, Kusnurk's fascist path is unlocked by losing the war with Nekaston. The Regency's "sane" path is unlocked by intentionally letting Roqualia seize southern Purrlin, and having the Herald go so insane over it that he realizes he needs help.

### Difficulty
The easiest way to gauge a path's difficulty is whether it can be reasonably accomplished on a player's first, blind try, or if multiple runs are needed to get it right. Adjust your plans accordingly!

Avoid random instant debuffs or wars with no warnings. The player should always have AGENCY. If they lose, it should ideally be THEIR FAULT for not playing well (although given there is some RNG in how nations pick their paths, there will unavoidably be "unfair" scenarios), not the GAME'S FAULT for throwing too much stuff at them. Kusnurk cannot be reasonably expected to fend off the SSU and Roqualia at once, for example. Have events, popups, decisions that hint that bad things are about to happen. For example, Kusnurk gets an event when the Reclamation starts, informing them that it risks escalating and how to stop it from doing so.

### Storytelling
Remember that we are biased! We care about our nations and Flusion. But, unlike many mods, we don't really have a "hook", as the setting is completely original. For Equestria at War, that hook is MLP. For Alt-History mods, the "hook" is, well, the real world re-imagined differently. So, ask yourself, why would a player with little to no prior knowledge of the setting care about your nation? The average player coming from Stellaris is going to, at MOST, know that Flusion has Katzens, *maybe* Roqualians, and a "bunch of other races" that the Kaiser takes over. They MAY recognize that the Herzlands are where Katzens are from if they paid attention to the resistance map, and that Katzens like war, but that's about it. Someone coming purely from HOI4 will have even less knowledge.

That is why you need to give them a reason to care. For each path, try to have some sort of narration going on. Maybe have an event chain describing the life of a random citizen under your nation and show how the player's choices affect their lives. Perhaps show what the leader is thinking, how their loved ones or subordinates react to their decision-making. Or have something thematic or some sort of  message: the Imperial Regency, for exemple, tries to tell the story of the Herald slowly going insane as he sinks into his delusions of the Kaiser returning. Roqualia may show how hatred for an invader may turn you into that exact invader. Takicardie shows that happens when a deranged individual gets ultimate power, and so on.

It doesn't have to be very deep, but it just needs to be there. Paths that are just "conquer neighbor, make factories, conquer neighbor, make formable" are pretty boring. Think of what the player will remember of your path after they're done playing. What moments, what events, what accomplishments will stick with them?

### Characters
A good story is ultimately character driven! Defining who the main characters are, and what role they'll play, is crucial to telling a good story. Usually the "main character" is going to be the country leader, so defining what their motives, backstory and ideals are will help flesh out the path.

## Tips
- Tree Length : "Full" content for a country is usually defined as lasting for 10 years of in-game time, but this can be shorter or longer. At first, aiming for five years for a given path is a good middle ground.

- Focus Depletion: Ideally, the player should never run out of focuses to do until the end of the path. As such, after defining the planned length for your tree and all its steps, define how many focuses you're going to need. If you want five years, you'll need about 60 35-days focuses. But parts of that will also be taken up by the army and economy trees, if they are separate, so those can provide focuses to be done in "downtime" or while the player accomplishes the prereqs to unlocking the next step of their path.

- Path Count : It is better to have few, well-made paths than many less interesting paths. At first, try to have ONE or TWO full paths for your nation. Do not go overboard! Scope creep kills projects! (speaking from experience...)

- Focus Length: Alternate between 35 and 70 days focuses. 35 day focuses for most of them, 70 day focuses for big projects or important endeavors. For VERY important things, 105 days (3 month) focuses can be considered, but this should be reserved for great occasions!

- Buffs and Debuffs: Try to avoid the typical setup of "the country has a ton of debuffs at game start, they are gotten rid of after a few years, and then you get buffs". This is rather overdone and gives a very "linear" view of history, of things always trending towards being "better". Ideally, you should have new debuffs and problems arise as the path grows. For example, the Imperial Regency gets massive resistance penalties as it expands through the Herzlands. HOWEVER, the global "power level" should still globally increase, with the new buffs and expansion still kinda outpacing the added debuffs, but not necessarily by much, as to provide a satisfying experience.

- Whenever a path is complete, it is a good idea to provide a "final event" that gives some closure or hints at the future.

- You do not need to strictly follow FSRP3. It is a good idea to take inspiration from it, but the setting is quite different, so it is fine to do things differently, especially if it translates to better gameplay.

- Define whether a path should be playable by AI, or if the AI should always go down a specific path. Some complex mechanics may have to be simplified/automated for the AI. You can add simpler, less interesting paths intended exclusively for the AI to do and to spice up neighboring players' experience (eg the "submissive" paths for Czechoslovakia and Manchuria in HOI4).

- Try to avoid "blobby" trees that are alwaus perfectly symmetrical. It's fine to have some of those, but it's also cool to have trees that are more asymetrical and irregular.

# Implementation
## Implementing it yourself
If you know how to mod HOI4, great! You can handle implementing your tree yourself.

## Getting it implemented
If you do not, you will have to rely on Elowiny or another dev to handle it.

As I simply do not have the time to make every focus tree "manually", I employ Github Copilot (the "Clanker") to streamline implementation of focus tree skeletons. This includes focus placement, loc key definition, basic effects such as ideas, dynamic modifiers, tech bonuses, building slots, and events, before going over each focus and adding more complex effects myself. The implementation of these basic effects, once they are designed, is what I'd call "mindless grunt work" (mostly a lot of copy-pasting and tweaking values...), as such I deem it an acceptable use case for artificial intelligence to avoid burning out with repetitive tasks.

However, to avoid "slop" and retain creativity, I wish for the AI to strictly remain an IMPLEMENTATION TOOL. It will NOT be tasked with any "designing" work beyond generating placeholder localisation. As such, if you are designing a tree, you should define each and every focus individually, explaining their effects, prerequisites and position relative to one another (with a diagram of the whole tree with focus names, if possible). This can then be given to Github Copilot, which will, as stated, handle basic implementation.