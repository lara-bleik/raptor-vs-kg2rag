# Audit of 20 randomly sampled RAPTOR summaries

Sample: `random.Random(20261122).sample(summaries, 20)` over the 148 final summaries sorted by node ID (15 level-1, 5 level-2).

Rule: a summary is **wrong** if its source contradicts, or does not support, at least one of its statements. Omissions do not count. A level-1 summary is checked against its passages, a level-2 summary against its level-1 summaries.

Status: LLM-assisted; **not yet checked by a person**.

Result: 17 wrong (8 relation, 3 qualifier, 6 invented), 3 correct. 17/20 = 85%, 95% Wilson interval 64.0% to 94.8%. Level 1: 14 of 15 wrong; level 2: 3 of 5 wrong.

## How to check it (about 30 minutes)
For each item, read the summary, then open **Source text** and read the source. In the **Your check** line, write **agree** or **disagree**.

Start with the four closest calls: **#3, #12, #15 and #20**. If time is short, check those four and skim the rest.

If you disagree with any verdict, send the item numbers. The counts in Section 4.4 and Appendix E then get updated, and the label changes to "checked by the author".

## 1. `63812:summary:l2:0000` (level 2)

**Summary:** Captain Fogarty faces a crisis aboard Kismet where systems fail, forcing him to confront pirates led by Lamps O'Toole. Snake, one of the pirates, had been drugged and joined out of boredom. Meanwhile, Carlton, an author, pretends to flirt with an actress on a different ship, unaware she is actually on Kismet. Johnny details how Stellar Transportation and Atomic Research's monopoly drives workers to piracy.

**Verdict:** Wrong, type Invented. Says Carlton flirts with the actress "on a different ship, unaware she is actually on Kismet". The source (l1:0006) says she "stays on board the Kismet"; nothing places her on another ship.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `63812:summary:l1:0001`: In a luxury spaceship Kismet, Captain Fogarty confronts a pirate threat. Despite the ship's advanced safety features, its systems fail, leaving the crew panicked. Fogarty orders the guns but learns they are non-functional. A pirate demands entry, prompting Fogarty to threaten boarding. A passenger, aware of the situation, secretly evacuates the airlock, disabling the emergency lock, allowing pirates to enter.
- `63812:summary:l1:0003`: Lamps O'Toole, leader of the pirates, greets Snake, admitting they are now full-fledged pirates like Blackbeard. He reveals Snake helped them board the Kismet, explaining boredom led him to seek adventure. When questioned, Snake admits he was drugged and believes Grandma is mad. Despite objections, some crew members suggest throwing Grandma overboard; Lamps intervenes, arguing they cannot abandon her.
- `63812:summary:l1:0005`: Captain Carlton feigned gallantry while flying, unaware of Darling Toujours' presence. He initially flirted with her, but was shocked when she revealed they were not alone. Later, pretending to be her, he tricked her into boarding the Kismet, planning to hold her hostage for ransom.
- `63812:summary:l1:0006`: Carlton E. Carlton, a renowned author, compliments an actress's mouth but is mocked by her for his perceived insensitivity. Despite this, she reluctantly stays on board the Kismet, the only first-class ship for two weeks, due to studio obligations. Captain Fogarty praises her mouth as well, comparing it to a blend of foghorn and steam whistle.
- `63812:summary:l1:0009`: Johnny explains that Stellar Transportation and Atomic Research (STAR) holds a monopoly over space flights, leading to unfair practices like abandoning passengers. Dissatisfied workers turned to piracy, seeing it as their last resort after being barred from legitimate jobs due to STAR's monopoly.

</details>

## 2. `61285:summary:l2:0000` (level 2)

**Summary:** Horsemen threaten guests in a tent; Retief calms them. Inside, a host dismisses danger, revealing immunity to insults. Retief advises caution around goats, leading to tension with Aga Kaga over livestock management. Conflict escalates as Georges criticizes Aga Kaga practices, threatening their authority. Meanwhile, a colony faces sabotage over genetically modified goat grazing, mirroring ancestral struggles. Georges and Retief prepare for a mission, testing each other's knowledge and skills amid cultural and moral tensions.

**Verdict:** Wrong, type Relation. "Horsemen threaten guests in a tent; Retief calms them." The source (l1:0000) says the horsemen approach the car and "Retief taunts them"; the tent comes later.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `61285:summary:l1:0000`: Brown-clad horsemen approach a car carrying Georges and Retief, rifles at the ready. Retief taunts them, warning they are guests in perfect safety. They are met by Blackbeard, who orders them to leave. Inside an ornate tent, a host greets them, dismissing the notion that any guest can be harmed. The host reveals he is immune to insults, and the encounter is part of a centuries-old tradition.
- `61285:summary:l1:0007`: A herd of goats grazed near ripe grain. Retief advised Georges to remain calm for a diplomatic mission, cautioning against smelling of goats. Georges threatened to physically attack the animals. Retief reassured him, suggesting they address the goat issue alongside other matters. The Aga Kaga noted Retief spoke like a learned scholar, quoting an old proverb about envy leading to sorrow over others' prosperity.
- `61285:summary:l1:0008`: The Chef d'Regime warns against Aga Kaga practices, including their harsh treatment of goats. Retief insists on delivering provisions despite the threat. Georges criticizes the Aga Kaga for laziness and dependence on women, leading to conflict when he directly challenges their authority.
- `61285:summary:l1:0009`: The passage describes a futuristic colony where natural processes would take millions of years to achieve similar results. Despite progress, the colony faces potential loss due to overgrazing by genetically modified goats. The Chef d'Regime plans to cultivate the land, but faces sabotage threats from unseen forces, hinting at further conflict.
- `61285:summary:l1:0013`: Ancestors' neglect of science condemned cultures to cultural stagnation. Characters grapple with destiny, personal goals, and ethical dilemmas. Some seize land morally, others pragmatically, while others lament societal decay and seek personal fulfillment. Analogies link ancestral struggles to contemporary conflicts, highlighting themes of power, morality, and cultural evolution.
- `61285:summary:l1:0015`: Retief and Georges prepare for a diplomatic mission amidst a sunset over a lake. Georges challenges Retief's use of muscle, while the Chef d'Regime offers to join. They ride through fields to an oasis, where Retief tests Georges' knowledge of historical precedents. Georges reacts angrily, revealing his frustration, leading Retief to caution about blending flattery and insults.

</details>

## 3. `51395:summary:l1:0010` (level 1)

**Summary:** The super-antihistamine proved unreliable; while hoping it worked, Lanceford experienced severe side effects. Despite warnings, he sent a distress signal via transmitter, realizing his condition would prevent completion. Base Alpha's potential value from his findings motivated him, though his deteriorating health made such efforts futile.

