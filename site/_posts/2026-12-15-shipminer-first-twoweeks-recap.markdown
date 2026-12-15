---
layout: post
title:  "First two weeks of Ship Miner in Early Access"
date:   2026-12-15 00:08:00 -0300
excerpt: Ship Miner was released in Early Access two weeks ago, here is an analysis on how it did, and also next steps.
author: Ariel Coppes
tags:
  - recap
  - shipminer
  - numbers
  - analysis
  - steam
  - postmortem
image:
  path: /images/shipminer-preview.png
  height: 100 
  width: 100
---

Ship Miner was released in Early Access two weeks ago, here is my analysis on how it did and the next steps.

The game launched on November 26th with around 16k wishlists (the last 6k from the Steam Personal Calendar btw). It sold a total of ~750 copies the first 24hs, by first week it was at ~1600 copies and by second week it was at ~2000 copies :muscle:. 

If I compare the units sold against wishlists, then you could say it had a good conversion rate, like ~6% on first day and then ~12% on second week. But there were sales that came from outside steam (twitter/x, etc) and others from inside steam like the personal calendar or other steam pages, that were not a wishlist, so the conversion rate was lower than that.

These are the units sold and revenue numbers:

<div class="post-image">
  <img src="/assets/shipminer/twoweeks/numbers.png" width="100%" />
</div>

The median play time started at ~45m and now it is sitting around 1h. When checking the graph last week it was cool because a lot of the players were in the right side (more play time) and the rest were moving in that direction over time:

<div class="post-image">
  <img src="/assets/shipminer/twoweeks/playtimestats-uform.png" width="100%" />
</div>

Now that it median moved up a bit and the graph changed to show hours instead of minutes played, and now it is a more sad graph where 50% of the players are in the 1hr bucket and 50% distributed all around which can't be easily seen. By the way, I hate that "below average" label, like hey your game is really bad compared to others :eyes:.

<div class="post-image">
  <img src="/assets/shipminer/twoweeks/playtimestats.png" width="100%" />
</div>

New wishlists continues to grow while there are a lot of deletes too _(Note: The game was still on the personal calendar during that period)_.

<div class="post-image">
  <img src="/assets/shipminer/twoweeks/wishlists-after-launch.png" width="100%" />
</div>

You can see here that the total conversion ended up being ~7.5% by today if I compare against wishlists on launch but steam says the conversion is around 6.2% right now (and I believe Steam here). I hope new wishlists per day doesn't go to 0 the day after personal calendar ends.

Finally, the reviews are Very Positive with almost 60 reviews, thank you!!

<div class="post-image">
  <img src="/assets/shipminer/twoweeks/reviews-small.png" />
</div>

## Some thoughts about the release

The number of units sold wasn't bad but was a bit below my expectations. I obviously wanted it to wake up with a good surprise so I could work full time on my game :grin: but that didn't happen.

Median play time is growing with the current game even though I didn't add more content yet, which makes me think that it could naturally improve by adding more content. I still have players not playing more than 1hr but I don't have much information of what it is happening. It could be they didn't love the game but don't hate it and want to support it, or maybe loved it but want to wait a bit more to play when there is more content, or maybe the main controls are completely broken and they can't play. There are different communications channels (and even the steam reviews) but didn't receive any clear signal of "this is why 50% of the players don't play more than 1hr". I am open to other options here, join the [discord server](https://discord.gg/h8pBSNkzXd) to discuss.

Wishlists conversion was low but it is a general trend I understand. Wishlists are losing their value as first day conversion since potential players get the not only the email on launch but also get 200 other emails of other games on sale (and this increases over time). But for the same reason, wishlists are still important since potential players get multiple emails during sales or even during the full release. 

I believe it wasn't a good week to release an unknown game (but maybe it was, who knows), there were like 100 different sales going on, from big games to small ones, even Dome Keeper was 75% off (which ended up being cheaper than Ship Miner). However, other small indie devs released their game the same week and did well anyways, that's why I am not sure how much it affected. Nowadays it is pretty impossible to have a "clean" week to release but I am sure I got more than 10 steam emails with games on sale during that week and not so many the next one.

Same reasoning for the overcrowded release month, steam was super delayed with reviews because of that, even the Steam Next Fest was overcrowded (and the worst in history imo). But again, some other devs did well releasing the same month/week.

I know Early Access convert less since it is leap of faith in the developer and if it was Supergiant nobody would've doubts that the game is going to be completed and released but it is more difficult for a small unknown developer like me. A way to balance that is to try to build trust over time, which I tried with the demo and the playtest and maybe it payed off since some people decided to buy the game. Another way is to have it cheaper during early access to reduce their risk in buying an unfinished game, and use that to build trust over time.

I didn't contact content creators and I didn't contact press with the release announcement either :sleeping:. One reason for that was that I believe the game is still not done and didn't want to share it yet? and the real reason is because I am stupid, I was focused on other things and left this for the last moment and never did it in the end. I will try to contact creators during early access but for the press announcement I lost a marketing beat. That doesn't mean they would've answer or care about the game but if I don't try it is more difficulty for them to notice it. For the 1.0 release I will put effort there for sure.

The pre release players (private playtest and demo) and early access ones are being super great, some writing on Discord and/or on the Steam Forum with good feedback and ideas, I love that and keep me motivated. That engagement and how the playtime evolved makes me feel the game is going in the right direction. From the global feedback I get that they want more, more this or more that, but more, and that's means the core is solid and I can continue working over it to provide what they want, and I want too. I even have friends that played the game more than 20h even though I didn't point them with a gun or pay them to do so and that is a good sign I believe.

## What's next?

During these two first weeks I was in maintenance mode, didn't want to start anything new, I was listening to players and I uploaded multiple small updates with bug fixes and some performance improvements. I also changed a bit the difficulty selection to be more explicit as part of the initial workflow. Thanks everyone for the bug reports btw!

Now it is time to continue working on the game. I don't have the exact plan :grimacing:, but I know I will try a couple of things next, here is an unordered list of abstract things:

* The Anomaly doesn't feel threatening and falls short fast
* I reach the limit of what I can do fast, and/or the tech lose its value in the medium to long term when traveling to bigger asteroids.
* Stations are unbalanced (mining stations in particular are too overpowered)
* More variation/difference between runs.

In practical terms, I am planning on adding more features/content to the anomaly to have more variation and make it more clear when it grows in strength. Maybe try to connect the anomaly progress with some player decisions, might be more explicit (like having to pick a "bad thing" when something happens) or more implicit (like getting a blueprint or mining a dark matter hole).

One thing that could slow me down with public releases is translating all the new content while I am iterating on things. For this reason, there are a couple of Steam branches for those interested in having updates faster but with partial translations, [join the discord](https://discord.gg/h8pBSNkzXd) if you want to know more details on how to select those branches _(Btw, I love how the translation team is working but it takes some time to solidify the texts and to translate them after)_.

## In other news

* [Ship Miner Soundtrack is now available on Steam](https://store.steampowered.com/app/5791090/Ship_Miner_Soundtrack/) :musical_note::musical_note:! 
* [A Streamer with 260k subs played the game](https://www.youtube.com/watch?v=3vtwVuwgIRw) :smiley:

I am as motivated as the first day and still convinced to reach full release. I still can't be working full time on Ship Miner with the current number of copies sold but thankfully I have an opportunity to work part time on another project, not related with games but it is something interesting anyways, while I complete my game. 

Thank you so much for trusting in the project :pray:, I will do my best :muscle:!!