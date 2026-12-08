# Episode 7

### Cold Open

This week, we’re going to talk about how to handle lots of video, a big gift for Godot, a guy who hooked his 1994 Jeep Cherokee up to ChatGPT, learning to use Darktable to deal with lots of RAW photos. All that and more, as I help you Take Control of Your Tech

### Intro

- Theater and dealing with lots of video and raw photos
    - Grateful my camera is really a film camera, because the stills are a manageable 20MB each RAW.
    - I asked a friend who has shot a lot of theater shows what he recommended, especially given that I’m using a 50-year old manual lens for the shoot, instead of a more automatic modern lens.
        - Autoexposure, bracketed in the settings and locked when I half-press the shutter (varies by camera, but I think I did 800ISO to 12500ISO)
        - Shutter speeds between 1/160 for slow scenes and up to 1/250th for fast scenes
        - Silent Shooting, so it’s not annoying for the other folks in the theater
        - Auto-white balance (although this is relatively easy to fix in post w/ raw photos)
        - High focus highlighting, given the janky focus detection on this particular camera
    - I got a bunch more good shots than I have ever had before, and I’m not posting any of them because they have a bunch of kids in them 😊
    - At the same time, I used a DJI Osmo 3 Pocket to record video and had to figure out how to deal with that
- 

### News