**Verdict:** Wrong, type Invented. "he sent a distress signal via transmitter". The source (chunk 0057) says he only considered setting up the transmitter and "would never finish the business of setting up the antenna, let alone send a message".

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `51395:chunk:0045`: The super-antihistamine developed by the Bureau was an unpredictable  sort of thing. Sometimes it worked and sometimes it didn't. He removed  the screw cap that sealed the needle and injected the contents of the  syringe into his arm. He hoped that this was one of the times the drug  worked. If it wasn't, he reflected grimly, he wouldn't be long for this  world.    He sighed and lay back.
- `51395:chunk:0054`: Lanceford groaned as a violent pain shot through his head. The  anti-allergin apparently wasn't going to work, for it should have had  some effect by now. He shrugged mentally—it was the chance one took in  this business. But he couldn't say that he hadn't been warned. Even old  Sims had told him, called him a unit in the BEE's shortcut trial and  error scheme—an error, it looked like now.
- `51395:chunk:0055`: Seemed rather silly—a Class VII civilization using techniques that  were old during the Dark Ages before the Atomic Revolution, sending  foot parties to explore a world in the chance that they might discover  something that the search mechs missed—anything that would shorten the  lag time. It was incomprehensible, but neither Sims nor the BEE would  do a thing like this without reason. And whatever it was, he wasn't  going to worry about it.
- `51395:chunk:0056`: In fact, there wasn't much time left to worry.  The reaction was observably and painfully worse.    It was important that the news of his death and the specimens he had  collected get back to Base Alpha. They might have value in this complex  game Alvord Sims was playing with men, machines and Niobe. But Base  Alpha was a good hundred miles away and, in his present condition, he  couldn't walk a hundred feet.
- `51395:chunk:0057`: For a moment, he considered setting up the powerful little transmitter  he carried in his pack, but his first abortive motion convinced him it  was useless. The blinding agony that swept through him at the slightest  movement left no doubt that he would never finish the business of  setting up the antenna, let alone send a message.

</details>

## 4. `52855:summary:l1:0002` (level 1)

**Summary:** Dan cautiously activated a lever, causing the time-cage to hover near a woman. Each subsequent lever movement accelerated the cage, until it passed through walls and hurtled towards a skyscraper. Panicked, Dan tried to brake but failed, slamming into the wall. Finally, the machine stopped abruptly, revealing Dan outside. He escaped just before the cage crashed through the wall.

**Verdict:** Wrong, type Invented. "He escaped just before the cage crashed through the wall." The source (chunk 0042) says the machine "shot through the wall and slammed to a stop", and then Dan scrambled out.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `52855:chunk:0034`: Cautiously he neutralized the control lever. The cage came to rest an  inch above the floor. As far as Dan could tell, he hadn't traveled so  much as a minute into the past or future.    He looked over the controls. There should be one labeled "Forward"  and another labeled "Back", but all the levers were plain, unadorned  black. They looked, Dan decided, like ordinary circuit-breaker type  knife-switches.
- `52855:chunk:0038`: Her back to Dan and  the cage, she tossed the racquet on a table, took a bite of the apple,  and began briskly unbuttoning her shirt.    Dan tried moving a lever. The cage edged toward the girl. Another;  he rose gently. The girl tossed the shirt onto a chair and undid the  zipper down the side of the shorts. Another lever; the cage shot toward  the outer wall as the girl reached behind her back....
- `52855:chunk:0039`: Dan blinked at the flash of blue and looked down. He was hovering  twenty feet above a clipped lawn.    He looked at the levers. Wasn't it the first one in line that moved the  cage ahead? He tried it, shot forward ten feet. Below, a man stepped  out on the terrace, lit a cigarette, paused, started to turn his face  up—    Dan jabbed at a lever. The cage shot back through the wall.
- `52855:chunk:0041`: With a sudden lurch that threw Dan against the steel bars, the  cage shot through the wall into the open air and hurtled off with  an acceleration that kept him pinned, helpless. He groped for the  controls, hauled at a lever. There was no change. The cage rushed  on, rising higher. In the distance, Dan saw the skyline of a town,  approaching with frightful speed. A tall office building reared up  fifteen stories high.
- `52855:chunk:0042`: He was headed dead for it—    He covered his ears, braced himself—    With an abruptness that flung him against the opposite side of the  cage, the machine braked, shot through the wall and slammed to a stop.  Dan sank to the floor of the cage, breathing hard. There was a loud click! and the glow faded.    With a lunge, Dan scrambled out of the cage.

</details>

## 5. `22958:summary:l1:0009` (level 1)

**Summary:** A suspicious ship is being searched. The narrator assumes no one knows what to expect, focusing on divers for underwater investigation. After initial silence, an attempt to communicate with the ship fails. Anderton suggests the ship’s cargo may be unshielded but warns against searching due to previous unsuccessful attempts. Joan begins a search using various detection methods, finding only background radiation and suggesting possible shielding.

**Verdict:** Wrong, type Qualifier. "Anderton suggests the ship's cargo may be unshielded", but Anderton says "It isn't shielded at all" (chunk 0018). It also says "an attempt to communicate with the ship fails", but the call goes to the divers, who answer (chunk 0016).

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `22958:chunk:0010`: It  could be a bomb—it could be anything.  We're sweating everybody on  board the ship now, but it's my guess  that none of them know anything;  the whole procedure was designed to  be automatic."    "All right, we'll take it," I said.  "You've got divers down?"    "Sure, but—"    "We'll worry about the buts from  here on.
- `22958:chunk:0015`: I shot them a couple  of sentences of explanation, trusting  them to pick up whatever else they  needed from the tape, and checked  the line to the divers' barge.    It was already open; Anderton had  gone to work quickly and with decision  once he was sure we were taking  on the major question. The television  screen lit, but nothing showed  on it but murky light, striped with  streamers of darkness slowly rising  and falling.
- `22958:chunk:0016`: The audio went cloonck ... oing , oing ... bonk ... oing ... Underwater noises, shapeless  and characterless.    "Hello, out there in the harbor.  This is CIA, Harris calling. Come in,  please."    "Monig here," the audio said. Boink ... oing , oing ...    "Got anything yet?"    "Not a thing, Dr. Harris," Monig  said.
- `22958:chunk:0018`: I'd rather  have Joan do it for the moment." I  passed the mike to her. "You'd better  run a probability series first."    "Check." He began feeding tape  into the integrator's mouth. "What's  your angle, Peter?"    "The ship. I want to see how heavily  shielded that dump-cell is."    "It isn't shielded at all," Anderton's  voice said behind me.
- `22958:chunk:0046`: "And it's my guess that we're  never going to get the answer by  diving for it—not in time, anyhow.  Remember when the Navy lost a  barge-load of shells in the harbor,  back in '52? They scrabbled for them  for a year and never pulled up a one;  they finally had to warn the public  that if it found anything funny-looking  along the shore it shouldn't bang  said object, or shake it either.
- `22958:chunk:0055`: I thought CIA  had all the brains it needed—ain't  you got machines to tell you answers  like that?"    I pointed silently to Joan, who had  gone back to work the moment the  introductions were over. She was still  on the mike to the divers. She was  saying: "What does it look like?"    "It's just a lump of something,  Dr. Hadamard.
- `22958:chunk:0056`: Can't even tell its  shape—it's buried too deeply in the  mud." Cloonk ... Oing , oing ...    "Try the Geiger."    "We did. Nothing but background."    "Scintillation counter?"    "Nothing, Dr. Hadamard. Could  be it's shielded."    "Let us do the guessing, Monig.  All right, maybe it's got a clockwork  fuse that didn't break with the impact.

