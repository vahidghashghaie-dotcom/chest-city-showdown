# City Gun Battle

A first-person 3D cartoon shooter that runs in your web browser. Explore a colourful city — walk inside furnished buildings and climb the towers — and the jungle around it, home to elephants, tigers, monkeys and parrots.

Start with a pistol, hunt the glowing chests in the streets, inside buildings and out in the jungle to unlock stronger guns, and battle the AI crew roaming the streets in waves.

**Weapon ladder:** Pistol → Ninja Star (pierces 2 enemies) → Shotgun → Rifle → Sword → Minigun → Ultra Magic Sword (also fires a magic wave) → Bazooka → Rocket Launcher (fires 3 homing rockets)

**Chests:** chests are random: the next, stronger weapon (Pistol → Ninja Star → Shotgun → Rifle → Sword → Minigun → Ultra Magic Sword → Bazooka → Rocket Launcher), money, or stuff you can sell. Once you have every weapon, chests give money, stuff, or ammo and health.

**Jungle animals:** elephants, tigers, monkeys and parrots roam the jungle. Leave them alone and they're harmless — but hurt one and it gets angry and attacks you (parrots dive-bomb). Each one you beat is worth 50 points, and new animals wander in later.

**Biomes:** the city sits in the middle of four areas.
- **Desert (east):** sand, dunes, cacti, an oasis with palm trees, and one Egyptian pyramid at the end of the east road. Walk in through the entrance tunnel to a painted tomb with torches, statues and a golden coffin, where four Egyptian people live. Desert bandits roam outside.
- **Suburbs (west):** streets of houses with gardens, full of innocent townspeople; a bandit only shows up now and then. Every house has a doorway and a furnished room, and each townsperson has a home they walk in and out of. Walk into someone's house and you're WANTED: an officer is sent to arrest you and take you to jail.
- **Jungle (north and south):** animals, poachers, a couple of bandits, the police station and the theme park — where townspeople ride the rides.

**AI people:** fighters (red headbands) attack you, and each wave is made of them. Townspeople (no gun) just stroll around and run away if attacked. Poachers (brown hat, rifle) hunt jungle animals and only fight you if you attack them first.

**Police and jail:** officers patrol the city, and there's a police station with a jail north of the city (follow the middle street's trail).
- Whoever shoots first is the troublemaker. If an AI enemy shoots you first, fighting back is fine and the police arrest that enemy and lock them in jail. If you shoot an enemy before it has shot at you, you become WANTED.
- Hurting an animal or an officer also makes you WANTED. Wanted, the police chase you with stun shots; if they catch you (or the stun shots wear you down) you're BUSTED and spend a short time in the jail cell.
- Killing an animal is worse: the police come with real guns that can knock you out.
- Some AI enemies are poachers who shoot the jungle animals — the police arrest them too.
- Stay out of trouble for about 25–30 seconds and the police let you go.

**Theme park:** follow the trail south from the middle of the city to the THEME PARK arch. Walk up to a ride's gate and right-click (or press R, or tap RIDE) to ride the Roller Coaster, Ferris Wheel, Merry-Go-Round or Drop Tower. Move the mouse to look around; right-click to get off early.

**Relax indoors:** look at a chair, sofa or bed and right-click (or press R) to sit down; right-click a bookshelf to pick one of five books and read it (the game pauses while you read); right-click a TV to switch it on and watch — click to flip between Cartoons, City News, Jungle Life and Chest TV. Move or right-click again to get up.

**Cars:** walk up to any car and press F (or tap DRIVE) to get in. W/S to drive, A/D to steer, Space to brake, F to get out. Run enemies over for big damage.

**Buildings:** one-storey shops have a single room; towers have every floor open, connected by ramps, with windows you can shoot from.

## Play

Open `index.html` in a browser, or use the GitHub Pages link once Pages is turned on.

## Controls

| | Computer | Phone / tablet |
|---|---|---|
| Move | WASD (Shift to run) | Left thumb |
| Look | Mouse (click the game first) | Drag on the right side |
| Shoot | Click | FIRE button |
| Jump | Space | JUMP button |
| Switch weapons | 1–9, mouse wheel, Q / E | Tap a weapon slot |
| Pause | Esc, or the Pause button | Pause button |
| Restart game | "Restart game" on the start screen, under your score, or in the pause menu (click twice to confirm) | same |
| Sound | M | — |

Headshots do double damage.

## Saving

Progress (wave, score, guns, ammo, health, position) saves automatically every 10 seconds, at each new wave, and when you leave the page. There's also a **Save game** button. Saves are kept in your browser on that device; getting knocked out clears the save.

## Built with

