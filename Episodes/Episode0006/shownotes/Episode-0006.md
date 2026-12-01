# Episode 6

Cold Open: This week, we’re talking Microsoft calls a Code Red, Kagi adds an email service, new math is dropping, the beginning of the tenets of Taking Control, and I finally got Affinity apps running on my Linux box. It’s time to Take Control of Your Tech 

Intro: 

Quiet thanksgiving at home, mostly offline, which was nice. We talked about the tech we’re thankful for over on this week’s TechPod, and a lot of my stuff was centered around this idea of taking control of my tech. 

I’ve started looking really hard at projects you can do with ESP32s 

Take Control Merch - [cottonbureau.com/people/will-smith](http://cottonbureau.com/people/will-smith) + link in the shownotes

Subscribe! [https://takecontrol.content.town/subscribe](https://takecontrol.content.town/subscribe) We crossed 100 subs last week, which is awesome and now I can’t say “there are dozens of us”. I need to figure out a stretch goal for when we hit 500 subs. 

News

- Post-mortem for the Microsoft November 12-13, 24 hour Teams, Outlook, and Exchange Online - [https://www.reuters.com/business/microsoft-declares-code-red-after-historic-outage-internal-memos-show-2026-11-24/](https://www.reuters.com/business/microsoft-declares-code-red-after-historic-outage-internal-memos-show-2026-11-24/)
    - Official Post-incident report: [https://tianyin.github.io/misc/pir_microsoft_365_11-12-2026.pdf](https://tianyin.github.io/misc/pir_microsoft_365_11-12-2026.pdf) - cascading failure caused by planned downtime and shifted traffic during peak NA traffic
    - Internal memos declared a Code Red to overhaul how it responds to major service failures
    - They referenced engineers triaging the problem across 11 Teams chats and more than 11k messages
    - The goal for urgent security fixes is detection > global fix deployment in one hour, but a recent incident took 5-6 days to fix.
- Kagi adds an email + calendar service
    - No native app, no address book yet
    - Seems promising, but early for me.
    - Paid - part of the $25/month ultimate plan, which also includes access to high end AI models
- Cryptography bombshell is maybe coming?
    - Slashdot article cites Scott Aaronson’s blog titled HOLY SHIT HOLY SHIT HOLY SHIT HOLY SHIT HOLY SHIT
        - He thinks that the AI companies are walking toward a P /= NP proof
        - I’m not a mathematician, but the basic gist is that this is a core underpinning for modern cryptography. The idea that you can have a problem that is fast to solve with the right info and extremely difficult to solve for without that is the basis for private key cryptography
        - [https://scottaaronson.blog/?p=10379](https://scottaaronson.blog/?p=10379)
        - More accessible Guardian article here: [https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos)
- Apple closed it’s 28-year-old community forum - Users helping users were great,

Feature

- What are the core tenets of Taking Control
    - Your software and devices should spark joy when you use them!
    - Your tech should work for you, not some faceless multinational company
    - Paid software should include a pay-once option.
    - Feature updates are optional and/or new features can be disabled
    - Security updates are available independently of feature updates
    - Software that includes cloud services should also offer options for self-hosting the cloud components - [TRMNL Link](https://docs.trmnl.com/go/diy/byos#implementations)
    - Software and devices should collect the minimum data required to perform a task—no more.
    - Software and devices should send the minimum data required to the cloud to perform the required tasks.
    - No dark patterns — no notifications panes with 1 million options so you can’t turn them all off easily, impossible unsubscribe options
    - Don’t use a closed protocol when an open one will work just as well

Linux Journey

- AffinityonLinux: https://github.com/seapear/AffinityOnLinux/tree/main
    - Got stuff generally working. Scaling is iffy on my laptop
    - Used the Bottles path, since i use it for some other stuff
        - Took two tries to setup the bottle, but the second time it worked fine.
        - Needed to manually install fonts c:/windows/fonts
- Plex Problems
    - It works super reliably on my desktop and laptop using the client or the web interface
    - problems on the AppleTV client
    - Someone has come up with a process to revert to the 8.45 version. [https://forums.plex.tv/t/fixing-tvos-reverting-the-plex-apple-tv-app-to-8-45/943850](https://forums.plex.tv/t/fixing-tvos-reverting-the-plex-apple-tv-app-to-8-45/943850)
        - I haven’t gotten this far down the hole yet, but this is next if the plex problems don’t settle down
- Started saving SSH keys for my remotes, god why didn’t I do this before?
    - generate a keypair ```ssh-keygen -t rsa
    - ssh-copy-id username@server

Questions 

- Some feedback from last week’s AI thoughts
    - Eric

<aside>
💡

- From Eric - 

I'd like to preface everything I'm going to say with I've been listening to you for something like 15 years and I intend to keep listening, I love your work. 

After listening to yesterday's episode and yelling at my radio a whole bunch, I figured I'd take you up on your offer to listen to opinions.

I find your takes on AI a bit confusing and exhausting

On one hand you've created a "Microslop" T-Shirt and regularly give Microsoft shit for slopcoding Windows.On the other, you've given into the "inevitability" of AI, or at the very least it sounds that way. 

I find the "inevitability" argument for AI to be suspect. I don't think the dust has settled on this yet.

I don't think we're anywhere close to reconciling the human, environmental, or economic costs of any of it yet.

The other thing I found infuriating was pointing out that you find AI use for generating art and writing distasteful but then not extending that same sentiment to software development. 

Software development is also an art. This is a statement I am certain you agree with (or maybe I'm just hopeful you do.

I don't want to litigate the usefulness of AI for code generation, the work speaks for itself.

I just don't think we live in a society that is in any way equitable enough to be ready for its use.

The people forcing the "inevitably" of it all on us are the same people that are going to use this technology to slash both jobs and wages at the first opportunity. This is already happening.

I suppose this makes me an AI Luddite. I only bring this up because you kept using the phrase "AI Absolutist" and it felt a bit unfair.

Anywho, I know this is all stuff you've probably considered. I just wanted to get that off my chest.

Love the show.
</aside>

<aside>
💡

As a software engineer, I've found that one helpful way to think about code vs other AI generated text, is that most of the time, code is *functional*. It performs a task that's measurable and deterministic. This is how software development can have things like unit tests, which are automated checks that tell you whether your code actually still does that thing you originally wrote it to do. A simple example would be a function that takes in a list of users and sorts them in some way. For its tests, you'd just come up with a few different lists of users and what you expect the sorted list to look like, then call the function and see if the results match what you expect. You can then run these tests after every change you make to the code, and have greater confidence that the changes you're making haven't broken anything. There are many different kinds of automated tests, some focusing on other metrics like performance, and others being complex enough that they drive a real web browser to use and test your platform exactly how a user would.

Art on the other hand, feels meaningfully different. The very idea of writing an "automated test" to check whether a painting is "good art" is nonsensical on its face. Having a person behind what's being created there is necessary for the output to be of any interest at all. That's not to say that code *cant* be art. A piece of furniture like a chair, while still serving the function of supporting somebody sitting on it, could also be an incredibly beautiful hand-crafted custom piece from a talented artisan. Or, it could be from an assembly line somewhere.

It's also incredibly important to point out that this only relates *one* aspect of why somebody might not want to engage with AI coding, even locally run AI. There are many other very good reasons, such as long-term effects on software engineering, concerns around how much energy LLM training uses, intellectual property concerns, etc, none of which should be brushed aside. Personally, I'm trying to remain a long-term optimist about a lot of this stuff (especially local AI), but it *is* pretty difficult when you see the sorts of people and companies driving the frontier of this technology.

- Seiru (say-roo)
</aside>

<aside>
💡

I was listening to last weeks episode and was very intrigued by Chiaki, unfortunately when I opened up the github page I was greeted by claude and its butthole icon being in the contributes.

While this does not immediate disqualify a entire project for me it does  make me very wary especially nowadays with more and more CVEs constantly being revealed, how do you go about verifying the safety of things especially with smaller projects?

Joe

</aside>

David asks about video codecs on Resolve in Linux

The answer is that Resolve typically uses your OS toolkit for codecs, so if you have the right packages installed and accessible, it will probably work. 

I have noticed that Resolve is much more finicky about container compatibility in the export process than it is on Windows. In order to get my GPU accelerated export, I can’t use their platform specific presets, it has to be a custom export. 

[https://github.com/EdvinNilsson/ffmpeg_encoder_plugin](https://github.com/EdvinNilsson/ffmpeg_encoder_plugin)

For import, you’ll want to either get used to using ffmpeg to unfuck whatever your cameras are doing inside their containers or if you’d rather use a GUI, Handbrake will let you convert to something Resolve can ingest.