- W4 Games donated its porting tech stack to the Godot Foundation
    - 5 years of dev time, millions of dollars of investment, and it’s already been used for porting dozens of games for godot to consoles
        - In exchange they are the recommended enterprise service partner for this tech
    - MIT licensed (except the elements that are subject to other licenses (from the vendors presumably))
    - Access is restricted until you have a porting license by a given manufacturer
    - This is a huge deal, because the porting situation has been kind of expensive on Godot. This will make it much more manageable
        - Lots of games have used Godot (Slay the Spire, Case of the Golden Idol, Galley House, Roottrees, pull more for a list)
        - I expect to see more.
    - [https://godotengine.org/article/godot-foundation-receives-donation-of-console-porting-technology-from-w4-games/](https://godotengine.org/article/godot-foundation-receives-donation-of-console-porting-technology-from-w4-games/)
- [Openmouse.app](http://Openmouse.app) lets you configure hardware options for a pretty large, cross vendor list of mice.
    - I’ve been testing it, it works well for most stuff, but it fails in a way that leaves the mouse usable for stuff like 8kHz polling (which is a Windows-exclusive feature, as far as I can tell)
- A guy built a AI interface for his 1994 Jeep Cherokee, and it’s kind of an incredible story, but also something you absolutely shouldn’t do.
    - There’s real solid Knight Rider vibe to this whole thing
    - [https://www.thedrive.com/news/man-hooks-up-his-1994-jeep-cherokee-to-chatgpt-and-the-results-are-astounding](https://www.thedrive.com/news/man-hooks-up-his-1994-jeep-cherokee-to-chatgpt-and-the-results-are-astounding)
- Fortnite now works on Linux (Uses Proton and Epic’s new EAC v2 for Linux).
    - Bazzite, Cachy, Nobara, Fedora, Debian/Ubuntu 26.1 or newer
    - Support for other games will come after an initial testing period with Fortnite
    - Still doesn’t work on Steam Deck or Steam Machine, because they don’t support Secure Boot properly
- Speaking of Steam, the November Steam Hardware Survey is out, and Linux has hit a 4% marketshare
    - 0.91% SteamOS, 0.67% Cachy and on down from there

### Linux Journey

- Finally learning Darktable
    - The metaphor is weird, but it has started to make sense.
        - The lighttable is used for managing the collection and organizing your photos, rating, sorting, etc.
        - The darktable is for editing and developing individual images
        - Learning the keyboard shortcuts for tagging them has been really good.
- Luciole testing
    - Main feature is a nested column interface that lets you jump around different levels of the filesystem really quickly
    - Handles network shares well, but only if you mount them using systemd or fstab
    - Pretty good, but has some weird issues copying files to network shares or partitions that won’t retain permissions. I’m sure this is a setting or whatever, but I haven’t had a chance to figure it out
- That ffmpeg script I wrote for last week has turned out to be really useful, since I was grabbing H.265 footage off of a DJI Osmo
- Next big project is moving my laptop to Umbriel, noctalia-greeter, etc

### Questions

- Lucca from Atlanta

<aside>
💡

- First time, long time, etc. When you mentioned having Car Talk style questions, I immediately thought of this fun noise my computer makes when turning on. My desktop I built 10 years ago! And it's still working great with a 4790k and 970 and 16gb of Ram with a smattering of SSDs and HDDs. However, whenever the computer turns on, the intake fan will spin up and make this fascinating sound. I used to think it was a hard drive, but when I took the front of the case off I saw it was the intake fan. It'll make this sound when booting up or coming back from sleep, and it'll keep making it until I smack the front of the fan to stop it from moving for a bit, and then let it go. It'll do this about 3 times, and then it's good and won't make this sound until the next boot cycle. I'd rather not replace it, but if I have to that's okay. I've been meaning to get a new desktop but with  **gestures wildly** everything going on, I've been waiting for costs to go down even just a little bit.

Take a listen and let me know what you think!
</aside>

<aside>
💡

Which are some services/applications/programs that must absolutely run on your PC/server?  How dependent do you want to be on a company that may or may not have its interests aligned with yours? And where do you draw the line?

Two practical examples:

- If you want to write a letter, or make a spreadsheet, do you use a local libreoffice install, or do you use something like google docs, and become dependent on google?

Jorge

</aside>

<aside>
💡

Pedja said 

It’s great that you (re)discovered SSH keys, but using them without the passphrase is a bad habit to get into, unless they are for ephemeral systems or locally spun VMs.

Take a look at using an ssh-agent, it's not <u>_that_</u> hard to setup.

And if you want to really level up, try SSH certs and/or 2FA :)

Some references to get you started:

[https://sumguy.com/ssh-key-generation-101/](https://sumguy.com/ssh-key-generation-101/)

[https://sumguy.com/ed25519-ssh-keys/](https://sumguy.com/ed25519-ssh-keys/)

[https://sumguy.com/ssh-certificate-authority/](https://sumguy.com/ssh-certificate-authority/)

[https://sumguy.com/ssh-hardening-guide/](https://sumguy.com/ssh-hardening-guide/)

Yes, they are all from the same blog, but I highly recommend it, it has quite a few interesting, well written, articles on bunch of stuff.

(No, its not mine, I am just a fan :))

BTW, if you are looking for some guests, may I suggest Michael Tunnell(of Tux Digital fame)?

He is a long time Linux user, and I am fairly sure you will find something to talk about :)

See you around.

Pedja

</aside>

<aside>
💡

Ben asks: With launchbox releasing a Linux version, I'm finally approaching the point when I can get away from windows 11. But there's a couple things that aren't generally included in the tutorials that are leaving me a bit uncertain (I could likely find the info, but this is what you're here for, right?).

I currently have a pretty sizeable amount of media storage connected to my pc (ah, the good ol' days when it wasn't horrifically expensive) split between a couple internal M.2 drives on my mobo, a pcie m.2 expansion card with 4 drives as 1 pool, and a synology nas. I have everything except the nas backed up with backblaze and the more essential files backed up to external drives.

First question: I'm curious if I need to do anything specific to make sure all my files are safe while switching over to Linux. Obviously the nas is only networked attached, so I assume that's good to go, but should I remove the internal drives during the switch? Just assume things will be safe and consider my backups as my safety net? Let it rip because the process is definitely data safe?

My second question is related to the backups: do you have a recommendation for a backblaze alternative for Linux? I'm on the unlimited storage plan currently, which is great (despite not covering the nas). As I understand it only their B2 service is available on Linux, which is currently pretty cost prohibitive for what I'd need.

And finally, a question that will thankfully no longer apply once I switch over, but can you give some insight in effectively banishing edge? I've tried every method I've found online, and it just keeps resurrecting itself!

Thank you,

Ben

</aside>

### Homework

- Last week’s homework was to try out a new browser or two. Tried two Firefox forks, with varying results)
    - Waterfox
        - I’m generally not sure about vertical tabs. It makes the whole metaphor for the browser feel broken to me. I like having each tab feel like a small sub-browser window. Not sure why that’s necessary still in 2026 though
        - Design choices are weird, with the location bar outside the tab pane. I do like the kind of nested tab organization
    - Zen
        - This felt a little more my speed. The design felt better, the UI is more unified, and it looks better

Next week’s homework - figure out Linux Audio. OBS is messing up the audio interface on my linux machine in a way that’s kind of maddening 

Next week - Talk about Plex fix and backup script for database