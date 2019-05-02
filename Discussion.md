From the start, it's important for me to state that my goal with the overarching project ("how-not-to-use-a-phone") that originated **shellphone** was to (1) facilitate alternative controller creation with smartphones and (2) to do so while focusing on reflective and/or critical playful possibilities.

### Regimes of attention and game design

Even though smartphones are ubiquitous, their use is often narrowly conceptualized from a task-oriented perspective: they are tools for specific goals, which quickly shift, but are hyper-focused while happening. Messaging with others, browsing websites, checking maps, playing games. The concept of microinteractions in digital design @saffer_microinteractions_2014 and its accompanying emphasis on single-use highly polished experiences is an example of this model of human-computer interactions. Attention flows from user to device and back again as a form of bonding and reassurance, establishing specific regimes.

Thinking more specifically about games and play, similar regimes of attention are emphasized. From the often-repeated need for flow @csikszentmihalyi_finding_1997 in game design (e.g. @sweetser_gameflow_2005), to game feel @swink_game_2009, to immersion models @calleja_-game_2011 or the indie argument for juicy games @jonasson_gdc_2012: all foreground a model of interaction that highlights responsiveness, short timescales, feedback as positive reinforcement, de-contextualization and concentration as aesthetic goals. When considering mobile game design, ideas on gameplay and usability heuristics for design evaluation @korhonen_playability_2006 echo this kind of attention regime and aesthetic models. Therefore, I aimed to explore a design space that escapes and surrounds these criteria.