</details>

## 6. `23160:summary:l1:0004` (level 1)

**Summary:** Moscow accused America of launching fake cars to ridicule Soviet space efforts, showing motion pictures of an approaching "automobile" near their satellite. Confusion ensued as Mount Palomar telescopes captured images of actual cars orbiting Earth. Washington convened urgent meetings, denying involvement while various agencies dismissed claims. Despite extensive investigation, no concrete evidence emerged linking the U.S. to the phenomenon, leading Moscow to humorously claim their rivals were still struggling to orbit a car.

**Verdict:** Wrong, type Relation. "leading Moscow to humorously claim their rivals were still struggling to orbit a car". The source (chunk 0060) says this of the Russians: "they're still burning their fingers trying to orbit a car".

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `23160:chunk:0002`: Moscow reported the conversation,  verbatim, to prove their space  vehicle was knocked from the sky  by a capitalistic plot. Motion pictures  clearly showed an American  automobile coming toward the  Russian satellite. Russian astronomers  ordered to seek other strange  orbiting devices reported: "We've  observed cars for weeks. Have been  exiling technicians and photographers  to Siberia for making jokes  of Soviet science.
- `23160:chunk:0003`: If television  proves ancient automobiles are  orbiting the world, Americans are  caught in obvious attempt to ridicule  our efforts to probe mysteries  of space." Confusion was also undermining  American scientific study of the  heavens. At Mount Palomar the  busy 200-inch telescope was  photographing a strange new object,  but plates returned from the  laboratory caused astronomers to  explode angrily. In full glory, the  photograph showed a tiny image of  an ancient car.
- `23160:chunk:0004`: This first development  only affected two photographers  at Mount Palomar. They were  fired for playing practical jokes on  the astronomers. Additional exposures  of other newfound objects  were made. Again the plates were  returned; this time with three little  old cars parading proudly across the  heavens as though they truly belonged  among the stars.
- `23160:chunk:0005`: The night the Russian protest  crossed trails with the Palomar  report, Washington looked like a  kid with chicken pox, as dozens  of spotty yellow windows marked  midnight meetings of the nation's  greatest minds. The military denied  responsibility for cars older than  1942. Civil aviation proved they  had no projects involving motor  vehicles. Central Intelligence swore  on their classification manual they  were not dropping junk over Cuba  in an attempt to hit Castro.
- `23160:chunk:0060`: They figure if they  can throw it into the sky, they can  move anything up to what astronomers  now call Solomon's Orbit,  where at last count, sixteen of the  seventeen cars are still merrily  circling the earth. As you know,  one recently hit the Russian television  satellite.    The Russians? We're told they're  still burning their fingers trying  to orbit a car.
- `23160:chunk:0062`: Extensive research did not uncover any evidence that the U.S.  copyright on this publication was renewed. Minor spelling and  typographical errors have been corrected without note.

</details>

## 7. `52855:summary:l1:0003` (level 1)

**Summary:** Manny warns Dan about a double-cross, prompting a tense standoff. Dan aims a pistol at Manny but is interrupted by Fiorello, who tries to escape with him. In the chaos, Manny is injured, and Dan is cornered by cops. As the room glows blue, the walls disintegrate, silencing the conflict.

**Verdict:** Wrong, type Invented. "the walls disintegrate": the source (chunk 0030) says the walls "glowed blue". "Manny warns Dan about a double-cross": Manny accuses Dan (chunk 0022).

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `52855:chunk:0022`: "Uh...."    "Oh-oh," Manny said. "A double-cross."    "I've—ah—been expecting you gentlemen," Dan said. "I—"    "I told you we couldn't trust no guy with nine fingers on each hand,"  Manny whispered hoarsely. He moved toward the cage. "Let's blow,  Fiorello."    "Wait a minute," Dan said. "Before you do anything hasty—"
- `52855:chunk:0027`: "One more minute and I'll have  the door open and collar the lot of you! Came up through a tunnel, did  you?"    "You can't go, my dear fellow," Fiorello said. "Room for two, no more."    Dan whirled to the cot, grabbed up the pistol Kelly had supplied. He  aimed it at Manny. "You stay here, Manny! I'm going with Fiorello in  the time machine."
- `52855:chunk:0029`: The balding man snatched suddenly for the gun. Dan wrestled with him.  The pistol fell, bounced on the floor of the cage, skidded into the  far corner of the vault. Manny charged, reaching for Dan as he twisted  aside; Fiorello's elbow caught him in the mouth. Manny staggered back  into the arms of Kelly, bursting red-faced into the vault.    "Manny!"
- `52855:chunk:0030`: Fiorello released his grip on Dan, lunged to aid his  companion. Kelly passed Manny to one of three cops crowding in on his  heels. Dan clung to the framework as Fiorello grappled with Kelly. A  cop pushed past them, spotted Dan, moved in briskly for the pinch. Dan  grabbed a lever at random and pulled.    Sudden silence fell as the walls of the room glowed blue.

</details>

## 8. `22958:summary:l1:0004` (level 1)

**Summary:** On a rare trip to New York, Abner Braun, a notorious businessman, brought his family. This deviation from his usual routine hinted at significant financial deals. Despite the CIA's involvement being unexpected, Braun's past as a union business manager and his recent shift towards legitimacy remained puzzling. His sudden return to the waterfront and plans for Detroit's slum clearance revealed a complex man torn between ambition and conscience. The author's investigation into Braun's activities was motivated by curiosity and ethical considerations, potentially revealing insights into their own political leanings.

