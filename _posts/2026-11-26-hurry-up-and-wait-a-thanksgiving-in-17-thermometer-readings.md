---
title: "Hurry up and wait: a Thanksgiving in 17 thermometer readings"
date: 2026-11-26
description: Two precooked Popeyes turkeys were due on the table at noon for
  about 20 people. At 9:23 AM the math had them ready at 5:22 PM, so I spent
  the morning sending a robot thermometer readings.
tags:
  - AI
  - thanksgiving
  - turkeys
published: true
---
Our Thanksgiving is big. We get about 20 people between my family and my wife's family, which means nieces, nephews, cousins, great-grandparents, great aunts and great uncles. Everybody brings a side, there are two hams and two turkeys, and the dog show is on TV. It's a good time. Most years the cops don't even show up.

Popeyes provided the turkeys; they sell them already cooked. After about 53 hours of defrosting, the whole job was to get two 10-12lb-ish birds hot and on the table between 12:00 PM and 12:30 PM, with skin that isn't soggy. Somebody at Popeyes had already done the hard part, it was on me to not screw it up.

Birds went in the oven at 9:00 AM, at 375°F, wrapped tight in foil with a thermometer probe deep in each breast. The first read after I closed the oven was 42°F for the smaller of the two. The other read 32°F, so 48+ hours of defrosting its middle was still frozen.

Twenty minutes later they were at 46°F and 37°F. I decided to loop Claude into this, because at this point, it's just math and physics (or thermophysics? is that a thing? Maybe it's just thermal physics? Why am I stuck on physics??). I'm bad at math (alternate: I ain't good at my numbers).

## So when the hell do we eat?

At 9:23 AM I sent Claude both readings and typed, "Extrapolate this data into cooking time and temps."

