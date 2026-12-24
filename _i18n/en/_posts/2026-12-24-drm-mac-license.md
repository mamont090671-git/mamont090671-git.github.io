---
layout: post
title: "If you charge for software — make sure the license doesn't break at the first fart"
date: 2026-12-24 15:30:00 +0500
summary: "How a MAC-address hardware ID and an unreachable license server turned a willing customer into a cracker."
---

*A note from a user who is ready to pay — but not for broken protection.*

## The thesis

Guys, if you write software and ask money for it — write it properly. And make sure the license doesn't break at the first fart.

I'm ready to pay for good software. But when I lose access to paid software because of broken protection — don't be offended: I'll have to crack your hack to hell.

## MAC address as hardware ID

Recently I ran into software protection that uses the network card's MAC address as the hardware ID. Is this the peak of idiocy, or greed at the edge of fantasy?

On my computer the MAC changes quite often — and so the software license got lost. Luckily it was a 2-month trial license: it broke on the second day of use.

## Day three and silence

On the third day I had to start figuring it out. I wrote an email to the software's author — no reply. I waited another day — nothing. So I started solving the problem myself:

- It turned out the program checks the license every 24 hours on a site that is unreachable due to network blocking.
- It turned out the protection is tied to a hardware ID — specifically the network card's.
- It turned out it was easier to crack than to fix.

And here's the irony: if the protection hadn't been broken, I would have simply paid and not bothered figuring anything out. Or if the author had answered emails promptly — I hope he would have solved this problem.

## Why I'm not writing to the author

I'm not going to report anything to the author. I already have the experience: found bugs, provided a patch — and in the end I was the one accused, plus they blocked my ability to use the software.

## Instead of a conclusion

Protection that breaks the license of an honest customer is not protection — it's a forced measure for the author himself: the customer leaves for those who crack. I'm ready to pay for good software. So let's just start writing it properly.