**Verdict:** Wrong, type Relation. "Braun's past as a union business manager". The source (chunk 0026) says he was "business manager of an insurance firm" that wrote policies for the union.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `22958:chunk:0001`: On the day that the Polish freighter Ludmilla laid an egg in New  York harbor, Abner Longmans  ("One-Shot") Braun was in the city  going about his normal business,  which was making another million  dollars. As we found out later, almost  nothing else was normal about  that particular week end for Braun.
- `22958:chunk:0002`: For one thing, he had brought his  family with him—a complete departure  from routine—reflecting the unprecedentedly  legitimate nature of  the deals he was trying to make.  From every point of view it was a  bad week end for the CIA to mix  into his affairs, but nobody had explained  that to the master of the Ludmilla .
- `22958:chunk:0024`: But the fact is that anything I  found would have been a surprise to  me; I went down looking for surprises.  I found nothing but a faint  trail to Abner Longmans Braun, most  of which was fifteen years cold.    There'd been a time when I'd  known Braun, briefly and to no  profit to either of us.
- `22958:chunk:0025`: As an undergraduate  majoring in social sciences,  I'd taken on a term paper on the old  International Longshoreman's Association,  a racket-ridden union now  formally extinct—although anyone  who knew the signs could still pick  up some traces on the docks.
- `22958:chunk:0026`: In those  days, Braun had been the business  manager of an insurance firm, the  sole visible function of which had  been to write policies for the ILA  and its individual dock-wallopers.
- `22958:chunk:0028`: Hence I was surprised to hear  somebody on the docks remark that  Braun was in the city over the week  end. It would never have occurred  to me that he still interested himself  in the waterfront, for he'd gone respectable  with a vengeance.
- `22958:chunk:0031`: "There's always an almost-open conflict  between the desire to be powerful  and the desire to be accepted;  your ordinary criminal is a moral imbecile,  but people like Braun are  damned with a conscience, and sooner  or later they crack trying to appease  it."    "I'd sooner try to crack a Timkin  bearing," I said. "Braun's ten-point  steel all the way through."    "Don't you believe it.
- `22958:chunk:0035`: She had been right; within the  year, Braun had announced the  founding of an association for clearing  the Detroit slum area where he  had been born—the plainest kind of  symbolic suicide: Let's not have any  more Abner Longmans Brauns born  down here . It depressed me to see it  happen, for next on Joan's agenda  for Braun was an entry into politics  as a fighting liberal—a New Dealer  twenty years too late.
- `22958:chunk:0036`: Since I'm mildly  liberal myself when I'm off duty,  I hated to think what Braun's career  might tell me about my own motives,  if I'd let it. All of which had nothing to do  with why I was prowling around the Ludmilla —or did it? I kept remembering  Anderton's challenge: "You  can't take such a gamble.

</details>

## 9. `31736:summary:l1:0003` (level 1)

**Summary:** A dark-haired, young woman named Sylvie, resembling her brother Hoppy, entered a flamboyant hangout frequented by wealthy "Century-Plussers." She kissed Hoppy on the forehead, causing red marks. Despite Hoppy's objections, Sylvie left with Gavir, who later learned she was a Senile Delinquent. At a mysterious location, Sylvie explained she broke free from Ethical Conditioning, choosing nothingness over its constraints. She smoked despite knowing it could cause cancer, living in the moment without purpose. Upon finding a note from Gavir, Sylvie expressed admiration for his wild spirit

**Verdict:** Wrong, type Relation. "Sylvie, resembling her brother Hoppy": Hoppy introduces "my mother, Sylvie Davery", who "looked like Davery's younger sister" (chunk 0037). "a note from Gavir": the note is signed "Hat Rat" (chunk 0057).

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `31736:chunk:0036`: The second woman was dark-haired and slender. She wore leather boots  and tight brown breeches. She was bare from the waist up and her  breasts were young and full. A jewelled clip fastened a scarlet cape  at her neck. Her lips were a disconcertingly vivid red, apparently an  artificial color. She kissed Hoppy Davery on the forehead, leaving red  blotches on his pink dome. He wiped his forehead and looked at his  hand.
- `31736:chunk:0037`: "Do you have to wear that barbaric face-paint?" Hoppy turned sad eyes  on Gavir and Malcomb. "Gentlemen, my mother, Sylvie Davery."    A Senile Delinquent! thought Gavir. She looked like Davery's younger  sister. Malcomb stared at her apprehensively, and Gavir wondered if  she were somehow going to attack them.    She looked at Gavir. "Mmm.
- `31736:chunk:0049`: Hoppy Davery said, "Sylvie, I don't think this is wise."    Sylvie uttered a short, sharp obscenity, linked arms with Gavir, and  strolled out.    "You screwball Senile Delinquent," Spurling yelled after Sylvie, "you  oughtta be locked up!" Lucifer Grotto was in that same quarter in which Gavir had been  attacked.
- `31736:chunk:0050`: Sylvie told him it was the hangout for wealthier New York  Century-Plussers. Gavir told her about the attack, and she laughed.  "It won't happen again. You're a hero to the Senile Delinquents now.  By the way, the big fellow with the broad-brimmed hat, he's one of the  most prominent Senile Delinquents of our day.
- `31736:chunk:0052`: Gavir hung back, but  Sylvie inserted a tiny gold pitchfork into a small aperture in the  glowing, rippling surface. The flames swept aside, revealing a  doorway. A bearded man in black tights escorted them through a  luridly-lit bar to a private room. When they were alone, Sylvie  dropped her cape to the floor, sat on the edge of a huge, pink divan,  and smiled at Gavir.
- `31736:chunk:0054`: He said, "Sylvie, why—well, why are you the way  you are? Why—and how—have you broken away from Ethical  Conditioning?"    Sylvie frowned. She spoke a few words into the air, ordering drinks.  She said, "I didn't do it deliberately. When I reached the age of  about a hundred it stopped working for me. I suddenly wanted to do  what I wanted to do.
- `31736:chunk:0055`: And then I found out that I didn't know what  I wanted to do. It was Ethical Conditioning or nothing, so I picked  nothing. And here I am, chasing nothing."    "How do you chase nothing?"    She set fire to a white tube. "This, for instance. They used to do it  before they found out it caused cancer. Now there's no more cancer,  but even if there were, I'd still smoke.
- `31736:chunk:0056`: That's the attitude I have.  You try things. You live in the past, if you're inclined, adopt the  costumes and manners of some more colorful time. You try ridiculous  things, disgusting things, vicious things. You know they're all  nothing, but you have to do something, so you go on doing nothing,  elaborately and violently."    A tray of drinks rose through the floor. Sylvie frowned as she noticed  a folded paper tucked between the glasses.
- `31736:chunk:0057`: She picked it up and read  it, chuckled, and read it again, aloud.    "Sir: I beg you to forgive the presumption of my recent attack on  you. Since then you have captured my imagination. I now hold you to be  the noblest savage of them all. Henceforward please consider me, Your  obedient servant, Hat Rat."    "You've impressed him," said Sylvie. "But you impress me even more.  Come here."

</details>

## 10. `52855:summary:l2:0002` (level 2)

**Summary:** Clyde Dan uses his time machine for Blote's plan to build on Earth. Meanwhile, Dan works undercover at a vault storing Harriman paintings, secretly hired by Kelly. He encounters a malfunctioning carrier containing a mysterious figure. Dan later assists Snithian, an Inter-dimensional Monitor Service agent, in protecting his paintings, revealing his true identity as Dan Slane.