![Maybe something else?](https://github.com/enricllagostera/shellphone/blob/master/Docs/mobile-heuristics.gif?raw=true)

I drew from ideas of gardening (in particular the non-colonial type) as a game design direction @kreminski_gardening_2018. I have worked in a similar design space before (in both Bonsai Worlds and Coralina), but I quite like the concepts Kreminski brings forward: de-centering players, games as parallel worlds, infinite play, and finally, that **relationships take time**.

**shellphone** explores a different kind of bounded and open-ended player agency. It does not fit in the "zero-player game" idea as presented in @bjork_zero-player_2012, as it is not a setup-only, AI-controlled, solved or hypothetical game. It is closer to an idea of "idle game" and I think this is a very legitimate and knowledge-building space (in opposition to positions like @purkiss_study_2015), specially in how it can explore ambiguity @gaver_ambiguity_2003. In the more interesting idle games players have to actively frame their agency and this negotiation is part of the game's design.

![Maybe idle games are more?](https://github.com/enricllagostera/shellphone/blob/master/Docs/idle-games.gif?raw=true)

### On sensors and time

One particular aspect that I wanted to try out in shellphone is the idea of using phone sensors against the grain of their dominant or immediate use in that micro loop of game feel or microinteractions. Longer timescales of input and continuous sensor use is common in the context of tracking technologies embedded in smartphones: GPS and localization tracking, step counters, fitness trackers. Many of these technologies are also deeply linked to surveillance and data collection integrated into capitalist flows of accumulation and platformization @srnicek_platform_2017.

I am interested in how apps like [Haven](https://play.google.com/store/apps/details?id=org.havenapp.main&hl=en) take the sensors on phones in an attempt to reverse the balance of power in such processes:

> It (Haven) is an Android application that leverages on-device sensors to provide monitoring and protection of physical spaces. Haven turns any Android phone into a motion, sound, vibration and light detector, watching for unexpected guests and unwanted intruders. We designed Haven for investigative journalists, human rights defenders, and people at risk of forced disappearance to create a new kind of herd immunity. @guardian_project_haven_2019  

Thinking from a game design perspective, I approached sensors in shellphone as a way to build slowness @hallnas_slow_2001, in asserting distance between the game and the player (no movement allowed, no touchscreen immediacy), while also affirming the proximity of the environment and the game (light sensors). The goal is to use that slowness created as an opportunity producing an experience of time, one that downplays the the regime of attention of the smartphone as an ubiquitous device.

## Process

Below are some extracts of my [log notes](https://enricllagostera.github.io/how-not-to-use-a-phone/), showing some of the evolution of the project during its development. From the first sketches, the idea of a translucent or clear shell covering the phone screen and blocking access to the touchscreen took shape.

![Initial ideation](https://github.com/enricllagostera/shellphone/blob/master/Docs/shellphone-first-concept.jpg?raw=true)

### Basic flow develops

> [2019-01-31] I’ve restarted development on the Shellphone idea, now fueled by a better and easier to use sensor plugin for Unity, as well as a one-script class for handling vibration feedback on Android. I believe all of the technical info I need for the game idea is ready, so it’s time to tie things together.
>
> Basically, the shell will create a coral garden if left alone for long enough. If it is interrupted / taken out of the shell for too long, all the coral garden dies, and the player can only see the final, faded, result. How the coral garden will grow and live depends on where it is is left, how much light it sees, how much it is moved, what is its battery status, and other factors. All these get translated into forms of feedback that are immediate (in showing something matters to the shell) and longer term.

### Haptic feedback

Then, I worked on creating a basic vibration-based mode of feedback. It is limited in order to be consistent across Android phones of different SDK levels. Here are some note from logs:

> [2019-02-01] After doing some corrections on the gravity-based growth of the corals, I’ve started doing some work on controlling the haptic feedback in the game. For that, I need to find ways to make the on/off binary controls of the Android vibration API into something more expressive. My plan so far is to use short patterns, with different proportions of on/off time. The choice of pattern would be controlled by an AnimationCurve, so it can be fine-tuned and drawn.
>
> The idea is to generate 3 patterns of equal length, one for each intensity. The AnimationCurve evaluates which pattern should be activated at each point in time,as soon as the earlier pattern is finished. With shorter patterns you get a quicker response to changes in the curve. It did work fine, and seems like a good way to control vibration patterns.
>
> As I experimented and tested the code out, I had an idea on how to implement a “live” vibration controller, that would give more granularity instead of the tri-band version I had going. So, I created a new ScriptableObject which I could use to refer to how the duration of the base effect would be, as well as other configurations (minimum durations for silence/vibration). It worked better than I hoped! I put a slider to control it in testing, but it could easily be just an AnimationCurve or some other variable. I think I’ll be using this system often in the project.
>
> After some refactoring and clean-up, I managed to get a pattern/curve effect that can be used as a loop or as one-shot feedback. Sounds like a good state to have it right now. I think I’ll start wiring it up to different moments of the game.

The haptic feedback was also accompanied by lighting effects around the edges of the screen, which gives the phone a glowing character, similar to bioluminescent deep water fish and jellyfish.

![Pulse](https://github.com/enricllagostera/shellphone/blob/master/Docs/pulse.gif?raw=true)

### Ideating mapping and feedback

> [2019-02-02] For brainstorming this, I decided to do a small exercise by making a few cards with 1) different inputs and changes in state and 2) different impacts that could show the consequence of an action. From these, I’ll then come up with the details of the short-term and long-term feedbacks involved. Here are some examples of these couplings, with inputs on the left and outputs to the right.

![Mapping ideations](https://github.com/enricllagostera/shellphone/blob/master/Docs/mapping.png?raw=true)

### On casing

> [2019-02-23] Checked different options for materials, beeswax to 3D printing. I went to the Digital fabrication lab and consulted with the technician about different options. One of the more interesting was resin printing, which creates a nice translucent object. Below is a photo of their example object. Based on this, I created a 3D model of a shell-shaped case in Sketchup. However, when I brought the model for printing, the technician told me that it had quite a few issues in how it was constructed. Specifically that test printing in resin could be expensive and time-consuming. From this point, we discussed other ways of fabricating the case. The more interesting one is printing as one layer of filament in a PLA printer. This creates a very thin and somewhat fragile object, but it is quite translucent and has a resistance that is a bit organic, kind of similar to a fungi or tree bark texture. I’ve decided to to a round of printing based on this technique. I’m planning on doing it sometime in the next few weeks.

After that round of work in the casing, I came to know more about hand-moldable plastics similar to [Instamorph](https://www.instamorph.com/about). I learned about them in the preparation for the design jam at [accessXchange](https://www.accessxchangeforum.com/) event. In the future I'll create a case version made with a thin layer of that material. It might be translucid enough so that the light-based communication works well while also blocking access to the phone's screen.

## References

Staffan Björk and Jesper Juul. 2012. Zero-Player Games Or: What We Talk about When We Talk about Players. 13.

Gordon Calleja. 2011. In-game: from immersion to incorporation. MIT Press, Cambridge, Mass.

Mihaly Csikszentmihalyi. 1997. Finding flow: the psychology of engagement with  everyday life. BasicBooks, New York.

William W. Gaver, Jacob Beaver, and Steve Benford. 2003. Ambiguity As a Resource for Design. In Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI ’03), 233–240. https://doi.org/10.1145/642611.642653

Guardian Project. 2019. Haven: Keep Watch (BETA) – Apps on Google Play. Retrieved May 2, 2019 from https://play.google.com/store/apps/details?id=org.havenapp.main&hl=en_CA

Lars Hallnäs and Johan Redström. 2001. Slow Technology – Designing for Reflection. Personal Ubiquitous Comput. 5, 3: 201–212. https://doi.org/10.1007/PL00000019

Martin Jonasson and Petri Purho. 2012. GDC Vault - Juice It or Lose It. Retrieved May 1, 2019 from https://www.gdcvault.com/play/1016487/Juice-It-or-Lose

Hannu Korhonen and Elina M. I. Koivisto. 2006. Playability heuristics for mobile games. In Proceedings of the 8th conference on Human-computer interaction with mobile devices and services - MobileHCI ’06, 9. https://doi.org/10.1145/1152215.115221811

Max Kreminski. 2018. gardening games zine. itch.io. Retrieved May 1, 2019 from https://mkremins.itch.io/gardening-games-zine

Blair Purkiss and Imran Khaliq. 2015. A study of interaction in idle games & perceptions on the definition of a game. In 2015 IEEE Games Entertainment Media Conference (GEM), 1–6. https://doi.org/10.1109/GEM.2015.7377233

Dan Saffer. 2014. Microinteractions: designing with details. O’Reilly, Beijing. 
Nick Srnicek. 2017. Platform Capitalism. John Wiley & Sons.

Penelope Sweetser and Peta Wyeth. 2005. GameFlow: a model for evaluating player enjoyment in games. Computers in Entertainment 3, 3: 3. https://doi.org/10.1145/1077246.1077253

Steve Swink. 2009. Game feel: a game designer’s guide to virtual sensation. Morgan Kaufmann Publishers/Elsevier, Amsterdam ; Boston.