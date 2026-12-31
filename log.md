---
title: Log
permalink: /log/
date: 2026-12-30 # Update this when you modify
layout: default
feed: true 
lazy_images: true
---

# Log

*This is a page for ongoing tiny updates on my projects and research, including technical notes, code, and screenshots of work in progress. You can [subscribe to the RSS feed](https://leetusman.com/nosebook/feed.xml).*

<a id="december-adventure-2026"></a>

## 2026-12-30

I have worked diligently each day this month, working to build a first version of the Flatgame Maker software and today I achieved my goal of producing an *MVP*, a first complete demo of the software capable of creating, editing, exporting and distributing a flatgame. It was a rain day in LA so I stayed in and finished up the last remaining big challenge that needed to be completed, then built a first flatgame with the tool. The goal of this thing was to make a standalone tool for creating and distributing flatgames, no Unity or coding knowledge required. This is a drag-and-drop tool for quickly adding assets to a 2d gameworld, creating animations, adding a soundtrack, adding collision detection, rotating images, resizing, etc. You can click to save, and the program automatically opens the last save, or any distributed game file bundled with the program. Today I fixed the last remaining basic issue of allowing dragging/panning, which allows creating (theoretically) infinitely larger gameworlds. I built up a little flatgame that gives a tour of anti-style graffiti in East Berlin, then had visiting friend S., who works in games and animation, playtest it. It was super fun to use the tool, especially with my new touchscreen, which makes scrolling easier. Finally, I tested out distributing a standalone game. I'll spend more time on bug fixes and polishing before creating a version 1 for distribution via itch.

![Flatgame Maker software showing a selected image object in the graffiti flatgame]({{"/images/log/flatgame-maker-graff.jpg" | absolute_url}} "Flatgame Maker software running showing a graffiti game in the editor")  
*Flatgame Maker software showing the editing window with title Berlin graff tour, and various image objects added. The selected image asset is surrounded in red, and has UI buttons.*

## 2026-12-29

I visited The Getty with B.

In the evening I finished up loading / saving functionality for the Flatgame Maker. I am THIS close to being able to make some games to test the tool out but unfortunately I forgot to implement a way to scroll/navigate the canvas in edit mode so I'll concentrate on that next.

## 2026-12-28

I created a simple save system for the flatgame maker that saves files and a gamefile locally. I'm trying to complete a *MVP* by the end of this month, so next I will work on building the game loader, followed by some debugging/refactoring and then building some simple flatgames with the tool.

## 2026-12-25

Work continues on the flatgame maker. Between yesterday and today I implemented an initial drag-and-drop system for adding animations to an object, showing it with a UI element that visually indicates the total number of animation frames and displays the animation. Clicking an object's remove button will remove an animation frame if there is more than one image, or otherwise removes the entire image. I also implemented preserving a player's coordinators when switching to play mode so that after playing a game and switching back it jumps to the initial coordinates. 

![MS Paint-like image showing a mockup of image objects in the flatgame maker. The upper left object has multiple animation frames, indicated by multiple red rectangle frames]({{"/images/log/ui-mockup.jpg" | absolute_url}} "UI mockup sketch")  

When I was trying to figure out the UI for displaying an object that has additional animation frames I made this sketch in JS Paint.

## 2026-12-23 

During the day I visited ICA LA to see the Carl Cheng retrospective with C and their friend. We also visited some galleries and restaurants.

![laptop repair - moving a hard drive from one machine to the other]({{"/images/log/laptop-repair.jpg" | absolute_url}} "laptop repair")  

In the evening my new (old) laptop I ordered arrived. I removed the base plate on both, disconnected the batteries, drained the batteries, removed the hard drive from my old machine and placed it into the new machine, then restarted. I had to modify the BIOS but in a couple minutes I booted into my new machine and all is well. And now I have twice the RAM and a touchscreen.

## 2026-12-22

I worked on the flatgame maker in the AM and solved the bugs that had been bothering me: I had been using the wrong rotation (degrees, without converting to radians). I also wasn't correctly checking the next space over when a character was moving. But it's solved now, Collisions DONE. I also added in the ability to rotate left OR right. Only having one-way rotation had been driving me a bit mad. Next I'll turn to work on the animation system. 

In the afternoon I visited LACMA and I enjoyed the new building and installed works.

## 2026-12-21

I worked on a *no-input mixing board* setup using the Koma Field Kit, Zoom multistomp and H5 recorder today. I did some recording. I'll likely record a number of recordings and studio edits.

Hiking earlier today in Elysian and yesterday in Griffith Park. A visit to one of my favorite taco spots on the eastside by day, and to koreatown in the evening.

## 2026-12-20

I'm in LA. I've visited the beach so far and I'm visiting friends.

I set up my grad school Macbook Air laptop (11 years old) with antiX linux, which I'm a [huge fan](https://leetusman.com/nosebook/fixing-macbook-trackpad-antix) of lately. I've also purchased a used more recent machine that should arrive hopefully before the new year that's actually a double of the machine I owned that died so hopefully I can just move my hard drive over to it. In the meantime I'm really happy with this older computer. It's compact and with antiX it runs super fast. You can't tell it's a decade old! Especially with using Vim (classic), the lightweight i3wm and L5 which is itself super lightweight.

![abstract textured blocks]({{"/images/log/airports.jpg" | absolute_url}} "abstract textured blocks")  
*generated visuals to accompany the music for airports work*

Today I ported over a p5.js project to L5 that I made 7 years ago that is essentially a 'version' of Eno's music for airports, even using the original tape samples but with my own visual blocks that are procedurally generated to accompany it, reminiscent of Bloom or Thursday Afternoon or other Eno style program. The change to working on sound is due to kicking off a thread where several of us are discussing building out the L5 sound library. But I do want to get back to trying to finish up the flatgame maker.

## 2026-12-16

New twin albums out! with jayrope.

[Wampelei](https://jayrope.bandcamp.com/album/wampelei)

[Belly-shaking](https://exquisitecorp.bandcamp.com/album/belly-shaking)


![Abstract image with gold, black, green]({{"/images/log/wampelei.jpg" | absolute_url}} "Wampelei album cover")  
*[Wampelei](https://jayrope.bandcamp.com/album/wampelei) album cover, with music selected by ExquisiteCorp*

![Abstract image with gold, purple, black]({{"/images/log/belly-shaking.jpg" | absolute_url}} "Belly-shaking album cover")  
*[Belly-shaking](https://exquisitecorp.bandcamp.com/album/belly-shaking) album cover, with music selected by jayrope*

> An artist-programmer professor from Brooklyn and a player-composer from Berlin meet online on the Fediverse, sharing music. Later they meet in person with their modular synths in Berlin and record almost 2 1/2 hours across two summer afternoons with breaks for tea, coffee, and conversation. It sounded great, so why not publish it? Now with 6400 kilometers distance between them a practical decision is made: to give their work some structure they each make selections from the original jam recordings, producing two related but unique twin albums. The musicians don't listen to each other's selections until the moment of the final stage readying for release, thus preserving their surprise and joy. And now that moment passes to you.

Recorded August 2026

The album cover artwork was produced through passing back and forth processed image files between the artists, starting as photographs, manipulated through manual image editing (Jayrope) and procedurally-generated creative coding with [L5](https://l5lua.org) (ExquisiteCorp).

ExquisiteCorp presents jayrope's version on [https://exquisitecorp.bandcamp.com/album/belly-shaking](https://exquisitecorp.bandcamp.com/album/belly-shaking) and jayrope presents ExquisiteCorp's on [https://jayrope.bandcamp.com/album/wampelei](https://jayrope.bandcamp.com/album/wampelei).

credits

Sounds adjusted by Ian Kristof at Echo Coordinate. Berlin, DE.

## 2026-12-14

Yesterday we held the L5 Contributors Conference to great success! Today I [posted a report](https://notapipe.itch.io/l5/devlog/1862223/report-from-the-l5-contributors-conference-december-2026). Discussions were so positive and the community is healthy! I'm so excited to collaborate with these folks in the months (years?!) ahead. There are so many plans in the works.

In the evening, my laptop died! The screen sputtered, the power failed, couldn't restart it. Really bad! Thankfully I am really good about backups so I don't think I lost any work. I'm working from my desktop studio computer now.

Today was lots of end of semester school work, checking out the student final projects in Drawing, Moving and Seeing with Code. There are some great student projects and games. I was so pleased. 

![album cover showing inversion filter on closeup and distorted skewed images of synths]({{"/images/log/album-generator1.jpg" | absolute_url}} "close-up image distorted and filtered showing synths")  

In the evening I worked on an album cover generator for the upcoming twin albums with Jayrope that we recorded last summer in Berlin.

## 2026-12-12

Visited Larpa to prep for L5 Contributors Conference Sunday. In afternoon/evening I visited the Synth Library NYC 5 year anniversary festival at Nowadays. In the later evening I worked on finishing up polygon collision detectionin prep for adding it to the flatgame maker software I'm working on. I got pretty stuck for a bit on trying to figure out how to know the vertices of a randomly placed and sized and rotated rectangle, but found some really [old forum posts](https://stackoverflow.com/questions/622140/calculate-bounding-box-coordinates-from-a-rotated-rectangle) that helped clarify things, combining that knowledge with Jeff's polygon collision detection algorithms tutorial so that I could implement in L5.

## 2026-12-11

I worked on porting Jeff Thompson's Collision Detection example of Polygon/Polygon overlapping to L5, which I'll be applying in the flatgame builder I'm working on.

![polygon/polygon overlapping example showing a blue pentagon and a polygon shape]({{"/images/log/polygon-collision.jpg" | absolute_url}} "polygon collision example")  

Later this winter I may port Jeff's whole book to L5 and make it an available collision detection library.

## 2026-12-10

Today was my last in-person class of the semester. We had a Flux Factory field trip to visit NYC Resistor and see work-in-progress by Ranjit.

In the evening I worked on the flatgame maker software and added a preliminary collision detection algo (using the dist() function) and a collider toggle. I thought my life would be easier with circle/circle detection but that won't really cut it for these rotated quads. I'll need to review its implementation in the [Collision Detection](https://leetusman.com/CollisionDetection/) book by Jeff.

## 2026-12-09

In flatgame development I added a selector. I implemented the ability to raise or lower an image object, after feedback from *and*. The player image can be selected, controlled with arrow keys. Clicking play/edit button switches between these play and edit modes. The game's overall UI is fixed but the player icon is clamped to center of screen now. 

## 2026-12-08

I did some preparation for the L5 Contributors Conference. In the evening I hosted the Permacomputing NYC meetup with Soft Circuits as guest speakers. 

I've been working a bit on the the Flatgame maker software in L5 for DecemberAdventure. It now has drag and drop implemented for audio in addition to images. Dropping a mp3 or wav sets the soundtrack. There are now 2 modes in the flatgame maker: edit and play, with a button to switch between. If you click and switch to play the soundtrack begins playing, the individual image UI buttons disappear. If you click to switch back to edit the soundtrack stops and buttons reappear. I have a 'rotate' option for each image. And I refactored the code a bit to squash some bugs. I started planning a bit of a DSL for exporting and importing individual flatgames into the flatgame maker software.

## 2026-12-07

I worked with a bunch of students on their final project for Drawing, Moving and Seeing with Code. In the evening I continued work on the flatgame maker, adding in some icons, the ability to rotate, and some bug fixes.

## 2026-12-06

On Amtrak train ride today I worked on a *flatgame* maker in L5. I implemented fullscreen/windowed mode, image sprite import/drag and drop, sprite (re)positioning, sprite resizing, player selection and player movement. Still lots to do. It's starting to take shape.

## 2026-12-05

Worked on trying to replicate aspects of Marcel Duchamp's [Anemic Cinema](https://www.youtube.com/watch?v=mi-4P5bOlNs) (1926) that I saw recently at MOMA. 

![rotating nested circles]({{"/images/log/duchamp-cinema.jpg" | absolute_url}} "rotating nested circles")  

## 2026-12-04

School meetings and holiday day today. Cooking and not much coding or artmaking today, though I did try a few edits to yesterday's snowshrooms project. I didn't keep it however. In the evening I tested out an alternative website build system for L5, using [properdocs](https://properdocs.org/), a fork of mkdocs, with [materialx](https://github.com/jaywhj/mkdocs-materialx), a fork of material for mkdocs. The goal was to see if these could be a drop-in replacement for the current site ssg and theme. In short, yes, it immediately worked. Will these be good longterm? Hard to say but I am feeling cautious. They each only have one maintainer, are recent forks, and have no clear anti-LLM policy. But at the very least, it's good to know there is something that works to take us through for a while if mkdocs breaks.

## 2026-12-03

![snowshrooms screensaver]({{"/images/log/snow2.jpg" | absolute_url}} "procedurally-generated snow-covered platforms and falling snow")  

I had office hours, ran some errands, then a long train ride. I implemented basically a similar project to yesterday's procedurally generated platform terrain but coded it in L5 today. I finished it up in the evening, added interactivity (generate new snow, change the wind, add more snowmen (snow-people?). The [snowshrooms](https://notapipe.itch.io/snowshrooms-screensaver) screensaver is now up on Itch.io.

## 2026-12-02

I had office hours and taught for 4 hours today. It was the last day of the semester for Programming Games and students were working on their final game projects, mostly platformers. I taught a bit about procedural generation for level design and showed some demos. While helping some students I demonstrated how to procedurally generate organic shapes for a platformer, and then I ended up continuing to work on it during my train ride home. Then at home I kept working further until I got a demo and I uploaded [Mushrat Escape](https://notapipe.itch.io/mushrat-escape) to Itch, warts and all. 

![a procedurally generated level in Mushrat Escape]({{"/images/log/mushrat.jpg" | absolute_url}} "a procedurally-generated platform level in Mushrat Escape")  
*a procedurally-generated level in [Mushrat Escape](https://notapipe.itch.io/mushrat-escape)*

## 2026-12-01

I'm participating in [DecemberAdventure](https://eli.li/december-adventure) again this year. It's the 4th year! Here are my past years: [2025](https://leetusman.com/nosebook/log/#december-adventure-2025), [2024](https://leetusman.com/december-adventure-2024/), [2023](https://leetusman.com/december-adventure-2023/). This log you are reading actually grows out of my past participation - since I enjoyed keeping a log of my projects so much in 2024 I just kept it going and started this minilog in January of 2025, which means it's almost the 2-year anniversary of this log. It's also been almost 10 years since I started this current blog, though I've been posting online since February 2010 elsewhere (previously on tumblr), and have had my own websites/domains since 2004.

Today is also the 10 year anniversary of the Ghostship warehouse fire, where my friend Jsun and [35 other people passed](https://extras.mercurynews.com/ghostship/). I met Jsun through the experimental music scene, but I'm not sure 100% where - probably somewhere online. Tumblr? Flickr? Myspace? We played shows together in the bay area and I stayed with him when I came up to perform at experimental performance nights. He was a tremendous musician and incredibly generous. A huge loss. 

![Tribute website to Jsun McCarty]({{"/images/log/jsun-site.jpg" | absolute_url}} "A website dedicated to the work of musician Jsun McCarty")  
*[Tribute website for artist Jsun McCarty](https://leetusman.com/jsun-mccarty)*

Today for the first day of December Adventure 2026 I did some needed maintenance work, going through the [website tribute to Jsun](https://leetusman.com/jsun-mccarty) I built 10 years ago, when I was not particularly experienced with HTML/website design. I had picked a cc-licensed html/css template from [HTML5UP](html5up.net), choosing it because it was simple, didn't require vendored JavaScript, complex CSS preprocessors or externally-hosted assets. Funny how I still value this kind of design, for its resilience. And sure enough, the site still works without having touched it for 10 years. I think if I built a new site today I'd make a different design, but the current design for the archive works fine, so I decided just to fix anything broken, particularly linkrot. I went through all of the links, updated and changing any pages that now lead to 404 messages or are otherwise broken, and I replaced missing pages with archived site copies from the Internet Archive Wayback machine. 

I hope the site lasts a long time. At least another deacde. It's always a good time to listen to Jsun's music. He was massively prolific. There are dozens of albums. Now imagine how much music there would be if we hadn't lost him. I recently picked up 3 of the [Coral Remains](https://coralremains.bandcamp.com/) albums on bandcamp and I recommend listening to them while going through the tribute site [Info and Archive of Jsun McCarty Music Projects](https://leetusman.com/jsun-mccarty/).

Later in the day I completed my NaNoGenMo 2026 project, which is now called 1234 Essential Metal Albums. Code, html output and a pdf file can be found in its [project repo](https://github.com/lee2sman/metal-album-reviews-nanogenmo). NaNoGenMo is an annual tradition of generating "novels" in the month of November. This year I used L5 with L5-tracery, which I forked from lua-tracery last month and made work with Love2d and L5. 

Example generated album:

![Generated metal album review, created in L5]({{"/images/log/metal-album.jpg" | absolute_url}} "A generated metal album, created in L5")  
*[Screenshot of a generated metal album from 1234 Essential Metal Albums](https://github.com/lee2sman/metal-album-reviews-nanogenmo)*

For the project I found an average generated "album" was 35 - 45 words so I divided 50,000 words by that number, then saw that 1,234 was a nice sounding number, and named the result 1234 Essential Metal Albums.

I think I should put more work into refining the grammar file for this as the sentences don't always make good-enough logical sense. But I feel like this is about as far as I want to go with it right now so it's now online.

Maybe the funniest part of it is that each generated album review has the name of the reviewer. I use the Corpora repository initiated by Darius Kazemi (and that I've contributed to periodically) and found a great list of wrestler names, so that's why you'll occasionally find an album reviewed by Andre the Giant!

## 2026-11-28

Bumped L5 to v0.2.6 on its website, github and itch. This contains the updated get() function that can grab a whole canvas, offscreen buffer, or individual pixels from these. I also added in some basic error checking and an error message within image() if one accidentally tries to draw something that isn't an image, to make it more clear where the mistake lies. I updated the [get()](https://l5lua.org/reference/get) reference page.

## 2026-11-27

An initial [video recording of Bodies of Flora performed at the Zimmerli Art Museum](https://youtu.be/QOEByt8pgPg?si=LE0ntpJvOcPRLqet&t=2668) is now live.

I received a question about L5's get(). Specifically, could it work like Processing/p5 where you specify an image rather than just pulling from elsewhere on the current canvas? I realized that it couldn't so in the late evening I worked to try to implement that functionality. First I considered trying to add a metamethod that would allow a syntax like *img:get()* but I couldn't figure out an implementation that wasn't too brittle. Instead I extended the current get() function to allow passing in an optional image argument like *get(img, x, y, w, h)* for example. It needs a bit of testing before it gets merged. And I realize it diverges a bit from the Processing/p5 style for this one but I think it can't be helped.

## 2026-11-23

Have had a super-packed week. Last Wednesday was a student algorave I organized with my students at Passage Gallery. I performed modular synth as the opener and between-act music. All of the performances were pretty different and great. Really great sounds and sights. Thursday was my performance with Sue for her Bodies of Flora project. I played a live score. We had an audience just over 100 folks. Big success.

Today my [interview with game designer Blake Andrews](https://rhizome.org/editorial/2026/nov/23/artist-profile-blake-andrews/) was published to Rhizome. I'll follow this with the audio interview on Artists and Hackers soon.

![2 laptops with smiling dogs desktop images]({{"/images/log/blake-laptops.jpg" | absolute_url}} "2 laptops with smiling dogs desktop photos")  

The recording of our Open Assembly talk earlier in November is [now live](https://youtu.be/y-iF5JrJgA4?si=VPEI-XKW6JV_oEig&t=2837) (time-stamped: we're at 00:47:16).

## 2026-11-17

The Open Assembly talk went well. All the talks were short and sweet.

Practice for live coding algorave Wednesday and performance with Sue at Zimmerli museum Thursday.

![Hydra-phobic algorave flyer]({{"/images/log/algorave.jpg" | absolute_url}} "Flyer for Hydra-phobic algorave performance")  

I put out a new [monthly newsletter](https://buttondown.com/leetusman) after taking off the previous month.

## 2026-11-11

I fixed a minor bug in L5 where L5 ignored or improperly set up the canvas size in some circumstances when using a conf.lua file to set parameters such as window width and height. Now fixed in love.load() and pushed in [v0.2.5](https://github.com/L5lua/L5/releases/tag/v0.2.5). This fix was a result of doing some tests after some online conversations with rainruse on improvements and refactoring in L5.

On Monday I organized a panel of my students to do a mini livecoding performance for some university guests. On Tuesday the Permacomputing Meetup NYC talk with Bryce about the Demoscene went really well. Today I had Jackie Liu come speak to our New Media and Programming Games students. Lots of questions. I think her combination of using the form/'package' of games, and websites as well, but injecting personal stories, experimental narrative, and hand created images from risograph or drawings is extremely compelling. The students seemed like they dug the work.

Today I met with Film and Media Studies. I'll be designing their film festival website. I proposed using Kirby on the backend, so that others can edit the blog/site later after I design it. I'm going to have Max draw all of the assets for the website. Tonight I set up the starterkit on Kirby and poked around a bit, re-acclimating myself. Caleb and I used it when we built the [Gas Gallery](https://gas.gallery) site a couple years back. I also re-evaluated Wix and Cargo as other potential ways to build the site, but I don't like that Wix is just a LLM frontend now, and Cargo's templates didn't seem to serve a film festival's needs. It would take me as much effort to figure out their system and redesign it as designing from scratch I think.

Sam and I prepped our talk on L5 for Open Assembly, an online conf organized by Processing Foundation.

## 2026-11-06

[I'm Bald](https://notapipe.itch.io/im-bald), a short game poem, is now live on my Itch page.

In the evening I worked on a silly homage project to Steve Reich (for his 90th birthday), a piece directly referencing and remixing his piano Phasing Piece. I wrote it in L5 in about 45 minutes or so. It seems like a good fit for Glorious Trainwrecks, but I don't know if there's a "game" in there or not.

<iframe loading="lazy" width="560" height="315" src="https://www.youtube.com/embed/3hQgaYzQ7mc?si=GJmF82hhzpFnWH1s" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## 2026-11-04

I have a post [What is a Processing and p5.js library?](https://processingfoundation.org/blog/what-is-a-processing-p5-library/) on the Processing Foundation blog. It's a summation of ideas from the paper [Processing/p5 Defined Through Practice and Learning](https://ieeexplore.ieee.org/abstract/document/11667389) ([link to pre-publication copy on arXiv](https://arxiv.org/abs/2608.26614).

I also posted on my own blog this week about various Linux and alternative distros such as [antiX](https://leetusman.com/nosebook/antix).

## 2026-11-03

I forked lua-tracery to [L5-tracery](https://codeberg.org/L5lua/L5-tracery) for procedural text generation through creating story-grammars. My students are using it for their projects this week.

Sam and I rehearsed our talk for [Open Assembly 2026](https://processingfoundation.org/programs/open-assembly/) online November 12. 

rainruse cleared out a number of issues, building out [an automated way to run the examples sketches](https://github.com/L5lua/L5/pull/36) in L5. Thanks!

I taught neighbors how to patch a flat bike tire. I voted. Other things happening on the home front.

## 2026-10-30

Rehearsal with Sue tonight for the upcoming [Bodies of Flora](https://zimmerli.rutgers.edu/event/bodies-flora-conversation) performance later in November.

I did some debugging and then put up an early version of the [L5-launcher](https://codeberg.org/exquisitecorp/L5-launcher) that I created for the L5 Cyber Cafe.

## 2026-10-25

I gave a short presentation on [DIY Cultures, Online Spaces and Experiments in Archives and Zines](https://leetusman.com/presentations/diy-web-culture) for School for Poetic Computation's Zine Making for the Web today, along with Mariame Kabe and Tega Brain. Rather than use slides I link surfed. We had a great conversation with the students after, and I enjoyed being in community with everyone.

## 2026-10-24

Back to hacking on L5, with more folks offering to contribute to the codebase.

On a bit of a lark, desiring to create a world map using [equal earth projection](https://en.wikipedia.org/wiki/Equal_Earth_projection) I tried to make a program in L5 to render the world, using a dataset from 2006 of the Earth's landmass, rendered as coordinates.

Here's a version showing colored dots in cities (or areas) that i've visited in the world.

![a world map showing equal earth projection, with colored dots in a selection of cities]({{"/images/log/world-map.jpg" | absolute_url}} "A map of the world showing equal earth projection")  

You can see there are bugs here, probably relating to enclosed polygon drawing of convex shapes.

I may hack some more on this, then turn it into a blog post or an example on the L5 website.

## 2026-10-22

I spent less time on the computer and more time biking, dancing and playing games with friends and loved ones these past couple weeks. That and lots of admin and teaching work at school. 

Last week Paper Bag Team spoke at the Permacomputing NYC meetup. Their [slides](https://leetusman.com/archive/vape-synths/) are up on the Dig Archive. 

Nilay Kumar implemented a [color persistence bug when fullscreening](https://github.com/L5lua/L5/pull/32) in L5 (thanks!). 

## 2026-10-06

Processing Community Day NYC went incredibly well. There were 300 people registered to attend. The L5 Cyber Cafe worked beyond my wildest dreams. I loaded antiX linux onto 5 of the 6 computers and had Haiku running on the 6th. We had over a dozen submissions to the [L5 Community Jam](https://itch.io/jam/l5lua-community-jam) and showed them with my L5 launcher on all of the computers, which ranged in age from 2005 to 2015. I've written up an [extensive post](https://leetusman.com/nosebook/l5-cyber-cafe-pcd2026) about it, and I hope to write more about it and host it in other spaces and exhibits. 

During the conference I met several people that use L5, and they showed work in the open projector. Sam and I led a workshop Creatively Permacomputing, An Intro to Creative Coding with L5, with a room full of people. That was fun. Also, due to the jam we've found some new contributors and people reporting bugs, which is great.

## 2026-09-30

L5: Pushed a fix to setting window size on Wayland compositors.

In my office today I found an old laptop of mine that I believe I got from the trash at UCLA about a decade ago or more. I brought it home and determined it was from 2005! I installed the latest 32bit antiX Linux (Debian), then LOVE and then L5 and downloaded and run a number of my L5 programs. Running these max out the computer's puny CPU but many do run, after a bit of a startup lag. Really excited to see one premise of L5 borne out, to be able to run the same program on 21 year old hardware! Will be exhibiting this Saturday in the L5 Cyber Cafe for Processing Community Day.

Some L5 Community Jam submissions are coming in.

## 2026-09-29

The [L5 Community Jam](https://itch.io/jam/l5lua-community-jam) began Friday! We are about halfway through the jam week, with 3 1/2 days left! 4 entries so far, but I expect most to come near the end. I submitted [Photocrapier](https://notapipe.itch.io/photocrapier), something I had begun before the start of the jam (which is fine for the purposes of this jam). I've added sounds of the photocopier, which has added a needed extra touch that improves the feeling a lot, even if it has no bearing on the rendered images. ll try to polish it up a bit more, with some better UI design, but I'm happy with this v1 so far.

I'm having fun teaching live coding this semester. Actually, I'm not so much teaching as getting out of the way of the student's ethusiasm. I think it helped that i have a previous student of mine as the Teaching Assistant who is demonstrating their own skills. And I have some low stakes 'performance' jam each week of class for the past couple weeks where i ask students to 'perform' or basically jam out for just 3 minutes, which doesn't seem like a lot. We've had one student get deep into midi and bring in their synthesizer, using Strudel with Ableton Live. I didn't teach any of this. They're excited so they're going deep. We'll host an algorave at the end of the semester.

In L5 dev work Sam and I met earlier today to prep for our presentation/workshop at the upcoming Processing Community Day NYC saturday. I'm working with a contributor to solve a scaling error in size() on Wayland compositors. I will do some testing on Windows and Retina Macs at school this week. I've also added the [CONTRIBUTORS](https://github.com/L5lua/L5/blob/main/docs/CONTRIBUTORS.md) doc to the L5 repo, so that we're recognizing [all contributors](https://allcontributors.org/en/), but I've not set up a bot to do automatically add to this doc based on posting to issues, as I want to minimize our reliance on GitHub infrastructure as much as possible so we can port everything to Codeberg or another forge later. Instead I'm opting to edit the document by hand. 

## 2026-09-22

I spoke on Moon's Bi-Weekly World of Processing live program on the Processing Discord today. That was fun. I gave an intro to L5, its motivation and how it worked, showed some example programs and the website running in various browsers. I talked about the upcoming [L5 Community Jam](https://itch.io/jam/l5lua-community-jam). It was nice to be in community with the Processing team.

Joe messaged me that the Collision Detection book site was down so I messaged its author Jeff Thompson and then rehosted a [static mirror copy of Collision Detection](https://leetusman.com/CollisionDetection/) and as a [compiled book](https://leetusman.com/archive/collision-detection) on the Dig Archive. This is a fabulous learning tool for learning to code, and to come back to when I need to see some example code. The code examples are in Processing on the site, but the ideas are useful for other languages including JS, Lua, etc. At some point I'd like to port them all to L5. It's a tremendous resource.

Jeff's original site relied on php very minimally, but php is an extra point of failure and the site wasn't currently loading. I notified Jeff but in the meantime I rehosted the site exported as a static site with vanilla HTML, CSS, js, plus it vendors processing.js (1.4.1, which is over a decade old!) and jQuery. Thanks to Jeff for the Creative Commons licensing CC BY-SA. Despite LLM companies abusing this license to ingest into their corpora, then meted out through chats that they charge money for, in addition to other ethical issues, the sharing of these kinds of resources has meant a lot to me and I've learned so much from open source and creative commons licensed works in immeasurable ways.

## 2026-09-20

I sent out an [email newsletter](https://buttondown.com/leetusman/archive/l5-community-jam-new-music-and-workshop/).

We are announcing the [L5 Community Jam](https://itch.io/jam/l5lua-community-jam).

I put up a new album on my self-hosted music website. These are recordings from the music rehearsal studio at Flux Factory.

<iframe loading="lazy" src="https://exquisitecorp.institute/45-million-years/embed/all/" style="border: none; height: 49.6px; min-width: 480px;" title="Audio player widget for &quot;45 million years&quot;"></iframe>

## 2026-09-15

Some warm-up studio practice today building a dazzle camouflage generator. I've been seeing this pattern all over some construction banners in the city.

![code and image written in L5 showing dazzle camouflage generator]({{"/images/log/dazzler.jpg" | absolute_url}} "Code and image written in L5 showing dazzle camouflage generator")  

## 2026-09-12

I completed a simple page for my unorganized browser [bookmarks](/bookmarks). This was a pretty rapid project I started a couple days ago. I had started by exporting my bookmarks as HTML from Firefox, then creating a blank CSS stylesheet and building it out from there. I used regex in vim (classic) to remove some extraneous metadata embedded in the links. It's not meant to be much of a public facing page, it's more of something I can use for plonking down and finding things I may want to revisit later.

## 2026-09-10

Finally I updated my [self hosted exquisitecorp faircamp music site](https://exquisitecorp.institute/). It has been a year! I couldn't get faircamp to build on Void Linux due to Rust dependency hell. I do wish Faircamp was 'finished', and not a rust project, and didn't rely on JavaScript, but so it goes. I'll be adding more recordings this fall.

I am working on a new podcast episode / interview. It's in the can, transcribed. I wrote an intro and outro, and it will be in conjunction with a published interview elsewhere (more info soon). I'm looking forward to releasing it.

## 2026-09-09

I tried out adding colors and fonts to the quilt poems but I wasn't happy with the appearance. It took some math trickery to get things working since each font has its own leading and baseline. But the aesthetic didn't do much for me. Also had some trouble getting the web builder to work as i expected on itch. Will try again but on my own site I guess.

Started building out my own personal bookmarking site. Mostly just using CSS with Firefox bookmark -> export.

![a mockup of a bookmark links page]({{"/images/log/basic-bookmarks.jpg" | absolute_url}} "Mockup of a web bookmarking page")  

## 2026-09-03

I took a 2 hour Amtrak train tonight and made a ton of progress on my converted quilt poems project. I have a working format that appears quite similar to the one I use for the Daily Quilt Poems output. Continuing from yesterday's progress on the codebase, I switched from a grid system to a line of text system. Rather than use a grid of standard block and fill the grid with words from a pattern I instead actually write the text out now as lines of text on a page. If a block is supposed to be a certain width (because the word above is longer, for example), then I'll pad the current word block with spaces surrounding.

![quilt poems generated in L5]({{"/images/log/quiltpomes-wip.gif" | absolute_url}} "quilt poems generated with L5")  
*work in progress: quilt poems procedurally generated in L5, black and white single font version test*

I'm pretty happy with the progress now, but it's all just the two color black and white. I think I want to keep working some more and try out using different fonts and maybe colors (or background color block) for various words. I also want to test out using the love.js web builder and creating a web build for testing. If all is successful I hope to deploy this new version, but I want to compare to fengari to test page size / bandwidth and cross-platform (desktop vs tablet vs phone) output. And maybe this sounds silly, but I trust my own codebase a bit more than Fengari's potential longevity (or not), even though L5 is younger as a library.

## 2026-09-02

Some work in progress started tonight: I'm revisiting my visual quilt poems project that procedurally generates visual poems laid out like patchwork quilt patterning. This was prompted by putting my [Quilt poems: Encoding Craft Traditions as Generative Poetry](https://leetusman.com/archive/quilt-encodings/) paper from the ELO conference proceedings this summer online on the ➘Dig Archive site. Incidentally, this might be item number #100 on the site, and there is a [RSS feed for added items](https://leetusman.com/archive/feed).

I want to update or make an alternative form of the [Daily Quilt Poems](https://leetusman.com/projects/quilt-poems/) that uses multiple fonts, maybe color, and perhaps rotates words. But I didn't want to faff around with fengari as I'm really more comfortable with L5 and I feel more confident in its longterm life as this turns into a multi-year project, something that I revisit and may want to change periodically and build up different variations.

Tonight I went in and implemented the part that picks 8 random words for each quilt's 8 different colored blocks from the selected quilt pattern. Then I implemented a function that calculates the width of the widest line of text from a quilt-poem. Next step is to kind of work backwards and figure out where to start drawing each quilt poem on screen. The translated x position should be (in pseudocode) *width/2 - quilt_max_width/2*, and I'll have to also get the max width of each column and pad out words as I write across. But if I want to have a different random font for each of the 8 words then my calculations will get a bit more complicated as I'll need to test the max_width of each word in its font and not just the max_width of an entire line of the same font. This will be a good test of my textWidth() implementation in L5!

I'm taking a train trip tomorrow, so hopefully I'll get some time to finish this up or push it forward. Once finished I want to test exporting for web with alexjgriffith's [LoveJS Builder](https://codeberg.org/alexjgriffith/lovejsbuild).

## 2026-09-01

Began teaching L5 in [Drawing, Moving and Seeing with Code](https://leetusman.com/dmsc_fall2026). Immediately we discover a strange macOS/iOS-only bug with noise(). The bug was [easy to fix](https://github.com/L5lua/L5/commit/734b627131194c066404d478ccc758c9f65619e4). Basically, Silicon mac and iOS don't use the jit compiler and fallback to C++ ffi implementations of math functions, and my error (sending through nil arguments if only 1 or 2) was fixed by passing through varargs.

Updated my [pages](/pages) page with listings/links to past talks and workshops. 

Added links to our published articles [Processing/p5 Defined Through Practice and Learning](https://ieeexplore.ieee.org/document/11667389) from Computer, vol. 59, no. 9, and [Designing L5: A Permacomputing Approach to Creative Coding](https://arxiv.org/abs/2606.18481), published in the proceedings of Computing Within Limits 26. Both were co-written with Kit Kuksenok. I also added my talk and paper on [Quilt Poems: Encoding Craft Traditions as Generative Poetry](https://stars.library.ucf.edu/elo2026/narrativesandworlds/schedule/8/) for ELO 26: Unsupervised.

## 2026-08-25

![pixelated inkspots spread on the canvas]({{"/images/log/inkspot.gif" | absolute_url}} "An algorithmic pixelated series of inkspots grows and take over the screen")  

Is there anything more satisfying than this implementation of an inkspot algorithm? I read about this algorithm in [julie's blogipode](https://tech.julipode.net/inkspot) and even picked up the [book](https://archive.org/details/cellularautomata00toff) where she learned about it, which turns out to be written with all example code in FORTH! Anyway, I read the concept, then thought, how hard could it be to implement in L5? 

The rule is: A blank pixel is dead. A colored pixel is alive. If any spot on the grid has exactly 3 neighbors alive, or if the spot currently is alive, then that spot becomes or stays alive the next frame that the grid is drawn. Thus the name inskpot, since it floods/spills out. So basically I created a 2-dimensional table in Lua to hold each pixel's state as alive or dead. Then I created a second grid the same size and just cycle through.

In an hour or two I was good to go with my first implementation. I've tried different speeds, algorithm variations and the like. I'm excited to teach this in my [Drawing, Moving and Seeing with Code](https://leetusman.com/dmsc_fall2026/) course [in](in) a couple weeks.

Speaking of which: today was the first day of class for the semester, and I taught all afternoon. I think it went well. We did programming in Apple LOGO ([class notes](https://leetusman.com/dmsc_fall2026/LOGO/)) and then in a web-based [JS LOGO IDE](https://calormen.com/jslogo/).

During class students spent time implementing a flag, based on this [Turtle Bunting Vexillological Reader](https://leetusman.com/archive/turtle-bunting/) I've collected in Dig Archive.

I hadn't coded in LOGO in a while so it took me some time to get back into the swing of things implementing functions with arguments and the like. I really enjoy the tooling of the JS LOGO IDE. I feel like its ideas should spread to other code editors, maybe even one I build someday.

![a flower drawn in Apple LOGO]({{"/images/log/logo-flower.jpg" | absolute_url}} "a geometric flower drawn in Apple LOGO")  
*An algorithmic 'flower' drawn with Apple LOGO*

Apple LOGO has its pleasures but I couldn't figure out how to overwrite a previous iteration of a function if I made a syntax error! And the lack of much editor tooling makes it a bit clunky to work in. But it was fun making work in it and sharing the experience with students, who seemed to get a lot out of it. It was a good reintro to just working with code in a low stakes kind of way to help us get started after the summer break.

I should also mention I created my own implementation of basic Turtle Graphics in a LOGO-like lang implemented in L5 this summer. Technically, it's minimal LOGO in L5 in Love in Lua in C. Anyway, I'll have to get it online at some point.

## 2026-08-24

Sam wrote a [wrapup blog post](https://notapipe.itch.io/l5/devlog/1637540/l5-summer-round-up) on their work on L5 this summer for the Summer of Code. It's been great working with them this summer.

In the past week I've transitioned to prepping for the semester, which begins tomorrow! I'm teaching Drawing, Moving and Seeing with Code - which will focus on using L5; and CS1, which I'll teach with Processing/Java, and Programming Games, which will be taught with Pico-8 and Love2d. What a busy semester!

I've set up my old/new Studio Computer again, an Alienware Aurora desktop, which I'm running antiX Linux on. I struggled to set it up, until I realized the old hard drive was busted, and ordered a replacement that is now in the machine. Now it's humming along, working well. I wrote a little about it in today's post on [Lowertech Repairs](https://leetusman.com/nosebook/lowtech-repairs).

## 2026-08-18

<video loading='lazy' preload='none' width="320" height="240" controls>
  <source src='{{"/images/log/l5-launcher.mp4" | absolute_url}}'  type="video/mp4">
Your browser does not support the video tag.
</video>

I've gotten much more of the L5 launcher project done, adding scrolling, settings and theme options, mouse control, and exporting project folders as self-contained *.love* files. 

I've made a few amoeba-like / self-painting programs in L5 these past few days. I also had some unproductive time trying to wrangle my old studio desktop computer to run but it seems a harddrive had a failure or needs a new SATA cable.

## 2026-08-14

![A mockup of the L5 launcher]({{"/images/log/launcher-mockup.jpg" | absolute_url}} "A minimal text-based menu program for launching L5 projects")  

Today I visited MOMA and saw the Duchamp retrospective. In the evening I cooked mapo tofu, then built out a first iteration of the L5 Launcher, clearly inspired by Adam Ledoux's [Bitsybox](https://ledoux.itch.io/bitsybox) design.

## 2026-08-12

Sam and I met to start to wrap up the work of their official GSOC contributor season they've been working on L5. It's been a huge boon to the project to have them be a part of it this summer. They've pushed some updated tutorials and video walkthrough for install of the L5 extension for VS Code/VSCodium. We began planning a L5 jam to run on Itch this fall, tested out some packaging/distribution options for later versions of the L5 extension, and communicated with the Usability Studies team working with us at UW. Yesterday on the plane I completed a draft of all of the annotations for L5. I showed them to Sam today. I put in a few dozen hours so am hoping it's actually useful and not just feel like busywork I did. I'll check the work before publishing. I also added a simple screenshotting tool to L5 by pressing Control-S (will be deployed when the annotations go live), based on conversaton with Olivia, creator of [Hydra](https://hydra.ojack.xyz/).

In the evening I made a first draft of a minimal dice roguelike game using L5 and images from the Metropolitan Museum's online collection of public domain images. Selecting suitable images to use took me as much time as programming, but I eventually found Unai no tomo: [Catalogues of Japanese Toys (1891–1923)](https://publicdomainreview.org/collection/unai-no-tomo), which look incredible, that I discovered through the Public Domain Review's [Public Domain Image Archive](https://pdimagearchive.org/images/5f6c28f7-8505-49dc-bd1e-5c132274cff8/).

## 2026-08-11

My last week and a half in Berlin I mostly spent with friends and visiting museums and cultural events. I was one of the presenters at the School for Poetic Computation event held at Trust (with Todd as host). It was great to have my Berlin and NYC friend community come together. In L5 I finished up a draft of the annotations, and while doing so completed a couple dozen bug fixes in L5 and documentation improvements. On my last day Janek and I met and record an hour and a half of music. There were definitely some gems there and he seems motivated to turn it into something finished. 

## 2026-07-31

Last day of residency at ZK/U. Afternoon DIY modular case repair with Janek, then we recorded an hour of music. Evening meet up with friends and an art opening. 

## 2026-07-29

Attended Show Us Your Screens at Offline tonight and saw 90% of my friends from Berlin in one place! Gave a short presentation on my recent projects and L5, and even performed with [n0iseband](http://notapipe.itch.io/n0iseband). 

Working on some bug fixes in L5 as well as the work adding annotations to the library. Received some L5 pull request written by LLM - nope! Clarified explicitly that isn't allowed.

Recent forays to 90mil, another club, and Reethaus this weekend. BBQ at ZK/U last night.

## 2026-07-24

![screenshot from Easy Read / Hard Read](https://leetusman.com/assets/img/projects/easyread-hardread/4.jpg)  *screenshot of my artwork Easy Read / Hard Read*

The Openhaus at ZK/U last night was a huge success, with several hundred people visiting. My studio was packed all night and I felt great about the works I showed and had conversations with visitors that I really enjoyed. It was also so great to see old friends come by (Chinendum, Camille, Arne, Leon, Lettuce, Grayson, Ste--, N--, ... ). I played what I think was one of my best sets, and I did manage to record this time. Not everyone was ready for a hard ambient noise (need some more adjectives here) set maybe, but I think I was in peak form as I transitioned from woodwind to effects to wall of synthesis and back. I definitely pushed the levels into the red, so hopefully the clipping doesn't ruin the recording. We'll see next week as I work on some audio projects, as I'll be trying to get more of them online. Thanks to ZK/U for organizing such a great event and to my fellow artists and guests.

Unfortunately, I took no photos of the opening but there was a photog at the event I'll try to grab documentation from.

> Three new works were developed while in residency: I’m Bald – an autobiographical game poem; Studio Visit at ZK/U – a riff on studio visits complete with a ‘wacky waving arm’ of the viewer, controlled by the mouse, a reference to the underlying obtuseness of the physical material of the human-computer interface and the kinds of 'interaction' made legible by creative coding libraries; Easy Read / Hard Read –  dealing with the in/adequacy of language, featuring journal texts presented in three forms: an obfuscated ‘easy read’, an obscured original journal, and a morse code translation presented aurally as a ‘hard read.’

## 2026-07-22

![A 'virtual studio visit' at ZK/U, created in L5]({{"/images/log/studio-zku-l5.jpg" | absolute_url}} "A virtual studio visit at ZK/U")  
*Work in-progress: A 'virtual studio visit' at ZK/U, created in L5* 

Stop the presses: we've been waiting for the first version of the L5 extension for VS Code to go live in the extensions. It's finally happened. The first version of the L5 extensions is now available in VS Code, VS Codium and Code-OSS thanks to the effort of Sam. Website documentation for install is forthcoming. You can now try it out! Please let us know if you find any [bugs to report](https://github.com/l5lua/l5-vscode-extension).

I am prepping for tomorrow's [Openhaus at ZK/U](https://www.zku-berlin.org/de/timeline/openhaus-juli-2026/) trying to get 3 projects up and ready for public presentation. In the past few days I've done a [refactoring of L5](https://github.com/L5lua/L5/commit/e1fb1d2060a3d4a4ed3159b885860eb06cc6016d) that reduces a programmer's access to internal functions, tables and variables that are used by L5 internally but not by a programmer using the library. Now I'm going through the library and adding annotations, which help populate syntax highlighting, autosuggestion, inline references and the like in any editor that uses the standardized language server. It will probably take me through next week to finish this up, at which time I'll publish it. In the process I've discovered some very minor bugs that I'm quashing and cleaning up some documentation pages. The whole goal of this effort is to make beginner-friendly tooling, that works with our new [VS Code extension](https://marketplace.visualstudio.com/items?itemName=l5.l5) and is also [available for VS Codium](https://open-vsx.org/extension/l5lua/l5) through the OpenVSX registry.

## 2026-07-20

I pushed a minor update to L5.lua to fix a bug when drawing an offscreen buffer using createGraphics() and then trying to draw that offscreen canvas to the main window. I found this because I'm drawing a fleshy arm offscreen, then applying it on top of the current scene image, and the arm kept taking on the default gray or black fill despite my efforts. Basically, the color fill() or tint() wasn't correctly saved and was being overriden. I added a check for this case in the overridden love.graphics.draw() that checks for the offscreen buffer canvas as well and resets the fill and tint. 

Tonight I'm giving a talk on my current work at ZK/U over dinner.

## 2026-07-19

The past few days have been very full. On Thursday I spoke at the Electronic Literature Organization 2026 conference, and attended other talks. My talk [Quilt Poems: Encoding Craft Traditions as Generative Poetry](https://stars.library.ucf.edu/elo2026/narrativesandworlds/schedule/8/) is now online, and I added links to videos of my talks about this project to the [Quilt Poems](/projects/quilt-poems) page on the website.

Friday the entire ZK/U residency did a gallery tour of Neukölln. We visited a dozen galleries and art centers. Some of the highlights were seeing exhibits at Kindl art center and at Spore. Spore is an interesting new art space, funded by a wealthy patron, not beholden to any government funders, and with a major focus on activism and community work. Even in a city that seems to prioritize this kind of work, it still stood out. 

Saturday I participated in the Berlin Creative Coding Jam, and in the evening I saw Limpe Fuchs perform at ADK, then met up with collaborators. R helped me solve a challenge in one part of my in-progress works *Studio visit at ZK/U*, and we also chatted with K and brainstormed ideas to make L5 even more beginner friendly in the new L5 extension for VSCode/Codium.

Sunday I did a workshop with Limpe Fuchs at Morphine Raum, which was really fun. I played Limpe's percussion instruments as well as my Venova.

## 2026-07-15

I taught an Intro to Creative Coding with L5 workshop  today at ZK/U, using Sam's first implementation of the new L5 VSCode/Codium extension. We are caught in a strange catch-22 waiting for M$ to approve the official extension, but we don't have that issue for the open source fork VSCodium, so I had everyone download that and install the new extension, after giving a general overview and intro to creative coding. It went well, and the tool proved its use: it made it easy to write and run L5 programs! Hooray! 

![A workshop on L5 at ZK/U]({{"/images/log/l5-zku-workshop.webp" | absolute_url}} "A workshop on L5 at ZK/U")  

In the evening I attended the online opening, keynote and talks of the ELO conference 2026. And during my brief foray into Insta tonight I saw that Tim Rodenbröker has been experimenting with L5 and posting about it!

<a id="week-of-patching-2026"></a>

## 2026-07-13

Technically #weekofpatching has finished but I visited Berlin's own Synthesizer Museum and played around particularly with the Buchla Music Easel today, so I'm counting that as day 8 (?) of [Week of Patching](https://palomakop.tv/week-of-patching/), a new weeklong jam organized by Paloma Kop around practicing patching-based creativity and workflows. 

![Buchla music easel patching]({{"/images/log/buchla-easel.jpg" | absolute_url}} "Patching the Buchla Music Easel")  

I'm also putting some time into prepping for my [talk at the Electronic Literature Organization's online conference 2026](https://stars.library.ucf.edu/elo2026/narrativesandworlds/schedule/8/) happening this Thursday.

Also, after days of brainstorming, I hit on what I want to create/finish for exhibition at the ZK/U open studios next week and started working on it. I've been building a new "open studio" tour and sound works in L5.

## 2026-07-12

I've forgotten to write here the past few days. It was the weekend, and I wasn't at home much so I didn't work "in the studio" as I was away from my laptop. On Friday J and I visited the Kyiv Bienniel at KW with Don. There was a video work that was an experimental narrative/doc on a metal refinery with found footage combined with recordings of affected indigineous community - a strong work. The biennial is nomadic, an impressive example of organizing and trans-cultural cooperation in wartime. Afterwards we met up with P and D at a foundation whose name escapes me, who exhibited some fairly simple paintings of leaves, fauvist style contemporary painting, and sculptures of metal penguins. This work did nothing. Then we went to an opening at Bethanien and saw lots of friends. The exhibit concept related to memory and archive; makes sense given the state of war and autocratic attempts to rewrite history. A bit more 'diy' than the kw show earlier in the day. In the evening we went to the Sonic Pluriverse concert with Asmaa Hamzaoui and Bnat Timbouktou. J and I loved the concert - the singing, the hand percussion, the syncopated and polyrhythmic gnawa music. The next day I worked from home during the day, 'attended' remotely a permacomputing organizers conference, then took a long walk and swam in a lake in the evening. Sunday was a restful day, then an evening session cooking with the other artists-in-residence, then J and I had an hour jam to cap off our [Week of Patching](https://palomakop.tv/week-of-patching/). We recorded our session. Let's see what we decide to do with it. Maybe we'll throw it up online, which reminds me I want to get a new site up for my music.

## 2026-07-09

No patching today. At least no modular synth patching. Instead I patched L5, fixing push() / pop() to now properly enclose styles (colors, fonts, stroke...). Before, it only fully enclosed transformaton matrices (positioning, scale...). I also updated the website documentation, and noticed the offline site downloads were missing, so I added them back.

Sam and I worked today looking into packaging L5 for homebrew package manager. In the evening, Jonah and I visited Hamburger Banhof museum, saw all the exhibits, then joined the Berlin Beats party with Low Jack b2b sofii.

## 2026-07-08

For Day 3 of #weekofpatching I played synth and venova in a 3 hour jam sesh with drums, guitar, bass, keyboard, and an egyptian rapper, rapping in arabic. It was really fun and good practice. Most of it was recorded.

We created a [mastodon account for L5](https://merveilles.town/@L5@tldr.nettime.org) on nettime, hooray!

## 2026-07-07

I wasn't super happy with my day2 #weekofpatching experiments on the modular synth but I did save recordings and my favorite was an accident where i recorded mini loops of my voice testing the microphone into the make noise morphagene. I like the little jittery glitches.

Sam and I worked for about 3 hours testing out their VSCodium extension packaging for Linux, running into bugs with Flatpak and the system path.

## 2026-07-06

I'm at the ZK/U art residency in Berlin this month of July, where I was in residence last fall.

This is the start of [Week of Patching](https://palomakop.tv/week-of-patching/), initiated by artist Paloma Kop, a week for experimenting with and documenting patching-based music, video or art creation. This week I'm concentrating on using my new Alto Venova woodwind with my modular synthesizer. I began yesterday (day 0?) with a first test. I [recorded a video](https://www.youtube.com/watch?v=iuYCss5zQrM) with the dinky ipad microphone recording the sound. Today is the first proper day 1 and this time I captured audio directly out of the modular synth with the Zoom recorder, and synced it with my ipad video, edited together into a [day 1 video](https://youtu.be/zvkOlv_IXz0) using the video editing software Kdenlive, which I'm trying out.

What I'm trying to do, beyond just putting the hours in to practice, is to develop some good patch systems for future performances and recordings featuring the Alto Venova with modular. I'd love to develop a patch somewhat like [Patrick Shiroishi's Mojave Desert Modular Experiment](https://www.youtube.com/watch?v=kOAKsRvt4E4), and listening back, perhaps I have. Though I'd say my sound comes across as a woodwind playing along with itself, which I think is intriguing, and I'd also like to develop a patch that sounds like an electro-acoustic woodwind with glitches and explosions. Reading Patrick's setup I see he used [different modules](https://www.perfectcircuit.com/signal/desert-modular-experiment-patrick-shiroishi), except for the Morphagene, so perhaps I'll try that out later this week.

## 2026-06-28

I've seen so much live music this past week! Maybe 5 shows. That's nuts. I'm in Vienna visiting Patrick. We went to see some performance art and enjoy the party at PART art residency. We also visited a noise show and techno night at Motorenwerk. 

I'm finishing up some writing and made some test edits to [n0iseband](https://notapipe.itch.io/n0iseband) (currently this links to the original noisejam3 release), creating a tablet/phone version of the software as well as a new version featuring an audio looper. Based on some feedback from Patrick I might try to build this out into more of an instrument that a musician can use to build their own sounds. How can you get it to sound more like their own custom instrument and less of a novelty toy or recreation of premade sounds? Less sampler and more experimental musical instrument.

## 2026-06-26

Several cities later (Praha to Cesky Krumlov to Salzburg) and a few things have happened. I presented our paper [Designing L5: A Permacomputing Approach to Creative Coding](https://arxiv.org/abs/2606.18481) at Computing Within Limits '26 on Tuesday. We also had a spirited online Q and A afterwards, with Kit participating as well. I was on a low bandwidth connection ironically. Thankfully, the presentation worked right until the very end as Kit started to answer questions too and my connection blanked out for a full minute.

Our [slides can be found as a love file](https://ashgreyseafoam.com/files/L5-design-computing-limits.love), at least temporarily. Yikes, it's 13mb, I forgot to compress the image files!

Sam and I met today to review their initial L5-vscode-extension that adds a "Run L5" and "Stop L5" buttons to VSCode/VSCodium, intended to help beginners work with L5. Sam created an initial implementation working on their Mac and tonight we debugged getting it to work on my Linux machine. Sam will be testing windows shortly, and work on lots of little debugging things. I'm thinking I will also prepare a tutorial for getting started with Geany since it's lighter weight and I want to provide an option for beginners to use a GUI IDE that aren't VSCode-pilled.

I went to a great noise show here in Salzburg, as well as a choral ensemble at the grand cathedral, and a modern opera at the music school here. And managed to visit Mozart's family home and the Fortress Hohensalzburg, and funicular!

## 2026-06-17

I'm in Budapest, tapping this out at the kitchen at my hotel. I flew Monday afternoon, arrived in Vienna Tuesday morning and met Patrick. In the airport the strap for the bag holding my modular synth broke, the synth crashed down, the Intellijel case broke. The horror! I tested the synth and many of the modules at Patrick's place, so I think it's okay, but will need to get the case fixed, or try to fix it myself maybe once i get to Berlin next month.

Sam and I (but more Sam currently!) are working collaboratively and remotely on the site and they've done a bunch of usability improvements, partly based on the UW usability suggestions from the spring. Check out the improved [L5](https://l5lua.org) website, now with improved top level navigation, cleaned up flow between pages, and less UI clutter.

We've worked hard to test the site across browsers, including Firefox, Chromium, Dillo, NetSurf, Links, w3m, offpunk, with some differences between these, not 100% compatibility on offpunk for example. Based on some feedback from friends online when I was trying to get the mac install instruction page size down I decided to replace the embedded iframe with an image of the youtube tutorial, then when you click it, some inline javascript replaces the image with the actual autoplaying tutorial, or lacking javascript, it jumps to the video page online. Of course, we still have a text tutorial and I fixed a bug with two of the images.

[Sam's weekly blog post on their updates for the Summer of Code](https://blog.smarmy.space/3mogaghoxss2a) contains lots of details, with images and great info on the design.

## 2026-06-11

Feeling accomplished on my birthday! I released the [Gluesticks and Gluecode Manifesto](https://notapipe.itch.io/the-gluesticks-and-gluecode-manifesto) a rapid project I made today for the Manifesto Jam 2026. 


![The Gluesticks and Gluecode Manifesto]({{"/images/log/gluesticks-manifesto.webp" | absolute_url}} "hand drawn images of glue and scissors and the title The Gluesticks and Gluecode Manifesto")  

I also released a project I've been working on for a couple days for Noise Jam 3, a jam on Itch. My tool is called ['not a pipe' presents n0iseband: a new approach to noise improvisation](https://notapipe.itch.io/n0iseband), which is a tool to practice playing experimental noise music over backing noise tracks. Inspired by some funny jazz improv method I came across in my childhood as well as the game Rock Band, neither of which I ever actually played/used. I believe my tool is the first practice app specifically for noise music, and almost definitely the first that features a (creative commons licensed) Merzbow track in it!

I tested it on a Macbook from 2014 and it "passed" and ran with flying colors! So great that L5 is doing the work I wanted it to do!

Yes, both projects, like most of my artwork and tools these days, were made in the L5 creative coding library. I also experimented with making executables for distribution on Mac and Windows. I tried out making web builds with love.js/WASM too as a little test for the future, and because people do ask about it, but I'll need to play with those some more in future tests as the resolution didn't perfectly match and my large text boxes didn't match perfectly.

!['not a pipe' presents n0iseband: a new approach to noise improvisation]({{"/images/log/noiseband.webp" | absolute_url}} "the title 'not a pipe' presents n0iseband: a new approach to noise improvisation and then a glitched semi woodwind but weird looking instrument")  

I also did some research and realized I'd been misunderstunding Firefox's Dev Tools Network section. The L5 website average page size is much lower than I said. All pages I tested appear to be under 1MB certainly, and most come in 250k on average and less than 500k throughout. Phew! This is important to me because I want to have a low bandwidth, accessible website, that works on underpowered devices, older machines or for those with limited access to the internet.

Tonight a fun Thursday Night Social Ride from Central Park to Brooklyn. Oh, and my laptop keyboard is now fixed. Hooray.

## 2026-06-09

Sam and I met and checked out their recent work to simplify and improve the L5 website documentation. It's absolutely moving in the right direction though page size I believe has steadily increased lately and I'm not sure why. We tested alternative SSG Zensical, made by the *material for mkdocs* person and it seemed like pretty much a drop-in replacement for material, so we'll try a test to switch to it later this summer.

In the evening we attempted some tests in self hosting with Coolify (Sam) and PostMarketOS (me and Jasmine and Jonathan and Paul). Moon also joined. No one finished but i think i will try to work with Termux next.

## 2026-06-08

I started working on a project using L5, building a noise instrument of sorts to play skronky free jazz sounds from an invented electro acoustic woodwind instrument. This is for the Noise Jam 3 on itch.

I am thinking it may turn into a *ddr* style piece where you accompany a *noise* track and you only have up down left right arrows (or a dance pad controller, ideally) to accompany. I've made a similar controller before with Makey Makeys but I left those at my office, very far from the home studio.

## 2026-06-04

![Two workshop hosts speaking to learners in a classroom]({{"/images/log/l5-itp.webp" | absolute_url}})  

Sam and I hosted a talk and workshop on L5 at ITP Camp at NYU. We had a couple dozen people join, all new to Lua. Only about a third had used Processing or p5.js or any creative coding library previously. We introduced L5, creative coding and permacomputing, then had folks install L5 (and Love) on their computers (99% had a mac). There was slightly less friction, probably because there were two of us helping, and maybe because of updated documentation. Then we walked through creating a *slime mold* simulation, building up by showing for loops, tables, processing/p5specific functions such as strokeWeight(), stroke(). We also had questions about changing the frameRate(), loading data with loadTable(), and advanced concepts like building classes and inheritance with Lua.

Sam worked this past week on turning usability recs from the UW usability studies into trackable issues ([e.g.](https://github.com/L5lua/L5-website/issues/25)), and started [improving the site design](https://github.com/L5lua/L5-website/pull/27). Here's Sam's [week 2 devlog post](http://blog.smarmy.space/3mnl2ctpg622e). Here's our [Welcome Sam](https://notapipe.itch.io/l5/devlog/1542318/welcoming-sam-our-summer-of-code-contributor) log post on Itch.

## 2026-06-01

Kit and I finished up our two accepted articles, for Computing within Limits as well as IEEE journal Computer.

This past week I started working with Sam on their Contributor fellowship, part of GSoC, organized in conjunction with Processing Foundation.

We're going to launch a [L5 blog on Itch](https://notapipe.itch.io/l5/devlog) this summer. we also tried out an alternative, adding the blog to our L5 site directly but our SSG required more plugins than we wanted to fiddle with. I even tried hand coding the blog generator but I don't want to go too deep on that as it adds complexity for others that may want to contribute to the L5 documentation site. Trying out blogging / devlog'ing on Itch will go hand in hand with another little pilot to host a mirror of [L5 on Itch](https://notapipe.itch.io/l5). We're piggybacking on some of Itch's infrastructure potentially using it for a mini forum and the devlog for example and I think some jams. Beyond using their infra a goal is to bring in more folks and playful games community on Itch seems like a natural group to work with.

![slime mold in L5]({{"/images/log/l5-slime.gif" | absolute_url}})  
*A basic slime mold simulation*

On Thurs we'll run a workshop at ITP Camp with an intro to L5 as well as a jam. I came up with a slime mold jam theme as well as example programs for participants to build upon.

## 2026-05-21

In progress for the [#TweetTweetJam](https://itch.io/jam/tweettweetjam-11) happening next week, where people make small 500-character-or-less games and post to Itch, I tried out a test to do some sizecoding (minimizing code size) in L5. Tweettweetjam traditionally results in lots of Pico-8 submissions, since it's a game engine and the language and API support minimal coding. L5 currently (and might always) require the require statement as well as setup() or draw(), which adds some boilerplate.

Nonetheless, here's one solution for the classic 10print maze ported from BASIC.

```lua
require'L5'function draw()textSize(48)c=frameCount text(random()>.5 and"\\"or"/",c%40*20,floor(c/40)*48)end
```

It's a bit of a weird solution, but it saves some characters over doing nested for-loops. The textSize() is required for getting good quality maze lines. It was too small with too much margins otherwise.

![a minimal maze made in L5]({{"/images/log/l5-10print-sizecoding.webp" | absolute_url}})  
*A minimal 10print-style maze in just over 100 characters*

The [original](https://10print.org/) in Commodore 64 BASIC is only 38 chars, so that's definitely more *elegant* in a way:

```BASIC
10 PRINT CHR$(205.5+RND(1)); : GOTO 10
```

## 2026-05-17

I visited Philly for a few days for my dad's birthday. We went to the new Calder Gardens museum, which is a gem. Really nice. Afterwards we got BBQ and then went to see new music (Sorey) and Bruckner performed by The Philadelphia Orchestra.

Today I headed back to NYC and participated in Flip Table at Hex House, where participants had to read/write data to *strange* databases. For example, people saved data to images, to wifi network names, to apple clock alarms, and the like. I wrote an L5 program that translated a string of data to morse code, then *saved* them through "oral history" by playing audo samples to an audience, consisting of samples of my voicing of the dits and dahs. There were amateur radio operators in the audience but unfortunately none of them knew morse code/CW so to most people it just sounded like experimental rhythmic music, and they couldn't 'store' the data in the first place. People got the idea and joke and it got laughs/applause.

On the train ride up and even in Penn Station in the waiting area afterwards I worked with my collaborator on finishing up an article for final submission to an academic journal. We also received notification that another paper was accepted to a conference this summer, with some 'shepherding' of final edits, so that's exciting to see our writing work has yielded results that we'll get to share.

## 2026-05-10

I visited the Greater New York triennial at MOMA PS1 and I loved it. There was a LOT of incredible work. Kudos to the curators. Of course, I've always loved this museum, and its curation. And it just feels good as an old school. Never change PS1! It contrast, the Whitney, which was "fine", is not nearly as interesting.

I can't even summarize what I saw at PS1 there was so much excellent work, and typical, the website fails to show any of the artwork really, much less exhibit shots or individual photos of all the works and their title and artist. But from my head some standouts included Tiffany Sia's videos on tiny monitors, hanging in the window, which looked great on a rainy day. I sat and absorbed and loved the "Bossa Nova Civic Club"-homage work incorporating an indigineous fairy tale by Mekko Harjo. There was an EXCEPTIONAL sound art work by the artist Coco Klockner. And fun experimental weavings bound to objects, almost like dyptichs. I failed to write down the artist's name for that. An installation with video (using oldschool VHS/video mixers) and installation, that noted it was based on techniques from noise shows and the DIY scene, by Tom Thayer, was also strong and I sat watching it many minutes. Typical, as I do a search for reviews of this exhibit (there are many), they show images from and describe artworks I didn't connect with very much at all, so I guess that goes to show, it's a big and diverse show with lots to see. 

In the evening I participated in a hackathon at CuteLab and implemented a minimal proof-of-concept web browser in L5 (text only at this time, and no way to navigate links currently). I call it *middlebrowser*. 

![Middlebrowser screenshot showing the text of the NPR website]({{"/images/log/L5-middlebrowser.webp" | absolute_url}})  
*A screenshot of this log, in middlebrowser*

Its entire code is currently less than 100 lines for the prototype. It calls out to the text browser links. I also tested with offpunk and curl and rdrview.

I'm not sure if I'll keep hacking on it, but it was fun to work on since I've had the idea in my head a while.

## 2026-05-09

Well, this was unexpected: [yvi](https://leetusman.com/projects/yvi/) (now with its own dedicated page on my website) is getting some public exposure, which I didn't expect at all. I just was scratching my own itch and thought a couple other internet friends might be interested. But surprisingly it was picked up by [Hacker News](https://news.ycombinator.com/item?id=48025540) and [written about in The Register](https://www.theregister.com/offbeat/2026/05/08/vi-clone-written-in-basic-proves-old-habits-wq-hard/5235594), where I learned it's actually the [50th year anniversary of Vi](https://en.wikipedia.org/wiki/Vi_(text_editor)#History).

Earlier today I spoke to Saber's CC Fest Teacher Training Camp, giving an intro to my art practice and background and to L5.

## 2026-05-05

![yvi running in cool retro terminal]({{"/images/yvi.webp" | absolute_url}})  

yvi now has its own dedicated [blog post](https://leetusman.com/nosebook/yvi) page, and I think/hope it's at a good place for public presentation and use. I added a number of commands, made movement and deleting composable prepended with a *count*, added in '~' expansion in file paths, added a 'c' cut mode, and simple single character 'r' replace.

## 2026-05-03

![black and white image of two performers before an audience, with a projected digital image above]({{"/images/log/jabf.webp" | absolute_url}} "Black and white photo of two performers before an audience, with a projected digital image above")  
*photo by Sam Vladimirsky*

Sue and I performed the opening night for the Jersey Art Book Fair. We had a good size audience, and the performance went really well. This was the first time we've collaborated together and it went together smoothly. We're looking for more opportunities to present the work publicly.

For the rest of the weekend I mostly took some time off to relax near the end of a busy semester. But tonight I worked some more on my implementation of a minimal Vi code editor in BASIC, specifically the Yabasic dialect. I'm calling its source vi.bas and the binary file (packaged with Yabasic) is called yvi. You can find it in [tildegit](https://tildegit.org/exquisitecorp/Yabasic-vi) or [GitHub mirror](https://github.com/lee2sman/yvi). I don't think it's complete yet, but at 420 lines of code, it's got most of the basics I wanted. But I may add a couple more text replacement commands (r, R, c for example).

## 2026-04-30

Wrote a [blog post](https://leetusman.com/nosebook/l5-dev-spring2026) on spring development work on L5.

Performance rehearsal in the afternoon/evening with Sue for our performance tomorrow at the opening night of the Jersey Art Book Fair. It went well. We tried out sounds and I've built a good system and score that's fun to play and responsive. It pairs well with the performance approach where Sue is reading her text while displaying black and white slide images and text on an overhead projector, projected on top of slowly moving minimal colored projected video. I'm using a sampled recording of Sue whistling, then processing it with the MakeNoise Morphagene. I'm also taking input from my microphone as I make wind-breath sounds, processed through Mutable Instruments Beads and Strymon Magneto. For the "ghost" section I'm also using Mutable Instruments Plaits and Rings, clocked by Marbles and modulated by a Cell
z touchplate sequencer.

Some progress in the evening implementing [Vi text editor in YaBASIC](https://tildegit.org/exquisitecorp/Yabasic-vi). It's up to about 375 lines of code, but sadly can't edit this file as it seems to require input files be in the same folder. Will look into that.

## 2026-04-29

Someone got in touch to ask whether L5 has a mask feature. I didn't think that was part of a Processing/p5 language but I checked and it turns out that both Processing and p5.js do, so I implemented [mask in L5](https://l5lua.org/reference/mask/) modeled on p5.js's implementation. 

And Tomasz Stecko also contributed an example of [metaballs](https://l5lua.org/examples/metaballs/) for the L5 examples section.

![organic shapes moving around the canvas]({{"/images/log/metaballs.gif" | absolute_url}} "Organic shapes hifting around the canvas, made up of smaller little balls")  

## 2026-04-24

I've been busy and I forgot to update this log! I'm writing this presently in Asheville, North Carolina, where I'm visiting for the weekend to perform at the original site of Black Mountain College for the event titled Re:Happening, organized by the Black Mountain College Museum. I'm performing a live score on my modular synth with performance artist Ivana Larrosa performing. We will perform two sets Saturday evening.

Earlier this week on Sunday in Berlin I gave a talk at xHain hackspace/makespace for the Berlin Permacomputing Meet-up titled [L5: A permacomputing-inspired Creative Coding Library](https://leetusman.com/presentations/pmc-berlin/L5-pmc-berlin-slides.pdf) (PDF of slides, originally created in L5 itself). I was especially excited for this because I spent so much time with this community in the fall as I worked on the initial release of L5. I enjoyed the conversation and feedback I received, and some new ideas bubbled up for some potential improvements and ideas to implement in L5. There was also a nice contingent of people visiting from the computer company MNT Research, so there turned out to be three Pocket Reform computers and they tried out installing L5 and running the L5-starter *hello world* sketch.

![L5 running on a Pocket Reform mini-laptop]({{"/images/log/pocket-L5.webp" | absolute_url}} "L5 running on an MNT Pocket Reform mini laptop")  

L5 was also presented at the [State of LibreGraphics 2026](https://media.ccc.de/v/lgm-2026-110659-state-of-libre-graphics#t=1275) (video link) in Nuremberg this week. 

Earlier in the month I led a workshop *Creative Coding for the Permacomputing Age: A Code Jam and Introduction to Creative Coding with L5* at the fabulous Electronic Faire at Temple University's Charles Library. 

And next week I have a performance at the New Jersey Art Book Fair! 

Oh, and [video documentation from my talk at the Algorithmic Art Assembly v3.0](https://www.youtube.com/watch?v=lyk1q5cMawk) is on YouTube now.

## 2026-04-06

I was able to fully install [Haiku OK](https://www.haiku-os.org/) (beta 5) on my Macbook, and now with the external Edimax wifi usb adaptor it is hooked up to the internet. I've set it up with all of my usual programs and even have L5 running on it. 

The next [Permacomputing NYC](https://nyc.permacomputing.net) meetup is scheduled for the 14th. Later this week I'm heading to Philly to attend and give a workshop at the [Electronic Faire](https://sites.temple.edu/efaire/schedule-and-registration/).

I started building out an alternative music hosting site for my albums, mixes and sound art. My current site is built with Faircamp static music site generator. I was excited about it when announced but the project is currently under active development. From my perspective, it should be quite simple and not really need changes but the dev, who I respect, is updating a ton. Fair enough, it's their project but I don't want to have to stay up to date with changes. For example, there is no release binary for my distro and I'd need to build from source, which requires a gigabyte of dependencies. Heck, I even tried building but I got stuck in 'dependency hell' and while the dev tried to help, there's just too many build system and changing dependencies to track. It reminds me of the problems with ruby gems. It's why I gave up with Jekyll and Hugo and eleventy static site generators and just built my own bash-based static site generator. Anyway, I couldn't get the current version of Faircamp to build so I decided it couldn't be that hard to roll my own. With just under an hour I've replicated 90% of the design and functionality. When I have some time later this month I hope to finish it up. 

## 2026-04-01

![computational art made in L5]({{"/images/log/100yrs.webp" | absolute_url}} "Computational art made for the Computational Poetry for 100 Years workshop")  

Last week I traveled to San Francisco to speak at the Algorithmic Art Assembly at Grey Area. I presented a workshop *Computational Poetry for 100 Years* on Thursday, then gave a talk about L5 on Friday afternoon. It was a fun conference on algorithmic art, musicians and toolbuilders. I love a conference combining workshops, talks and evening performances. I connected with new and old friends and collaborators. I also made some L5 stickers, which I handed out. There's an algorithmic logo sticker and a graff/drawing sticker too.

![stickers, including L5]({{"/images/log/l5-sticker.webp" | absolute_url}} "Stickers including L5")  

Some other folks have been using L5 in their own practice. For example, *durian* has made [Dicey Passwords](https://durianbean.itch.io/dicey-passwords), using L5 and Fennel.

All of the GSoC proposals have now come in. The idea is to have someone work with me remotely this summer to implement improvements and add functionality to L5.

## 2026-03-17

![Haiku OS desktop on my macbook air]({{"/images/log/haiku.webp" | absolute_url}} "Haiku OS on my Macbook Air")  

I downloaded and ran a test of the [Haiku](https://www.haiku-os.org/) operating system on an old intel macbook air. I went through the Tour through *WebPositive*, its built in browser. Unfortunately the Mac's broadcom doesn't have drivers on Haiku currently, so I ordered a small USB Wifi dongle that I read should work. I made a test website on the machine, but as there's no internet on the device yet I only ran it locally. I'm looking forward to getting this set up and running L5 on it and doing more 'creative coding' on it! Seems like a cool path to try this system out, and it works well on older machines, but it's definitely a niche.

In response to some questions asked on Discourse about L5 for [GSOC proposals](https://discourse.processing.org/t/gsoc-2026-join-the-processing-foundation-as-a-summer-of-code-contributor) I wrote up some [notes](https://discourse.processing.org/t/gsoc-2026-join-the-processing-foundation-as-a-summer-of-code-contributor/47450/128?u=lee) on how we might structure new L5sound and L5video libraries. 

## 2026-03-16

Many new [examples](https://l5lua.org/examples/) added to the L5 website, thanks to work started by hmyam6090-lab, who also contributed our custom 404 page last week. I also worked with Kit on our paper. In the evening, NTS DJ Graham Dunning played from my latest album [ZK/U 1](https://exquisitecorp.bandcamp.com/album/zk-u-1) that I recorded with Ella and Siiri (as ExquisiteCorp, kuunsirpale and Ella Prokkola) at ZK/U in the fall. I'm on no-input mixing board, vocals and microcassette. Siiri played clarinet and did vocals. And Ella did vocals. The show was DJed on NTS Radio, called [Fractal Meat on a Spongy Bone](https://www.nts.live/shows/fractalmeat/). 

## 2026-03-15

Six of my themes for pyradio were [added to the latest release](https://github.com/coderholic/pyradio/releases/tag/0.9.3.11.28). I contributed an [updated package](https://github.com/void-linux/void-packages/tree/master/srcpkgs/pyradio) to Void Linux.

![Wasp theme of black, yellow, purple in PyRadio]({{"/images/log/wasp.webp" | absolute_url}} "Wasp theme for Pyradio of black, yellow, purple in the radio streaming TUI app")  

I've been working steadily on L5, and so have a lot of other people! Pull requests and issues from at least 6 people in the past week. The most significant was a collaborative improvement to [adding in parameters to creating custom shapes](https://github.com/l5lua/l5/issues/9). Four of us were involved!

## 2026-03-04

It's march. So many applications for fellowships and conferences were due over the weekend. My collaborator K and I received peer reviewed comments to our submission of our submitted academic paper, so we've been working on that. Processing announced its [Summer of Code](https://discourse.processing.org/t/gsoc-2025-join-the-processing-foundation-as-a-summer-of-code-contributor/45854) call for contributors. L5 is listed in the suggested project list. The usability studies of L5 conducted by University of Washington are underway. And we have our next [Permacomputing NYC](https://nyc.permacomputing.net) meetup on the calendar for the second Tuesdays of the month at Ridgewood Commons through May at least.

![Permacomputing NYC flyer for March 10 at Ridgewood Commons]({{"/images/log/pmc-march.webp" | absolute_url}} "Flyer for Permacomputing NYC March 10 @ Ridgewood Commons with an abundance of frogs, ladybugs and ants")  
I acquired a used (dual) Compressor / Limiter, a DBX166XS, so it's time to get back in the (flux) studio to work on some no-input mixing music.

## 2026-02-26

We had a successful opening for the new Taproot Project Interactive Media Lab. There was a live podcast recording in the new studios, displays of student animations, 3d printers a-printing, a workshop I co-taught using computer vision and p5.js to build projects with OpenCV face detection. Technically, we called the workshop Goblin Mode, as we were making digital masks, puppets, props, or subverting the camera. Students worked in groups on a number of projects. Overall we had dozens of students and faculty come through the reimimagined space. It was nice to see the lab activated as we build it out further.

I created [six themes for PyPadio](https://github.com/lee2sman/pyradio-themes), my favorite radio streaming application, which is TUI-based. In ongoing L5 work I am working on a bug fix for rendering custom shapes in L5 and adding in more parameters to receive parity with p5.js and Processing.

## 2026-02-22

A few developments in the past couple days: I was invited to write a music score for a performance in North Carolina in April for my friend Ivanna. I reviewed some music and we talked through some options. It's nice to work with friends, and she had been so positive about my previous music that it was easy to say yes. There may be some other performance of the work in Japan and elsewhere. I also worked on an exercise tracker in L5, not for "art" as such but just because I had an idea for one that I want to see exist. In other positive news Processing Foundation was approved as a participating org and I'm a mentor for GSOC working with Processing Foundation so it will be possible to have a funded fellow work on L5 development this summer. Students can submit proposals for their fellowship until March 31. There is currently a list of possible [Project Ideas](https://github.com/processing/Processing-Foundation-GSoC/wiki/Project-Ideas-List-(GSoC-2026)). Speaking of L5, I received an issue with a suggestion on a way to improve text buffering in word wrap to improve performance.

## 2026-02-19

I gave a talk at WordHack tonight on L5. As mentioned previously, the slides and slideshow software I wrote in L5. In fact, due to the nature of the funny curved back wall of the stage, I actually modified the sketch code live during intermission to resize the window to fit better on the wall. I think the talk went well!

## 2026-02-16

I got a ton done this weekend. I built slideshow software and made the slides, in L5 (!), for my upcoming talk [Feb 19 talk at WordHack](https://withfriends.events/event/IfGKzXyY/wordhack-feat-lee-tusman-jackie-liu-and-game-poems-magazine/) at Wonderville. I fixed some L5 website issues, added an example page on drawing [minimal spanning trees](https://l5lua.org/examples/min-span-tree/) after learning about them. I watched an olympic curling match between the women's team from Canada and another country, with my Canadian friend and colleague Joe. We worked on some writing and brainstorming art and technology lab workshops together and played board games (I won! sorry Joe). I also made a first implementation of hot-reloading for L5 and tested it. I think it probably makes sense to make it auto-detect saving and then reload, if possible, but I first implemented a simple keybinding Control-R for hot-reload. Thanks to online friend @vga256 for the tip.

![slide with title What is permacomputing? in wiggly font followed by a definition and a purple flower bud]({{"/images/log/l5-slideshow.webp" | absolute_url}} "A slide with title What is permacomputing? written in a wiggly font and pop-up flower bud below")  
*A slide with title What is permacomputing? written in a wiggly font along with the definition*

## 2026-02-11

I added a new page about [L5 on the permacomputing wiki](https://permacomputing.net/L5/). I had a great discussion with Max over dinner after Tuesday's meetup and I talked about how I didn't want to over-promise what L5 can do, and that I had been initially hesitent to brand it as a capital-P Permacomputing project since it's so new, still in alpha. Its longterm use going forward hasn't been fully tested, though I have tested it "backwards," all the way back to my 2008 Eee PC that runs L5 on it. But I also don't want to make it seem like L5 is only useful for old computers. It's fast and fun and a great choice even on the latest machines. Max said that these kinds of considerations were actually a positive, and I appreciated hearing that.

Unrelated: I created a pipeline for automatically [converting PDF to text](https://gist.github.com/lee2sman/3c38b7767a59e7437cbc7dc93cbf5e05) files, leveraging Tesseract-OCR, aspell spell checker, and sed. It's a well-commented fish shell script. I used it succesfully on a few PDF papers, though it also failed and produced gibberish on a poorly-scanned PDF I had as well.

## 2026-02-09

I created a new starter [Permacomputing NYC website](https://nyc.permacomputing.net/) yesterday and today we held our first Permacomputing NYC meetup, at Ridgewood Commons. It went well, and just about 20 people attended. We started with an hour discussion of permacomputing. We got into it! Really good discussions, explanations, interrogation: software, chips, permaculture definition, degrowth, hardware, reformists vs 'junkers,' and much more. In keeping with the theme, we used a repurposed very old monitor that I plugged my laptop into. Then [Max](https://infrastructures.us/) gave a presentation on [Lichen-markdown](https://lichen.commoninternet.net/) that was itself presented as a site built with Lichen-markdown. Lichen-markdown is a series of software projects with the final iteration as a web-based collaborative space for editing text that makes a website, an alternative to the heavier infrastructure requirements of a Wordpress installation for example. This prompted lots of discussion, and Max presented with humor and humility. Pretty much everyone who attended had ideas to share. This was followed by my own presentation of L5, showing how it worked, features, its implementation, the software stack, a discussion on 'bedrock' platforms, limitations, bugs, planned features and more. There was interest in various IDEs like Max curious about a minimal CLI L5 coding IDE, another person interested in having an L5 extension for VS Code, and also a discussion of a web-IDE possibility. (a year!) or writing a code editor in L5. It was also clear that a fast/hot-reloading feature, what the p5.js web editor calls *tweak* mode, would be nice. Someone else had interest in trying L5 with Fennel (Lua base lisp). There was also a chat about shaders, limitations on older computers. We ended two and a half hours after we started, with the regular circuit hacking night beginning, and plans to try to keep meeting monthly, pending my own organizing energy and regular meeting space secured. Lastly, there was an interest in an email listserve, [now set up via Framagroupes](https://framagroupes.org/sympa/info/permacomputing-nyc), and I have lots of notes for future presentations/discussion topics.

## 2026-02-06

This past week I've been working on a paper proposal about L5 for a conference, and teaching. I worked a little bit on [panblog](https://github.com/lee2sman/panblog) Bash-based static site generator, trying to squash some bugs for Mac/BSD-derived systems. On the L5 side I added the require statement to all of the L5 reference page examples so it's nakedly obvious it's required, based on feedback from one of the Usability Studies students at University of Washington. Today I added a page on my website for the [Pomodoro Timer](https://leetusman.com/projects/pomodoro-timer/) program for Pico-8 fantasy console. It also runs as an embedded cart in the web browser. In the evening tonight I [added an article](https://leetusman.com/archive/torn-seams/) to the Dig Archive.

## 2026-01-30

Huge overhaul of install instructions and many improvements to the [L5](https://L5lua.org) website today. Worked with a friend (Jessica) to majorly improve the [download](https://l5lua.org/download/) installation instructions. We added step-by-step install instructions for Mac (with photos), Windows, and Linux. There's also a new [Getting Started](https://l5lua.org/getting-started/) with GUI and CLI instructions for running programs, some improvements to the [First Steps](https://l5lua.org/tutorials/first-steps/) tutorial, updates to some reference pages and more clarifying descriptions throughout the site. Improved some tutorials, adding printToScreen() functionality/description. Added photos to Mac install instructions. Created new getting-started page for after install. And more subtle improvements.

## 2026-01-29

Added a [Mac installation tutorial](https://l5lua.org/tutorials/install-mac/). Fixed bugs with printToScreen() so that output is not affected by any filter(), and that font and color are restored after drawing the print text to screen. Also working on some public project proposal with a friend. Some brainstorming time in the evening. Received some issues on GitHub for my panblog static website builder - issues present on Mac. Knocked out a few workaround fixes and will get back to it when I can test on a Mac again, soon.

## 2026-01-28

Well this is exciting: tonight when I got home from teaching I got L5 running on an Eee PC 1005HA that I picked up last week from someone on Craigslist. This laptop is from 2008! It took some wrangling to get Love2d to work. The Love devs don't ship 32bit / i386-processor builds anymore. So what I did was download a couple years old Debian-based Linux distro, [antiX-21](https://antixlinux.com/), which runs Debian 11 (Bullseye), which has the last officially shipped binaries for Love2d, albeit an older version, Love 11.3. This isn't even that old a distro, as Debian only released version 13 last summer, after I had started working on L5.  After installing, I had some errors running it, but a friend of a friend on Mastodon helped me debug and fix a missing library. They actually compiled and uploaded a binary and I had to move a library in place. I'll need to document this better. The next step was to download L5. I got a shader error but then I both tried my alternate shader branch and ran with the incantation `LIBGL_ALWAYS_SOFTWARE=1 love <directory>` and it worked! WOOHOO! A big moment. The Intel graphics on the Atom processor was struggling so the forced software rendering was meant to get it working, and it did. 

Basically the GPU is too old for hardware-accelerated OpenGL with LÖVE 11. So software rendering via *LIBGL_ALWAYS_SOFTWARE=1* is the workaround.

The current version of Love is 11.5 but we're running 11.3 on this machine. I haven't done a ton of testing of all the API so it's possible there are some bugs, but initial tests went well.

Merged some pull requests for the L5 website from Jessica, who built out CONTRIBUTING, as well as other contributors. It's really great to see some community forming and people excited to try L5 out and help make it better.

## 2026-01-26

There's now an [L5 category](https://discourse.processing.org/t/about-the-l5-category/47800/2) on the Processing Foundation's forum. I also posted on Discord for the first time in 3 years, announcing L5 on the p5.js discord. Not sure I'll stay there, but I'm trying to *"meet people where they are at."*

I set up my two spring courses' class websites, both built using my [panblog](https://tildegit.org/exquisitecorp/panblog) website builder. It's still doing the job! I think I've used it to build 8 or 10 websites since I created it!

## 2026-01-25

I improved the test feature *showPrint()*  that I worked on yesterday, so that it now uses the default font no matter what other user fonts are loaded. The default size of the onscreen text is 16, but you can now specify an optional textsize argument. 

Just (re)-learned about the Website Carbon Calculator and ran L5.lua through it. [We get an A+](https://www.websitecarbon.com/website/l5lua-org/)! *Chouette.* 

> 1 tree : This web page emits the amount of carbon that 1 tree absorbs in a year.

## 2026-01-24

I visited the Met today and saw the Man Ray exhibit [When Objects Dream](https://www.metmuseum.org/exhibitions/man-ray-when-objects-dream), which featured his rayographs, paintings and film. I met my friend Emily, and we talked about recent books, film, and just life in general. She's following The Artist's Way book. I've never read it. Should I check it out? Then I spent a couple hours walking through lots of the cultural halls. I had such a great time, despite the cold outside and the horrible political climate lately.
  
In the late evening I took an idea from a conversation with Jessica yesterday and implemented a [test branch](https://github.com/L5lua/L5/tree/print-in-window) of L5 containing an experimental feature where all printed text output is drawn to the sketch window. This came out of a conversation we were having on the difficulty of installing L5 for beginners and non-command line users. It's much easier for them to just drag and drop their project on the Love application icon rather than running their code from the command line if they have no previous experience with that. Even installing a code editor and setting it up could be tricky for folks. The Drag and Drop is preferred. But there isn't a default way to see the print output if you don't run from the command line. So inspired by Pico-8's [print](https://pico-8.fandom.com/wiki/Print) command I added quite a big workaround that overrides the default Lua print to draw print output to the screen. It also scrolls down the screen. 
  
I added a new custom function *showPrint()* that needs to be added to a sketch for it to run. I did it this way rather than making it the default since I am trying to keep parity with Processing-p5 and don't want to diverge too strongly. I added this to the L5 [issues](https://github.com/L5lua/L5/issues/7) with a request for feedback. Hopefully people will try it and give some feedback and I can merge it into main.
  
I need to test more and I hope to merge it so that it can be tested by the Usability teams from University of Washington that I've met with over the past week that will be doing usability studies on L5. 

## 2026-01-20

I've been prepping for spring classes starting this week. In the afternoon I met with UW students who will conduct usability studies on L5. In the evening I updated the UI for the [purch.us redirectory](https://purch.us/), a bookmarks page and short-url redirector for long URLs or hard-to-find locations on the Purchase website.

## 2026-01-19

I attended the [Coop Cloud](https://coopcloud.tech/) meetup at Ridgewood Commons today and saw a ton of old friends and some new ones. We talked about deploying shared infrastructure and I tried out their tool [abra](https://docs.coopcloud.tech/abra/) and deployed hedgedoc to a temporary server. In the evening I went to the last night of the New Ear Festival at Fridman Gallery. It was great to reconnect with Luke and Sara (Lucky Dragons). We chatted about a ton of past and current things. Then they performed as the headliners tonight. The other performers were strong as well. A great, varied music festival.

## 2026-01-16

Had a really great studio visit with Ivana at CFF today. She spent hours looking at my work and gave some great feedback. She encouraged me to put together a solo show with my work and to pitch it to some places. In the evening I went to Sue's "New Ear" performance and it was a compelling show.

## 2026-01-13

Today was the first L5 Contributors meetup! From a small post I had made on Thursday on Instagram looking for one or a couple folks to help with testing L5 on older computers it grew to a 10-person meetup today, which we held at CuteLab. It went really well, and I met a number of people I hadn't met before. Thanks to everyone that joined today. I posted a [report](../L5-meetup) to the blog.

## 2026-01-12

I updated my old [Pomodoro Timer](https://www.lexaloffle.com/bbs/?tid=144025) application for Pico-8 to now have a nice UI with ticks around the timer that replicates a physical Pomodoro timer.

<iframe loading="lazy" src="https://www.lexaloffle.com/bbs/widget.php?pid=pomodorotimer" allowfullscreen width="621" height="513" style="border:none; overflow:hidden"></iframe>

## 2026-01-10

I worked for hours tonight trying to do some debugging of L5 of the filter system implemented with shaders. I tried an alternative implementation of blur to achieve parity with p5.js using gaussian blur, and built in fallback in case a computer's GPU is older and can't work with nested shader code, or else it prints a warning but shouldn't error the compiler. Need to test on older Mac and PC computers this coming week or two. I missed that I had received a website pull request several weeks ago to make more explicit some functions that I am not currently implementing in L5. I had used the html strikethrough tag but learned that it is more a stylistic thing and that some browsers and screen readers won't report strikethrough so they suggested adding a more explicit *Not Implemented* text. Great idea. I also started work on a paper about some of the L5 design decisions relating to permacomputing.

## 2026-01-09

Earlier in the week I sent out a [newsletter](https://buttondown.com/leetusman/archive/l5-a-new-creative-coding-library-out-now/) announcing [L5](https://l5lua.org) creative coding library.

On the website I added a [web-based survey](https://l5lua.org/survey) to get some early feedback on L5, and there are three ways to fill it out: web-based form that outputs to an email, a no-Javascript option that displays the questions and asks you to send an email, and a link to a Google form. Why I did this is to be consistent with my goal of serving older computers and folks on lower bandwidth and limited resources. I had tried to make the form work with just HTML and CSS only but the *mailto* link didn't copy the info correctly so there is now the JavaScript (using pre-ES6 code, for compatibility with some older browsers) to send the info correctly. I used *noscript* tags and tested on Firefox, Netsurf, Dillo, Brave, w3m and offpunk browser clients.

I also tightened up some info on the L5 landing page. Thanks to a survey response from Gottfried I added a [L5 Starter Project](https://l5lua.org/download/#l5-starter-project-recommended) to the downloads page for L5. This was a great suggestion, modeled after p5.js's download, and should make it easier for folks to begin using L5. I also tried to clean up and simplify the [Getting Started](https://l5lua.org/tutorials/getting-started/) tutorial.

Speaking of which, I put out a local call in my network in NYC to meet up to work on L5 next week as a group to document installation and test on old Macs and PCs and test/update our docuentation. A dozen folks responded! I'm now looking for a room for us all to meet next Tuesday afternoon and wrote to a couple friends looking for space suggestions.

Today, instead of coding one of the prompts for [Genuary](https://genuary.art) I instead started working on something with marquees and broadcasting text, that I created with L5. I was working improvisationally and iteratively, but thoughts kept returnning to the news and I found myself making something that in retrospect looks like a Barbara Kruger perhaps, or the repurposed theater marquees initiated by Jon Rubin. I'm echoing some notes from my journal, reflecting on violence by ICE. The screenshot doesn't do it full justice as the scrolling text starts from the edges and rolls in, building up into a crescendo.

![text from my notebook, laid out reminiscent of the lines of a US flag]({{"/images/log/marquee.webp" | absolute_url}} "A galloping hores and rider, presented at different scales and mirroring")  

```lua
require("L5")

function setup()
  windowTitle("Thinking out loud")
  textSize(100)
  fill(0)
  noStroke()
  fullscreen()
  describe("scrolling text from top to bottom, alternating direction, vaguely reminiscent of a flag, with thoughts on today.")

  messages = loadStrings('thoughts.txt')
  messagePos = {}
  for i=1,#messages do
    messagePos[#messagePos + 1]=
    {x = random(width), y = 100 * i - 50, delta = 1, bg = 'red', c = 'white'}
   
    --even or odd?
    if (i % 2 == 0) then
      messagePos[#messagePos].bg = 'white'
      messagePos[#messagePos].c = 'red'
    end
  end
  fill(0)
end

function draw()
  background(255)

  for i=1,#messagePos do

    fill(messagePos[i].bg)
    rect(0, messagePos[i].y - 100, width, 100)
    fill(messagePos[i].c)

    text(messages[i], messagePos[i].x,messagePos[i].y)
    messagePos[i].x = messagePos[i].x + messagePos[i].delta

    -- check offscreen
    if messagePos[i].x > width or messagePos[i].x < -width then 
      messagePos[i].delta = messagePos[i].delta * -1
    end
  end

end
```

## 2026-01-04

I've been steadily working on doing Genuary each day for the past 4 days. Today was the first prompt that actually excited me: *Lowres. An image or graphic with low resolution, where details are simplified or pixelated.*

<iframe loading="lazy" width="560" height="315" src="https://www.youtube.com/embed/BeBybEHceI8?si=oZbJY5FPl-2jKLGa" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

I coded this in about 25 lines of L5. Photographs by me, taken in Berlin while in residency at ZK/U. Music recorded by me and ZZZelin on no-input-mixing-board with microphones.

```lua
--genuary 2026 day 4. Prompt: Lowres
require "L5" 

function setup()
  fullscreen()
  img = {}
  for i = 1, 9 do
    img[i] = loadImage('assets/graff/'..i..'.jpg')
  end
  mouseDragged() --pick an image to start
end

function draw()
  buffer_w = map(mouseX, 0, width, 15, 200)
  buffer_h = map(mouseY, 0, height, 15, 200)
  pg = createGraphics(buffer_w, buffer_h)

  pg:beginDraw()
  image(current_img, 0, 0, buffer_w, buffer_h)
  pg:endDraw()

  translate(width, height)
  rotate(PI)
  image(pg:getCanvas(), 0, 0, width, height)
end

function mouseDragged()
  current_img = random(img)
end
```

Made two writer friends this past week: a (famous) journalist for the New Yorker, and a writer of comedy and theater.

## 2026-01-02

Still going with Genuary tonight. The prompt was *Twelve principles of animation*. This immediately brought Muybridge to my mind...

![a galloping horse and rider, presented in several different directions scaled and mirrored at times]({{"/images/log/gallop.gif" | absolute_url}} "A galloping hores and rider, presented at different scales and mirroring")  

## 2026-01-01

I coded a little fast thing for [Genuary 2026](https://genuary.art/) tonight. It's too simple to post it here maybe, but I may try to do more of the Genuary prompts throughout the month.

## 2025-12-29

A bit less coding lately as I have been traveling, guest-hosting and it's the holidays. 

Someone filed the first issue not reported by me on the L5 repo and suggested a solution that I used to resolve the issue in a new commit. It basically solves the issue that if you try to save a screenshot in the current folder but you don't have write permissions for that folder, the default case is to save to the default Love2d directory in a new folder with the same name as the current folder. 

## 2025-12-20

We had a power outage that began Friday afternoon and continued until this evening. We lost all lighting, heat, and of course wifi. I worked on the [langjam gamejam](https://itch.io/jam/langjamgamejam) on the laptop. Thankfully its battery lasts a while. Today I went to a friend's place to work while they were away, but as they didn't leave the wifi password and weren't accesible I worked without internet, so had to use my own brain and not look things up that much except for sometimes on the cell phone :) 

I ended up finishing a working version of [cellarscript](https://notapipe.itch.io/cellarscript) and a first game written in the language. The game is a 2d roguelike dungeon crawler genre game, where you simply are trying to pilot the player to the stairs to descend each level of the dungeon without coming into contact with a creepy-crawly. But, *record skips*, rather than arrow keys or WASD you program a line of code to control the player. And in fact all of the enemies, their movements, colors, and even placement of the stairs are all also programmed in *cellarscript*, the language I created for the jam, a kind of Forth-like stack language. cellarscript is inspired by [PuzzleScript](https://www.puzzlescript.net/) and [Teletype](https://monome.org/docs/teletype/#learning-teletype) most directly, as well as LOGO and Forth and some other language whose name I forget. It was created in less than a week for the jam, so it is not the most robust, but it works and there's a first game written in the language, called [Cellars All the Way Down](https://notapipe.itch.io/cellarscript). I am excited to have a first version, and if I'm feeling up for it or there seems to be more interest, I may go back and improve the artwork, make more levels, or expand the language or make the engine more robust. While the levels and in-game interpreter run cellarscript, the game engine I created was written in L5.

![a grid-based dungeon crawler game]({{"/images/log/L5-cellarscript.webp" | absolute_url}} "A 12 by 12 grid with various colored little entities scattered around")  

## 2025-12-18

Yesterday I installed a new SSD hard drive in my laptop and since it was a new disk, installed a fresh copy of [Void Linux](https://voidlinux.org/), my OS of choice. I used my [dotfiles](https://github.com/lee2sman/dotfiles) to quickly set up, which basically meant moving over the config folder and some *etc* files, starting *runit* services, and downloading packages, and I was rapidly ready to go. Today I reinstalled macOS on a 12 year old Macbook from my parents that has been sitting unused. That took a little extra effort because of Apple's various restrictions that try to verify the original owner via their Apple account, but eventually I prevailed with a [net recovery](https://support.apple.com/guide/mac-help/use-macos-recovery-on-an-intel-based-mac-mchl338cf9a8/mac) install. The main reason I wanted to set up this machine is as a testing platform for L5 on old Macs. And once set up, with L5 and Love2d installed, I tested 2 reported bugs. The [shader bug](https://github.com/L5lua/L5/issues/1) wasn't present but a [minor bug in background rendering in fullscreen](https://github.com/L5lua/L5/issues/3) was.

## 2025-12-16

I visited the newly re-opened Princeton University Art Museum and really enjoyed the architecture, the exhibits, and the cultural works and their presentation. This museum, like many others, must still reckon with what should be done next with so much pilfered artifacts removed from their land.

I did a little work on the langjamgamejam project. Now you can specify the entity, their own miniscript, which gets parsed, and numbers pushed or pulled from the stack. I added some *forth* words.

## 2025-12-15

FINALLY finished the academic article I've been working on with my collaborator. They were a pleasure to work with, and I feel really good about what we wrote. I'm hoping it's accepted and published.

Added [Harold Cohen and AARON: Collaborations in the Last Six Years (2010–2016) of a Creative Life](https://leetusman.com/archive/cohen-last-years/) to the ➘Dig Archive.

In the evening I worked on the [langjamgamejam](https://langjamgamejam.com/) and started a stack language and built a mini interpreter. I didn't do a ton but just really the start of the interpreter that I'll call *cellarscript* right now. Currently I'm only pulling in the script file, tokenizing and executing or pushing to stack. It's no much. But I think what I may want to do next is use the cellarscript file (the 'bones file?') in a way influenced by [PuzzleScript](https://www.puzzlescript.net/) as well as the stack language for [Monome Teletype](https://monome.org/docs/teletype/). I'm thinking a line should be prepended with the entity/monster and then the commands for that object. Alternatively, you could also specify just x y coordinates for placement, for example. The target would be to get the player through the dungeon to the stairs to descend the level, avoiding obstacles.

Example script:

```
player: 1 4 xy
monster1: f f r
stairs: 5 3 xy  
potion: 8 random 8 random xy 
trap: wait wait spike
! this is a comment
```

In this script, the player starts at 1,4. The monster moves forward, forward, turns right, then repeats in a loop. The stairs are at 5,3. The potion is at a random x and y on the 8x8 board. The trap rests two tics, then spikes, then rests 2, etc in a loop.

## 2025-12-14

I reworked my small cadavre exquis generator, which uses original images, which should now be public domain in the US, from the earliest surrealist games by Man Ray, Miro, the Tanguys, Breton, Masson, Morise, Hugnet and others. These kinds of [code sketches](https://leetusman.com/nosebook/code-sketching-2019) are nice because with an exploratory, iterative approach and not many lines of code I can build little generative projects. The speed of execution with L5 is so fast. And the ease of write code, run -> write code, run -> write code, run supports this too. Here's an example output from running the program. Note that you're not seeing the interactive parts. Hovering over a section causes that section to be re-'generated' with randomly selected body parts for that section.

![a new exqusite corpse image from 3 separate body source images]({{"/images/log/L5-exquisitecorpse.webp" | absolute_url}} "An exquisite corpse drawing made up of 3 separate drawn body parts, source 1926 surrealist artists")  

In the L5 library itself I think after debugging some of the shader code, adding in tutorials, I need to start concentrating on implementing the L5 mode to the Processing IDE (PDE), so that others have an easy intro. It would be nice to add in an auto-refresh mode I think as well. I like how in Pico-8 you have the Control-R keybinding. At the very least, I should add that binding to my neovim setup.

I spent much of the day finishing up an academic article, checking out the snow, and spending time with family. I put in a little block of time getting started on the [Langjam gamejam](https://itch.io/jam/langjamgamejam) as well, with a tiny exploration of creating a mini lang for robots roaming around a dungeon/gameworld.

## 2025-12-13

I wrote a [post](https://leetusman.com/nosebook/early-alpha-feedback-L5) on the alpha release of L5.

Over the past two days I've been working on an academic paper on the Processing ecosystem including L5. Discussion with my collaborator has been really helpful as they gave me references for accessibility in command line interfaces, continued our ongoing conversation on what makes something *feel like* a Processing language. Things that come up while working on the research paper have helped inform me on ideas on contributions from others, what features to implement, and how decisions should be made in community.

Yesterday I visited the Philadelphia Art Museum to see the Dreamworld: Surrealism at 100 exhibition, and then Space 1026 in the evening for their annual art auction and to catch up with old friends. I bid on some works but didn't win anything!

Before bed I worked on a small *cadavre exquis* generator based on the work I saw at the museum, but I didn't finish.

## 2025-12-11

I added Orllewin's [Walking Lines](https://l5lua.org/examples/walking-lines/) example to the L5 site. I set up issues templates for the website and library. Someone is using L5 as the basis for a stack language they created with visual output. It's really unique. But they're experiencing shader bugs on their computer, a 2009 Windows machine! This is a good opportunity to double down and try to make sure the language actually does what it says and try to get it to work on these old machines! I will try to set up new and old Windows machines to test on.

## 2025-12-10

Finished up adapting a dozen intro [tutorials](https://l5lua.org/tutorials) for L5 from the Happy Coding p5.js website that are now on the L5 site with the title [A complete introduction to programming with L5](https://l5lua.org/tutorials/#a-complete-introduction-to-programming-with-l5). In that process, I discovered some inconsistencies between p5.js and L5 for event key and mouse handling so patched those to achieve parity. 

## 2025-12-09

I added example implementations of [10Print](https://l5lua.org/examples/10print/) and [Conway's Game of Life](https://l5lua.org/examples/conways-life/) and my own mini [Daily Rituals](https://l5lua.org/examples/daily-rituals/) to the L5 examples page. Then I added an [L5 project page](https://leetusman.com/projects/L5/) to my web portfolio, because why not? It's in its infancy but I'm proud of it. In the evening I met up with an old friend that I hadn't seen in 15 years at the diner we used to go to a couple nights a week in the summers of high school and college. It was really nice to reconnect. Back home, after a fairly extensive review of many creative commons-licensed materials, I decided the Happy Coding intoductory p5.js tutorials would work best for my purposes, so I spent much of the evening adapting them to L5. 

I made a big mess-up today too. I had been working for a day or so on the start of an academic paper and I accidentally overwrote it before backing it up this morning. I tried everything I could to recover it, but it's gone, sheesh. I started to try to write again from memory, but lost momentum and will have to try again another time.

## 2025-12-08

I added an [Offline Documentation](https://l5lua.org/download/#offline-documentation) section to the L5 website's Download page so that someone can download offline documentation for the language, available as the full website (8MB) or without images (2MB). I also updated instructions on building/editing the website, for potential contributors. 

I added windowTitle to the reference and updated windowTitle() so calling it without arguments returns the window's title or untitled if not. Does this sound like a zen koan? (*What is the window's title if you haven't yet set its title?*) Then I added a few more example program, along with some minor updating to reference pages. I also used a bash script to add proper crediting info to the bottom of every reference page, in addition to the [Copyleft](https://l5lua.org/copyleft/) page.

*oppen* tagged me online, showing a video of his Metaballs code sketch. It's the first example of L5 programs "in the wild". It lives!

## 2025-12-07

I replaced the battery on my dad's 10-year-old Macbook laptop, thanks to ifixit for their instructions. I also tried to work on some tutorials but got bogged down and didn't complete them, but I did get some good writing down for some articles. Lastly, after installing L5 on my dad's old Mac, I decided to test some of the example code from the website. The horror: I found an annoying tiny bug that won't be commonly experienced by many people, and yet, bothers me since I am trying to get cross-platform equivalency of L5. The bug is this: when switching to fullscreen on the old Mac, the setup's background color didn't persist when switching to fullscreen if no further color was added in draw. On Linux, I can't reproduce the bug. I don't have a Windows machine around now to test on that. I spent almost two hours trying to solve this bug, with all sorts of solutions, but the only solutions that worked caused other problems in their stead. In the end, I gave up and will have to document and hopefully learn some more and try again another day. Frankly, it's easy to fix if a programmer just adds a background color to their draw, or adds a background color in the windowResized function. Hmmm, that gives me an idea on another way to try to fix it internally in the library....

## 2025-12-06

I created a new [tutorials](https://l5lua.org/tutorials/) and [examples](https://l5lua.org/examples/) sections to the L5 website and began porting some from the p5.js and Processing sites, which are licensed CC BY-NC-SA. I updated video playback and added functions: loop(), noLoop(), time(), volume(), and native methods play(), pause(), seek(), isPlaying(), getWidth(), getHeight(). I updated image() to handle videos as well as images for restoring/drawing tints, and fixed CHORD in arc().

## 2025-12-05

Was out most of the day and visited Joe's opening for 'First Friday' at GrizzlyGrizzly in evening. I saw some old friends. I really enjoyed the exhibit.

In the evening I did some work on L5 and the website. I had a bug so fixed arc drawing for chord() mode. After I tried starting to build out an *examples* section to the website and porting over some examples from p5.js but didn't complete it.

## 2025-12-04

I finished the first alpha release of [L5](https://l5lua.org)! I'm typing it here first, then will post online and notify friends. I've easily put hundreds of hours into getting to this moment. I feel like I should rest, but the next steps are to try to spread the word to friends and get some initial use and feedback. Then based on that start building out further and getting some contributions. I'd like to add lots more tutorials, build out the error system, and refactor and expand the API with any functions I've missed or are incomplete.

In the afternoon I met with Kit to work on our academic paper. Most of the rest of the day beyond cooking has been making sure [L5's code repo](https://github.com/L5lua/L5/) and [documentation site](https://l5lua.org) were complete. I finished the reference pages (197 of them) that I wanted to get done, tagged L5 with a 0.1.0 release, added download links.

My friend Janek liked the little L5 studies project Painterer I made two days ago and asked if it could live on the web. Well, yes, it could in p5.js! So I made a quick [port of Painterer to p5.js](https://editor.p5js.org/2sman/full/gynGKq8by). So far I've ported hundreds of p5.js example sketches to L5 so it was funny for the first time to go in the reverse direction. Now it is possible some L5 sketches could be made to run with love.js for web but I don't know if I want to pursue that for now but maybe a script that's a p5.js-to-L5 bash script could be next, lol!

## 2025-12-03

I updated the [p5.js to L5 converter bash script](https://gist.github.com/lee2sman/f84e03ef5e5209a9466d2c0795c2d50a), which is basically a collection of regex expressions with sed. I did have help but it still could use some improvement. This is what I use as my starter each time I create a new reference page since I'm starting with p5.js's reference and converting what I can.

Then I put it to work again and started grinding through editing/building more reference pages and bug-fixing L5 as issues came up. I updated hex() to pad to 8 digits by default, for feature parity with Processing-p5. I made sure all conversion functions have table support so they can accept an array and return an array with all members converted. I did some tests with push() and pop() and realized L5 does not have parity with Processing-p5.js in terms of containing style changes. It only contains transformations. I thought about implementing style on top but decided against it for now as I don't want to introduce too much more heavy internals so I just documented this on the [push()](https://l5lua.org/reference/push/) and [pop()](https://l5lua.org/reference/pop/) reference pages. Anyway, I'm moving right along on the reference and hope to finish the reference maybe tomorrow.

## 2025-12-02

Today was spent working on reference pages and debugging the [L5](https://l5lua.org) language library, getting ready for the pre-alpha release. What I worked on today: save() can take an optional filename. I added an alternate data structure for single element tables to saveTable. I updated text() to deal with non-strings. Lots of fixes to events: key detection majorly improved, fixing delete and function keys, etc reporting. Surgical fix so that keyTyped() reports true at the correct spot. Cleaned up mouseWheel() (no need to report x-value since wheel only scrolls vertically). The biggest update/fix was debugging and correcting the order of mouse handling events. mousePressed() runs as soon as the user clicks the mouse. mouseReleased() runs as soon as the user releases the mouse click. mouseClicked() runs immediately after mouseReleased(). Phew. Worked through a ton of reference pages and it looks like I have a bit under 30 left to do now. At the rate of 10 a day I seem to be on now maybe there are 2 - 3 days left.

Before bed when I should have gone to sleep I decided to work on some *L5 Studies*, where I code sketch and try out building different projects in L5, usually improvising as I go. I ended up making a procedural painting generator inspired by [No Paint](https://nopaint.art/) app.

![a procedurally generated digital painting - lots of squiggles and bright colors and lines]({{"/images/log/L5-painterer.webp" | absolute_url}} "a procedurally-generated digital painting")  
*a procedurally-generated digital painting with lots of squiggles and bright colors and lines*

<a id="december-adventure-2025"></a>

## 2025-12-01

This is the start of [December Adventure 2025](https://eli.li/december-adventure), an unofficial monthlong activity started in 2023 by online friend Eli where all who choose to participate work at their own pace on code and other creative projects, and keep a log about their work throughout the month. In fact this very log you are reading right now grew out of my past positive experiences participating, so I'll continue things from here. 

Here's some projects I'll work on this month:
* I'll finish up the initial round of documentation pages for the [L5](https://l5lua.org) creative coding library in Lua.
* I'll also deal with bug fixes as they come up
* I'll come up with a good system for contribution (git, issues, what else?)
* I'll work on some emulator projects
* maybe a BASIC interpreter in Lua
* I want to get up all my concert recordings from this summer/fall, and perhaps rebuild the faircamp website
* Move Dig Archive to a custom domain.
* I'm not sure what else

Little things come up periodically. Today I started and finished NaNoGenMo 2025 with a [small project](https://github.com/NaNoGenMo/2025/issues/24), based on Ulysses. I used a bash script to shuffle lines of the experimental novel. I started with something else, but bash won out in the end.

## 2025-11-30

It's been a whirlwind few weeks as I completed my residency at ZK/U. On the 20th we had our Openhaus open studios. I presented new works, including *Altar*, built at ZK/U. I also performed a live concert with Zelin and Siiri. I traveled back to the US for Thanksgiving and a reunion. 

![Stepan looks on at installation with 3 monitors showing black and white images, graffiti, plants, old laptop, mug, skateboard, speakers]({{"/images/log/altar.webp" | absolute_url}} "Stepan looks at Altar installation with monitors, plants, custom software, sound, graffiti, skateboard")  
*Stepan with Altar, 2025* 

After Openhaus and continuing to today I worked on bug fixes and L5 reference documentation. Here's some of the more notable fixes from the git log: 

* added helper references to loadTable
* max and min functions can accept tables
* added exp()
* fixed resizeWindow()
* fixed deltaTime output from seconds to milliseconds for alignment with Processing and p5.js
* add resetMatrix(), fix applyMatrix()
* fixed a backBuffer canvas tint issue
* fixed fullscreen() to correctly send to external displays on Windows
* update defaults to filters. fix inconsistent pixel loading.  
* fix tinting to apply to image objects not all drawables
* add in error checking to imageMode() rectMode() ellipseMode() angleMode() loadImage() loadVideo()
* fix textAligning and wrapping
* wrote, edited documentation and produced screenshots or gifs for 150+ reference pages
* updated some colors, fonts and added a copy button for all of the codeblocks on the L5 website

## 2025-11-19

In the afternoon I worked on a few more reference pages. Then band practice improv sesh with Siira prepping for our concert. Afterwards I began working to set up for tomorrow's Openhaus open studio at ZK/U. In the process, for the first time I tested whether the fullscreen function accurately could send to external monitors as one of my installations uses multiple screens. I found it didn't work correctly on the 12 year old Windows machine I've been testing L5 with, but with some fixing it works well and with parity on Linux and Windows, and now it's easy to send a sketch to play fullscreen on an external display. I set up a pretty large multi-monitor installation, running a generative L5 program on each of 3 monitors. Afterwards studio visits with Zelin and Stepan, and feedback from Nina remotely from Greece. 

## 2025-11-18

In past 5 days I've put in dozens of hours of fixes to L5 and work on the reference pages, of which there are now just under 200 pages! In contrast, p5.js has just under 400 pages, but it has a LOT of browser-specific functions that don't make sense for L5, so while L5 is expected to grow a little bit more, I can't imagine more than 20 to 50 more functions to be added? Some of the functionality I've improved in the past couple days are textAlign(), textWrap(), text() (BASELINE positioning), imageMode(), rectMode(), ellipseMode(), set(), filter(), tint(), loadImage(), loadVideo(), bezier(), the pixels array, loadPixels(), updatePixels(), 

Tested the website on non-JavaScript browsers in links (command line), w3 (command line, with an image extension to show images), and Dillo (an oldschool, tiny, non-JS web browser). I also removed the web loaded font to slim down the page load, with the goal that the website (like the L5 library itself) be fast to load even on older equipment or on lower bandwidth devices.

I sent out my monthly email newsletter. Our ZK/U Openhaus is this Thursday. More music practice with ZZZ and Siiri for our concert.

## 2025-11-16

Last night I went to a performance with Z at Volksbuhne of performance art scores/music by Nam June Paik. It was a bit zany post-fluxus performance art. Afterwards was a big fundraiser event at ZK/U.

I spent much of the weekend plugged into my laptop trying to grind through the reference pages and fixing bugs in L5. I fixed some of the color modes like HSB and HSL which I think should be working much better now. 

So now you should be able to work with colors in all of the following ways:

* fill(grayscale)
* fill(grayscale, alpha)
* fill(R, G, B)
* fill(R, G, B, alpha)
* fill(HSB)
* fill(HSL)
* fill('HTML color name') or
* fill('#3-digit hex code') or
* fill('#6-digit hex code') or
* fill(color-object-table) 

Wow, that's a lot! I hadn't thought about it until now. And that's why debugging took me so much time. I had to build in some sanity checks and make sure things worked correctly for: color(), fill(), background() - which also takes an image file input, and fixed lerp(), lerpColor(), brightness(), lightness(), hue(), alpha(), red(), green(), blue().

In addition, I had to fix all of the documentation pages for each of these, plus many others, test all of the code and produce screenshots to add to the documentation pages. There are about 200 pages right now! It's a lot. Still a good bit to go but I'm on a roll and the end is (soon) in sight. Will keep grinding through it this week. 

## 2025-11-14

I've put a good deal of work into L5 this week, both expanding the library to add many more functions, as well as improve the documentation website to get it ready for a soft launch.

I added boolean(), byte(), char(), float(), hex(), str(), unchar(), unhex(), fract(), log(), norm(), pow(), sq(), sqrt(), asin(), acos(), atan(), atan2(), randomGaussian(), randomSeed(). These were mostly trivial to implement in Lua/love. I experimented with building a noWindow() mode to run headless, but I don't yet know if it's possible to render graphics to a file this way (I think not), so am holding off on adding this to the library. I spent a lot of time on the website, writing some introductions, tutorials, and the like, and cleaning up all of the reference pages. There are 186 reference pages. I also included a few notes where some of the functionality was still missing but intended to be added later. 

Today I had *band practice* with Zelin and Siiri. We'll be performing together next Thursday for the Openhaus at ZK/U, which is also when I'll put out the pre-alpha of L5 to friends for testing.

## 2025-11-09

In L5 Studies tonight I implemented a first version of a webcam library!

I'm not targetting finishing this by the time I release a pre-alpha of L5 but it is important to me that there is a useful audio library and a camera library that can be used with L5. I have already set up a test of an audio library a month ago and it went ok. Tonight I tried to take on accessing the webcam, which wasn't obvious what to do at first. I implemented a little webcam library using libjpeg-turbo in C wrapped in a little webcam.lua library that can be used with L5.

![L5 code and window showing screenshot from live camera footage, thresholded into black and white]({{"/images/log/L5-webcam.webp" | absolute_url}} "L5 code editing with running program showing a window with live footage of my camera showing me, thresholded into black and white")  
*Screenshot showing code and a threshold filter running on top of the live camera footage*

## 2025-11-08

I'm in Leipzig for the weekend and visited GfZK museum, 47m Contemporary, a beautiful university library, and a GDR history museum. I met Chaline for lunch. It was really nice to reconnect after their great talk at Offline a couple months ago.

Before bed I put in a couple hours on L5 and lo and behold solved the "double setup" bug so that setup is only called once and properly draws graphics to the screen. The bug had been a result of incorrectly modifying the underlying framework which only allows drawing in draw by default, but I wanted it to work like Processing/p5 and allow drawing graphics anywhere. I also corrected the fullscreen() function to support monitor selection, and simplified the call to parallel Processing rather than the more obtuse p5.js version. The next step is to finish the reference this week so I can create a pre-alpha release and start getting testing from people beyond just me.

## 2025-11-06

I added [FLOSS + Art](https://leetusman.com/archive/floss-art/) to the ➘Dig Archive.

## 2025-11-05

Studio visit with Compost collaborator [Arne](https://arnes.space/) today. Arne is currently building a processing-like web-based IDE for coding visuals on E-ink screens and displays, implemented in Lua! We exchanged ideas on IDE design and I tried out writing code in the inkblot language. I also showed L5 and we played with PureData/PlugData and I spent time making music with Arne's PureData patches for midi hardware. Really fun. We'll try to get together again before I leave the residency program.

In the late evening I had an idea to implement a writing program in L5 that emulated creating Captcha-style text. First I looked for Captcha fonts but didn't find anything to my liking. Then I spent a surprisingly long time to attempt writing the software, and ended up adding applyMatrix() function to L5. Each key or mousepress re-mixes the text display.

Here's one of many iterations:

![L5 code and Captcha program running, with the text Hello L5]({{"/images/log/L5-captcha.webp" | absolute_url}} "L5 code editing with running Captcha program, displaying Hello L5 in captcha-style text")  

## 2025-11-04

![Speaking at UDK Generative Kunst]({{"/images/lee-at-udk.webp" | absolute_url}} "Giving a talk to the Generative Kunst class at UdK")  
*Giving a talk in the course Generative Kunst at UdK Berlin, photo by Bruno Gola*  

I was invited by computational artist, sound artist and live coder [Bruno Gola](https://bgo.la/) to give an artist talk to the Generative Kunst class at UdK University of the Arts Berlin this afternoon, for a course with Prof. Alberto de Campo. I spoke about my background, showed my artwork, my recent research on encoding quilting, and my work in artist-run community. I also introduced [permacomputing](https://leetusman.com/nosebook/permacomputing-links) and intersections with our work as computational and new media artists. Afterwards we had a lively discussion and the students had interesting ideas to discuss around preservation, speculative design, permacomputing and community infrastructures.

In the evening I added [A Traveling Network of Feminist Servers](https://leetusman.com/archive/feminist-servers) to the [➘Dig Archive](https://leetusman.com/archive/). I met with Caleb to show each other what we're working on. He gave a suggestion to add in some curatorial/best-of section to the Dig Archive like UbuWeb does with their TopTen, or some other sites do with suggested syllabi. I tested the site size and it's less than a 1MB on load so maybe I should submit it to [1MB club](https://1mb.club/). Maybe I could get it down further?

## 2025-10-30

Made a little rainfall screensaver in L5 studies to start the day.

![rainfall and wind coded in  L5]({{"/images/log/L5-rain.webp" | absolute_url}} "rainfall and wind simulator, coded in L5")  

## 2025-10-28

I coded a few projects in L5 for my *L5 Studies* series this past couple of days. I made a daily *ritual* program that provides a prompt for a little daily ritual to perform (a meditation, art-making instructions, etc). It changes only when the day changes. 

![A daily rituals program in L5]({{"/images/log/L5-rituals.webp" | absolute_url}} "A daily rituals program in L5")  

This weekend was also the streaming Roguelike Celebration conference, for game designers, academics, programmers, etc who work in procedural generation broadly and in *roguelike* games specifically. I found myself tinkering on such a game myself while tuning in. It is not at all a complete game, but it's on its way.

![A little roguelike in L5]({{"/images/log/L5-roguelike.webp" | absolute_url}} "A little roguelike in L5")  

Finally, while listening to a Brian Eno interview today in the times I decided to do some free-coding and I ended up making a pretty nice acquarium simulator that I think is fun to leave on in the background.

![A blurry acquarium in L5]({{"/images/log/L5-acquarium.webp" | absolute_url}} "A blurry little acquarium simulator, coded in L5")  

In the afternoon Anna gave us an intro to some knitting. In the evening we had our group dinner and artist presentation at ZK/U, and then we played poker and then did more knitting.

## 2025-10-26

In the past few days I've been planning work on a book outline and some brainstorming. The goal is to turn the podcast into a printed form. I also did some L5 work, and mocked up a simple roguelike system in about 160 lines of code while watching the streaming Roguelike Celebration conference. Lastly, did some music with Zelin again on no-input mixing board but hurt my ears! Ugh. I saw some great shows prior to that: Suzanne Ciani, DJ Haram, and some others.

## 2025-10-22

### Work on L5 today

* added loadVideo() function
* Added a Video page with example code, intro to working with video playback, and adapted notes from Godot documentation on working with Ogg Theora files. Since it has the same issues as L5 built on the Love2d framework, I adapted the notes for L5, thanks to the Creative Commons licensing of its documentation.
* Added the ability to set a background image by specifying an image variable to background()
* Added copy() and blend() pixel functions. The copy function works fine but the blends could use more work likely implementing them in shaders.
* Added ability to set custom cursor images via filepath

## 2025-10-21

In the evening I visited panke.gallery for a reading/discussion group on Hito Steyerl's new book. I met some interesting artists and scholars, and we discussed Machine Learning and exploitation, and military origins and ongoing connection to computing.

Today I added the loadVideo function to L5, which turned out to be trivial after some testing, and added documentation pages to the in-progress documentation site for the language. The mechanisms for loading and playing video differ between L5, Processing and p5.js. L5 is the simplest in terms of loading and playing, but unfortunately, the underlying library Love2d only allows Ogg Theora video files currently (ogv), so video files have to be converted from other codecs first (mp4, mkv, mov, etc). In comparison, Processing has a separate Video library, and its API differs a bit from vanilla Processing, which is not very learner-friendly in my opinion, but it allows more codec options. Likewise p5.js allows more codecs but one must use the createVideo function which adds a separate video element to the browser's DOM, which must unfortunately be manually hidden, and while the video is loaded asyncronously one must check first that it is loaded before drawing video frames to canvas. I considered whether I should ship a tool to convert videos to ogv but instead I've currently just linked to Handbrake video converter and mentioned ffmpeg command line tool.

## 2025-10-20

I made a compelling abstract artwork using L5 today and my photographs of graffiti in Berlin. Randomly layered additive thresholded and tinted images build up, creating a heavily textured shifitng composition.

![layered textures of black and white graff in L5]({{"/images/log/L5-graff.webp" | absolute_url}} "Layered textures of black and white graff in L5")  

## 2025-10-19

Two hour jam today with Siiri. Ella joined us for some time as well. Our instruments were clarinet, microphones, and no input mixing board. We recorded the full set and will hopefully put some online.

### L5 work today: 

* Fixed looping ( see: loop(), noLoop() and isLooping() )
* Added default width and height to offscreen graphics canvas in createGraphics()
* Added ability to draw textures to (custom) shapes with newly implemented functions texture(), textureMode() and textureWrap()
* Added a bunch of reference pages with example code and screenshots

## 2025-10-18

I joined the Creative Code Jam organized by Creative Code Berlin today, to work on L5. I cleaned up my comments in the library, then implemented custom shapes. I spoke with Stef who works on the Processing infrastructure, did some tests in p5 and based on that implemented a p5-like version of these functions using Love2d's polygon function and passing in an array of vertices.  

![beginShape function in L5, with code editing on left and rendered custom shape on right]({{"/images/log/L5-beginShape.webp" | absolute_url}} "An example of creating a custom shape with the new beginShape(), vertex() and endShape() functions.")  

And in L5 studies tonight I decided to use the new functions and draw a grid of random blobby polygons and colors.

![code and grid of blobby polygons in L5]({{"/images/log/L5-blobbies.webp" | absolute_url}} "Code and grid of blobby polygons in L5")  

## 2025-10-15

Monday I led an introduction to making visual art with code, with p5.js, at ZK/U. After I gave an artist talk on my practice and current work in the residency.

![Leading a workshop at ZK/U]({{"/images/log/zku-workshop.webp" | absolute_url}} "Workshop at ZK/U")  

Tuesday I met with Kit to brainstorm for a research paper we're co-writing. In the evening I saw Tuvan ensemble [Huun-Huur-Tu](https://huunhuurtu.wordpress.com/) perform. I saw them play one other time, while living abroad in Prague 22 years ago!

## 2025-10-12

Added [Practical Retrofitting](https://leetusman.com/archive/practical-retrofitting/) for Obsolete Devices to the ➘Dig Archive. I think it's an interesting topic that would be valuable to share with others in another format, particularly as a zine. But unfortunately its creative commons licensed with No Derivatives, meaning that you cannot remix or alter the format or contents.


## 2025-10-11

I polished up the Toothbrush Timer app a bit, adding in positioning that indicated what quadrant of the mouth your brush should be in, and where to change every 30 seconds til done. I also added a nice ending slide when you're finished. I've also now used the program while brushing my teeth :)

## 2025-10-10

Tonight in L5 studies I coded a simple toothbrush timer. It shows a moon or sun smiling depending on time of day, and a rotating toothbrush. Every 30 seconds the toothbrush moves to a different position to remind you to move to a different quadrant of your teeth. When you're done, it just says "Donezo" but maybe it should stick out its tongue? Well, it's a minimal version of the program and I need to stop now but will hopefully come back and finish it off in the days ahead. 

![Toothbrush timer app with code on left and a smiling moon with toothbrush on the right]({{"/images/log/L5-toothbrush.webp" | absolute_url}} "Toothbrush timer app with code on left in L5 and a smiling moon on right with toothbrush")  

This was a good task because it reminded me I should add hour() minute() and second() functions, thankfully trivially easy in Lua.

Also, earlier in the night I went out with Fletcher and Grayson, who both wanted to know why they or other folks that already use Processing or p5 would want to use L5, or even vs TouchDesigner, OpenFrameworks, etc for that matter. Good question! I gave some answers and a more full answer will be presented later, but here's quick thoughts:

* works on old/ancient computers (need to define this. So far I've tested on 12 year old Windows, old iPad, new Mac, 5 year old Linux...)
* stable, very fast, consistent
* cross-platform
* desktop-oriented though same code can (likely) be packaged for browsers through love.js (via Emscripten)
* consistent, cohesive syntax
* long term reliability of Lua and Love2d
* small (size) - only 4.5MB and doesn't require a browser or internet.
* can package up sketches into application
* a compiled languages, scripting language, dynamic typing
* more TBA

## 2025-10-09


![Zelin's hand on our No Input Mixing Board]({{"/images/log/no-input-zelin.webp" | absolute_url}} "Zelin with our no input mixing board")  

I did a recording session using the No Input Mixing Board as our instrument, with Zelin at ZK/U. See [No Input Mixer Workshop from The Noise Upstairs](https://leetusman.com/archive/no-input/) in my Dig Archive for more on this technique. We played for an hour and a half or so, having a great time with feedback and two microphones added in. Later we listened back and took notes. We created a mix, a little studio work moving or removing some sections. It's currently 36 minutes, and I'm enjoying listening to it. Since we're both also doing field recordings in our practices, we talked about integrating these recordings to get a more dense and changing textures into our sound. 

I've also been listening to other No Input Mixing Board recordings, to identify what I like or don't like in the style. Far from being just a wall of erratic noise I'm enjoying the subtleties and textures possible. Toshimaru Nakamura, considered father figure of the technique, has dozens of albums available on Bandcamp. I picked up [Stationary](https://awavepress.bandcamp.com/album/stationary) by Nakamura working with US composer Mark Trayle on laptop. I like the variety of textures, the use of space, the overlapping of sounds. I also picked up [UK ツアー 2019](https://scatterarchive.bandcamp.com/album/uk-2019) with Sam Andreae on alto saxophone and DIY electronics, David Birchall on electric guitar, Toshimaru Nakamura on the no-input mixing board and Otto Willberg double bass. This one I really love, for marrying the free improv post-jazz scene and sound with Nakamaru's reworking of industrial noise into sensitive soundscapes, tones and texture scrapes. It's been nice playing the mixing board as something that opens up new sound possibilities and still feels intuitive as an instrument with just enough unpredictability to make it interesting, in some ways a more constrained and less precious alternative to my modular synth.

## 2025-10-07

I added set() and get() and a number of reference pages and examples for L5 today.

## 2025-10-06

I updated the json data of [rappers from XXL's Annual Freshman cover](https://github.com/dariusk/corpora/blob/master/data/music/xxl_freshman.json) and it was merged to Darius Kazemi's Corpora, which I occasionally have contributed to. The Corpora project is a collection of word data for creating bots, computational poetry and rapid prototyping of other art and code projects. I use it in my teaching as well.

I started working on adding the ability to address the pixels array in L5. Tonight I implemented pixel-drawing functionality: global RGBA pixel array, loadPixels(), updatePixels(), pixelDensity() and ported example reference code from the Processing and p5.js references.

I also made a variation on my long-running note-taking tool *today* that lets me save info to previous days (*yesterday*).

For example, to write an entry for today:

```fish
# today
set filename (date +%Y%m%d).MD
nvim ~/DOS/CAROUSEL/ENTRIES/JOURNAL/$filename
```

If I wanted to update yesterday's entry:

```fish
# yesterday
set filename (date -d "yesterday" +%Y%m%d).MD
nvim ~/DOS/CAROUSEL/ENTRIES/JOURNAL/$filename
```

These fish scripts are each saved in /usr/local/bin. The CAROUSEL from the path name is a reference to typewriter program [CAROUSEL](https://partytimehexcellent.itch.io/carousel) by Rachel Simone Weil.

## 2025-10-05

I was away on a trip and away from my computer for about a week. I'm back. I made a small little L5 Studies sketch tonight before bed when I wasn't feeling like diving into something that deep. On my trip I had my iPad and took some notes on things to fix in the L5 library this week. I also did some testing with the main maintainer of [pyradio](https://github.com/coderholic/pyradio) to figure out some UI improvements I suggested.

![L5 'nothing' bright lines sketch]({{"/images/log/L5-nothing.webp" | absolute_url}} "Openhaus at ZK/U")  

## 2025-09-30

I worked on L5, fixing the blur filter, changing from Gaussian to Exponential based on info from Processing and p5 folks Kit and Raph. I also tried to fix my setup code issue where I am calling setup twice, once to set screen size and global vars relating to that, and a second time to draw any graphics there. I'm causing some minor bugs in my current system where I modified Love2d's default run and load functions. I didn't solve it yet but have some ideas to try. I also started compiling tables of what I'm currently calling Processing Family Langs, based on the [Uzulangs site](https://uzu.lurk.org/). I think seeing all of the Processing-related languages in one place would be a helpful starting point for some kinds of research and development, not to mention history.

In the evening I presented [Dig Archive](https://leetusman.com/archive) and a short live performance with Modular Play on my Playdate for the Show Us Your Screens event at Offline place. I met some artists and really enjoyed the work presented. I took lots of notes of projects to check out.

## 2025-09-26

I monkeyed around with the build script for Dig Archive, and now there is a [RSS feed](https://leetusman.com/archive/feed.xml). Chouette! While I was at it I also added a [404 page](https://leetusman.com/archive/404.html). 

For my L5 Studies tonight I took on a bit of a challenge to make a collection of microgames in the style of beloved [Warioware D.I.Y.](https://en.wikipedia.org/wiki/WarioWare_D.I.Y.) I was looking earlier today to see if such a thing existed for the Playdate handheld console. It seems like it should exist, no?! There was evidently a microgames jam with that idea in mind.

In any case, for my L5 programming tonight I ended up making some confused hacker mini game system with 3 different games. It's 'complete' in the sense that you can play it. It took me a couple hours and is a couple hundred lines of sloppy improvised coding. I've been using my own reference pages from the as-yet-unpublished L5 reference docs website (they still need work, more pages and polishing before going live), which has been helpful.

Anyway, here's a screenshot of gameplay of my silly microgames.

![Hacker minigames]({{"/images/log/L5-minigames.webp" | absolute_url}} "Code and gameplay from my Hacker-ish minigames")  

## 2025-09-25

![Openhaus at ZK/U]({{"/images/log/zku-openhaus.webp" | absolute_url}} "Openhaus at ZK/U")  

Openhaus at ZK/U went really well. We had 100 or so visitors and I showed *Dig Archive* and the generative digital quilt patterns work, using Jayrope's 12 year old PC. I showed the *Hyphenated* project, created in p5.js, on a giant flatscreen monitor. Lastly, I projected *Comfortably* on the wall, a work currently exhibited via NY's [New Media Art Space](https://newmediartspace.info/current.php), BUT...I didn't want to pull up a browser, then run fullscreen, then reload to get the right dimensions, and worry about a browser having memory issues. So instead, I ran the L5 port of the project I made last month and ran that instead. And lo and behold, it worked really well. It ran continously from 4pm until midnight, never once crashing or needing a restart. I'm really happy with it, and this is the first time a L5 program has been *exhibited.* I performed a good and noisy music set tonight too. I wish I had recorded it.

While doing L5 Studies tonight before bed I wanted to draw to an offscreen buffer. The reason for this is because I wanted to draw freehand but have the underlying background color change randomly only once each time the mouse is pressed. To do this requires allowing continuous drawing on an offscreen buffer that then gets applied on top of the background. This meant it was time to implement offscreen buffers in the L5 library, so I created the createGraphics() function (that's what it's called in Processing API). 

In this example I created a drawing program that lets me draw with photographs. The background only changes when the mouse is pressed down, but the drawn photos are persistent due to...the new createGraphics() function.

![An L5 program that makes use of drawing to an offscreen buffer, then applying that on top of a changing background]({{"/images/log/L5-offscreen.webp" | absolute_url}} "An L5 program that makes use of drawing to an offscreen buffer, then applies that on top of a changing background")  

I also added my [Quilt Poems](https://leetusman.com/archive/quilt-poems/) chapbook to the Dig Archive as I'm almost out of print copies and some folks asked me for them. I will probably try to print another edition though.

## 2025-09-24

I began setting up for the Openhaus at ZK/U. In the evening I added [Decolonising the Digital: Technology as Cultural Practice](https://leetusman.com/archive/decolonising-digital/) to the Dig Archive. I also enjoyed listening to podcast episodes [The World on a Wire Show 1: Beautiful numbers, magic numbers, & illegal numbers](https://archive.org/details/ep01_20190910) and [Solarpunk Presents: Low Carbon Methods for Doing and Communicating Research With Dr Anne Pasek](https://www.solarpunkpresents.com/season-five/low-carbon-methods-for-doing-and-communicating-research-with-dr-anne-pasek).

I worked on L5 studies to make a simple poster generator and realized I hadn't implemented int() so I went back to L5 and took some time to try to correctly add it. Since Love2d uses Lua prior to 5.4 I didn't have the math.tointeger function to rely on. Once that was finished I threw a bunch of screenshots in my posterer directory and used them as sources to generate some simple poster page layouts, then called it a night.

![An L5 program and very simple layout page of a the Three Lores zine by Mark Price from Dice Crew with one of my generated Pico-8 quilts overlaid]({{"/images/log/l5-posterer.webp" | absolute_url}} "A screen of L5 code and the generated posterer output showing hollowed out dice and dollars overlaid with a 8bit digital quilt")  
*An L5 program and very simple layout page of a the Three Lores zine by Mark Price from Dice Crew with one of my generated Pico-8 quilts overlaid*


## 2025-09-23

Prep has begun for the Openhaus happening at ZK/U this Thursday. I'll be screening a work I created at Signal Culture a few years ago, as well as new work I made in p5 for an online exhibit. I'll be performing modular synth too. 

In the evening tonight I jumped back into L5 working within my *L5 studies*, an approach to mastering a tool or technique by starting from zero and iteratively building small projects and experiments with that tool. I learned this while following the [Teletype Studies](https://monome.org/docs/teletype/studies-1/) several years ago, and a couple years ago I did [Puzzlescript Studies](https://leetusman.com/projects/puzzlescript-studies/) for about a month. 

The L5 studies is a way for me to use my language when I'm not feeling like developing it, but it's also a way to debug, test and find its affordances and limitations. Since the Processing / p5 API is second nature to me after using it for a decade, it's quite easy for me to try things out.

Tonight I implemented a LOGO-like turtle graphics mini language, fairly rapidly in a couple dozen lines of code, then tested it out.

![A random turtle walk implemented in a LOGO-like language created in L5]({{"/images/log/l5-turtle.webp" | absolute_url}} "A screen of L5 code and the turtle graphics library running in a screen on the right")  
*A random turtle walk implemented in a LOGO-like language created in L5*

I also added [The Scores Project: Essays on Experimental Notation in Music, Art, Poetry, and Dance, 1950 - 1975](https://leetusman.com/archive/scores-project/) to the Dig Archive. Later I added Anne Pasek's [Getting Into Fights With Data Centers zine](https://leetusman.com/archive/fight-data/). Thanks to the authors/editors of both for Creative Commons licensing their work.

## 2025-09-15

I'm back from the UK. I arrived in Sheffield Thursday evening for the [Algorithmic Pattern Salon 2025 conference](https://2025.algorithmicpattern.org/). Friday I attended talks, met folks I had previously only seen online, like the [Pastagang](https://www.pastagang.cc/) live coders. That evening was a performance night. The next day were more talks, including my own on Encoding and Experimenting with Vernacular Quilt Patterns. I think it went well, there were some good questions from the audience, and I spoke with a number of people afterwards. That evening was a festival of live coding performances at two venues that went late. The next day was the last. After a morning workshop I attended on a japanese weaving technique I traveled with Bérénice and Hannes on the train from Sheffield to the Manchester airport. I'm back now in Berlin and feeling motivated on my projects.

## 2025-09-10

Great opening of Everest's exhibit at panke.gallery tonight. I feel so self-conscious about irl presentations of my artwork, made on a computer, with an audience i usually consider online-first. So this reassured me about my old Babycastles days and my own approach: set up some screens, make it a varied and interesting use of the space, and trust your audience will be able to view the screen as 'primary', with screens as surfaces. While it was a 'minimal treatment' it was still compelling. Everest set up old broken internet pieces starting from the right of the gallery entrance and then more recent and working pieces as you moved around the space, and used a variety of types of screens (CRT, flatscreen, large monitors, old, etc) and some wall-mounted printouts of bots, printed books and interactive games/engines. 

In the evening I added an [interview with Danielle Brathwaite-Shirley](https://leetusman.com/archive/danielle-interview/) to the Dig Archive. 

## 2025-09-09

Added [PocketC.H.I.P. original documentation](https://leetusman.com/archive/pocketCHIP/) and my collaborative [Radical DIY Computing zine](https://leetusman.com/archive/radical-diy-computing/), from a workshop taught using the PocketC.H.I.P., with Echo Theohar, to the Dig Archive.

Saw DJ Marcelle at Hamburger Banhof tonight. Great set.

## 2025-09-05

Big success getting a working version of the 3d quilt pattern generator going in Picotron. I'm pretty happy with this, with maybe some work to be done to see if I can shift the color pallet any further.

This is a little animation of what the program looks like. A new *quilt* is generated from the quilts.lua pattern data every couple seconds.:

![Animation of a rotating Little Coins quilt and 2 more, in Picotron]({{"/images/log/quilt_2.gif" | absolute_url}} "Animation of a rotating Little Coins quilt where there is a dominant white color with little bits of colors throughout the digital 'quilt', in Picotron")  
*Animation showing the current state of the program. It generates a Little Coins quilt pattern, Diamond in a Square variation quilt, and God's Eye pattern - all 8x8 resolution.*  

The 3d effect is an optical illusion caused by the "balls" shifting in scale in relation to each other. I tried some variations with squares but it just didn't look very good. The balls were able to maintain the illusion better.

Here's my favorite *housetop* pattern, generated.

![A housetop pattern 'quilt', in Picotron]({{"/images/log/quilt_5.png" | absolute_url}} "housetop patterned quilt, in Picotron")    

I also modified the program to accept any resolution input grid so that it would scale up and down depending on the size. These tests above are all 8x8. But I performed tests with larger sizes as well.

![A test of a larger grid size, in Picotron]({{"/images/log/quilt_4.png" | absolute_url}} "Test of a larger quilt grid size, in Picotron")    

## 2025-09-04

I saw it was on sale so I purchased [Picotron](https://www.lexaloffle.com/picotron.php) the *Fantasy Workstation* by Lexaloffle (maker of Pico-8, that I use and teach with). I have too many projects right now and thought I would be too busy to get into it (an OS coded in Lua) until finishing some projects here but I put about an hour into it tonight, modifying the 3d carpet program from Zep. I added file input and fed in a 64x64 gridded quilt pattern and then modified it to allow any size input grid. It works! 

![Checkerboard pattern "quilt" grid in 3d, in Picotron]({{"/images/log/quilt-3d.png" | absolute_url}} "heckerboard pattern grid in 3d space made up of small colored balls, low resolution, in Picotron")    

## 2025-08-31

Saw lots of performances over the past week, especially some great music performances at Atonal festival and at a noise show at Aktionhaus. Started German class A1.2. Did some "L5 Studies" tonight as a way to get back into semi-daily L5 work. Fixed a bug where width, height weren't set when running without size (for example, default or in fullscreen mode). Rapidly implemented a 10print maze in L5.

![A 10print style maze in L5]({{"/images/log/10print.webp" | absolute_url}} "A 10print maze with code on left and maze on the right")    

## 2025-08-28

Last day of intro German class today. In evening I went to Collective Capernauts at Cittipunkt. There were performances, poetry readings, performative talks (?). I really enjoyed Nina's invented opening ceremony (can't describe it here). 

In the evening I added some more items to the Dig Archive: 

* [Permacomputing](https://leetusman.com/archive/permacomputing/) interview with Marloes de Valk and Ville-Matias Heikkilä in Counter-N
* [Librarian Is My Occupation](https://leetusman.com/archive/librarian/): A History of The People's Library of Occupy Wall Street
* [Occupy at One](https://leetusman.com/archive/occupy-one/) in BOOG CITY
* An issue of [Computer Graphics and Art](https://leetusman.com/archive/computer-graphics/) from 1977
* The exhibition catalog from the [SEQUENCEBREAK](https://leetusman.com/archive/sequencebreak/) experimental arcade exhibition
* [Curatorial Archives in Curatorial Practices](https://leetusman.com/archive/curatorial-archives/)

## 2025-08-27

I made some minor updates, added some new items, and edited the item page builder to include my editor's notes. And with that I made [➘Dig Archive](https://leetusman.com/archive/) public today.

## 2025-08-26

I spent a bunch of hours on the archive site tonight trying to get it close to a *ready to publish* state. I'm feeling pretty good about it. I just need some feedback from friends and to possibly make some adjustments to color contrast based on accessibility testing.

![New Dig Archive screenshot, in-progress page showing a 2 column centered digital archive gallery page]({{"/images/log/dig-archive2.webp" | absolute_url}} "A blue and light blue 2 color Dig Archive website shot showing a 2 column view of archived works in a centered 2 column grid")    

## 2025-08-25

I added the [CrankBoy](https://github.com/CrankBoyHQ/crankboy-app) emulator to my Playdate and added some roms, such as ones I already owned like Super Mario Land, Paperboy and the like. I also chipped away a little bit at the reference pages for L5 again. I grow weary of this slow process. I think I want to work on other areas, then come back later to fix the reference pages and take screenshots for example.

Next I jumped over to working on my archive page. I changed the CSS, which looks better now, but I still think I may want something to make it feel a bit more *modern* in some way. I added some javascript to change order randomly, by editor's choice, alphabetically, and to open a random page. I also changed the name, to *Dig Archive*, which I also think sounds more current and compelling. But I'll sit on it for a few days and see if it sticks!

![New Dig Archive screenshot, in-progress page showing a 2 column centered digital archive gallery page]({{"/images/log/dig-archive.webp" | absolute_url}} "A blue and light blue 2 color Dig Archive website shot showing a 2 column view of archived works in a centered 2 column grid")    

## 2025-08-24

Mostly took off from coding this weekend. Today I updated my paper for the Algorithmic Pattern Salon, then worked on L5 a bit. I updated the [p5 to L5 conversion script](https://gist.github.com/lee2sman/f84e03ef5e5209a9466d2c0795c2d50a) and then manually went through and started cleaning up the generated reference pages and taking screenshots. I think this may take too long, so I may skip performing screenshots for all the pages and work on some other tasks first so I can get the pre-alpha out the door to those who are interested in testing L5 at this point. I also parked the l5lua.org page. I'll change it when I'm ready to push the web pages live.

## 2025-08-21

I moved the ported reference pages for L5 to the documentation site and manually added them in. It was something like 130 automated pages, compared to my own hand typed 15 pages I did previously in many more hours. This was only the first pass and I still have to edit these pages, add any pages that are missing, fix code examples if anything is broken or not L5-idiomatic (!), and set up automation to do screenshotting of each of the example code programs.

## 2025-08-18

Some scripting implemented to convert all the p5 pages to L5 pages. Initial run seems like it worked, and so did the p5.js to L5 converter. Next step will be to add these to the L5 documentation site, removing anything unused (WEBGL code examples, function calls not present in L5). Then afterwards I'll try to implement an automated screenshotting system to use the Example code blocks and save to an assets directory.

## 2025-08-16

On Friday I met Raphael and Steffe at Praxis to interview them about their work on Processing over the past year+. This was my first live in-person interview in a while for the pod. They are really kind and after our interview we actually spent time looking at the modes of Processing (so that I can later hopefully integrate L5) and we looked at some workflows for forking and converting the p5js reference pages in a more automated way.

That evening I hosted a BBQ and dinner concert at ZK/U with Flux friend and collaborator Patrick, visiting from Vienna, myself on mod synth, and pal SarahGHP doing live coding visuals in her La Habra. Wesley was helpful and generous with food he brought. We pulled out a construction fence to project onto, and many ZK/U folks helped with setup, grilling. 

![Performance at ZKU]({{"/images/log/pat-lee-zku.webp" | absolute_url}} "Performance on the patio, with a construction fence and screen with live coded visuals, a musician in the background, and a crowd watching")    
*Patrick Topitschnig performing music and SarahGHP live coding visuals in front of a crowd at ZK/U in Berlin*

After Patrick and I played we had a performance by Lor on vocals/looper pedals and then enjoyed DJing by Blackmoonchild to close out. The afterparty went late and we had a really nice audience maybe 30ish folks joining us, including some people from my language classes.

## 2025-08-13

Lots of ups and downs with compost.party. First I had issues when I woke up late one day, replugged the server on the roof and it didn't accrue enough power to run through the following night. It came up the next day but then died the following night out of the blue after a full charge. I was trying all sorts of hacker-y things on a flickering broken screen, ssh'ing in and such, communicating with Arnold who was on a bikepacking trip and debugging with me! Finally after hours and days he suggested he needed to pay the cell phone bill, and that there was finally a static IP issue on the raspberry pi at his house while he is away. And so that's where it's at currently, with Compost presently down. I also started some additional logs on there, so have been busy getting that going though can't be seen til the site comes back up and I should be doing L5 and some other work.

Started German classes this week. Es geht's gut. Zuper.

I got some utility scripting done this week.

Rather than remember all the different SSG build/serve command incantations I made a fish function command [blog-serve](https://gist.github.com/lee2sman/3afa82cb75b962877de2f7c7aa96efe4) that will run the correct command to build a site and serve it via Panblog, Jekyll (with custom url), mkdocs or Eleventy.

And my [p5.js to L5 converter](https://gist.github.com/lee2sman/f84e03ef5e5209a9466d2c0795c2d50a) brute forces converting hundreds of p5.js reference programs to L5.

Finally, I made some site builders for compost.party that automatically build custom static site generators. That one will remain private for now until I make a more general iteration useful for others.

## 2025-08-08

Yesterday we installed the [compost.party](https://compost.party) server on the roof here at ZK/U, where I'll be caretaking it for the next several weeks while its regular hosts are away. It's a postmarketOS (Alpine-derivation) setup on an older Xiaomi Poco F1. I'm now set up with XMPP, a new git instance, and server access myself. Helping to host this means having to do daily physical activity to unplug and re-plug-in the solar panel to the phone each day. This is a cool project and I'm happy to be part of it.

![On the roof at ZKU]({{"/images/log/zku-roof-dithered.png" | absolute_url}} "On the roof at ZK_U, dithered")    
*On the roof at ZK/U*

## 2025-08-06

I played at OHM tonight for Zoll 19 Stammtisch. I think there were 10 or 12 of us playing together. It was pretty epic. I wonder if there's anything like this in NYC when I get back. 

![Synths and players lined up at OHM]({{"/images/log/ohm.webp" | absolute_url}} "Synths and musicians lined up at OHM")  
*My view of synths and players lined up at OHM*  

I got home pretty late but tested my port of All the Greens (originally HTML, CSS, JS) to L5. It looks 99% the same. Actually, it looks very slightly nicer. 

## 2025-08-05

I played a show at Pedalmarkt for Zhzhzhzh aka [3333]. The headliners were [Silver Galaxy](https://silvergalaxy-official.bandcamp.com/), consisting of Anna-Maria Van Reusel on synth and Dennis Slypen on guitar and pedals. They were absolutely incredible. One of the best performances I've heard in years. Both are virtuosic musicians. They played in perfect synchrony and harmony. Just gorgeous music. OMG, I played after them. Thank goodness there was a break first. I played a short set, which received a good response, and afterwards I enjoyed talking with folks about the music. Thanks to Pedalmarkt for putting together such a cool event and to Anna-Maria and Dennis for giving me a ride home with my synth.

In the late evening I worked just a bit on the L5 library. Today's goal was to alter the filter shader code to also work on Mac. Success! I sent the updated code to my iPad mini through [LocalSend](https://localsend.org/), an open source alternative to Airdrop that works on Linux too. I then saved to local files into the Love2d-studio files folder. All I have to do is hit play to test, and it compiles. Great! I test some programs. L5 is now (I think) cross-platform. I'm making it a priority to get the reference documentation done over the next week, then to soft launch the site and get some testing from friends before announcing more widely and getting a million bug reports (and eyes on my kludgy code!).

## 2025-08-04

Tested L5 on a 12-year old Windows PC today: It worked fine out of the box, including the filters (shader code).

## 2025-08-03

![All the Greens, a screenshot]({{"/images/green4.webp" | absolute_url}} "All The Greens screenshot of green pixelated chunky blocky artwork with lots of meandering digital doodahs")  
*All the Greens, screenshot, HTML, CSS, JS, Digital Drawings*  

I participated in HTML Day yesterday and made [All the Greens](https://leetusman.com/everyday/298/green/) in a field and in Offline, literally without internet. The piece is generative in that each time you click you get a new variation. Full [writeup](https://leetusman.com/nosebook/html-day-2025) blog post.

## 2025-08-01

In the evening was the Creative Code Berlin meetup. Before heading out I sent the latest L5 to Dan to check on his Mac - which was the first time anyone other than me was checking out the library, and the first test on a Mac. The horror, error! It didn't compile and the error message confused me.

At the Creative Code Stammtisch it was a packed place, maybe 50ish people. I showed my work on L5 and other projects, and mentioned I need to test on Mac/PC hoping someone would say, here's my old Mac for testing purposes! The presentation was fun and I had some good audience questions, including about later adding a 3d library. Maybe! Later I decided to see if I could figure out the Mac compilation problem from earlier and learned in some research that between Lua 5.1 and 5.2 they switched from unpack to table.unpack, however, Love uses LuaJit, which should be 5.1 but they modified this in Love, and it might be the Mac one compiles a different version of Lua. I didn't have ready acces to a Mac for testing but I did have an iPad mini, and I downloaded Love2d Studio app. I converted all table.unpack() to unpack() globally, and had no more errors about that. Now I had a shader error, which seems to be a result of needing to write these differently for different architecture. I turned off the shader code and now my example programs ran on the iPad. My next step will be to look into the shader code and see if I have some alternative options, which could mean rewriting them, changing out for non-shader options, or having to ship alternate versions of L5. Maybe the most logical would be to separate things out into more files and pull the needed module depending on architecture.

## 2025-07-31

I'm really cooking. Lots more bug fixing and I've been building out a website for L5. I came up with a logo, theme site design, and all that. I've completed the intro pages, figured out the license, and started converting the reference pages from p5.js. Screenshotting the sketches takes a while, so I'm not sure if i can figure out a way to automate that, but maybe I'll try that next.

[The script to convert p5.js programs to L5](https://gist.github.com/lee2sman/f84e03ef5e5209a9466d2c0795c2d50a) worked pretty well on the half dozen scripts I tested tonight.

Here's a screenshot of what the website currently looks like. I need to add more art made in L5 so the site looks less framework-y.

![first version of the L5 documentation website with logo and yellow background and intro text]({{"/images/log/L5-website1.webp" | absolute_url}} "First version of the L5 documentation website with logo and yellow background and intro text")  
*Prototype pre-v1 version of the L5 documentation site*

In the process of getting this up I figured out some new problems but mostly have been fixing old bugs that cropped up, like arc, rect and ellipse modes, and much more. But as I cross things off the TODO checklist, new ones seem to get added!

## 2025-07-29

In the past few days I worked on L5 as well as an artwork for the exhibit LOVE.exe at New Media Artspace. In L5 I knocked out some bugs from my TODO list: fullscreen now works correctly; the transform works correctly; I fixed the ellipses and circle drawing modes and the rectangle modes. I also created some test sketches like a basic chessboard:

![L5 code with an overlaid chess board]({{"/images/log/chess.webp" | absolute_url}} "L5 code with an overlaid chess board. Pieces in starting positions.")  
*L5 code with an overlaid chess board*

The artwork I created for LOVE.exe I wrote initially in p5.js but then tried to port it over to L5. At this point, the port is only semi-successful. I hadn't implemented filter() in L5 yet, and I think it will take me some more effort as it will require a shader. Instead I tried to use tinting but that's not really the same thing. Another minor issue was the speed of the background gradient effect was somewhat different. I'm not 100% sure why. And I haven't implemented basic sound like p5.sound yet.

Here's a screenshot from the work, just a moment in time. The piece is of infinite duration, a generative piece called *I Act Comfortably With Others*. 

![grayscale glitched downsampled faces merging together with overlaid text]({{"/images/log/loveexe.webp" | absolute_url}} "grayscale glitched downsampled faces merging together with overlaid text")  
*screenshot from I Act Comfortably with Others, in p5.js*

In the evening was *Show Us Your Screens* at Offline. I gave a 10 minute presentation, showing L5, my new piece, and some previous work. Alex McLean gave a talk and demo of new functions added to Strudel and TidalCycles livecoding music languages, and I got to meet Alex for the first time in person and a number of other artists I had known previously only online.

## 2025-07-24

I went to Casey's opening and talk at DAM Projects. It was great to be able to hang out with Casey, Lauren, Raphael and a number of other folks. I talked with them about L5. Casey mentioned there had been a Lua implementation of Processing maybe 18 years ago! Lauren said when she started p5 there was processing.js, which I forgot about, but she persisted and p5 was adopted and expanded its community, so that reassured me I perhaps am not crazy to embark on this project. Funny question: what if this takes off and it turns into a decade-long project with lots of work and community participation? We'll see!

After a nice dinner (25 of us gathered around two round tables at a chinese restaurant) tonight I returned home and kept plugging away at the API. I implemented the remaining mouse functions and some other API features I'd left. I need to add color modes, then debug and refactor code. I added onto the documentation I started and started looking into how to build a documentation site, especially to host tutorials and a reference.

## 2025-07-23

Sunday was a nice hang with lots of folks at Jack's birthday at the park. I got to see his partner's looms and other devices. I'd love to try them out. Tuesday I saw a great performance, my friends Daniel Fishkin and Catalina Alvarez performing music and film with Berlin-based musicians. Today I met up with Mike for a little college reunion. In the evening I completed most of the P5 API. I added onto the random() function so it auto-detects a table input and outputs a random value. I implemented loadStrings(), saveStrings(), loadTable(), and saveTable(). The current data formats are csv, tsv and lua. I considered adding in a loadJSON() function, and still could at some point, but didn't think it made sense to DIY build a basic JSON parser or drop in something now. Could always be added later.

There's a few remaining color modes to add in: HSB, a noise function, some vertex functions, and then lots of debugging and refactoring. Notably, I have not tested on a Mac or Windows machine yet, or any computer other than my own! I also need to review how I'm implementing drawing from setup(). My current method is a bit dumb and draws twice. But ultimately, I'm feeling pretty good about the library so far.


![L5 code with an overlaid window of robots roaming, one has grabbed an orange box]({{"/images/log/L5-robots.webp" | absolute_url}} "L5 code with an overlaid window of robots roaming, one has grabbed an orange box")  
*L5 code with overlaid window of roaming robots, programmed in preliminary L5*  

I've also been making documentation and example programs. Here's the most complex one: a demonstration of OOP with robots that roam around and grab a box.

## 2025-07-21

I'm nearing completion on my initial goals for implementing a Processing API in Lua. I added a lot of functions today: save() (screenshotting the window), smooth(), noSmooth(), strokeCaps, strokeJoins, displayWidth and displayHeight, millis(), mouseWheel() and describe(). Describe() comes from from p5.js and I looked into some options and decided for my initial implementation and testing to render text to the console. I'll need to do more user testing of this of course. I also added in color tables, fixed up some color rendering, screen buffering, and some other details. I still have some typography, I/O file management (like importing and exporting text and data files) to do, as well as debugging my arc() graphics function.

## 2025-07-20

Added mouse events, did more debugging of the L5 library. Started adding documentation. I also did some audio editing of podcast episodes.

## 2025-07-17

It took two days, and I don't know if I solved it completely yet or not, as I'm afraid there may be more corner cases, but at least so far, I believe I have solved the screen flickering problems in the drawing library L5. I added back the ability to draw in any event function call (like keyPressed(), mousePressed(), etc). I also reset the screen transformation each frame. Finally, getting drawing functionality in the setup nearly broke me, but I hacked together a solution that I will definitely need to refactor later. This will all sound like psycho-babble, but I've put in a dozen hours attempting to fix these related bugs over the past 2 days as I re-wired how the underlying framework Love2d works. It's a testament to how well it's built that it is so flexible that I can sculpt it into another *language*. Now I'm back on trying to finish up the rest of the API. Once that's complete I'll make more example files, complete some small programs, then build out documentation. I'm feeling satisfied.

Here's the worst, most basic drawing program I can hack together in 60 seconds:

![L5 code with a drawing program that says It Works]({{"/images/log/L5-works.webp" | absolute_url}} "A hacked-together ugly drawing program that says It Works with the code for the program in the background")  
*L5 code with a drawing program, It Works!*  

Other things I added: the ability to color with html color codes, like "Rebecca Purple", "Dodger Blue", "Lawn Green". I also have a hexcode to RGB color converter. Big thanks to vga256 for pointing out some approaches and functionality, to Alexjgriffith for pointing out I can customize how love2d renders, and to Olivia (and Jack) for co-working with me. It was really fun to work on while having friends simultaneously working on their own programming projects and tools.

## 2025-07-15

I completed more of the Processing API for L5, all keyboard functions and vars. I still have to do the mouse functions/vars, typography, and color modes to feel like I'm finished the main draft of all functions. I built a basic version of pong, with an enemy AI. I hit a bit of a road block after implementing keyPressed(), keyTyped(), etc. Basically, I had modified love.run() so that there is persistence between draw frames, but now there is flickering after these event function calls. Love2d was designed so that the draw calls happen only in draw(). I think I am doubling the draw calls, causing the flickering. I tried multiple approaches to try to solve it but couldn't get a satisfactory solution yet.

## 2025-07-14

I implemented most of the Processing API in my Love2d/Lua hybrid. I corrected some function calls to be standardized with Processing. I fixed the screen reset and transformation between frames. I started to try to build in error handling but that remains to be finished. I added in more trigonometry functions and implemented angle modes. I corrected drawing stroke lines. After doing this I attempted to run a number of the example sketches on the p5.js website and found I have some bugs, such as when drawing an arc, that I'll have to fix. I created a TODO list. But still, I'm pretty happy with the progress so far.


![L5 pre-alpha with code and a rotating square]({{"/images/log/l5-rotating-square.webp" | absolute_url}} "A rotated blue square with red stroke and its code in background")  
*L5 code and rotating square*  

## 2025-07-13

I visited open studios at gr_und today. I liked the group exhibit. Good use of public infrastructure for presenting the work (via a borrowed fence/barrier). In the evening I attended the permacomputing meetup for a talk by [Chaline Bang](https://chalinebang.com/), speaking on her artworks, hosting servers on smartphones, and feminist server communities. She also ran a server on the phone and a borrowed router there and we connected in a shared drawing space on the local network. If you visit Chaline's website it says *"this website is hosted on a upcycled MacBook Air 2010 in my living room in Rotterdam."* I liked the talk a lot; I have some new ideas percolating. It was also great to meet a few folks I had been in touch with online previously, like Brendan and Roman.

In the evening I banged away at the L5 project building an unofficial version of *Processing in Lua*. I implemented constrain(), map(), time and date (millis(), day(), month(), year()), transform (push(), pop(), rotate(), translate(), scale()), max(), min(), dist(), text(), bezier(). 

## 2025-07-12

I did a tape loop workshop with [Sascha Bachmann](https://hand-music.com/)/HAND today at Saftladen. He's a great instructor. He started with a performance, then led us step by step through deconstructing tapes, and cutting together loops. He was very open to our experiments. For example I brought my microcassette recorders and tapes and he offered advice and help, though I found them a bit too small to nimbly work on with my fingers! The third section of the workshop was recording loops, minimizing gaps by blocking out the eraser playhead. I found this useful and am excited to do more studio manipulation of cassette field recordings. 

In the past couple days I saw a number of interesting exhibits, especially Ayoung Kim at Hamburger Banhof. Tonight I saw a sound art installation with Catalina in the Wasserturm water tower in Prenzlauer Berg. There was also the PLASMATRON performance by Felix Kubin. The sounds were crisp, fried, as well as saturated, with surprising twists and growing moving sections. The art projection (and one of the speakers) were on a rolling cart being pushed by a staff member, who pushed around the concentric rings, with the audience following in total darkness except for the black and white projection. Afterwards, I went next door to the other cavern and listened to a 360 sound art installation by Hanna Hartman that was equally strong.

In the late evening I kept working on L5, adding some math functions like different rounding functions, as well as a frame counter. I have a "punch card" of the Processing/p5 API that I'm trying to work through implementing. I'm perhaps more than halfway, but I also have to make some aesthetic and design choices. For example, I'm basically removing the normal update() function native to Love2d and instead having people code inside draw(), but that removes the consistency that update() has with deltatime in favor of being in line with the Processing work flow. I think that's the right approach since the goal is to make a Processing API in Lua, and there's always the regular Love2d for anyone that needs that, but it's something I need to document and note.

## 2025-07-09

I had a podcast interview with Cara today. It was a great interview. I'm excited to get back into podcasting again! I need to hone my editing chops however! In the evening I visited Synthlab at the FabLab Neukölln. I met friends of Jonah and showed off my synth and checked out the modules and other sound projects being built. It's an active group, that meets weekly. At home, I turned back to the L5 (Processing-in-Lua) project. I dumped out a bunch of the Processing and p5 and py.processing reference words into a text file. I had to make some judgement calls, at times throwing out things that I didn't think useful or practical to add. Anything that looked simple to implement in a minute or two I added, so I quickly added lots of things like frameRate(), deltaTime, resizeWindow(), clear(), TAU. I also listed many other things (typography/fonts, image loading/displaying, perlin noise, transforms, input/output, day/time) that I want to add to get to an alpha useful library and then start writing some programs in it.

## 2025-07-08

As is typical when I have other work unfinished, I procrastinated by working on another project: I am implementing a version of the Processing API graphics library with Lua using the Love2d library. I had had this idea years ago but decided it wasn't worth pursuing since Love has similar uses but different enough calls. However, the idea has been growing on me. I had kept it in check for fear it could spiral out into a lot of work, but I couldn't help myself and began to implement it. The library is about 216 lines now and I've implemented: 

```
setup(), draw(), mousePressed(), width, height, PI, HALF_PI, QUARTER_PI, TWO_PI, PIE, OPEN, CHORD, rect(), square(), ellipse(), circle(), quad(), triangle(), arc(), point(), line(), background(), fill(), rectMode(), ellipseMode(), noFill(), strokeWeight(), stroke(), random(). 
```

Here's an excerpt of a test program running:


![L5 pre-alpha with some of the code and a window of colored shapes]({{"/images/log/L5-pre-alpha.webp" | absolute_url}} "A first little test of L5, a processing-like graphics library in Lua showing some code and colored shapes in an inset window")  
*L5 code and colored shapes*  

This is a portion of some test code I wrote and a window showing it running. I tried to get my function calls as close to p5/processing API as I could. I'm currently using the working title L5. I think I will probably continue working on this a bit over the next few days as I'm enjoying it, but I do want to get back to finishing my archive and podcast episodes!

## 2025-07-04

I'm in Berlin now. I spent a few days prepping and arrived this afternoon. In the evening I visited the monthly creative coding meetup, and I met Raphael after following along with his work in Processing for many years. Tonight I also played around with writing a Processing-like API in Love2d. Just some small experiments.

## 2025-07-02

Saturday's performance went really well. We had a large audience and the performance was well-received. I recorded the concert, so I'll likely make an edit, possibly on its own or maybe some combination from the performance and the three recorded rehearsals. There was also photo and video documentation. We'll be looking for more venues to perform this again.

## 2025-06-25

Yesterday we did two rehearsals for Saturday's VENIS performance for the opening of [Shared Grounds](https://www.fluxfactory.org/event/opening-shared-grounds/) at the new Flux IV location of Flux Factory this coming Saturday. Actually, the performance will be held close by, at Hunter's Point South Kayak Ramp at 5pm. Both rehearsals went really well and I recorded them. I'll likely do some light editing and put them online at some point.

We're in a heat wave. Today I met up with artist and writer Robby Herbst and had such a great time connecting in-person together for the first time. Lots of things to talk about in LA and NYC in art and DIY community. 

In the afternoon I added lots of items to the growing archive site I'm working on. I also edited an *editor's note* section to add in my own commentary on items. I'll implement adding that to the page a bit later. 

I added in error checking and output to the build script and updated the README. The script is slightly more *expensive* now as a result, but I think is worth it. For example, this is a run showing one processing error and 41 successful page builds.

```
❯ ./build.sh

❌ Skipped 1 file(s) due to YAML parsing errors:
  - items/klik-n-play.md
    Error:
      YAML parse exception at line 8, column 0,
      while scanning a simple key:
      could not find expected ':'

✅ Successfully processed 41 file(s).
```

It's hard to pick favorites but today I particularly enjoy adding photographs from Kazimir Malevich's suprematist funeral, and a recording of Barry McGee's slideshow at BAMPFA in 2013. 

![Funeral Car for Kazimir Malevich with black square mounted on grill]({{"/images/log/funeral-car.webp" | absolute_url}} "A working draft of Cabinet of Curios mobile responsive view")  

*Funeral Car for Kazimir Malevich with black square mounted on grill, 1935*

> How would you describe what you do to a stranger?
> 
> I think maybe by doing rather than describing. We could start by cutting some holes in fences, throwing paint at billboards, and maybe have a swim in the ocean. *--Barry McGee interview, 2013, in [Acclaim Magazine](https://acclaimmag.com/art/interview-barry-mcgee-appearing-at-carbon-festival-2013/)*

## 2025-06-23

More work on the archive today. Performance rehearsal with Jemila in the afternoon. At one point struggled to handle feedback and distortion and trying to pin down the source in my fairly complex synth with wireless mic system! I was receiving J's mic and putting it out unprocessed, and simultaneously with delay/reverb as well as through the granular delay processing I use that is the heart of my setup. I needed to balance volume levels for these three. I ended up coming up with a different order for chaining modules together that was easier for me to balance the levels and really worked. So for voice it now looks like:

```
mic -> transmitter > input amp (ears)

input amp > delay/reverb (magneto)

input amp > processed vocals (beads) > delay/reverb (magneto)
```

This makes it a bit easier to handle. I can keep her original vocals with a bit of reverb higher and mix in just the right amount of processed vocals underneath it. 

In the evening I met up with friends for a party for Cata's birthday in Chinatown. More work on archive before bed, mostly inputting and processing items.

## 2025-06-22

Lots of progress on the Archive project today, including creating a github [repo](https://github.com/lee2sman/archive) to share the working code.

I wanted to document how pandoc and variables and templates work so I wrote up a [tutorial](https://leetusman.com/nosebook/pandoc-variables) for my nosebook blog. Then I built a template for the generated item pages and then a build script for the whole site. It uses a Lua filter to extract metadata.

![Responsive view - Cabinet of Curios mockup]({{"/images/log/cabinet.webp" | absolute_url}} "A working draft of Cabinet of Curios mobile responsive view")  
*mockup of a new archive page*  

This is a generated page from the static site generator I wrote. This landing page is populated with item pages in markdown with metadata entirely in the front matter.

I have a starting group of 8 pages up. Now I just need to screenshot the remaining 68 items and fill out their item pages with metadata. I also want to work on the design a little bit.

## 2025-06-19

I began working on a database site for an archive of articles, audio, books, pamphlets and other ephemera I've collected and that is stored on the Internet Archive, a collection of (currently) 76 items. These are a collection of out of print items or those that can't be found elsewhere, many open source or freely shared. My goal is to make my own custom and self-hosted collection page, that I can organize as I wish. The underlying items will remain stored on the Internet Archive as well as another collection backup. I am again building a static site, and I used CSS Grid as a base and began building out a template for the landing page and individual item pages. I used my knowledge gleaned and starter code I developed from my panblog project and work I had done during December Adventure 2023. This project grows out of an intention I set when the Internet Archive experienced DDOS attacks as well as my own desire to provide more of a curated space for a collection of texts and other ephemera that relate to my art practice and interests.

![A working draft of Cabinet of Curios]({{"/images/log/curios.webp" | absolute_url}} "A working draft of Cabinet of Curios")  

*A working draft of Cabinet of Curios (working title).*

Colors, final details of items, and even title of the archive collection are all in flux. Currently, hovering over a collection item highlights, changes background color and changes the image back to full color. I am designing with accessibility in mind. This means using color combos with high contrast and clearly labeled screen-readable text with semantic tag markup. The page is designed to be low bandwidth with lazy-loading of images, and a mobile-responsive view, all as a static site with no Javascript.

In the evening I attended WordHack (in its 11th year!) and was one of the presenters during the Open Projector. [I showed Quilt Poems](https://youtu.be/EGQEoXw47hE?si=EbM4UYYjrLoDMxEe&t=3302) and for the first time read some of them out loud! This was an audience of programmers that work with technology and poetry or writing - so an ideal audience for the work. I ended up distributing more copies of the Quilt Poems zine during the night.

## 2025-06-18

I sent off the code poetry piece Directions to Nick at Bad Quarto.

In the afternoon I worked at Flux. The wireless system and microphone had come in, so I set them up and tested them with Jemila. For our performance on June 28 Jemila is speaking vocals (while performing / dance) that I am processing through Mutable Instruments Beads (texture synthesizer). I had researched wireless systems a couple weeks ago and felt reasonably confident it would all work together nicely but there's nothing like realworld testing to confirm. We're using a Shure BLK wireless system. Rehearsal and audio testing went really well today and our system worked flawlessly. Afterwards I spent some time working on multitrack recording with the Zoom and added some [recording notes](https://leetusman.com/notes/music/recording.html) to my wiki. I set it up to record two pairs of stereo tracks, so I can record two voices, one going through the Golden Master, a combo of EQing, compression and mid/side processing with brickwall limiter. 

I worked a bit on scaffolding the site builder for my wiki, starting with a modified form of the [panblog site generator](https://tildegit.org/exquisitecorp/panblog). I had thought about trying to build the wiki with Jekyll but since I'm moving off that tech stack it makes more sense to keep it in house and keep using panblog.

## 2025-06-16

About a third of the Quilt Poems zines I made last week have been distributed, and I anticipate more will go to new homes if I attend WordHack later this week. In the past couple days I submitted some work to a new [Game Poems](https://www.gamepoems.org/) magazine. Today I worked on a small computational text work for Nick Montfort's [Bad Quarto](https://badquar.to/) press for an upcoming zine. As each writer/programmer has only a page I first brainstormed, then prototyped, and then did a bit of *sizecoding* to get the size down a little, but I didn't really do the full minification that would result in hard-to-read code. I was happy with the output, but I'm going to revisit in the next couple days and see if I want to make any changes.

Here's an example snippet of output from my current working version of the code, under the working title *Directions*:

```text
How to go home:
At the turn don't go right
At the turn do go left
At the intersection do go on
Stop when you get to it
```

In the evening there was a monthly Striped Light concert of experimental music. The whole night was great but one highlight was a quartet of synth, woodwinds, percussion kit with bagpipe. This unlikely combination produced unruly, funky but also compelling grooves and squonks. I loved it.

## 2025-06-13

 I finished printing and assembling the first run of the [Quilt Poems](https://leetusman.com/projects/quilt-poems/) chapbook zine in a small edition of 25. I'm looking forward to distributing them.

![assembling the quilt poems chapbook zine]({{"/images/log/quiltpoemschapbook.webp" | absolute_url}} "assembling the quilt poems chapbook zine")  

*zine assembly in action*

## 2025-06-10

Studio visit with Sam Gentle today. We shared our projects and gave each other feedback. This was super helpful. Sam generously shared aesthetic and conceptual critique of my in-progress Hyphenated project as well as spent time looking at code with me. Sam is a champion programmer and helped me figure out an alternate system for panning the background display using uv mapping. We also looked at some of the browser performance issues, and Sam gave excellent feedback on the project overall. I updated some of the modeling on the figures' lips, and tried an alternate texturing. I think I'm feeling close to getting to a final draft version of the piece soon.

## 2025-06-09

Writing up my conference paper took most of the day. I also updated my Pico-8 quilt program, encoding a number of new quilt patterns to the dataset.

<iframe loading="lazy" src="https://www.lexaloffle.com/bbs/widget.php?pid=makeaquilt" allowfullscreen width="621" height="513" style="border:none; overflow:hidden"></iframe>

I'm also uploading one of the photo grids generated using my software and quilt pattern data. This piece is currently work in progress. This is a screenshot from a generated animation.

![drunkard's path photo grid screenshot]({{"/images/log/drunkardspath-grid.jpg" | absolute_url}} "a drunkard's path grid arrangement of images in a quilt-like pattern")  

In the evening I updated the Faircamp site I built to host my music and added the Flux 1 track mastered by bad diode. I'm pretty happy with how the music came out. I guess I'm soft launching the site and music now by linking to the site [ExquisiteCorp.institute](https://exquisitecorp.institute).

## 2025-06-08

![Pico-8 quilt]({{"/images/log/pico8quilt.gif" | absolute_url}})  

Today was the parade of the trains on the old BMT (present day Q line) of the subway. I went with Dan, L and their kids to ride subway trains from 1904, 1914 and 1960s. Incredible. In the evening I submitted and had accepted a pull request adding [build instructions](https://codeberg.org/simonrepp/faircamp/src/branch/main/BUILD.md#void-linux) for installing Faircamp on Void Linux. I worked on a new program to generate quilts using my quilt dataset I created previously for the photo grid and quilt poems projects from the past year. The program still has a bug I have to chase down, and the colors are a bit garish due to the constraints of Pico-8. I also added some patterning that vaguely resembles stitching but I may want to try some other variations, and potentially also consider working with the PAL mode of Pico-8 to see if it unlocks any better color options. I started writing up a big overview of the quilts I encoded as data and how I work with them to submit to a conference in England.

## 2025-06-07

I worked on some music, then contacted a Merveilles friend about mastering. Then I set up rust and cargo, downloaded [faircamp](https://simonrepp.com/faircamp/) and built a minimal static site for my music. I attended the NEW INC Demo 2025 and caught up with many friends. A huge group of us went out to dinner for Banh Mi. Wendy thought she had only just met me Wednesday but realized we've met long before. After dinner we went to the Demo party - dark club experience with hanging plants on the 5th floor of a skyscraper. Cyberpunk. Before bed I got back to work on the faircamp site - theming and editing and rebuilding. I also edited photos for potential use on the site.

## 2025-06-05

In the morning I met with Caleb and we chatted about our projects. Caleb is creating a number of personal and artist websites right now and we talked about static site generators, and about updating our Jekyll site for [Artists and Hackers](https://artistsandhackers.org). In one project he's working with someone with limited technical knowledge beyond HTML/CSS so a static site seems beyond their ability and they want to use Neocities. I suggested a Kenneth Goldsmith/UbuWeb-like approach. In [Duchamp Is My Lawyer](https://cup.columbia.edu/book/duchamp-is-my-lawyer/9780231186957/) (highly recommended), he talks about his web dev knowledge despite running [UbuWeb](https://ubuweb.com/) for almost 30 years. He mostly uses html with some minimal CSS and basically any time he needs to make a new page he copies an artwork/film/video/song page and pastes or writes in the new work's title and description and uploads the media and links to it. Caleb seemed convinced that would work for the project! Great.

Afterwards I headed to a performance rehearsal with Jemila at Chez Bushwick. My first time there. A really nice and affordable, large room for dance or performance, in a warehouse in East Williamsburg. Jemila was costumed and we did a run through of the score. Afterwards we spent some time researching wireless mic and transmitter/receiver options since Jemila will be doing vocals during the performance that I'll be live processing through the synth. We settled on a fairly straightforward Shure system with an earset mic. Mic → transmitter pack → receiver → Mutable Instruments Ears. I may need a mic-preamplifier too. In the evening I had a studio visit with Dan L., checking out some of his work, which uses and builds upon his [Community Game Development Toolkit](https://danielp73.github.io/Community-Game-Development-Toolkit/). His current project combines photographs with 2d images, and we talked about billboarding effects, and looked at various other artists that combine *handmade* items from the world in this DIY aesthetic. More than a coincidence that we both work in this way, and both love games but have little patience for many 3d games. Later I spent time editing my audio recordings from synth recorded earlier in the week. Oh, and I purchased [Reaper](https://www.reaper.fm/), as it felt like I've evaluated it, I really like it, and now it's time to buy it.

## 2025-06-03

Today I worked on music at the music studio at Flux Factory. I did some sound tests with Jemila for our upcoming performance at the end of the month. I recorded our rehearsal and afterward I recorded for another thirty minutes. I'm really pleased with my sound lately and want to put more of my music online. I planned to do some studio edits at home on Reaper DAW but needed a bit more knowledge to use all of the features I needed so I watched tutorials on envelope automation in Reaper. I also have been under-using the Endorphines Golden Master on my modular, an end of chain module like a channel strip (EQ, compression, limiter, sidechain). I need to do some more tests but I am thinking I may want to do my end-of-chain mastering 'in the box' there, and just use Reaper for studio edits like moving around sections, fades and the like. I could also add in my microcassette or my 4track into the chain for some extra warmth.

## 2025-06-02

![Riso cover test]({{"/images/log/riso.webp" | absolute_url}})  

I created a short workshop [Intro to Making Games (with Pico-8)](https://leetusman.com/notes/programming/pico8/) that I taught today to a class of rising sophomores at my school. Afterward I worked with the risograph printer in our Media Art Lab, trying to mock up a zine of my generative quilt poems. Although I like the image I wasn't super satisfied with the cover print. The default paper stock didn't seem to help the print to really pop. I also think that rather than overlay text I should create a duotone to get that textured riso print imperfections. I'll have to do more tests. It might be that a different font and size could help resolve it.

## 2025-05-30

I spent the day working with my parents scanning in old family photographs from the early 1900s up to the 1990s. Several online friends recommended the Epson V600, so we purchased a newly refurbished one. It comes with a CDrom of its firmware and scanner software. I see that imagescan v3 for Epson is available in the Void package repos, but my parents have a Mac. I looked on the epson.com site but couldn't find the software for download, but when checking epson.ca (the Canadian site), bingo. I downloaded and updated their firmware and installed Epson Scan 2 on their macbook. The software worked well. It allows you to place up to 5 or 6 photos on the scanner bed and the software individually separates them out to separate image files and allows you to quickly rotate if needed before doing the final scan. I also purchased a lens cleaner, dust blower and microfiber cloth for a couple bucks at the nearby Microcenter and used these periodically to clean the scan bed. We scanned a couple hundred photos and put them in organized directories. We were able to scan almost everything. Next I'll purchase some archival boxes and paper to send to my parents to rewrap their photos and protect them. Some of these images might find their way to art projects but mostly it's just another way to 'preserve' and share these photos to other family members.

## 2025-05-29

I spent part of the day exporting my remaining Glitch.com project pages since they've notified us they're shutting down hosting within the next 6 weeks. A Glitch employee built a python exporting script. I had a few errors and they kindly offered a patch. So I was able to export about 237 of my 251 repos. The exported projects don't rewrite Glitch's image CDN links so I'll need to write a regex to change the CDN path to *glitch-assets/imagename.png* or manually check individual project sites and update.

## 2025-05-28

I exported the [Open Source Tools for Artists](https://leetusman.com/open-source-tools-for-artists/) from Glitch.com (shutting down in a month!) and transferred it to GitHub hosting. This was fairly straightforward as a static site save for Glitch's convoluted image CDN process meant I had to manually export the image files one by one. I also built a [project page](https://leetusman.com/projects/open-source-artists/) for my website portfolio.

## 2025-05-22

I read Mozilla's announcement today they are winding down Pocket, which I've used off and on since 2016 as a read-it-later article service. It was especially convenient on my phone on the subway, or to read on my Kobo e-ink reader since it was integrated. I've already created [Bookmobile](https://tildegit.org/exquisitecorp/bookmobile/) in the past, and today with some help from the internet I added on an additional script that can bulk download articles from one's exported Pocket list of articles. Thanks to Darius for a simple parsing suggestion. RIP Pocket. [Full writeup](https://leetusman.com/nosebook/rip-pocket) on the blog.

## 2025-05-21

![Lil Dungeon]({{"/images/log/lildungeon.webp" | absolute_url}})  

Thanks again to @pancelor for their comment on [lil dungeon](https://itch.io/jam/tweettweetjam-10/rate/3557507) I was able to get the code down to 439 characters, though with the spawning error still present. When a new level is spawned the monsters get to move once before the player, which means a player could die when a new level is spawned. I tried some simple things to debug but struggled a bit with the obfuscated code and GOTOs to get a fully working system in minimal code. Will have to revisit another time. But still, I'm happy with where I've gotten:

```lua
r,x,y,f=rnd,3,3,1::i::e={}a=r(9)\1b=r(8)\1for i=1,5do repeat g=r(8)\1v=r(8)\1until g-x|v-y!=0e[i]={x=g,y=v}end::m::d=16for y=0,114,d do for x=0,114,d do
fillp(r(♥))rectfill(x,y,x+d,y+d,2)end end
?"▒",a*d+4,b*d+5,9
?"🐱",x*d+4,y*d+5
?f,2,2,6
for j in all(e)do 
z=r(4)\1/4j.x+=cos(z)j.y+=sin(z)?"😐",j.x*d+4,j.y*d+5,8
if(j.x==x and j.y==y)stop()
if(x==a and y==b)f+=1goto i
end 
repeat flip()v=btnp()until v>0
x+=v\2%2-v%2y+=v\8%2-v\4%2goto m
```

This reminds me: maybe I should have a type-in games jam in Pico-8 and p5.js?

## 2025-05-20

Since my last log entry I've been somewhat busy. At school I hosted an algorave with my students in Drawing, Moving and Seeing with Code. It went well. I opened the show and made interstitial music between the acts. We finished the semester and I'm now working on the podcast, practicing for a performance on modular synth next month, and prepping for sabbatical. I delved a bit into working in Reaper DAW on audio production for the first time. I like it. I'm just making a rough audio mix from a practice session that will lead up to my performance next month. I want to put more rough mixes, one-offs, performance recordings online. To that end, I purchase a [domain](https://exquisitecorp.institute/) and will start building out site content there.

I participated in [TweetTweetJam 10](https://itch.io/jam/tweettweetjam-10), where the goal is to produce a game in 500 characters or less. I created a dungeon crawler-esque chaser game [Lil Dungeon](https://itch.io/jam/tweettweetjam-10/rate/3557507). I created a first version, then with some online comments that helped me reduce the code, I later reduced the size on further iterations. As of tonight I still feel like there's at least one more version I'll produce to fix the monster spawning code.

In any case, it was fun making this tiny game in Pico-8, and especially gratifying that it's compelling enough not just for me but a raft of people that have contacted me or commented on the game to let me know they are playing it.

## 2025-04-06

Head down on school work the past few weeks, and had a week of illness with fever so little work then. Visited MOMA, Brooklyn Historical Society, and lots of bike riding as the spring weather improves lately.

I worked on a small [Chezz simulator](https://notapipe.itch.io/chezz-simulator) game for the Merveilles [Flickjam](https://itch.io/jam/flickjam-2025/entries) 2025.

![Chezz Simulator screenshot]({{"/images/log/chezz.png" | absolute_url}})  

## 2025-03-22

Despite the annoyance of losing some work (see previous post), it wasn't so bad to recreate what I had lost, and then build some more. I put back in almost everything. At this point, it's been a week since the workshop and I've posted the results, my workshop, games and programs [in a post about BASIC Games](https://leetusman.com/nosebook/basic-games) up on the blog. I just wanted to mention one minor drawback of using Yabasic: I haven't found a working online Yabasic compiler that consistently runs the games correctly (specifically inkey$), so it means the games will have to be run and compiled on the actual computer.

Now I'm prepping for my performance Sunday March 23 at The Living Gallery in Brooklyn.

## 2025-03-13

First the first time in years I lost some work! I accidentally overwrote the Cyberhoss game file and since I hadn't pushed it to GitHub or backed up in a couple days I lost the last few days of changes, including that previously mentioned AI player. Ugh. I'll try to recreate later? In the meantime, I wasn't feeling like going back and trying to redo it. I made a different game, based on Dope Wars/Star Trader/Drug Wars that I called Catanite. It was meant to be a minimal buying/selling market game, where you buy / sell resources from Settlers of Catan but my 'minimal' version took me a couple hours and is 250 lines of code, so not as minimal perhaps as I would have hoped. But I did try to code it with very basic programming skills, for example I didn't use arrays (dim in Yabasic) and only used global vars.

## 2025-03-10

More work on Cyberhoss. I've added in an enemy AI as well as some mechanics to balance the game better. Basically, the top hoss odds are always 1X. Meddling with any hoss affects the probability that it will stumble during a race, in proportion to the strength of meddling. I'm not sure if I should build in a mechanic where meddling could potentially get the player caught. I think I may want to add a leaderboard later as well. But so far the game is now playable and fun. It's in a good state and I'd be happy to present this, which I will do after the upcoming Electronic Faire conference I'm presenting at this coming Friday.

![Cyberhoss AI]({{"/images/log/cyberhoss-ai.webp" | absolute_url}})  

## 2025-03-09

Some more work today on the Cyberhoss game. I have a working demo for one player. I think I want to add in some AI players as well, then run some playtesting with other players.

![Cyberhoss win]({{"/images/log/cyberhoss-win.png" | absolute_url}})  

## 2025-03-08

The [upcoming workshop](https://charlesstudy.temple.edu/event/14200746) I'm teaching at the [Electronics Faire](https://sites.temple.edu/efaire/) at Temple University's Charles Libary is a week away. I began work on another game, a clone or demake of the [Quibble Race](https://ufo50.miraheze.org/wiki/Quibble_Race) game from UFO 50. I think I've made a pretty good working version. Just need some tweaks to wrap up and I think it's already pretty fun. I'm thinking it would be useful to make one more really simple game demo in prep for the workshop, something that absolute beginners can build off of. Once the workshop occurs I'll make my game source code available online.

![Cyberhoss]({{"/images/log/cyberhoss.webp" | absolute_url}})  

## 2025-02-28

For the Hyphenated project I ran a test with the [p5.glitch library](https://github.com/ffd8/p5.glitch), seeing if I could put it to use glitching out the image textures on my character's faces. I made a simple [proof of concept](https://editor.p5js.org/2sman/sketches/73LUdJxaA) 3d ellipsoid blob but it kept crashing for me. I opened an issue to ask about performance savings in webgl and based on the answer there decided to try in Chrome, where it didn't crash for me in laptop but it still crashed on phone. Based on this, I think I'll probably proceed without the library and instead manually switch out glitch textures that I build up as image file textures.

## 2025-02-24

I tried out the [Openshot](https://www.openshot.org/) open source video editor to make an excerpt from one of my fall performances and [uploaded](https://youtu.be/QRva9XkAZN4) it to YouTube.

<iframe loading="lazy" width="560" height="315" src="https://www.youtube.com/embed/QRva9XkAZN4?si=sozIDLTA9wsaGI9i" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

This is from a performance at Flux Factory on Governor's Island in September for the Emergent Behavior performance, accompanying the exhibition [Spiritual Machines](https://spiritualmachines.neocities.org/).

## 2025-02-23

Today I finished writing Gobi in Yabasic, to be used in the [upcoming workshop](https://charlesstudy.temple.edu/event/14200746) I'm teaching at the [Electronics Faire](https://sites.temple.edu/efaire/) at Temple University's Charles Libary March 14. It's an Oregon Trail-like adventure game, and I've previously [published a web version](https://notapipe.itch.io/gobi) that I wrote for the web, with photographs for the graphics. It helped to look up my previous algorithms, like how much food is consumed per turn in the desert, how much resting improves the camel health, water and food replenished at an oasis, etc, but I did make some tweaks. I enjoyed the process of writing it in BASIC. 

![Gobi text adventure game]({{"/images/log/gobi.jpg" | absolute_url}})  
*Gobi text adventure game in Yabasic, showing one of many ways to die. This is running in CoolRetroTerm terminal emulator.*

One thing that made this easier than The Oregon Trail that I was working on previously was that I was...using subroutines instead of GOTO statements. This makes it so much easier to get to the right section to fix things. In the updated [Basic Computer Games](https://github.com/coding-horror/basic-computer-games?tab=readme-ov-file#project-goals) repo where participants port the old games to *modern* conventions one of the guidelines is:

> Please DO update for modern coding conventions. Support uppercase and lowercase. Use structured programming. Use subroutines. Try to be an example of good, modern coding practices!

Going back to the original OREGON has been difficult because I have to figure out the control flow. Hamurabi was short enough and I was lucky enough that keeping the GOTO statements in *just worked.* But Oregon's increased complexity means I still have to put more work into it.

## 2025-02-09

Today I worked on the version of the game [The Oregon Trail](https://github.com/clintmoyer/oregon-trail/blob/master/oregon.bas) from 1978. It's a trip to work with code written years before I was born. I made some basic (sorry) changes to get it to run in the modern [Yabasic](http://2484.de/yabasic/), which is a maintained free and open source BASIC interpreter that is at least 25 years old, and runs on Unix-like systems and Windows. First I convert rnd() to ran() (could have just added a subroutine call, but find/replace was just as easy). Then I add in goto and endifs explicitly since that's required in Yabasic. Last I convert semicolons to commas. And with mostly just that, The Oregon Trail runs. 

Then I notice the passing strangers in the game never attack, so there's possibly some work to do there. I also try to "hunt" and the program crashes. I decide to tackle hunting, and through that, I went on a deep dive. The 1978 program calls CLK(0) probably to get the time. I check the original 1980 Microsoft BASIC reference manuals but can't find CLK() listed. This must be a different BASIC? But I thought it was MS BASIC? In any case, there are LOTS of code comments in the original code, and despite the much-maligned GOTOs, the code is not bad to follow. So I isolate out the HUNT code into a separate program to try to debug. First I see that a player self-selects their skill level at hunting. Then I realize there is an array of words ("BLAM","POW", etc) and a prompt that asks the player to type one of these selected randomly, by a certain time. With that, I devise my own hunt program. Two hours later I got a fully functioning hunt program and with an added minor improvement that I check the user typed the word correctly, which was not included in the original as far as I can tell. But at the cost that my version takes many more lines of code. I have much more detailed info on this and source code on my [blog](https://leetusman.com/nosebook/oregon-comments). 

## 2025-02-08

I did some work to prepare for my workshop for LOW TECH at Temple University next month. I started by porting the Hamurabi game to Yabasic, which I had saved in a [GitHub repo of BASIC games](https://github.com/lee2sman/BasicGames/) over a decade ago! Porting was straightforward and I wrote some notes on my process. I didn't try to translate GOTOs to subprogram (functions) for example. Mostly I needed to alter conditionals to explicitly have *GOTO* statements and end with *endif*. I also switched out RND() for RAN() and formatted text. It worked! Incredible. I'm still really bad at the game. And studying the code doesn't mean I've learned how to get better. The code is from 1978, and the game is even older, so it's really cool to be working with the same code from almost 50 years ago. I wrote up my process and some links to learn more to include in my workshop materials. Next I came across [The Oregon Trail](https://github.com/clintmoyer/oregon-trail) source code and took a look. It contains both the original code as well as some other refactors. With some of my own refactoring for Yabasic I got the main functionality working except for hunting, and some other things (bandits never seemed to attack). It's been fun working on this so far. I haven't placed any of the code or notes online yet but will do so when I get farther along.

## 2025-02-07

Added the [pages](https://leetusman.com/pages/) page to my website, which links to lots of things that were previously harder to find, such as tutorials, my links page, this log, and my more public software projects and class websites. I also added a direct link in the navbar, but wasn't sure at first what to call it. I ended up going with *+*, implying, click here on the plus sign to see more. Hopefully that works. I did some css cleanup on the jekyll blog and cleaned up the links page a bit, though I hope to grow it further.

## 2025-02-06

I updated my Pomodoro Timer for Pico-8. I tweaked the UI and added the ability to change timer length. For Pico-8 owners you can find it in *splore*, or anyone can run it via the [embedded web player](https://www.lexaloffle.com/bbs/?tid=144025). It should also be easy to get it working on Picotron.

![Short looping animation gif of Pomodoro Timer for Pico-8](https://www.lexaloffle.com/media/51769/5_pomodoro_0.gif)  

I had a proposal accepted to the low-tech electronics faire conference in March. I'm going to teach a workshop in making oldschool video games using BASIC. Specifically, I proposed to teach a video game workshop with [Yabasic](https://2484.de/yabasic/), since it works on both old and new computers, and has some modern programming conveniences (subroutines, graphics commands). Inspired by ideas of permacomputation, minimalism in digital humanities, retro-computing, and *platform studies*, I think BASIC will allow us to explore these concepts in a hands-on, engaging way. I started by looking for the source code for Hamurabi, Star Trader, Drug Wars and Lemonade Stand. There's also my game [Gobi](https://notapipe.itch.io/gobi) (an Oregon Trail-like), not to mention modern economic sims like M.U.L.E., Reigns, Democratic Socialism Simulator, and many others. I want to create some starter code that folks can use in a workshop. To practice with Yabasic I made a simple version of Twenty-one, Pig dice game (I previously coded one in Tiny Basic), a basic Hello World window, and a random dice roller. 

## 2025-02-03

Minor fixes to [Daily quilt poem](https://leetusman.com/everyday/293/), separating out the html, css and lua script to separate files. I also improved the css so it looks better on mobile. One fun note: I am using the *noscript* tag, used to convey a message to a visitor to a site that they are unable to see the full working site without javascript. In what may be a first, I let the reader know the site requires javascript to render the Lua script, or alternately, they can read quilt poems as a book.

![noscript message on Daily quilt poem]({{"/images/log/noscript.png" | absolute_url}})  
*Message to users not running Javascript in their browser. I'm testing this on the [Dillo browser](https://dillo-browser.github.io/25-years/index.html), one of my favorite minimalist browsers, and also no-Javascript.*  

## 2025-02-02

I cleaned up organization and published some of the demo projects to my [everyday](https://leetusman.com/everyday) mini-site, which is really a back-of-house place for me to do experiments, daily coding sketches and the like. I added some projects testing an experimental [pseudo-radio player](https://leetusman.com/everyday/291/) for a residency this summer, a tribute to the earliest incarnation's of Harold Cohen's self-drawing AARON program that I viewed at the exhibit at the Whitney last year, the [LoremSoft](https://leetusman.com/everyday/294/) generative lorem ipsum shareware page. 

I found the remnants of an earlier test I had tried in using [Fengari library](https://github.com/fengari-lua/fengari-web) to run Lua code in a website's frontend code (implemented in Javascript). I was on an Amtrak train back to NYC and started by writing a minimal demo example to interact with the DOM.

```
<!-- minimal example using Lua to control the DOM -->
<body>
<div id="demo">
  Starting text
</div>
<script src="fengari-web.js" type="text/javascript" async></script>
<script type="application/lua" async>

	local js = require "js"
	local window = js.global
	local document = window.document
	demo=document:getElementById("demo")
	demo.innerText="I've changed it!"
</script>
</body>
```

Next step: I wanted to build a quilt-poem-a-day generator as a prototype. I've not exhausted my ideas on the quilt-poems yet evidently! I adapted my code from my previous Lua-based quilt poems generator, and SUCCESS, it worked! I really enjoyed using Lua in the browser. Next steps were to add some minimal CSS, import a wordlist, change to monospace font, keep spaces because javascript will try to strip them out, implement daily seeding. All that I accomplished with another hour of work, so this was a pretty rapid project. I added in a single list of minimal words to start and got a smolweb style theme going with shades of blue. I'm not sure if I'll keep adding to this daily quilt poem project here or leave it as is for now, but I [published](https://leetusman.com/everyday/293/) this version in the browser within my everyday daily code sketches section of my website, so you can return and visit every day if you like.

![Daily Quilt Poem 2025-02-03]({{"/images/log/daily-quilt-poem.png" | absolute_url}})  
*The inaugural [daily quilt poem](https://leetusman.com/everyday/293/).*

## 2025-02-01

Had an idea to make the quilt poems even smaller. I thought it would be complicated but the implementation was trivial. Rather than a single variable to hold the max width of words in a quilt I have a table (array) of 8 values: one for each column. The previous time I cycled through each individual word checking for its width, so now I compare each word's width to the current max width for its column and simply replace it if it's longer. These 8 max column width values are then used to pad out with blank space when writing a quilt poem as output. So this means that each column could be a different width rather than all standardized. Visually, I think it looks better, and it will better fit when I try to do printing for a chapbook.

So next I worked on mocking up a chapbook. I asked for some suggestions on fedi and did some searching of my own. I ended up generating a lot of quilt poems, then selecting favorites and adding them to a document in LibreOffice. I copied my previous NaNoGenMo layout and added in a colophon page, the code and quilt library before the selected poems. I found [Zine Arranger](https://nashhigh.itch.io/zinearranger), a really wonderful web-based layout tool that resizes a source PDF to new dimensions, and used it to create a half fold zine. I also selected a public domain image of an old quilt from the 1800s to be the cover image. I printed off a sample at home and it looks good. Next time will be to print an edition, bind them (I have my long-arm zine stapler), and then distribute. Will try to do it as a riso zine.

Found this online [riso print simulator with ink shift](https://risottostudio.com/pages/print-simulator-ink-shift) tool (reminds me of the [Experimental Archive Space](https://www.experimentalarchive.space/) zine maker that Caleb and I designed - maybe same or similar library under the hood?). Mocked up cover and a sheet.

![Mockup of a riso-printed cover]({{"/images/log/riso-cover-mock.webp" | absolute_url}})  

![Mockup of a riso-printed sheet page]({{"/images/log/quiltpoems-riso-mock.webp" | absolute_url}})  

## 2025-01-31

Updated the [quiltpoems](https://github.com/lee2sman/generative-quilt-poems) algorithm to make better visual output. The previous algorithm I wrote scans through every *possible* word "patch" selected for a quilt and finds the maximum word length. Now, I've changed it to only scan through the *actual* used words in each quilt. This theoretically means a performance drop (e.g. "more expensive") since I'm checking 64 times for each quilt instead of the previous 8 times (so 8 times slower) but in practical purposes the total rendering out of 700 visual quilt poems was still less than a second, and that's more than fine. The point of this change was so the columns of a quilt would get smaller, particularly for Amish bars-style quilts. I thought about whether I wanted to change column size for any column with only shorter words in it (such as happens in a Cross Bars quilt) but decided to keep columns consistent for now. The change I've made improves the visual quality on screen and should also make it easier to include more quilts at larger text size in a half-fold printed chapbook/zine, which is one of the things I'd like to do next with this project.

Two examples from today:

```
Mess Juice Big Quarters Quilt 

 mess  mess juice juice  mess  mess juice juice 
 mess  mess juice juice  mess  mess juice juice 
juice juice  mess  mess juice juice  mess  mess 
juice juice  mess  mess juice juice  mess  mess 
 mess  mess juice juice  mess  mess juice juice 
 mess  mess juice juice  mess  mess juice juice 
juice juice  mess  mess juice juice  mess  mess 
juice juice  mess  mess juice juice  mess  mess 
```

And another, as a pic:

![Lobby Leery Drunkard's Path Quilt]({{"/images/log/lobby-leery.png" | absolute_url}})  

## 2025-01-24

Updated documentation for [panblog](https://tildegit.org/exquisitecorp/panblog).

[Bookmobile](https://tildegit.org/exquisitecorp/bookmobile) is a command line program for saving articles from the internet, that I originally wrote four years ago, as an alternative to Pocket or Wallabag or *Save as...*. Bookmobile downloads articles, scrape off the ads, sidebars, navigation bars, and any other extraneous junk. Then it saves the article as an epub for ebook readers, or as plain cleaned up html, or a new html file with a CSS theme, or just as plain markdown text. Tonight I worked on the backend of the program, removing the npm/node.js dependency and replacing it with rdrview. While many folks do use node.js/npm, I certainly don't want to require it, and rdrview is a C program with equivalent functionality. I also cleaned up some of the bookmobile code with proper pandoc titling, the filenaming system, and updated the README documentation. 

## 2025-01-21

Procrastinated on some school prep by creating my own [Lorem Ipsum](https://leetusman.com/lorem/) "shareware description" generator. Then procrastinated even further by writing out a [Website Tracery tutorial](https://leetusman.com/nosebook/tracery) since I couldn't find any basic tutorials  on how to integrate Tracery into a website and got stymied until I figured out it required jquery as a dependency! Now I've come full circle, and the tutorial will be useful in my classes! :)

## 2025-01-18

Published initial version of my class website for [Creating User Interfaces](https://leetusman.com/cui_spring2025/), built with my panblog static site builder. I came across the [Reasonable Colors](https://www.reasonable.work/colors/) system for creating accessible color palletes and tried it for the first time to ensure I had met minimum color contrast ratios.

I tried out the latest v1.2 version of [Lichen-Markdown](https://codeberg.org/ukrudt.net/lichen-markdown) by @abekonge, @soapdog, and @notplants, a fork of the original Lichen by @sensorstation. I had previously suggested they build in locally-running php-only support, and tried out this new feature. It's a big improvement since you can then just publish static pages afterwards. I sent some suggestions on additional beginner-friendly improvements: wysywig buttons for adding the main markdown things (headings, links, code, images), and a suggested fix for adding image titles with spaces in the name.

## 2025-01-17

Added a mini fish script to complement adding simple entries directly to [CAROUSEL](https://partytimehexcellent.itch.io/carousel) (by Rachel Simone Weil) notetaking program without having to launch DOSBOX.

```fish
#!/usr/bin/env fish
#place in /usr/local/bin

set filename (date +%Y%m%d).MD
nvim ~/dosprogs/CAROUSEL/ENTRIES/JOURNAL/$filename
```

The site I built for Sara and Michael's exhibit is [online now](https://isthereanaftertasteoflifeinthesegraves.com/). Its full title is *Is there an after-taste of life in these graves? And in the flowers’ mouths do bees find the hint of a word refusing speech? O flowers, prisoners of our instincts toward happiness, do you return to us with our dead in your veins? Flowers, how can you escape our grip? How can you not be our flowers? Does the rose really use all its petals to fly away from us? Does it want to be only a rose, nothing but a rose? No one’s sleep beneath so many eyelids?*


![Screenshot of the Is There an Aftertaste of Life... 24 hour animation website at 14:15:32]({{"/images/log/flower-clock.jpg" | absolute_url}})  

The site works like a 24 hour film. I programmed it to run like an extremely slow flipbook animation. Here's a screenshot of the site at the moment about halfway through the minute at 2:13pm. Due to the fires in LA the exhibit opening was postponed and now is going to open this coming saturday at Timeshare gallery.

## 2025-01-16

Published online the first pages of the Drawing, Moving and Seeing with Code [class site](https://leetusman.com/dmsc_spring2025/), built with my [Panblog](https://tildegit.org/exquisitecorp/panblog) static site generator that I created in December. It's really easy to use, and to publish with GitHub pages from a docs directory is simple. I also programmed a little fun wandering bee for the landing page using the DOM function calls (formerly p5dom) in not many lines of p5.js code, using perlin noise. I tested the site on Firefox, Falkon, Dillo, Netsurf, and w3m. 

![Drawing, Moving and Seeing with Code screenshot WIP]({{"/images/log/dmsc.jpg" | absolute_url}})  
*Screenshot of initial build of Drawing, Moving and Seeing with Code website. This is a still, the bee is animated through p5.js.*

Last month I built a web-based artwork in the form of a 24-hour movie/animation presented on a custom website. This was work-for-hire for artist friends as part of an exhibit of their work opening at a gallery in LA this month. Today it was deployed and I tested on several browsers and phone.

## 2025-01-15

I'm back in NYC. The past few days I did some course prep for my course Drawing, Moving and Seeing with Code. I'm excited for the class. On my laptop I installed [Moby](https://www.moby-thesaurus.org/) open source thesaurus and created a simple command line function alias.

## 2025-01-12

Yesterday Yuehao and I visited MOLAA the Museum of Latin American Art and saw [ARTEÔNICA: Art, Science, and Technology in Latin America Today](https://molaa.org/2024-arteonica), which I had been recommended to see by Katherine Moriwaki and Jonah Brucker-Cohen only last week. I'm so thankful for the recommendation as this was an incredible survey exhibition of work from decades past to today. This is a well-curated exhibition, directed by Gabriala Urtiaga. I loved many of the works and took lots of photos and notes. I'm going to include teaching about these artists in my Drawing, Moving and Seeing with Code course next semester.

I spent time researching a number of the artists from the show. [Francesco Mariotti](https://www.mariotti.ch/en) has a great website documenting his portfolio of works over the years since 1964! I downloaded photos and a PDF from his website on [Chullachaqui](https://www.mariotti.ch/en/bibliography/1984/chullachaqui-5/) Intelligencia Artifical, a series of "AI" projects influenced by Tristan Tzara's dada experiments to modern software arts. He worked with programmers who wrote software in BASIC on the Commodore64 to produce audio and text animals for performances and interactive installations over many years. There was an interview in the PDF and [I used Google Translate to translate to English](https://archive.org/details/inteligencia-artificial-chullachaqui). 

I am still in LA. Two flights on two separate days already cancelled on me! Hoping I can fly home tonight.

## 2025-01-09

Studio visit with Yuehao Jiang and Matt Doyle. We showed each other our recent projects. Yuehao gave some great feedback on my interview art piece currently titled *Hyphenated*. One suggestion was to simplify the background to make the speakers the focus, and to add subtitles. I tried out a 'basic primitives' version and a wilder one in my typical style. Still need to add the subtitles and some other improvements when I'm back in NYC.

![two basic 3d model heads made out of primitive shapes are facing each other. Their skin and feature textures are glitchy drawings and the background is also a big glitch image of many colors]({{"/images/log/heads-wild.jpg" | absolute_url}})

## 2025-01-08

Added a page on Lua to my [Programming Notes](https://leetusman.com/notes/programming/) page. I also started working on building a basic theme template system for the note pages.

I continued work on my Forth-like language.

## 2025-01-05

I'm kicking off this tinylog today. I'm not 100% sure I'll stick with it, but I enjoyed participating in the [December Adventure](https://leetusman.com/december-adventure-2024/) last month and thought I should have a spot to plop down further thoughts as I build projects or do research or what-have-you. I think anything that isn't quite a blog post or a project page could go here.

The past couple days I've been reviewing NTTP's tutorial [More About Tiny Scripting Languages](https://notimetoplay.org/engines/more-scripting.html) and trying to wade into continuing work on my 3th (Forth language). I am having trouble implementing nesting and delimiters.

I went back into the ExquisiteCorp site I prototyped for my music website, but I'm still not sure what domain to register for it and whether the graphics I mocked up really fit with the kind of music I'm making.

![mockup of ExquisiteCorp website? - phone size screenshot of a website with title exquisitecorp followed by a 2column grid of 'fried' images]({{"/images/excorp-mockup.jpg" | absolute_url}})

Hmmm. Not sure that works. In any case, I've been recording music lately and need a place to plop it!

