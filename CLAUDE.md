# Kid games

Browser games for children aged 3 to 5, played mostly by touch on a tablet. `hub.html` links to every game. Each game is one self-contained HTML file.

`robot-band.html` is the gold standard for play. `ant-hill.html` and `spark-lab.html` are also good references, then `robot-workshop.html`. Copy how they play, not their button and text sizes, which are smaller than the standards below.

## Standards for every game

### Play

- The child is in charge. Either they do the action themselves, like strumming a guitar, or they make the calls that decide what happens, like sending ants to work or calling a car into the pits. Cars and ants can move on their own.
- The steps are the game. Getting a rocket ready for launch, preparing a plane for takeoff, or working a fire truck or garbage truck is the fun part. Keep those steps, and never cut them to make a game simpler. Watching can be fun too, like riding along on a rocket flight. Adding something to do there is a bonus, not a must.
- Just-for-fun taps count. Cheering for a horse is fun even if it doesn't change the race, just like cheering in real life.
- Playing starts within two taps. The start screen is big pictures with good choices already picked, not sliders, settings forms or rules. Launch checks and other hands-on jobs count as playing, not setup.
- Every tap answers at once with movement and sound, even a wrong tap. If the result comes later, like a car reaching the pits, still confirm the tap right away.
- The child can't lose. Mistakes are funny, fixable or get a hint. No game over, lost progress or countdown pressure. Finishing last in a race is fine, and so is earning fewer stars for being slow. A setback can be big, like running out of gas or crashing a rocket by acting too slowly on landing, if the child can see it coming and the game goes on.
- Offer free play plus short missions, with one small goal shown at a time.
- The next step glows, and a "show me" button does it for a stuck child.
- Wins get a celebration, then one big button to go again.
- Teach one true thing, named in one short sentence.
- In STEM games, use the real engineering word, such as circuit, voltage, thrust or torque, not a childish stand-in. Kids are smart and can learn it. Show what the word means with a picture or something moving on screen.

### Look

- Pick the view that fits the game. Pit Stop Sprint is seen from above, Ant Hill is a cutaway of the nest, and a flying game can look out from the cockpit. Not every game should be a flat side view.
- Bold cartoon art: thick outlines, bright colors and a full scene, from any view. No plain rectangles standing in for cars or people.
- Use big characters with reacting faces where they fit the game, as in Robot Band. Games like Pit Stop Sprint and Ant Hill don't need them.
- Each game has its own colors, but green always means go, gold means "tap this", and stars are the reward.

### Touch and reading

- Main buttons are at least 100 px. Everything else a child taps is at least 64 px.
- One finger only: tap, swipe or an easy drag. No two-handed play, double taps, long presses or fast precise timing. Two exceptions: a flying game can have a stick and throttle, and a rocket landing can depend on acting in time.
- Playable without reading. Text is at least 18 px and about eight words or fewer.
- About six things to tap on a play screen. A cockpit or truck panel can have more when working it is the game, with the next step glowing. Put extra options behind one button.
- Messages never cover the controls, and they clear when the screen changes.

### Sound

- Each action has its own friendly sound. Nothing harsh.
- No spoken instructions.
- A mute button on every screen. Sound stops when the page is hidden.

### Technical

- Tablet first. Design buttons, layout and gameplay for a tablet and check both orientations, for example 1180 x 820 and 820 x 1180. Phone support is a bonus: never give up tablet usability or gameplay to get it.
- Block page zoom, scrolling, text selection and long-press menus. Respect safe areas.
- Start audio on the first tap.
- Save stars and creations to `localStorage` inside `try/catch`. Ask before deleting anything.
- A house button in the same corner of every game leads back to `hub.html`.
- Everything still plays if an online resource fails to load.

## Adding a game

Add a card for it to `hub.html`, in alphabetical order, matching the existing cards.