**Verdict:** Correct, type -. No statement contradicts or goes beyond its first-level summaries.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `52855:summary:l1:0008`: Clyde Dan is approached by Blote, a Vegan trader, offering to use Dan’s time machine for trade. Blote plans to establish a sales center and manufacturing complex on Earth using Dan’s device. Initially hesitant, Dan agrees to accompany Blote, who provides fuel cells and directs the machine towards a five-story building.
- `52855:summary:l1:0009`: Snithian, a portly, eagle-eyed man, dismisses Dan's suggestion of additional guards in the vault where Harriman paintings are stored. Dan reveals he plans to infiltrate the vault secretly, offering to work cheaply. After initial resistance, Kelly agrees to employ Dan if he passes background checks. Dan begins his undercover operation, observing the vault's security while maintaining secrecy.
- `52855:summary:l1:0010`: Dan accidentally entered a carrier belonging to Blote, a criminal. After escaping, he discovers the carrier has malfunctioned, revealing a hidden figure in a white uniform. Panicked, Dan must decide whether to activate the carrier again or find a safer location, unaware the mysterious figure may pose a threat.
- `52855:summary:l1:0011`: Dan struggled with speech for his audience, eventually settling on "Welcome to the Twentieth Century" instead of "Greeting, visitors from the Future." He activated a time machine, finding it crude but functional. A girl appeared, offering him a job running the machine. Initially confused, she revealed her ignorance of time travel technology. Dan agreed to provide her with a working time machine in exchange for a deal.
- `52855:summary:l1:0012`: Dan approaches Mr. Snithian, offering assistance. Initially suspicious, Snithian reveals he needs help safeguarding his paintings. Dan identifies himself as Dan Slane, though Snithian misinterprets this as a reference to Vorplischers. Snithian introduces himself as Dzhackoon, an Inter-dimensional Monitor Service agent. They discuss Snithian’s painting collection and Snithian mentions a siren sighting, which Dzhackoon confirms was his.

</details>

## 11. `61285:summary:l1:0015` (level 1)

**Summary:** Retief and Georges prepare for a diplomatic mission amidst a sunset over a lake. Georges challenges Retief's use of muscle, while the Chef d'Regime offers to join. They ride through fields to an oasis, where Retief tests Georges' knowledge of historical precedents. Georges reacts angrily, revealing his frustration, leading Retief to caution about blending flattery and insults.

**Verdict:** Wrong, type Relation. "Retief tests Georges' knowledge of historical precedents". In the source (chunk 0075) Retief says this to Stanley: "I see you're quite a student of history, Stanley".

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `61285:chunk:0017`: He accepted a tall glass from a  white-jacketed waiter and regarded the flamboyant Flamme sunset, a  gorgeous blaze of vermillion and purple that reflected from a still  lake, tinged the broad lawn with color, silhouetted tall poplars among  flower beds.    "You've done great things here in sixty years, Georges," said Retief.
- `61285:chunk:0028`: "Strong-arm lads, eh? What have you got in mind, Retief?"    "A little muscle in the background is an old diplomatic custom," Retief  said.    The Chef d'Regime stubbed out his cigar thoughtfully. "I used to be a  pretty fair elbow-wrestler myself," he said. "Suppose I go along...?"
- `61285:chunk:0035`: Side by side they rode, through the brown-golden  grain, cutting three narrow swaths that ran in a straight sweep from  the ridge to the air-car where Retief and the Chef d'Regime hovered,  waiting.    Georges scrambled for the side of the car. "Just wait 'til I get my  hands on him!"    Retief pulled him back. "Sit tight and look pleased, Georges. Never  give the opposition a hint of your true feelings.
- `61285:chunk:0046`: "From the  expression on the whiskery one's face, we're in for trouble. What was  he saying?"    "Just a routine exchange of bluffs," Retief said. "Now when we get  there, remember to make your flattery sound like insults and your  insults sound like flattery, and you'll be all right."    "These birds are armed. And they don't like strangers," Georges said.
- `61285:chunk:0047`: "Maybe I should have boned up on their habits before I joined this  expedition."    "Just stick to the plan," Retief said. "And remember: a handful of luck  is better than a camel-load of learning." The air car followed the escort down a long slope to a dry river bed  and across it, through a barren stretch of shifting sand to a green  oasis set with canopies.
- `61285:chunk:0075`: "I see you're quite a student of history, Stanley," Retief said. "I  wonder if you recall the eventual fate of most of the would-be empire  nibblers of the past?"    "Ah, but they grew incautious. They went too far, too fast."    "The confounded impudence," Georges rasped. "Tells us to our face what  he has in mind!"

</details>

## 12. `61285:summary:l1:0014` (level 1)

**Summary:** Retief diplomatically engages with Aga Kagan's leader, using wit and biblical references to defuse tension. Despite threats, Retief maintains composure, dismissing the leader's insults and asserting their right to visit the Aga Kagan. The exchange escalates into a playful yet confrontational dialogue, ending with Retief suggesting they should proceed to see the Aga Kagan.

**Verdict:** Wrong, type Relation. "using wit and biblical references to defuse tension". In the source Retief's proverbs provoke the leader: "Enough of your insolence!", "You mock me, pale one", and "The bearded man's face grew purple" (chunks 0041 to 0043). The summary reverses the effect of what Retief says.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `61285:chunk:0037`: He  drew at it, puffed out a cloud of smoke and glanced casually at the  trio of Aga Kagan cavaliers.    "Peace be with you," he intoned in accent-free Kagan. "May your shadows  never grow less." The leader of the three, a hawk-faced man with a heavy beard,  unlimbered his rifle. He fingered it, frowning ferociously.    "Have no fear," Retief said, smiling graciously.
- `61285:chunk:0040`: "To praise a man for what he does not possess is to make him appear  foolish," Retief said. "These are the lands of the Boyars. But enough  of these pleasantries. We seek audience with your ruler."    "You may address me as 'Exalted One'," the leader said. "Now dismount  from that steed of Shaitan."
- `61285:chunk:0041`: "It is written, if you need anything from a dog, call him 'sir',"  Retief said. "I must decline to impute canine ancestry to a guest. Now  you may conduct us to your headquarters."    "Enough of your insolence!" The bearded man cocked his rifle. "I could  blow your heads off!"    "The hen has feathers, but it does not fly," Retief said. "We have  asked for escort.
- `61285:chunk:0042`: A slave must be beaten with a stick; for a free man,  a hint is enough."    "You mock me, pale one. I warn you—"    "Only love makes me weep," Retief said. "I laugh at hatred."    "Get out of the car!"    Retief puffed at his cigar, eyeing the Aga Kagan cheerfully. The youth  in the rear moved forward, teeth bared.
- `61285:chunk:0043`: "Never give in to the fool, lest he say, 'He fears me,'" Retief said.    "I cannot restrain my men in the face of your insults," the bearded Aga  Kagan roared. "These hens of mine have feathers—and talons as well!"    "When God would destroy an ant, he gives him wings," Retief said.  "Distress in misfortune is another misfortune."    The bearded man's face grew purple.
- `61285:chunk:0044`: Retief dribbled the ash from his cigar over the side of the car.    "Now I think we'd better be getting on," he said briskly. "I've enjoyed  our chat, but we do have business to attend to."    The bearded leader laughed shortly. "Does the condemned man beg for the  axe?" he enquired rhetorically. "You shall visit the Aga Kaga, then.  Move on!
- `61285:chunk:0055`: For  example, 'A Bedouin is only cheated once.'"    "We have no such intentions, Excellency," Retief said. "Is it not  written, 'Have no faith in the Prince whose minister cheats you'?"    "I've had some unhappy experiences with strangers," the Aga Kaga said.  "It is written in the sands that all strangers are kin. Still, he who  visits rarely is a welcome guest. Be seated." III

