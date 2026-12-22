# Episode 9

## Cold Open

On this week’s show, we’re going to talk about getting Just the Links, ma’am, LG’s ill-advised AI monitor stunt for CES, some more core tech moving to Home Assistant, Apple delaying the two creepiest features of this year’s Apple Watch, and a really nice emoji picker for Noctalia. It’s time to Take Control of Your Tech

## Intro

Theater season has concluded and I’ve got my weekends and evenings back, for a while at least. I love the “figure it out” nature of the theater, especially smaller community theaters. My wife and I helped throughout the runs, but I was really blown away by the whole community working together to strike the show after the last production. There’s very much an ethos of “Well, whether it was supposed to work this way or not, this is how we’re doing it” that I love and feels very in line with what I’m doing here. 

The one challenge that they’re facing is with audio. The school doesn’t currently own mics for any of their venues, which is tough for the kids, especially as they’re starting out. Before the next show season in the spring, I’ve offered to put together some recommendations for some audio upgrades that we could pull together to help with audio. I’m wondering if the rise of cheap-ish influencer mics (like the digital/USB DJI and Rode packs I’ve used before) gives a less expensive, more off-the-shelf solution for stage mics than were previously available.  

The other big project for the holiday break is to do some spring cleaning and completely tear down and rebuild my desk setup. I’ve got years of tech debt in the form of routed wires and hanging stuff from my desk, and I want to get everything off the floor. I’ll report back on how it goes, and maybe even take some pictures if it isn’t too embarassing. 

## News

