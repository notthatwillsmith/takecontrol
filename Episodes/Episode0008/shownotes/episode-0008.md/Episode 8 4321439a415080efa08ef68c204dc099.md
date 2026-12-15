# Episode 8

HDMI 2’s encryption is (kind of) cracked, Microsoft is finally fixing Start Menu search, 

- More theater stuff this weekend
- How to get rid of new Siri

AD: Take Control Merch! 

I’ve got a couple of Take Control merch items on my Cotton Bureau shop. You can get this fabulous Take Control of Your Tech design on a variety of clothing items in a handful of colors. There’s also a tumbler with the Take Control logo on a decal. It’s insulated and came with a lid, and it fits in the cupholders in my car. 

I highly really like Cotton Bureau’s premium lightweight shirts—I’ve been wearing them for years and both the printing and the shirt have held up well for me, much better than other print-on-demand sites I’ve used. They’re spendy but good. The link is in the shownotes, and in the header at takecontrol.content.town

## News

- [https://blogs.windows.com/windows-insider/2026/10/07/from-searching-to-doing-building-a-faster-more-streamlined-windows-search/](https://blogs.windows.com/windows-insider/2026/10/07/from-searching-to-doing-building-a-faster-more-streamlined-windows-search/)
    - They’re getting rid of the webui view, and getting rid of the crap on the right side of the start menu
        - You’ll also be able to turn off web results and results from the MS Store
    - On the Insider Build, you just see a list of the items you searched for.
    - 
- HDCP 2.x is kind of cracked - https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html
    - Explain what HDCP is. HDCP 1.x was broken in 2010
- https://www.bleepingcomputer.com/news/technology/logitech-harmony-cloud-outage-leaves-tv-remotes-unusable-for-days/
    - Explain Harmony Remotes
        - Explain Universal Remotes
        - Explain TV?
    - The outage started on December 9 and was resolved on the 11th
    - you could bypass the problem by restarting the remote hardware without a connection to the internet, which involved either blocking it at the router, blocking its DNS entries, or turning off your wi-fi while it booted up
    - All their cloud services, public api, support site and teh pro portal for installers are down now
    - Harmony NG and Melodius are open alternatives to Logitech’s mostly abandoned software, and are reportedly quite good.
- Discord is ditching Electron for Rust
    - Explain Electron
    - Explain Rust
    - Switch in User settings by searching for Phoenix
        - Only for Discord Nitro subs right now

## Feature - Five Utilities I Love

- Browser Tamer / Choosy for Mac - From Wes Fenlon
    - Let’s you decide which links you click open in which browsers (Microsoft stuff in Edge, Video conferencing in Chrome, everything else in Firefox)
- Bluebubbles - If you have access to an old Mac (I’m running on an old Intel Mac Mini) you can push iMessages to Windows, Linux, and Android devices. It works really well, including group chats, but doesn’t support rich messages, like the ones that come when your kid wants to buy something on the App Store
- OpenDeck - A Linux-compatible client for my Stream Decks. Very useful, but it only supports a subset of the full Stream Deck plugins and some in only limited ways. I use it for Home Assistant, OBS, running some key scripts (turning monitors on and off, etc), and Discord
- AmpCast - music player for both streaming services and local services. Doesn’t seem super popular yet, but it’s really lightweight and had the features I want
- LocalSend - a cross platform alternative to A

## Linux Journey this week is boring

- I’ve been moving my laptop to the same software stack as my main PC
- I did a little bit of experimentation with Qwen4, and used it to write a script that posts the stuff from my podcast host to the Ghost site in the appropriate format when the podcast comes out. It worked great when I tested it, and we’ll find out if it worked in production right about now. (takecontrol.content.town).
- OBS Wayland Hotkeys plugin for universal hotkey support

## Letters

<aside>
💡

I've been listening to Take Control of Your Tech, and thought you'd be the perfect person and it would be the perfect show to ask some questions!

What is a HomeLab? What is the general reason a person would make one? What is Usenet? What is Radarr? What is Sonarr? I'm being told Jellyfin is better than Plex, and also being told they are basically the same thing? Can a homelab and Docker give me an open source RSS feed? Can it give me a better way to truly keep photos out of a cloud service?

Apologies for the rapid fire nature of the questions! I hope you can help me parse through all this information, and perhaps other listeners can benefit from your knowledge on the subject.

Keep up the great work!

Best,

Tony

</aside>

mention the old “Why is there a server in my home?” microsoft ads 

<aside>
💡

I think I am a couple weeks late, but I wanted to mention that I switched to Nobara Linux after my new-used LG monitor installed their bullshit.

I felt comfortable enough to do so because it's just a gaming box, it's all AMD, and my stupid windows is tied to my Microsoft account so it's low stakes.

Mostly though it's because of you and dual boot diaries.

Helldivers 2 builds shaders every. Single. Time. I open the damn thing on Linux. Why? Help!

Love your stuff!

Robert

</aside>

Disable shader pre-caching for Helldivers 2, especially if you’re using a non-Valve version of proton. It’s probably building shaders every time because it’s detecting a mismatch somewhere. The setting is in Steam, Settings, Downloads,  and disable Enable Shader Pre-caching

<aside>
💡

I’ve been really enjoying the show and appreciate the message you’re putting out.

Music streaming is where I’ve put the most effort into taking back control, so I thought I’d share my experience.

After Google Play Music shut down, I bounced between streaming services before settling on Apple Music, though I struggled to find a good Linux client.

After a mixed experience with Cider, I discovered Ampcast, a Winamp-inspired music player that connects to streaming services and self-hosted libraries. It worked great with Apple Music, but those self-hosted options in the settings piqued my curiosity.

That led me to Navidrome and the realisation of just how easy it was to host my own music library and ditch streaming subscriptions altogether. It’s also been great fun digging through second-hand CD shops.

I use Arpeggi as my iOS client and it’s been flawless. I’ve been blown away by how much more enjoyable it is to open a music app and just see the music I care about, rather than promotions for artists, playlists, audiobooks and podcasts.

Keep up the good work and all the best,

Max South Australia

</aside>

<aside>
💡

One question I have is the best android and linux compatible notes solution. I am currently stuck on google keep. I have previously tried using sync thing to sync markdown files of my notes between my phone and laptop(s). I used quillnote on the phone side and obsidian on the laptop side to edit and view these. This worked fine but only when connected to the same wifi network. I also tried an obsidian github add-in that didn't quite deliver what i wanted either. I know your family is an iphone clan but wondered if you or the listeners had any experience on this?

-Dan in the UK

</aside>

I’ve used Obsidian w/ Dropbox off and on over the years. It was quite good, but you did have to have clients on both sides that understood how to interact with Dropbox

Homework last week - figure out something that’s bugging you. I tackled OBS killing the audio on my PC when I’m recording in two different applications at the same time. I haven’t made much headway, but I do have some commands to run the next time it happens, so I can get more detailed debug info. I’ll report back when I find out more