</details>

## 13. `51395:summary:l1:0008` (level 1)

**Summary:** Niobians have aquatic origins with seal-like nostrils, large eyes for binocular vision, and sharp teeth indicative of a carnivorous diet. Intelligent but technologically primitive, they are excellent swimmers but live on land. Lanceford finds their tastes varied, including revolting to him. Their living quarters are basic, yet comfortable. Despite their rudimentary technology, they offer a meal politely, emphasizing the importance of courtesy. Lanceford, uncomfortable with the meal, feels compelled to accept due to cultural norms.

**Verdict:** Wrong, type Qualifier. "sharp teeth indicative of a carnivorous diet". The source (chunk 0015) says the teeth "indicated a carnivorous ancestry. But the modern Niobians ... ate anything".

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `51395:chunk:0015`: Slitlike nostrils, equipped with sphincter  muscles like those of a terrestrial seal, argued an originally aquatic  environment, and the large intelligent eyes set forward in the skull to  give binocular vision, together with the sharp white carnassial teeth  and pointed canines, indicated a carnivorous ancestry. But the modern  Niobians, although excellent swimmers, were land dwellers and ate  anything.
- `51395:chunk:0016`: Lanceford couldn't repress an involuntary shudder at some of the  things they apparently enjoyed. Tastes differed—enormously so between  Earthmen and Niobians.    There was no doubt that the native was intelligent, yet he, like the  rest of his race, was a technological moron. It was strange that a race  which had a well-developed philosophy and an amazing comprehension of  semantics could be so backward in mechanics.
- `51395:chunk:0025`: The natives, he  thought wryly, must be born with no sense of smell, otherwise they'd  perish from sheer propinquity. One could never honestly say that  familiarity with the odor of a Niobian bred contempt—nausea was the  right word.    The interior was typical, a dark rectangle of windowless limestone  walls enclosing a packed-dirt floor and lined with a single deck of  wooden sleeping platforms.
- `51395:chunk:0031`: In some ways,  Lanceford reflected, native customs had undeniable merit.    Presently Kron rose from his place beside the fire and pointed out two  empty sleeping platforms where they would spend the night. Lanceford  chose one and sank wearily to its resilient surface. Despite its crude  construction, a Niobian sleeping platform was comfortable. He removed  his pack, pulled off his mud-encrusted boots and lay back with a grunt  of relaxation.
- `51395:chunk:0032`: After a day like this, it was good to get off his feet.  Weariness flowed over him.    He awoke to the gentle pressure of Kron's hand squeezing his own. "The  food is cooked," the Niobian said, "and you are welcomed to share it."    Lanceford nodded, his stomach crawling with unpleasant anticipation.  A native meal was something he would prefer to avoid.
- `51395:chunk:0034`: That would be discourteous  and offensive, and one simply didn't offend the natives. The BEE was  explicit about that. Courtesy was a watchword on Niobe.    He took a place by the fire, watching with concealed distaste as one  of the hunters reached into the boiling vat beside the firepit with a  pair of wooden tongs and drew forth the native conception of a hors  d'oeuvre.

</details>

## 14. `52845:summary:l1:0013` (level 1)

**Summary:** Sabrina York's presence is hinted at by an open door and a kitchen named Sabrina York. Blake follows her footprints leading to a Martian waterway and a campus, deducing she's hiding mentally. He finds her handkerchief with initials SB, realizing she's in his mind. Unwilling to confront her, he leaves, noting her footprints indicate she entered and exited via the same gate. His attraction to the location has turned to revulsion.

**Verdict:** Wrong, type Invented. "Unwilling to confront her, he leaves". The source (chunk 0075) says her footprints show she "had left by the same route, so there was no reason for Blake to linger".

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `52845:chunk:0027`: The house was flanked on one side by a section of a New Earth spaceport  and on the other by an excerpt of an Ex-earth city-block. Behind it  flowed a brief blue stretch of Martian waterway.    Sabrina's footsteps led up to the front door, and the door itself was  ajar. Perhaps she was still inside. Perhaps she was watching him even  now through one of the remembered windows.
- `52845:chunk:0033`: No, he had made no  mistake: the first word was "Sabrina", and the second was "York".    He stepped back. Odd that a kitchen range should have the same name as  his quarry. But perhaps not unduly so. Giving appliances human names  had been common practice for centuries. Even a name like "Sabrina  York", while certainly not run-of-the-mill, was bound to be duplicated  in real life.
- `52845:chunk:0034`: Nevertheless a feeling of uneasiness accompanied him when  he left the kitchen and climbed the stairs to the second floor.    He went through each room systematically, but saw no sign of Sabrina  York.
- `52845:chunk:0038`: He picked up Sabrina's trail  in the back yard and followed it down to the Martian waterway and  thence along the bank to where the waterway ended and a campus began.  Not the campus of the university which he had visited two days ago to  attend his protegee's graduation.
- `52845:chunk:0066`: He had suspected the truth immediately, and when he had seen the  woman's handkerchief with the initials "SB" embroidered on it lying  by one of the filing cabinets he had known definitely that his quarry  was hiding out in his mind. Retiring to his bachelor quarters, he had  entered at the same place-time and set off in pursuit.    Her only advantage lost, Sabrina York was now at his mercy.
- `52845:chunk:0075`: Sabrina York must have been attracted to the place, for her footprints  showed that she had turned in at the gate, walked up the little path  and let herself in the door.    They also showed that she had left by the same route, so there was no  reason for Blake to linger. As a matter of fact, the fascination that  had brought the place into being had been replaced by an illogical  repugnance.

</details>

## 15. `51650:summary:l2:0000` (level 2)

**Summary:** Peter Matheny, a university professor, navigates a church setting and then a disorienting encounter with Sastro, a Martian recruiter. Initially uncomfortable, he agrees to be a confidence man, accepting surveillance and eventually gambling in a Martian casino. Later, he faces harsh living conditions on Mars, where gambling is illegal, leading him to suggest a lottery to Martian settlers. His experiences highlight the challenges of integrating into Earth's sophisticated yet restrictive society.