According to "the math", running a straight line through those readings and the turkeys reach 140°F (where the thermometer's alarms were set) at **4:22 PM and 5:22 PM.** This felt very...early ChatGPT, so I gave it some clarification around what I was looking for.

The oven was still recovering from having two cold turkeys shoved into it, it said, and the heat was still working its way in through the foil, so everything would speed up. I don't know why it felt the need to explain how ovens work to me, but alright. I'm the moron asking a computer for tips on food it can't eat or see. Its real guess was somewhere between **11:30 AM and 12:30 PM.** That left about five hours between what the math said and what the robot was guessing, so I offered to keep sending readings and told it to name an interval frequency.

![Each turkey's heating rate in °F per hour between the scheduled readings, 9:00 AM to 11:39 AM. Both start under 15°F per hour. The small turkey reaches 94.3°F per hour before it leaves the oven at 10:33 AM, and the big turkey levels off near 60°F per hour. The oven change at 9:52 AM is marked.](/images/popeyes-turkeys/heating-rate.png)

It said every 15 minutes. I said "Remind me," and it put 13 reminders on my phone, each one titled "Turkey probe reading → Claude," with the last one set for 12:35 PM. I am more certain every day I will be one of the first sent to the silicon mines when we reach AGI.

## Both birds stay whole until serving

The next reading had both turkeys heating twice as fast, so Claude's aka the robot's aka the computer's theory was holding up. The one after that had them drifting apart, and by 9:50 AM one turkey was on pace for 11:45 AM and the other for 1:00 PM.

I asked what I could change and gave it the rules:

- some time out of the foil to brown up
- a 30-minute rest
- served around 12:00 PM-12:30 PM

It had me crank the oven to 425°F and turn on the convection fan (done at 9:52 AM). It also had a Plan B for the slow turkey, which was to carve it into pieces and finish them in a pan with some broth.

I asked for tables and diagrams (yes, about two turkeys) and got a timeline with a carved-turkey lane on it. I asked what exactly it meant by carved and got seven numbered steps for taking a turkey apart. I did not want to take a turkey apart. I asked it to please stop suggesting taking turkeys apart, and also, stop describing carving a turkey that way.

## There's always an academic source. Always.

The slow turkey was also the bigger turkey, and once I mentioned that, the robot relaxed. "The gap is size, not a problem to fix," it told me.

I told it to recalculate, then stopped it halfway through and told it to check its math and equations against an outside, reliable academic source.

It came back with a physicist. Which, if you know any physicists, shouldn't surprise you at all. W.K.H. "Pief" Panofsky ran SLAC, the particle accelerator lab at Stanford, and he disliked "30 minutes per pound" enough to work out his own turkey formula:[^1]

```
cooking time (hours) = W^(2/3) / 1.5        W = weight in pounds
```

By that formula a 12 lb turkey takes 12.9% longer than a 10 lb one. The robot's own numbers had my big turkey running 48% behind the small one, and for size to explain that, it would've had to weigh nearly twice as much. The robot took back "size, not a problem to fix."

![Cooking time by turkey weight under the Panofsky formula for a stuffed turkey at 325°F. A 10 lb turkey takes 3.1 hours, a 12 lb turkey takes 3.5 hours (12.9% longer), and it takes an 18.0 lb turkey to run 48% longer.](/images/popeyes-turkeys/panofsky-formula.png)

Then it tried real physics, a heat-flow equation that treats a turkey as a sphere (physicists do the same thing to cows, apparently).

> *I wonder what shapes other animals are in mathematical terms?*

Either way, assuming a turkey-shaped turkey was a sphere missed a reading I'd already sent by 4.3°F and got thrown out.

What ended up working was a lot dumber than a sphere. The big turkey was doing exactly what the small turkey had done, about 24 minutes later.

![Both turkeys' temperature curves through the morning, with the time gap between them marked at four temperatures. The big turkey reached 50°F 19.1 minutes after the small one, 70°F 23.9 minutes after, 90°F 26.8 minutes after and 110°F 32.1 minutes after.](/images/popeyes-turkeys/lag.png)

That made the small turkey a preview, because whatever it did, the big one would be doing about 24 minutes after. (The gap stretched past half an hour by the end of the morning, so Panofsky may get the last word.)

## Hurry up and wait

At 10:20 AM the preview did something new and jumped 19°F in 15 minutes. The robot, which an hour earlier had shown me a line ending at 5:22 PM, now said the small turkey "needs to be slowed down or it will be done an hour early."

![At each reading from 9:20 AM to 10:33 AM, the time the straight-line math said each turkey would reach 140°F. It starts at 4:22 PM for the big turkey and 5:22 PM for the small one and falls to 11:33 AM and 10:48 AM.](/images/popeyes-turkeys/straight-line-forecast.png)

Its plan was to pull the small turkey at 115°F with the foil still on, park it somewhere insulated while the big one caught up, and put both back in bare at the end to dry out the skin. (It also wanted the oven at 450°F for that last part. We weren't doing that.)

At 10:27 AM it told me the thermometer's alarm would go off at 10:34 AM. The alarm went off at 10:33:32 AM, and I typed "Your estimate was 40 seconds off good work," which is the nicest thing I said to it all day, or possibly ever. I burned a little bit of ocean to compliment the calculator's math.

## A cooler is just a shitty oven (if you put something hot in it)

The small turkey went into a dry cooler, still in its foil, with a towel under it. We figured it would coast up about 10°F and settle near 125°F.

Two minutes later it was at 121°F. Claude suggested to take the towels off, and I had to tell it the turkey was in a cooler, sitting on the only towel. It seemed confused by this, despite never telling me to cover it with towels. At 10:40 AM the turkey was at 128°F, the robot redid its math and promised a peak of 134.2°F, and the next reading was already past it.

Somewhere in the middle of this I asked to see the equations it was using, just so I could see them:

```
rate (°F/hr)     = (T2 - T1) / minutes between readings * 60
time at target   = now + (target - T_now) / rate * 60
lag              = when big turkey hit T - when small turkey hit T
big turkey ETA   = when small turkey hit the target + lag
```

That's middle school math, and all of it is about a turkey in an oven. The turkey in the cooler was at the bottom of the list, under a heading that said "No equation, just my estimates."

It kept climbing, to 141°F at 10:50 AM and 146°F at 10:55 AM. (The robot drew me a chart of this that didn't load, because it had named a variable `top`, and the browser already has one of those.) At 10:57 AM I took the turkey out of the cooler and pulled the foil off, which is what finally leveled it off.

![The small turkey's temperature after it left the oven: up from 115°F to 146°F in 22 minutes, past a predicted 125°F and a predicted peak of 134.2°F, then leveling off after the foil came off at 10:57 AM.](/images/popeyes-turkeys/cooler-climb.png)

A turkey that was supposed to settle at 125°F had gone from 115°F to 146°F in 22 minutes with no oven involved. As far as I can tell, a hot turkey wrapped in foil in a closed cooler is just a slower, shittier oven.

(A few minutes before the cooler, the robot had caught itself assuming a turkey only climbs 10°F once the foil comes off, and fixed that. Then it assumed 10°F for the cooler.)

## The turkeys are pre-cooked. Just remember that.

The big turkey never left the oven. It hit 110°F at 11:02 AM, right when the robot said it would, lost its foil, and kept plodding along at about 60°F an hour.

The small turkey, meanwhile, had been sitting bare on the stovetop for 25 minutes, and at 11:22 AM it went back in the oven so the skin could dry out. The robot's schedule gave it 8 minutes. I asked if it really thought the skin would brown that fast, and it said no, admitted 8 minutes probably wasn't enough, and suggested I brush the turkey with melted butter or oil. I forgot to tell it not to be a sycophant, so it thought this was a spectacular idea.

I typed, "It's a seasoned Cajun turkey from Popeyes. I'm not gonna baste it with butter."

Two minutes and one more table of target temperatures later, I had to stop and point out that "The turkeys are pre-cooked. Just remember that."

In fairness to the robot, its numbers had been reheating numbers all morning. It just kept talking like somebody still had to cook these things.

## We did not eat at 5:22 PM

Both turkeys were out by 11:42 AM, and the last reading had them at 146°F and 143°F. That left room for the whole 30-minute rest with the serving window still open.

![Every reading from 9:00 AM to 11:39 AM for both turkeys, with the oven change at 9:52 AM, the small turkey leaving the oven at 10:33 AM and going back in at 11:22 AM marked.](/images/popeyes-turkeys/every-reading.png)

The small turkey's morning went oven, cooler, stovetop, oven. The big one stayed put.

![A timeline of each turkey. Big turkey: in the oven wrapped until about 11:03 AM, then bare. Small turkey: in the oven wrapped until 10:33 AM, in the cooler until 10:57 AM, bare on the stovetop until 11:22 AM, then back in the oven.](/images/popeyes-turkeys/timeline.png)

### Turkey talks, bullshit walks

This all worked out swimmingly, and I think without Claude it would have turned out worse. I think this is a perfect use case for personal AI usage. I knew enough about cooking and interacting with AI to get a result. Claude (read: all the training data it consumed like the machine from *Fern Gully*), knew enough math to get me over the line.

Everyone enjoyed the turkey, and my house was full of happy people, screaming[^2] children, and dogs who stole enough food to satisfy animals twice their size.

## The data, for the nerds

### Equipment used

- [Thermoworks Square DOT](https://www.thermoworks.com/products/square-dot)
- x2 [Pro-Series High Temp Straight Penetration Probe](https://www.thermoworks.com/products/tx-1004x-sp)
- 2021 iPad Pro (Camera + Claude)

### All readings

| Time | Big turkey (°F) | Small turkey (°F) |
|---|---|---|
| 9:00 AM | 32 | 42 |
| 9:20 AM | 37 | 46 |
| 9:35 AM | 44 | 53 |
| 9:50 AM | 51 | 63 |
| 10:05 AM | 59 | 75 |
| 10:20 AM | 68 | 94 |
| 10:27 AM | 74 | 105 |
| 10:33 AM | 80 | 115 |
| 10:35 AM | 82 | 121 |
| 10:40 AM | 86 | 128 |
| 10:45 AM | 92 | 136-137 |
| 10:50 AM | 97 | 141 |
| 10:55 AM | 103 | 146 |
| 11:02 AM | 110 | 144 |
| 11:05 AM | 112 | 145 |
| 11:17 AM | 125 | 148 |
| 11:39 AM | 146 | 143 |

### What changed, and when

| Time | What changed |
|---|---|
| 9:00 AM | Both turkeys in the oven at 375°F, wrapped in foil |
| 9:52 AM | Oven to 425°F with the convection fan on |
| 10:33 AM | Small turkey out at 115°F and into a dry cooler, still wrapped |
| 10:57 AM | Small turkey out of the cooler and unwrapped on the stovetop |
| 11:03 AM | Big turkey unwrapped, still in the oven |
| 11:22 AM | Small turkey back in the oven, unwrapped |
| 11:42 AM | Both turkeys out |

### What Claude predicted

| When | The robot said | What happened |
|---|---|---|
| 9:23 AM | Straight line: 140°F at 4:22 PM and 5:22 PM | Small turkey about 10:50 AM, big turkey about 11:33 AM |
| 9:23 AM | Its real guess: 140°F between 11:30 AM and 12:30 PM | Big turkey landed inside it. Small turkey was 40 minutes early |
| 10:05 AM | Big turkey hits 140°F at 12:37 PM | About 11:33 AM |
| 10:27 AM | Small turkey hits 115°F at 10:34 AM | 10:33:32 AM |
| 10:31 AM | Parked turkey settles near 125°F | 146°F |
| 10:40 AM | Parked turkey peaks at 134.2°F | 146°F |
| 10:55 AM | Big turkey hits 110°F at 11:02 AM | 11:02 AM |

References:

[^1]: The formula is a Panofsky family story, told by his grandson in [Symmetry magazine](https://www.symmetrymagazine.org/breaking/2008/11/26/the-panofsky-turkey-constant) in 2008. It got a real paper in 2021: Jin, Wang and Wang, ["Physics in turkey cooking: Revisit the Panofsky formula,"](https://doi.org/10.1063/5.0067811) *AIP Advances* 11, 115316. The 1.5 is for a stuffed turkey in a 325°F oven, so the only part that applied to mine was the exponent. Also don't stuff your turkeys, that's *disgusting*

[^2]: With joy. Most of the time.
