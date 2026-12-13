---
# BLOG POST STARTER
#
# Copy this file to src/blog/<slug>.md, then edit the fields and article.
# The filename becomes the URL, e.g. src/blog/field-day-notes.md becomes
# /blog/field-day-notes/. Use lowercase letters, digits and dashes.
#
# Set date to the publication date in YYYY-MM-DD format. Blog posts are
# listed newest first. Keep tags: blog so the post appears on /blog/.

layout: layouts/blog-post.njk
title: "AnyTone APRS "
date: "2026-11-25"
summary: "Experiments in APRS with my D878UVII Plus"
description: "The author catalogs using APRS via D878UVII Plus"
tags:
  - blog
---

## Why APRS and Why the 878?

I originally purchased my AnyTone AT-D878UVII Plus in late 2021 to try out DMR.  I had just moved into a new house and had no antennas up, nor any solid plans for any antennas, but I wanted something that at least *felt* like I was operating in some fashion.  I'd also obtained an RTL-SDR dongle that I could play with a temporary/portable antenna off and on.  ***...that was the 878 origin story.***

I've dabbled sparsely but consistently with DMR since then, keeping the radio firmware and contacts up-to-date.  I really do like this radio as a gateway into DMR.  The programming can be daunting at first, but you are fortunate enough *- like I was -* to obtain a code plug that is already established for your locale, you can easily enough model after what's there to make any enhancements or additions with a much easier time.  I had to do just this when I obtained a DMR hotspot so I could operate without needing a clear shot to the nearest repeater from inside my metal-roofed home.

Fast-forward to May of 2025, when I served my first tour-of-duty as a Ham Radio Operator for The Flying Pig Marathon in Cincinnati.  Up until then I'd really only made the association between APRS and balloon tracking.  Pretty neat, but not something I've explored even at this point.  The "Sweep Bus" (the bus that trails the end of the race picking up any runners ready to tap out and that also marks the end of the official race obligations) had an APRS beacon onboard, and through [APRS.fi](https://aprs.fi) I was able to keep an idea of where it was on the route, and I thought that was pretty neat.  I returned to The Flying Pig to provide support in May of 2026, and observed the utility of it once more  ***...that was the APRS seed firmly planted.***

## First Success With APRS

This year I added another race to my event support endeavors.  This time it was bikeMS in Oxford in July.  As a bike race, the routes involved are a bit larger, and it was requested that each radio operator either have their own APRS solution, or they would be lent one.  

If there's one thing that without fail gets me excited to use something I have or to learn something new, it's a proper use case.  I read instructions and tutorials and got the APRS setup working on my 878 a few days in advance.  The morning of the race, I loaded my car, turned on my 878, set the APRS.fi app to "follow" my beacon, and drove the half-hour or so to my assigned position along the route in Eaton.

My route there and back was *mostly* tracked on APRS.fi.  I suspected during the drive that my HT with its antenna inside the passenger cabin wasn't getting quite the range it would outside of a kind of faraday cage, but it was serviceable and while I was outside of the car at the event I walked around and observed it beaconing without issue.

## Recent Experiments

Over the past couple of weeks I've plunked a magmount onto the roof of my car and connected a BNC adapter to my 878 so I can speed-swap to the magmount.  I've gone on some adventures just to see how things go and it's working out really well.  Following are some snips of some of my routes taken from the APRS.fi iOS app:

11/14/2026 trip into town and back (note I hadn't yet changed the extra text for my packet uploads - it still references bikeMS)
<!-- ![November 14 trip to town and back](/assets/img/blog/anytone-aprs/img_0228.png) -->

<img src="/assets/img/blog/anytone-aprs/img_0228.png"
    alt="November 14 trip to town and back"
    width="275">

11/16/2026 walk at a local park (Nagoya antenna)
<img src="/assets/img/blog/anytone-aprs/img_0231.png"
    alt="November 16 walk at a local park"
    width="275">

11/24/2026 commute home from work (using the mag mount on the car roof)
<img src="/assets/img/blog/anytone-aprs/img_0261.png"
    alt="commute home from work"
    width="275">

## Conclusion

While I would consider the AnyTone D878UVII Plus complete overkill as a decicated APRS beaconing solution, since I already had one I didn't need to buy anything but a BNC adapter to match up to the antenna solutions I also already had on hand.  Make no mistake, though, this has me also researching purpose-built APRS solutions, as well as evaluating the suitability of setting up an APRS iGate here at my home.  I may end up getting into a balloon adventure someday, too! 🎈

--KE8OIR