**Verdict:** Wrong, type Qualifier. "harsh living conditions on Mars, where gambling is illegal". The source (l1:0012) says "Gambling is illegal on Earth". It also calls Sastro "a Martian recruiter", while l1:0007 makes Matheny the recruiter.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `51650:summary:l1:0001`: Matheny, confused and uncomfortable, navigates a church setting where he realizes he needs to leave. He encounters Peri, who seems disheveled, and a stern lady. After a brief exchange, he decides to leave, only to be offered a drink and a new identity. Feeling out of place, he agrees to stay for a night but insists on privacy. Upon checking into a hotel, he learns he must remain under surveillance. Despite initial discomfort, he accepts the offer, feeling a mix of confusion and resignation.
- `51650:summary:l1:0006`: Peter Matheny meets Sastro, a Martian, who asks him to be a confidence man. Sastro reveals he has contacts but isn't the type. Matheny, intrigued, agrees despite reservations, learning he should take chances. Sastro mentions a female contact, sparking Matheny's curiosity.
- `51650:summary:l1:0007`: Peter Matheny, a university professor, attempts to enter Earth with a five-year visa from his home planet. Despite being a recruiter, he is questioned by an official who suspects his true intentions. Matheny explains he seeks an advisor for recruiting purposes but is met with skepticism. He realizes the embassy’s limited influence and considers breaking the law, hinting at the secretive nature of Earth’s advanced technology and organizations like the Red Ankh.
- `51650:summary:l1:0009`: A Martian outsider among Earthly sophisticates finds himself in trouble. Dismissive glances from outdated attire contrast with Matheny's discomfort at the neon-lit spaceport. He considers sitting down but is deterred by the weight of his luggage. Desperate for help, he offers his services to terminate someone, though he declines involvement.
- `51650:summary:l1:0010`: Astronaut Matheny visits a Martian casino after years away. Initially homesick, he finds the environment alien and overwhelming. After struggling with the games, he wins at craps, only to realize he forgot his chips. Embarrassed, he struggles to communicate, feeling out of place despite the advanced technology.
- `51650:summary:l1:0012`: Martian settlers face harsh living conditions and limited resources. Gambling is illegal on Earth, hindering their attempts to establish casinos. Despite producing alcohol locally, it fetches high prices on Earth due to transportation costs. Matheny explains that while they offer lucrative investments, few Earth entities are interested due to Mars' lack of unique assets. They struggle with anti-gambling laws and low profits from stamp sales. Matheny suggests setting up a lottery, but Earth's anti-gambling laws prevent this. Martian settlers feel exploited by Earth corporations and lack the means to compete economically.

</details>

## 16. `52855:summary:l1:0006` (level 1)

**Summary:** Kelly, a cop, disrupted Manny and Fiorello's successful peanut business. The narrator declines Kelly's offer, unaware that the loss of these two men will affect their criminal operation negatively. Kelly hints at a potential comeback for the group, though the narrator remains skeptical.

**Verdict:** Wrong, type Relation. "The narrator declines Kelly's offer" and "Kelly hints at a potential comeback". In the source (chunk 0051) Dan declines the Vorplischer's offer, and the Vorplischer says "we may yet recoup the situation".

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `52855:chunk:0045`: "What happened to Manny and Fiorello?"    "They—I—There was this cop. Kelly—"    "Oh-oh." The brown eyes blinked deliberately. The many-fingered hands  closed the peanut carton and tucked it into a drawer.    "Well, it was a sweet racket while it lasted," the basso voice said. "A  pity to terminate so happy an enterprise. Still...." A noise like an  amplified Bronx cheer issued from the wide mouth.
- `52855:chunk:0051`: "No, thanks."    "If you don't mind, I believe I'll have a Big Orange." The Vorplischer  swiveled to a small refrigerator, removed an immense bottle fitted with  a nipple and turned back to Dan. "Now, I got a proposition which may be  of some interest to you. The loss of Manny and Fiorello is a serious  blow, but we may yet recoup the situation.
- `52855:chunk:0077`: The word is imprecise, of course, but it's the best our  language coder can do, using the Anglic vocabulary."    "What do you want with me?"

</details>

## 17. `63812:summary:l1:0002` (level 1)

**Summary:** Captain Fogarty confronts Mrs. Perkins about signing a contract. She explains her name change due to her late husband. Ignoring her, he orders her to leave. Mrs. Perkins enters Darling Toujours' suite, admiring the decor. When confronted, she mocks the room and Darling, leading to her being ejected. Later, she sits in the lounge unnoticed, comparing herself to guest Agatha.

**Verdict:** Wrong, type Relation. "she mocks the room and Darling": she stares "with avid pleasure" (chunk 0016). "comparing herself to guest Agatha": she tells Darling "you remind me ... of my grandniece, Agatha" (chunk 0031).

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `63812:chunk:0012`: The Captain took command. "Now, look here, Madam," he sputtered. "What  is it you want?"    "I really wanted to see you, Captain," she told him, her battered old  shoes bringing her fully into the room with little mincing steps. "The  Purser says I have to sign a contract of some kind with you, and I  wanted to know how to write my name. I'm Mrs. Omar K.
- `63812:chunk:0013`: Perkins, but you  see, I'm really Mrs. Matilda Perkins because my Omar died a few years  ago. But I haven't signed my name very much since then and I'm not at  all sure of which is legal." She put one bird-like little hand to  her throat and clasped the cameo there almost as if it could give her  support. She looked so small and so frail that Fogarty forgave her the  intrusion.
- `63812:chunk:0015`: Captain Fogarty gave her his hardened stare of the type which  withered most people where they stood. Mrs. Perkins just smiled sweetly  at him.    His rage getting out of hand, he finally blurted, "And now, Mrs.  Perkins, I think you'd better be getting back to your quarters. As you  know, this is a private lounge for the first class passengers."    Mrs. Perkins continued to smile at him. "Yes, I know.
- `63812:chunk:0016`: It's lovely,  isn't it? I'll just go out this way." And before anyone could stop her,  she had moved to the door to Darling Toujours' suite and had opened it,  stepping inside.    "That's my room, not the door out," Darling said loudly.    "So I see," said Mrs. Perkins, staring at the opulent furnishings  with avid pleasure.
- `63812:chunk:0017`: "It's such a pretty thing, all done up with  mother-of-pearl like that, isn't it? And what a pretty lace nightie  lying on the bed." Mrs. Perkins picked up the sheer, gossamer garment  to examine it. "You do wear something under it, don't you?"    Darling screeched and darted for the door. She snatched the nightie  away from Mrs.
- `63812:chunk:0018`: Perkins and rudely propelled the older woman out the  door, closing it behind her. "Captain, this woman must GO!"    "I was just leaving, Miss Toujours. I hope you and your son have a very  happy voyage. Good day, Captain Fogarty," she called over her shoulder  as she exited. Carlton E. Carlton's shrill laughter followed her down  the companionway. Mrs.
- `63812:chunk:0019`: Perkins had been lying in her berth reading for less than an hour  when the knock sounded at her door. She would have preferred to sit up  and read, but her cabin was so small that there was no room for any  other furniture besides the bed.    "Come in," she called in a small voice.    Johnny Weaver, steward for the cheaper cabins, poked his youthful,  freckled face through the door. "Howdy, Mrs. Perkins.
- `63812:chunk:0028`: Carlton, were  seated there, Miss Toujours having the place of honor to the Captain's  right.    Grandma watched them as they finished up their food and then she moved  from her little table over to one of the very comfortable sofas in the  main lounge. In reality she wasn't supposed to be sitting there, but  she hoped that she could get away with it.
- `63812:chunk:0031`: "I hope you don't mind, Toujours, but you know, you remind me a great  deal of my grandniece, Agatha. She was undoubtedly the most lovely  child I've ever seen."    "Why, thank you, Mrs. Perkins," Darling purred, starting to preen just  a bit. Anything could be forgiven someone who complimented her.