- [EFF releases Just the Links browser extension](https://www.eff.org/pages/just-links) which gets rid of all the extra crap from Google and Bing
    - Chrome and Firefox, also Android Firefox. iOS Safari
- [LG AI sidekick for monitors](https://arstechnica.com/gadgets/2026/12/lg-announces-ai-sidekick-software-for-its-2027-monitors/) - AI by Me - SirCadian
    - ChatGPT or Gemini - uses the sidebar of an ultrawide to shrink a game to 16:9 and lets you scan the screen.
    - Seems to be tied to system software, if you don’t install it you’ll be OK, it seems like
    - Also seems like CES BS. Long history of garbage software tied to accessories that don’t require software
- [WLED donated to Home Assistant](https://www.openhomefoundation.org/blog/securing-a-bright-future-for-wled/) - Zander
    - Christian Schwinne built it to control LED strips from his phone. It’s become a universal toolkit for controlling RGB LEDs
        - Now he’s donated it to the Open Home Alliance and will work on it full time there.
    - ESP32 and ESP8266
    - Paulus link
- [Apple also delayed the always listening feature of the Apple Watch 12](https://www.404media.co/impact-apple-delays-ai-always-listening-features/) (404 Media)
    - Live Rewind (double tap the crown and it recaps the last 15 seconds of what you heard) and Siri Recap (transcribes your conversations using AI)
    - People reacted poorly to the 404 Media story about using this in a coffee shop. in addition to the reporters conversations, it picked up a bunch of conversations with people around them that they weren’t a part of 🤮
        - This is literally a thing that happens to us constantly, but no one really wants a technological solution to this problem.
        - Losing the thread of a conversation and having to retrace it or recreate the thought process that got you there and sometimes not being able to do that is part of being human.
    - They’re still in the developer and public betas though
- [Apple is tagging AI-edited photos with the SynthID watermark](https://www.engadget.com/2345278/why-ios-27-hides-invisible-watermark-ai-photos/)
    - iOS 27.2  - if you use Clean -up, extend, spatial reframing, image playground or image wand
- [Meta is now doing the thing with Muse that people have always accused it of doing with their phones](https://www.axios.com/2026/12/19/meta-muse-ai-ad-targeting-privacy)
    - They’re using conversations you have with the AI to target ads to you.
    - (Ina Fried - Axios)

## Linux Journey

- The OBS problem.
    - found the solve for OBS
        - I ended up finding out that the problem was that OBS was hitting Umbriel with 145 hotkeys requests at once, which was causing a problem in Umbriel. I vibecoded an OBS pluigin that setup an allowlist of hotkeys, so it wouldn’t hit them all at once, which fixed that problem but uncovered another.
        - The next problem was that the Opendeck software isn’t great at emulating keypresses. So I found another another solution
            - obs-cmd - triggers OBS events (including plugin events) from a script.
            - Now I have hotkeys on the stream deck for each section in the show.
            - obs-infowriter dumps an EDL file, which essentially pre-cuts the whole show for me and lets me easily mark edits and stuff.
    - This is a huge QOL upgrade
- Laptop transition is done. Everything’s running Umbriel, noctalia-greeter, and a handful of dotfiles are synced over using chezmoi (fish, niri, umbriel, noctalia right now)
    - biometric login works on both machines
    - I need to figure out how to skip the machine specific files in favor of local ones for thinks like my monitors.toml on my laptop
    - Chezmoi stuff
        - I love that it flagged API keys it saw in stuff I tried to add
        - next up is learning templating and storing secrets in my password manager
            - stuff is in a private repo for now, and the only API key in play is for wallhaven, so I don’t feel too unsafe
- fish functions - save in ~/.config/fish
    - basically turn any series of fish commands into a command. The fish language is pretty straightforward if you’re used to navigating the command line
    - holy crap is this useful
    - using this to turn all the MP4s in a folder with encumbered codecs into AV1 MP4s using ffmpeg with a command
    - It’s maybe two complicated to get into here. I was having a problem with timecodes getting stripped using my ffmpeg shell and asked my local model to help me troubleshoot and it suggested this at the end.
        - [https://fishshell.com/docs/current/cmds/function.html](https://fishshell.com/docs/current/cmds/function.html)
- Small thing, but I found a great emoji/symbol picker plugin for Noctalia, called emoji-picker
    - [https://noctalia.dev/plugins/community/emoji-picker](https://noctalia.dev/plugins/community/emoji-picker)
        - I wasn’t able to get wtype working to automatically paste the emoji into what I was working on, but that’s fine.

## Questions

<aside>
💡

Someone beat me to the punch and wrote an email asking about off-site/cloud backup solutions like Backblaze.

The solution I've come up with is to use a cheap Hetzner "storage box" (I'm in Canada but it's hosted in Germany for ultra off site redundancy). I tried a few solutions until I landed on Borg Backup which can do snapshots, deduplication, compression, etc. So the backups are small, lightweight and don't grow exponentially.

I set it to do an initial backup of my entire homelab machine. I tried initially to ignore common bloat like temp files and node_modules directories but I eventually just decided to sync it all.

I set up a cron job to sync nightly and the process usually only takes a few minutes.

The only frustrating thing about it is you can't tell which files were backed up without mounting a snapshot as volume. Though, that is also how you can restore/recover files, so it's kind of a good thing that there's "one true way" of doing it.

There are some tools like Borg UI that make this even more transparent.

Cheers,

Ian from Toronto

</aside>

<aside>
💡

Nick from Michigan here. I just wanted to send a follow-up to your praise of BlueBubbles. It does have a local-only mode, where Bluebubbles is only accessible inside the local network. I work from home 99% of the time, and so local Bluebubbles is all I need (I have a Macbook for working on-the-go). 
 It's a much more secure option, and so it may help alleviate some people's concerns about connecting Blueblue to outside services like Cloudflare.

Nick

</aside>

<aside>
💡

Getting a fresh install of Windows to behave has become a chore.  It used to take me about four hours to tweak the settings for windows and the apps I use every day. Now I'm lucky if I can get it done in three days. To streamline the process and make sure I don't forget the important stuff I have collected all of the important changes into the attached text file.

Some of the links and settings may not be very fresh as It's been about 18 months since the last time I went down this path, A good chunk of that three days is verifying that the settings still work.

Anyway, I hope this helps,

Matthew

*I love documenting this!* 

</aside>

TypoThermic 
Different style of question perhaps? What's your method / strategy for keeping on track with your projects? I have a terrible habit of making progress then putting projects aside.  The final 20%, being the most work... so true.

## Outro

- break next week
- Enjoy the holidays!