[three.js](https://threejs.org/) r128, loaded from cdnjs. Everything else is in the single `index.html` file.

## Cinema
North of the city (follow the trail north from the top of the city, east of the police station) there's a **CINEMA**. Walk inside, aim at the ticket booth and right-click to pick a movie. You can sit in the red seats too. While a movie plays: Space = pause, ← / → = skip 30 seconds, Esc = leave.

Now showing (all original movies):
- **The Marshmallow Monster** (3 min): a fluffy made-up monster looking for a friend
- **Captain Comet** (5 min): superhero action against the Thunder Robot
- **Brick Builders** (7 min): building castles, bridges and a block rocket
- **Terragon: Mountain Titan** (8 min): a giant stone-and-crystal titan battles the storm-bird Skyreaver
- **Kraktopus Attacks!** (10 min): a giant sea monster searches the city for her lost baby

## Games console
Every suburb house has a TV with a NOVA games console (the black box with a glowing blue stripe) on the floor beside it. Go inside, aim at the console and right-click to turn it on (careful: going into someone's house still brings the police!). Three original games:
- **Turbo Dash**: change lanes with left/right, dodge the traffic, grab coins
- **Star Blaster**: move left/right to shoot down waves of aliens (hold Space to fire faster)
- **Jumpy Joe**: Space to jump, press twice to double-jump over spikes, boxes and birds

Controls: arrow keys or WASD, Space/Enter = A, Backspace = back to the game list, Esc = turn off. Touch screens get on-screen buttons. Best scores are saved.

## Swimming, aquarium and the secret tomb
- **Swimming:** a river runs across the desert, the oasis has water, and there's a SWIMMING POOL north of the city (follow the trail at the north-east). Look at the water and right-click to jump in. WASD to swim, Shift to swim faster, right-click to climb out. You can also sit on the pool loungers.
- **People at the pool:** when you're near the pool, townspeople (and sometimes a fighter or bandit) come for a swim, then climb out and leave. Bad guys don't shoot while they're swimming, but watch out when they get out! If a friend is following you and you jump in, they jump in with you.
- **Animals at the water:** every now and then an elephant, tiger or monkey wanders over to the pool, river or oasis for a drink, and often climbs in for a swim.
- **Aquarium:** north of the city (north-west trail). Walk in to see a coral reef with tropical fish, a shark tank, jellyfish and an octopus, and sea turtles with a stingray.
- **Secret tomb:** inside the pyramid's treasure room there's a trapdoor. Right-click it to hide in a secret tomb where the police can't see you. But the police come to check the tomb at random times, and never more than 3 minutes apart. If you're wanted when they find you, you go to jail!

## Money, shops and pets
- **Money ($):** you start with $25. Earn more from chests, knocking people out, selling stuff, and stealing from the money jar in each house (stealing is a crime, so the police will come!).
- **Your bag:** items from chests and houses (toy robots, gems, gold watches...) go in your bag. Aim at an innocent townsperson and right-click to sell them something. Each person buys one thing and pays their own price.
- **Theme park food:** the three stalls are SNACKS, SWEETS and DRINKS. Right-click a stall to buy food that restores health.
- **Pet shop:** north-west of the city. Buy a dog, cat, bunny or turtle at the counter. Your pet follows you, stays close, and you can right-click it to pet it. If you have a dog, it jumps into the pool (or river or oasis) after you and swims along with you.

## More animals
Bears, pandas and rhinos now live in the jungle. Bears attack you if you get close, and some rhinos (the darker ones with angry red eyebrows) charge at you, but they never leave the jungle. Fighting back against an animal that attacked you first is self-defence, not a crime.

## Diving board
At the pool, aim at the diving board and right-click: you walk out, bounce, and dive into the pool.

## Lamps
Aim at any lamp in a building or house and right-click to turn it off or on. Lamps that are on glow softly when you're nearby.

## Invitations
In the suburbs, a friendly neighbour sometimes walks up to invite you over (look for the green diamond above their head). Right-click them to accept, then follow the green arrow to their house. Visiting a house you were invited to is not a crime, so the police won't come. The invitation lasts 3 minutes, and ends when you leave the house.

## Chat
Look at anyone (townspeople, neighbours, police officers, even fighters) and right-click them, or press **T**, to chat. (If you have stuff in your bag, right-click a townsperson to sell instead, and use T to chat.) Type a message and press Enter; Esc says bye. People answer from built-in replies. Ask a neighbour if you can come to their house: if they say yes, you're invited (follow the green arrow) and the police won't come. Ask someone to come with you ("can you go to the pool with me?", "follow me") and if they say yes they'll follow you for a while; say "stop following me" to let them go. They also know where every place is, and answer questions like "do you like the zoo?" or "what's your favourite animal?". About half of the innocent people are girls.

People answer what you actually ask. Ask for money ("can you give me some money?") and they say yes or no; if they say yes, they give you a few dollars (friends who are following you are more generous). Ask for food when you're hungry and they might give you something for your food bag. You can also ask where they live, their favourite things, and more. You can ask the same things by text message.

People reply to what you actually say: tell them how you feel, what you like, what you have or what you did, and they answer to match. They remember what they just asked you (like "How about you?" or "What's your name?") and understand your answer, and they'll remember your name. Their first words fit the moment (good morning, it's late, welcome to my shop, the police are after you...). Threaten to tell the police and innocent people beg "No, please don't! I didn't do anything!" while bad guys plead with you (a poacher might even pay you to keep quiet). They also react sensibly if you say you're going to jail, threaten them, or plan to steal.

## Zoo and jumping castle
- **Zoo:** in the north-east (take the trail north from the east side of the city). Eight enclosures: elephants, giraffes, zebras, lions, pandas, bears, rhinos and penguins (with their own pool). The zoo animals wander their enclosures safely behind the fences. There are benches to sit on.
- **Jumping castle:** in the south-east (trail south from the east side of the city). Climb in and you bounce automatically; hold Space for a super bounce! Some kids are bouncing there too.

## Your house and doors
- **Your own house:** the suburb house closest to the city (on the inner row, just south of the middle road) is yours. It has a green YOUR HOUSE sign and mailbox, and shows as a green square on the minimap. Going in is never a crime. If anyone else goes in, they become wanted and the police come to arrest them. Now and then a masked burglar tries to sneak in! Friends who are following you are welcome guests.
- **Finding your house:** press **H** (or the green Go home button) to go straight to your front door. A big green house marker floats over it, and it shows as a green **H** on the minimap.
- **Furniture store:** in the south-west (trail south from the west side of the city). Buy a sofa, bed, dining table, piano, fish tank, arcade machine (plays the NOVA games), fridge, beanbag, lamp or plant; it's delivered to your house (6 spots: 4 big, 2 small) and stays there between games. Restart game clears it.
- **Food Mart & Bakery:** in the south-east (desert side, past the jumping castle). Buy bakery treats (bread, croissants, donuts, cupcakes, apple pie, birthday cake) and groceries (apples, milk, cheese, pizza, juice, sandwiches). Food goes in your food bag (up to 12); press **X** to eat. Buy a fridge for your house, then right-click it to store food and eat it later (the fridge keeps food between games).
- **Other people's houses:** if anyone goes into a house that isn't theirs (and they weren't invited), the police come and arrest them. People at home in their own house are fine.
- **Doors:** every building and house has a door that swings open when you (or anyone else) walk up, and closes again after. The cinema, aquarium and pet shop have big double doors.

## Phone (press P)
- **Phone app:** dial any number. **000** calls the police (they come to you if you're in trouble, and if you tell them poachers are attacking the animals, they go and arrest the poachers). **555-7492** is Pizza Palace: order a pizza for $8 and it's delivered to your food bag. Ask people in chat for their number ("what's your phone number?") and they're added to your **Contacts**; call them and ask them to come to you.
- **Messages:** text anyone whose number you have (tap 💬 next to them in Contacts, or open Messages). They text back, and you can ask them to come and find you. Your contacts sometimes text you too.
- **App Store:** download three games:
  - **Dig Deep:** dig down, find coal, iron, gold, diamonds and rubies, sell them at the top and buy better pickaxes.
  - **Sword Clash:** sword battles; win money to buy better swords (up to the Fire Sword). ▼ blocks.
  - **Deep Dive:** dive for treasure, avoid jellyfish, sharks and eels, and get back to the surface before your air runs out. Treasure only counts once you're back at the surface.
- **Camera:** click to take a photo of the game world; see them in **Photos** (up to 12 are kept).
- You can keep walking with the phone out: WASD to walk, arrow keys to turn (not while playing a phone game). The world keeps going too, so watch out!
- Your apps, contacts, game progress and photos are kept between games.

## Computer
Buy a computer at the furniture store ($50) and it's delivered to your house (there's also one to try in the store). Right-click it to play every game in one place: Dig Deep, Sword Clash and Deep Dive from the phone, plus Turbo Dash, Star Blaster and Jumpy Joe from the arcade machine and TV console. Your phone game progress is shared with the computer. The computer also has all the phone's apps: Phone, Messages, Contacts, App Store, Camera and Photos.

## Piano
Right-click a piano (in the furniture store, or your own) to play it: click the keys or use A S D F G H J K L ; ' and W E T Y U O P.

## People at home
Neighbours inside their houses sit on their beds and sofas, sit on the floor to watch TV, or play their games console. A shopper sometimes comes into the furniture store to play the arcade machine.

## Day and night
- A clock at the top of the screen shows the time and day. A whole day takes about 12 minutes. Evenings have a sunset, and nights are dark with stars.
- **At night** (8 PM to 6 AM) more police are on patrol, and more thieves and bad guys come out. Burglars try your house more often too.
- **Sleeping:** at night, right-click your bed to sleep until 7 AM. You wake up with full health. Your house now comes with a bed. You can't sleep if the police are after you or bad guys are close by.
- **Sleepovers:** ask someone in chat "do you want to have a sleepover at my house?" and they may come home with you (they won't be counted as intruders). Ask "can I sleep over at your house?" and they may invite you; then you can sleep in a bed at their house at night. In the evening, neighbours sometimes come over to invite you to a sleepover.

## People talking to each other
Townspeople stop and chat with each other (you'll see speech bubbles), sometimes swap phone numbers, and then call or text each other later.

## Driving accidents
Bumping into people, animals or walls with a car is an accident, so you don't become wanted. But if the police find you, an officer walks over and gives you a fine ($5 for crashing, $10 for hitting someone or an animal, $20 for hitting a police officer).

## Town life
- **Chapel** (south-west, next to the furniture store): once a day, two townspeople walk down the aisle and get married. Watch the vows and the confetti. Married couples sometimes have a baby (you'll see the parent carrying it), and a couple of days later the baby grows up and starts school.
- **School** (south-east, next to the jumping castle): kids walk to school in the morning, sit at their desks with a teacher at the front, walk home at 3 PM and play outside until bedtime.
- **Jobs:** many neighbours have jobs at the **office** (north-west), the school, the furniture store or the food mart. They walk to work in the morning, work until 5 PM (shopkeepers stand behind the counters) and then go home.
- Ask people "are you married?", "do you have kids?" or "where do you work?".

## Sports: play for Argentina 🇦🇷
- Three stadiums, each with four steps of seats all the way round, full of fans: **soccer** (desert, north of the pyramid), **rugby** (desert, south of the river) and **basketball** (in the jungle, north of the city between the aquarium and the cinema). Teams are always playing in them.
- Walk in through the gap in the west stand, or right-click the blue booth outside to play for **Argentina** for **$10**. Win and you get **$15**; lose and you get nothing.
- You play **in first person** on the real field with your teammates: walk/run with WASD and the mouse, and **click** to kick the ball where you're looking (soccer), shoot at the hoop (basketball) or pass back (rugby, where you score a try by running into the end zone). **Passing:** look at a teammate and click to pass the ball to them. In rugby you may only pass backwards: a forward pass gives the ball to the other team! Your teammates pass too: to you when you're in a good open spot ("Your ball!"), and sometimes to each other. Press **L** to leave a match.
- Don't run onto a field while a match is being played (unless it's your own match): the crowd shouts "Get off the field!" and you become wanted.
- Each sport has 4 rounds: Group match, Quarter-final, Semi-final and the FINAL. Win all four in a row to win that sport's **World Cup**, and the trophy appears in your house. If you lose, you start again from the group match.
- Your matches are on **Sports TV** (live while you play), and everyone in town talks about how you did.

## Playing together
- Everyone who opens the game from its shared link at the same time plays in the same city. You'll see each other walking, driving and swimming, with name tags (🌍 marks a guest from outside your organisation), and on the minimap as big yellow dots.
- Type your name on the start screen. Press **Y** to say something to the other players (it pops up above your head and as a message for them), and **J** to jump straight to where your friend is.
- **Shooting each other:** your bullets hit other players (headshots count double). If you run out of health from another player's shots you're knocked out and wake up at home with full health; whoever knocked you out gets a message. Shooting other players doesn't make the police chase you.
- **Same time:** everyone playing together shares one clock. If one player sleeps through the night, it's morning for everybody.
- Each player still has their own townspeople, police and chests.

## Secret helicopter 🚁
There's a secret: stand at your own bed, look at it and press **L**, then type the secret code (ask Rohan!). A helicopter appears outside your house and stays yours.
- **F** next to it to get in or out (you have to be near the ground to get out).
- **W/S** forward and back, **A/D** sideways, **Space** up, **Shift** down, and the mouse to steer.
- **Right-click** fires missiles. Other players see you flying in your helicopter too.

## Laser eyes 👀🔴
Hold **G** to fire red lasers from your eyes wherever you look. (Right-click no longer fires lasers; it's just for doors, furniture and the helicopter's missiles.) There's also a secret: look at your own bed and press **H** to show the laser eyes label on screen (press H at your bed again to hide it).

## Movement
- **Shift** to sprint (the view widens a little as you speed up), **C** to crouch.
- **Slide:** while sprinting, press **C** to slide along the ground. Jump at the end of a slide for a longer jump.
- Movement has a bit of momentum now: you speed up and slow down smoothly, and you can steer a little in the air.
- **Glider:** when you're falling from high up, press **Space** to open a glider and float down. Press Space again to close it.
- **Skydiving:** you can now jump out of the helicopter high up (press F). Your glider opens by itself if you forget.
- **Fall damage:** falling a long way without your glider hurts.

## Graphics
The game starts in **Realistic** graphics: smooth soft shading instead of flat cartoon bands, no black outlines, sharper shadows and warmer sunlight, a sky that fades from deep blue overhead to the horizon (with sunsets and night), big puffy clouds, and grass growing in the jungle. Prefer the original look, or is the game slow on your computer? Pause and press **Graphics: Realistic** to switch to **Cartoon** (the game remembers your choice).

## People, damage and the army
- **People** now have joints: hips, knees, shoulders and elbows, so their legs bend when they walk or sit and their arms swing. Someone holding a gun holds it in their right hand, raises just that arm, and the other arm keeps swinging. They also have hands, shoes, faces with eyes, eyebrows, noses and mouths, ears, and different hairstyles.
- **Cars break:** crashing hurts your car (watch the car health at the bottom of the screen). Damaged cars smoke, badly damaged ones catch fire, and if a car's health runs out it explodes and becomes a burnt wreck you can't drive. You jump out but get hurt.
- **Buildings break:** missiles and explosions damage city buildings. Damaged buildings smoke and burn, and after about three missile hits a building collapses into a pile of rubble. Destroying buildings makes the police chase you.
- **The army:** if the police can't stop you (you stay at top wanted level for a while, or knock out several police officers), the army arrives: four soldiers with rifles, an attack helicopter that circles and shoots at you, and a giant walking **mech** that stomps through buildings and fires rockets. Shoot them down or lose your wanted level and they pull back.
- **Fall damage:** falling from a high place hurts, and the higher you fall the more it hurts. Open your glider (Space) and you land safely.

## Knocking on doors
Stand next to any door and press **N** to knock. If someone is home they come to the door and answer: they might invite you in, say they're busy, or ask what you want and start a chat. They won't open up if the police are after you, and they get grumpy if you knock in the middle of the night. Nobody answers if they're out or at work. Shops tell you whether they're open, the school asks you to come back after class, and the chapel says everyone is welcome.

## Fighting other players
Every real person playing with you can be hurt by guns, laser eyes, missiles, bazookas and explosions, and by running them over with a car. Players flying a helicopter are a bigger target. Each player has a health bar under their name (green, then yellow, then red); at zero they're knocked out and wake up at home.

## Seeing other players' pets
If a friend playing with you has a pet, you see it following them around, with a label like "Bob's dog". They see your pet too.

## Cartoon characters
Everyone in the city has a chunky, cartoon look of our own design: big shiny eyes, eyebrows, rosy cheeks and a smile, a heroic V-shaped body, rounded arms and legs, big hands, chunky sneakers, and a dark outline around the whole body.

## Snow Mountain, the campsite and the werewolf cave
Find the blue cable-car pad just outside the bottom-left corner of the theme park (it shows as a blue 🚡 marked SNOW on the minimap, with a tall blue light beam in the sky) and step on it to ride to Snow Mountain (step on the pad there to come back). Near where you arrive is a campsite with tents, a crackling campfire, logs and a picnic table. Next to it is a rocky cliff with a dark cave. Go inside the cave and a werewolf jumps out of the dark and chases you. Further up is deep snow with snowy pine trees, snowmen, a frozen pond and falling snow, where yetis roam. If a yeti sees you, it chases you. Yetis and the werewolf knock you out in one hit: you wake up at the campsite and lose up to $10. You can fight back: a yeti is worth $40 and the werewolf $60.

At night (after 8 PM), right-click a tent at the campsite to crawl in and sleep until morning. You can't sleep if the police or a monster are chasing you.

While you're on the mountain, the minimap shows the mountain instead, with the camp, the cave, the yetis and the way back.

Characters have smooth arms and legs: no round balls at the shoulders, elbows or knees.

## Performance
The game combines pieces that never move into a few big meshes when it loads. The city, trees and mountain pieces of the same kind are merged, each door is one piece instead of three, and animals, cars, police and people's hats and hair have their still parts merged. This cuts the number of separate things the graphics card draws each frame by about 60%, with no change to how anything looks or plays. Building collapse, doors, car wrecks and animal animations all still work.

## Smart replies
When you talk to someone (T) or text them on your phone, Claude writes their reply, so it always answers what you actually said and remembers the conversation. Claude also decides what they do: give you money or food, share their phone number, follow you, invite you over or come to your sleepover. The game's fair rules still apply (police don't give money, no repeat gifts within two minutes, nobody invites you over while you're wanted). Each player sees a one-time permission prompt, and each reply uses a little of that player's own Claude usage. If Claude isn't available, the game falls back to its built-in replies.

## Wild Valley and polar bears
On the mountain side (ride the cable car), walk west from the campsite past the "🦁 WILD VALLEY" sign into a sunny savanna with flat-topped trees, big rocks and its own ring of mountains. Elephants, rhinos, lions, tigers and bears roam there. Crocodiles live in and around the Crocodile Pond, and gorillas live in the leafy Gorilla Jungle in the far corner. Polar bears now roam the snow with the yetis. Lions, tigers, bears, crocodiles and polar bears come after you if you get close (each bite hurts, and if your health runs out you wake up at the campsite). Elephants, rhinos and gorillas are gentle unless you shoot them. If you hurt an animal enough, it runs away into the bushes and comes back later. The mountain minimap shows the valley, the pond, the jungle and every animal.

## Cavemen in the cave
Three cavemen with beards, fur tunics and wooden clubs live at the front of the werewolf cave, around their own campfire and straw beds. Walk up to them and they talk to you ("Ugg! You friend. Fire warm!"). Every now and then, when you're near the cave, the werewolf comes out of the dark to attack them, and they fight back with their clubs. Sometimes the cavemen win and sometimes the werewolf knocks them out (they get back up later). The werewolf runs back into the dark when it's badly hurt.

The werewolf, yetis and every animal on the mountain side can be hurt with guns, swords and other hand weapons, laser eyes and explosions, and a health bar appears above them once they're hurt.

## Ride Shop
Next to the blue cable-car pad by the theme park is the Ride Shop, an open stall with a red-and-white striped roof. Right-click the counter to buy a Skateboard ($25), Kick Scooter ($30), Bicycle ($45), Electric Scooter ($70), Hoverboard ($120), Quad Bike ($150) or Motorbike ($180). Your new ride is parked by the shop. Right-click it to hop on, ride with WASD (hold Shift for extra speed), and right-click again to get off and park it. Each ride has its own speed, the wheels spin and it leans into turns, and the hoverboard floats and glows. Your rides stay where you parked them, even after you close the game, and friends playing with you see you riding.

## Detailed city buildings
City buildings have glass in their windows, with frames, cross bars and sills (some have flower boxes). There are trim bands between floors, chunky corner columns and a darker base. Ground floors have shop windows beside the door and a striped awning over it. Some buildings have balconies with railings and potted plants (you can step out onto them from upstairs), and rooftops have a low edge wall plus air-conditioning units, water tanks, solar panels, antennas with a red light and roof-access huts. The details are placed the same way every time, so saved games keep the same city, and they still crumble with the building when it collapses.

## Starter pack
Every time you start or continue a game you have at least $890 and every weapon unlocked with full ammo (if you already had more money, you keep it). After you're knocked out you get your weapons back, but not the money (see below).

## Getting married
Talk to a grown-up in town (T) and ask "Will you marry me?". Most people say yes (Claude decides, and gives a reason if it's no). Then go to the chapel next to the furniture store and stand next to them at the front. The minister asks if you promise to be best friends forever, you both say "I do!", and confetti flies. Your husband or wife has a 💕 above their head, follows you for a while after the wedding, and knows they're married to you when you chat. You can only be married to one person, and it's remembered when you continue your game.

## Detailed weapons
Every weapon has a detailed model of our own design: the pistol has a slide with grip lines, sights and a trigger guard. The shotgun has a pump grip, a tube under the barrel and a wooden stock. The rifle has a scope with blue lenses, a rail, a magazine and a stock. The minigun has six barrels that spin as you fire, plus an ammo box with a bullet belt. The bazooka shows its green warhead, with yellow stripes and a sight. The rocket launcher has three tubes and a glowing targeting screen with an antenna. Swords have wrapped handles, a gem in the guard and a shiny edge, and the Ultra Magic Sword's blade glows. People in town hold the same detailed guns, each built as a single piece so the game stays fast.

## Avatar Shop
Next to the Ride Shop is the Avatar Shop, with a purple-and-white striped roof and a mannequin wearing your current look. Right-click the counter to buy costumes: Superhero ($60), Ninja ($80), Pirate ($100), Astronaut ($120), Knight ($150), Robot ($180), Dino Suit ($200) and Golden VIP ($300). Costumes you own can be worn again for free, and switching back to Classic is free too. Other players see your costume, and your sleeve and hand in first person match it. Press V for an over-the-shoulder view to see yourself (V again to go back). Your costumes are remembered.

## Aiming (pistol, rifle, shotgun and bazooka)
The pistol aims with iron sights: hold right-click and the gun rises up to the middle of the screen so you look along its top, lining up the red front sight between the two back sights, with a slight zoom. The shotgun (2× sight) and bazooka (3× sight) can aim too, the same way as the rifle. With the rifle, hold right-click to look down its scope. The view zooms in about 4×, with crosshairs, a red dot and a dark ring around the edge. Shots are much more accurate and the mouse turns more slowly for careful aiming. Let go to go back to normal. If you're looking at something you can use (a door, a person, a shop), right-click still does that instead.

## Zoom
Hold X to zoom in with any weapon (the mouse turns more slowly while zoomed so you can aim carefully). Let go to zoom back out. Eating food from your food bag is now on the B key.

## Walking on roofs
Land on any roof and you stay on top: flat city rooftops, the sloped roofs of suburb houses (you can walk up and down them), and the roofs of the chapel, school and office. You can also land on top of walls and other solid things.

## Phones, tablets and computers
On touch screens there's a row of extra buttons for things that used to need a keyboard: ZOOM (hold; with the rifle it aims down the scope), VIEW (behind view), TALK, EAT, KNOCK and LASER (hold). Phones start with lighter graphics settings (sharpness, shadows, grass and view distance), and the game still raises the quality by itself if the phone is fast enough. On small or short screens the score panel, minimap, weapon bar and pop-up messages shrink so you can see more of the game. On every device the minimap redraws 12 times a second instead of every frame, which saves effort.

## Shotgun
The shotgun fires one big, accurate slug per shot that does 90 damage, instead of a spray of small pellets.

## Realistic people
In Realistic graphics mode (the default), people look more natural: real-sized eyes with coloured centres, eyebrows, a nose, lips and a chin, a neck and shirt collar, buttons and a pocket, short sleeves with bare arms, hands with fingers and a thumb, and normal shoes. In Cartoon mode (switch it in the pause menu) they keep the big-eyed cartoon look. People who appear after you switch modes use the new style, and pressing Restart rebuilds everyone.

## Medkits and reviving
The Medkit is item 10 on your weapon bar (press 0). You start with 3, and you can buy more at the grocery for $20. Hold it and right-click (or left-click): if you're looking at a friend, you heal them by 50, or revive them if they're down. If no one is in front of you, you heal yourself by 50. When your health runs out you go down for 30 seconds: you can't move, you see a countdown, and other players get a message. If a friend uses a medkit on you in time (or your husband or wife runs over to help), you get back up with half health and keep your money. You can't revive yourself. If no one saves you before the timer ends, you lose all your money.

## Detailed cars
Cars come in three body styles: sedan, hatchback and SUV (with a roof rack). Each has a shaped body with a sloped hood, glass windows and windshield, roof pillars, door lines and handles, side mirrors, wheel arches, bumpers, a grille, number plates, headlights and tail lights, plus wheels with silver spoked rims that spin and steer. Each car is a single combined piece, so the game stays fast.

## Hospital

There's a hospital in the park, east of the cable car pad. It has a red cross on the roof, and the minimap shows it as a white circle with a red cross. Walk up to the doctor at the counter and right-click to get healed to full health for $20. If you're already healthy, or you don't have $20, the doctor will tell you.

## Hero style people

People now have a chunky, stylish hero look by default, with straight shoulders that run flat into the arms and a flat chest that lines up with the tummy, smooth oval heads with bold faces, big gloves, chunky boots, knee pads and a belt with pouches. Each person wears one of four original outfits: a hoodie, a tactical vest, an open jacket over a T-shirt, or a tracksuit with stripes. Many also carry a backpack. The Graphics button in the pause menu switches between Hero style, Realistic and Cartoon.

## Pulled over in a car

If you're wanted and driving, the police can catch you once your car is stopped or going slowly. You get pulled over and pay a fine instead of going to jail: $100 for 1 star, $200 for 2 stars, $300 for 3 stars. If you don't have enough, they take what you have. Drive fast to get away.

## See other players' cars and gliders

When another player is driving, you see their car in the same colour and style they're driving, with their name above it. When another player is falling with their glider open, you see the glider above them.

## Pistol ammo

The pistol now holds 200 bullets instead of unlimited. When it runs out you switch to your next gun, and opening a chest refills it.

## Chests, ammo bag, gym and fists

- **Chests:** when you open a chest you see what's inside. That includes every weapon getting refilled, plus an **AMMO BOX** showing how much ammo it holds. Each weapon gets that much ammo, and anything extra goes into your **ammo bag** (🎒).
- **Reload (R):** press R to refill your gun from your ammo bag. If there's nothing to reload, R still does its usual job.
- **Fists (X):** press X to switch to your fists. Normal fists do the least damage of any weapon (8).
- **Gym:** find the orange 🏋️ on the minimap. Inside, press **L** to lift weights. Every 10 lifts raises your strength by one level, with no maximum, and each level adds 6 damage to your punches. Your strength is saved.
- **Zoom** has moved to **Z**.

## Other players' army and police

If the army or police are after another player, you can see the soldiers, police officers, mech and helicopter chasing them. You can attack them too, but you instantly become wanted with 3 stars and the army comes straight for you. Damage you do is real: it hurts that player's army or police.

## Punch with N

Press N to switch to your fists and punch. If you're standing at a door, N still knocks.

## Talking and selling with F

Right-click no longer talks to people or sells to them. Press F (or T) to talk to someone. To sell, ask them in the chat, for example "do you want to buy my toy robot?". If they say yes, the sale happens and you get the money. If they say no, you keep your item.

## Boxing ring

Find the red 🥊 on the minimap. A yellow plate on the floor beside the ring (on the right, or the opposite side if the right is blocked) starts a match: right-click it and you begin on that side of the ring. The Ferris Wheel now stands at the back of the theme park so it is out of the way. You box with your fists, and the health bars for you and your opponent show at the top. Nobody can die in boxing: if you'd be knocked out, the match just ends and your real health isn't touched. Win to earn prize money; each win makes the next boxer tougher. Train at the gym to punch harder.

## Townspeople visit the gym and doctor

People in town now walk to the gym to lift weights and to the hospital to sit on the beds or wait for the doctor, then head back out.

## Bodies

When someone dies, their body lies on the ground with a red pool by their side. It fades away after about 30 seconds.

## Call 000 for an ambulance

On your phone, call 000 and choose Police or Ambulance. The ambulance drives to you with flashing lights. A paramedic heals you to full health for free, or takes away people lying on the ground nearby.

## Girl boxers and the boxing leaderboard

About half of your boxing opponents are now girls, and each boxer has a name (like Ava, Zara, Max or Kai).

A 🏆 LEADERBOARD board stands next to the boxing ring. Right-click it to see the strongest boxers. They are ranked by strength level, so anyone stronger is always higher, with boxing wins only breaking ties. The list includes:
- you
- players who saved their scores
- players online right now (🟢)
- the town champions (⭐)

## Heavy and mega barbells

The gym has two stronger lifting stations on the benches by the back wall:
- **🟠 Heavy barbell** (left bench): you need strength level 5. Every lift gives **+3** strength.
- **🟣 Mega barbell** (right bench): you need strength level 10. Every lift gives **+5** strength.

- **🟡 Titan barbell** (the big gold one in the middle): you need strength level 20. Every lift gives **+15** strength.

Stand next to a bench and press L. If you aren't strong enough yet, it tells you what level you need. Anywhere else in the gym, L uses the normal weights (+1).

## Better graphics on Snow Mountain and in the Wild Valley

- **Werewolf:** a muscly chest, shaggy fur tufts, a mane, glowing yellow eyes, an open jaw with fangs, pointed ears, claws, torn purple shorts and a bushy tail.
- **Yetis:** shaggy fur all over, a blue face with a frosty brow, glowing icy eyes, little ice horns, fangs, big hands and icy claws.
- **Wild animals:** all rebuilt with more detail:
  - an elephant with big pink-lined ears, a curling trunk, tusks and toenails
  - a rhino with armour folds and two horns
  - a lion with a big mane
  - a tiger with stripes and white cheeks
  - brown and polar bears with fur tufts and claws
  - a silverback gorilla
  - a crocodile with ridged back scales and teeth
- **Snow:** snowflakes fall while you're in the snowy area.
- **Savannah:** golden tufts of tall grass, flat-topped acacia trees and termite mounds.

## Muscles

The stronger you are, the more muscly your character looks, to you (press V for the behind view) and to other players online:
- Strength 20+: chest muscles
- Strength 50+: a 4-pack
- Strength 100+: a 6-pack and big bulging arms

Other players see your muscles too, even on dark outfits like the ninja suit, and strong players show their strength on their name tag (for example "💪 1825"). Your whole body also grows as you get stronger, up to a maximum size at strength 300. After that you just keep getting stronger. Townspeople can be buffed too: about one in five people in town is already strong, with muscles and a bigger body. Anyone who works out at the gym gets a bit stronger each visit and says "💪 I got stronger!". Strong townspeople also take more hits. Your view also rises with your size, so when you are bigger you see the world from higher up.

## Arcade

Find the purple 🕹️ on the minimap. Inside the arcade, right-click a game machine to play. Press Esc or ✕ Close to go back to the city.

- **⚗️ Element Clash:** tap SUMMON to get 🔥 Fire, 💧 Water, 🪨 Earth or 💨 Air. Drag one element onto another to merge them. Two the same level up; two different make a new element:
  - 🔥+💧 = ♨️ Steam, 🔥+🪨 = 🌋 Lava, 💧+🪨 = 🌱 Plant, 💨+🔥 = ⚡ Lightning, 💨+💧 = ❄️ Ice, 💨+🪨 = 🏜️ Sand
  - stronger combos like ⛈️ Storm, ⬛ Obsidian, 🌳 Forest, 🌨️ Blizzard, 💎 Crystal, 🌪️ Tornado and ☀️ Sun
  - legendary 🐉 Dragon, 🦅 Phoenix, 🐙 Kraken, 🗿 Golem and 🌌 Galaxy

  Every element is its own original creature, like Flamepup, Bubblefin, Pebblor, Puffwisp, Zappix, Frostbit, Treebeast, Yetiflake, Solaris and Cosmo. Level-ups add stars and a glow, and the other team's creatures have angry faces.

  There are 23 elements in all. Press BATTLE to fight the other team's elements. Some elements beat others (water beats fire, for example). Each wave you win earns real game money, and the other team gets stronger.
- **🐍 Snake:** eat apples and grow longer.
- **🧱 Brick Breaker:** bounce the ball to break all the bricks.
- **🐤 Sky Hop:** flap through the gaps.

Every game saves your best score.

## Swim with F

Stand next to water and press F to jump in and swim. Press F again to climb out.

## Small changes

- People no longer have noses, in all three looks (Hero style, Realistic and Cartoon).
- The shotgun no longer aims. The pistol, rifle and bazooka still aim with right-click.

## Fires and the fire brigade

Fires sometimes break out around the city, and rocket or bazooka explosions can start them too. People run away shouting "FIRE!".

If you get too close, you catch fire. The screen glows orange with flames and you keep burning for a few seconds after you step away. Jumping into water puts you out.

Call 000 on your phone and choose 🚒 Fire brigade. A fire truck drives over with flashing lights, firefighters in helmets spray water on the fire until it's out, and then they drive away.

## Getting back up (multiplayer)

When a player is down, everyone sees them lying on the ground with their name tag over them. When they're revived (by a medkit, the ambulance or their spouse), everyone sees them stand back up with a green sparkle and the message "💪 (name) is back up!". If nobody saves them in time and they come back to life at home, everyone sees them appear there and the message "🔄 (name) came back to life at home!".

## Standing back up in multiplayer

When you are revived or healed, other players now see you standing and walking on two legs straight away. The game always sends whether you are down, so an old "down" can't get stuck.

## Escaping jail

If you get out of the jail building before your time is up, you're free: the IN JAIL timer goes away and other players see you as playing again.

## Knocking with G

Stand at a door and press G (or N) to knock. Away from doors, G is still the laser. Friends nearby hear your knock, and if you're home they're told someone is at your door.

## Rich Hills and homes for sale

Walk west from the suburbs along the middle road, through the golden gate, into Rich Hills. It has six mansions and big houses. Rich people live in some of them, and the rest are for sale. Four suburb houses are also for sale.

- Prices: suburb house $25,000, big house $80,000, mansion $250,000. Buy at the FOR SALE sign out the front.
- Homes for sale are open houses, so you can look inside without getting in trouble.
- Mansions have 3 real floors and big houses have 2, with stairs inside and a flat roof you can stand on.
- At your own home's sign you can let other players live with you. They can come in without getting wanted. Anyone else who walks in is breaking in.

## Copyright
© 2026 Rohan. All rights reserved. Not for reuse.

City Gun Battle was made by Rohan. You're welcome to play it, but the code, artwork and stories may not be copied, changed or reused without permission.
