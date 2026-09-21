**1. Why is YTubic premium account gated?**

Starting from [0.2.0](https://github.com/NUber-dev/YTubic/releases/tag/v0.2.0):

_Important_

_Playback and caching now require an active YouTube Music Premium subscription._
_YouTube's Terms of Service require ads to play, and YTubic has no way to show them. To keep the project alive without breaking those terms, playback and offline caching now need Premium. Browsing, search and your library stay open to everyone, and YTubic itself stays completely free and open source._

**2. Has anyone been banned from Google when using this fork?**

I have personally not been banned and even if unlikely, it is safer to use a new email on the off chance it does gets banned.

**3. Where are the changes to this fork?**

There are two branches main and feat. Main is for the original YTubic and feat is where my commits are found [here](https://github.com/NUber-dev/YTubic/compare/main...Onemanleft:YTubic:feat).

The changes are to make endpoints to mine, Tauri authentication proving code is from me, and changing the free account check to premium. Clicking the commits will show you how little I changed from the original code to make the free to premium work.

The other commits are to merge my feat changes to the main original branch for new releases. Sometimes I have to discard my changes and commit them again if there is a change in the original files from the creator.

**4. Does check for updates work?**

Yes, you can update straight from the client if there is a new update.

**5. What other forks are there?**

There are many [other forks](https://github.com/NUber-dev/YTubic/forks) which you may prefer to use instead with more features. I created this fork because I wanted to use it with a free account with minimal changes to the original version.

**6. What if there is an issue I encountered?**

I probably can't help with that. I don't think my free to premium change would be related to the issue but I am hesitant to advise you to make an issue report on the original YTubic on the off chance it is related and waste his time troubleshooting. 

**7. Why did playback stop working?**

Probably not related to my change but the [the last time it happened](https://github.com/NUber-dev/YTubic/issues/74#issuecomment-5354576576): 

_The app was pinning yt-dlp to specific YouTube playback clients, and YouTube stopped serving audio through them, so anything not already cached failed. The pin is gone, so yt-dlp picks a client that works. This is a temporary fix by its nature, since it depends on yt-dlp keeping up with YouTube, but playback should work again._

Solution is to wait for a new release that hopefully fixes it since my fork is to try and be as true to the original but with free account support.

**8. When is the next release?**

Whenever I see there is a new release and I have time it will come out at most two days barring any unexpected issues.

**9. Will I stop making new releases?**

If the original creator does not patch the simple method I use then I will continue to make new releases since it isn't much work to merge and push a release.