</details>

## 18. `51650:summary:l1:0004` (level 1)

**Summary:** Gus Doran, impressed by Peri’s electrical abilities, offers her an unusual date: a Martian with no political connections, described as a “yokel” with $100 million in untraceable funds. Peri, skeptical, agrees to meet him for a night out despite her reservations. Doran hints that the Martian’s lack of background makes him a valuable asset for her.

**Verdict:** Wrong, type Invented. "Peri, skeptical, agrees to meet him" and "a Martian with no political connections": neither appears in chunks 0003 to 0006.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `51650:chunk:0003`: It's you."    Gus Doran's prawnlike eyes popped at her. "Holy Success," he whispered  in awe. "You sure the wires can carry that much voltage?" "Well, hurry up with whatever it is," snapped Peri. "I got a date  tonight."    "I'll say you do! With a Martian!" Peri narrowed her silver-blue gaze and looked icily at him. "You must  have heard wrong, Gus.
- `51650:chunk:0004`: He's the heir apparent of Indonesia, Inc.,  that's who, and if you called up to ask for a piece of him, you can  just blank right out again. I saw him first!"    Doran's thin sharp face grinned. "You break that date, Peri. Put it off  or something. I got this Martian for you, see?"    "So? Since when has all Mars had as much spending money as one big-time  marijuana rancher?
- `51650:chunk:0005`: Not to mention the heir ap—"    "Sure, sure. But how much are those boys going to spend on any girl,  even a high-level type like you? Listen, I need you just for tonight,  see? This Martian is strictly from gone. He is here on official  business, but he is a yokel and I do mean hayseed. Like he asked me  what the Christmas decorations in all the stores were!
- `51650:chunk:0006`: And here is the  solar nexus of it, Peri, kid."    Doran leaned forward as if to climb out of the screen. "He has got a  hundred million dollars expense money, and they are not going to audit  his accounts at home. One hundred million good green certificates,  legal tender anywhere in the United Protectorates. And he has about  as much backbone as a piece of steak alga.

</details>

## 19. `61285:summary:l2:0003` (level 2)

**Summary:** Retief delays signing documents citing diplomatic caution, criticized by his team. He offers to personally deliver a note, risking potential risks. Sternwheeler reluctantly agrees to a protest note. Retief plans a peaceful delegation, hinting at conflict. Meanwhile, bureaucratic issues delay action. Retief seeks Corps support for Boyars, facing threats of retaliation and potential conflict over outdated policies. Corps avoids inflammatory actions, risking tension without Boyar accommodation.

**Verdict:** Correct, type -. No statement contradicts or goes beyond its first-level summaries.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `61285:summary:l1:0001`: Retief delays signing a document, citing diplomatic processes. His team criticizes his caution, suggesting he act decisively. Retief argues for patience, noting the Note has not been delivered. He offers to personally deliver it, despite skepticism about its effectiveness and potential risks.
- `61285:summary:l1:0002`: Under-Secretary Sternwheeler doubts the necessity of Mr. Retief's absence, suggesting usual procedures. Retief explains he suffered writer's cramp. Sternwheeler reluctantly agrees to a protest note. Magnan, annoyed, offers to draft one, considering whether to view aggression or violate technicalities. Retief declines, stating he already has a draft. At Government House, Retief plans a peaceful delegation, hinting at potential conflict. Meanwhile, an air-car flies over potholed roads near the capital, symbolizing bureaucratic distance from reality.
- `61285:summary:l1:0003`: Under-Secretary Retief insists on personal confirmation of his point, while Deputy Magnan explains overwhelming reports due to fiscal year-end. Retief sarcastically suggests a military intervention, which is rejected by the Under-Secretary, who warns against provoking the Corps Diplomatique, fearing backlash and labeling any resistance as aggression.
- `61285:summary:l1:0016`: Retief seeks Corps support for Boyars on Flamme, now settled with 60-year-old settlers and armed detachments. Under-Secretary warns of outdated policies, but Retief insists on concrete proof. Boyars threaten retaliation if not backed, citing Corps sabotage of oyster beds and vigilante preparations. Corps policy avoids inflammatory actions, leading to potential conflict without Boyar accommodation.

</details>

## 20. `61285:summary:l1:0008` (level 1)

**Summary:** The Chef d'Regime warns against Aga Kaga practices, including their harsh treatment of goats. Retief insists on delivering provisions despite the threat. Georges criticizes the Aga Kaga for laziness and dependence on women, leading to conflict when he directly challenges their authority.

**Verdict:** Correct (borderline), type -. "Retief insists on delivering provisions" where the source says "the mail must go through" (chunk 0027). Counted as correct.

**Your check:** agree / disagree

<details><summary>Source text</summary>

- `61285:chunk:0027`: "I could use a couple  of escorts—preferably strong-arm lads."    The Chef d'Regime frowned, blew out a cloud of smoke. "I wasn't kidding  about these Aga Kagans," he said. "I hear they have some nasty habits.  I don't want to see you operated on with the same knives they use to  skin out the goats."    "I'd be against that myself. Still, the mail must go through."
- `61285:chunk:0039`: "Begone, interlopers," he said. "You disturb the goats."    "Provision is not taken to the houses of the generous," Retief said.  "May the creatures dine well ere they move on."    "Hah! The goats of the Aga Kaga graze on the lands of the Aga Kaga."  The leader edged his horse close, eyed Retief fiercely. "We welcome no  intruders on our lands."
- `61285:chunk:0066`: "But  not quite good enough to cover the odor of goats."    The Aga Kaga snorted. "I thought the goats were overdoing it a bit  myself," he said. "Still, the graybeards insisted. And I need their  support."    "Also," Georges said distinctly, "I think you're soft. You lie around  letting women wait on you, while your betters are out doing an honest  day's work."
- `61285:chunk:0082`: Georges blurted, standing. "We don't need any  lessons from goat-herding land-thieves!"    The Aga Kaga's face darkened. "You dare to speak thus to me, pig of a  muck-grubber!"

</details>
