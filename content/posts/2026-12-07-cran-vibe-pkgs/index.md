---
title: An LLM and a dream
extra:
  subtitle: R package dev won't slow down and CRAN can't keep up
date: '2026-12-07'
author: Josiah Parry
taxonomies:
  categories:
    - r
    - cran
    - ai
---


R has jumped back to the top 10 of the [TIOBE
index](https://www.tiobe.com/tiobe-index/).

There is no doubt in my mind that that is because of the growing
ubiquity of LLMs used for development purposes.

I’m so old that I can remember when [GitHub
copilot](https://github.com/features/copilot) and inline code assistants
were “the future.”

Well, the future is here and it consist of <s>yelling at</s> asking
[Claude](https://claude.ai/) or [Codex](https://openai.com/codex/)
politely to make an R package with clear (or maybe not even clear)
guidelines.

<div class="alert-warning">

## 🌶️ Hot Take!! 🥵

This is actually a good thing.

</div>

People made the claim that R isn’t innovative. Okay—maybe the base
language is stuck in “compatability with S” land. But R developers? Some
of the most ingenius people I’ve ever encountered on the internet. The
success of [dplyr](https://dplyr.tidyverse.org/),
[ggplot](https://ggplot2.tidyverse.org/),
[sf](https://r-spatial.github.io/sf/), the
[rayverse](https://github.com/tylermorganwall) etc. are a testament to
that.

But now, we are seeing that CRAN package submissions are **sky
rocketing!** Publish a package to CRAN has historically been a hurdle
that prevented all but the most committed to the craft to submit their
packages. Now, with a few dollars, an LLM, and a dream, almost anything
can be submittd to CRAN. Claude, the sycophantic model of choice for
most—myself included—is more than happy to take the reins of your
machine

<div class="aside">

btw, that clanker 🤖, Claude, has taken to calling my machines it “my
laptop” far too often for my own comfort. The singularity is near.

</div>

So much so that the response time from CRAN is at nearly 1 month. As of
today Dec 7th, 2026, packages in the [**newbies**
folder](https://r-hub.github.io/cransays/) are up to 26 days old.

## A human in the loop

CRAN, as we all know, is run on the work of volunteers. It is, as I
suspect, a largely thankless job. And it can only be getting made more
difficult by the voracity of R packages being submitted to CRAN.

I cannot comprehend how CRAN can keep up with this work without some
sort of automation and crow-sourcing. **No, LLM assisted package review
is not an option!!!!**

## A pivotal moment

I think today we are at a pivotal moment for R. R can continue to grow
by unburdening developers of the CRAN scaries. However, CRAN now has
their own scaries to contend with.

Your ingenuity can be unleashed. But also, be careful that what your
robot may make can aboslutely be complete and total slop. Make sure that
whatever you publish to CRAN is worth their time and their resources.

## Donate!!

Naturally, one thing that you can do is to **donate**! Forego one cup of
joe ☕️ and donate to the [R
Foundation](https://www.r-project.org/foundation/donations.html)!

Or, if you have influence at your organization, consider becoming a
member of the [R Consortium](https://r-consortium.org/). Members of the
R Consortium directly fund the Grants program. You can thank the R
Consortium’s grant program for some of your favorite R-related tooling
and social infrastructure:

- [R Ladies](https://rladies.org/)
- [sf](https://r-spatial.github.io/sf/)
- [DBI](https://dbi.r-dbi.org/)
- [R-universe](https://r-universe.dev/)
- [extendr](https://extendr.rs)
- [stars](https://r-spatial.github.io/stars/)
- [sfnetworks](https://luukvdmeer.github.io/sfnetworks/)

And personally, I was just awarded a grant for
[{geoarrowrs}](https://github.com/JosiahParry/geoarrowrs/).

## What do we do?

Great question! I am SO glad you asked!

Well, for one, we can make all of the [extra
checks](https://cran.r-project.org/web/packages/policies.html) that CRAN
volunteers do manually part of `R CMD check`.

I think there should be an official and codified way to bring in new
CRAN volunteers focused strictly on reviews of new packages (I would be
more than happy in case you’re reading this 👀).

**Require** a public Git / version control system (VCS) url on R
packages! This way everyone can be able to look at the source of the
package, contribute, and make changes as we see fit. There are a
surprising amount of packages that **do not** have this and when they
are orphaned it becomes even more scary.

## Further reading

In June, 2026, R legend [Joseph Rickert](https://rworks.dev/) wrote [New
CRAN Packages: signal or
noise?](https://rworks.dev/posts/too-many-R-packages/)

Surprisingly, there is an [AI generated blog
post](https://ideaverse.ai/blog/too-many-r-packages-cran-submissions-surge-but-quality-lags-mqs8wyic)
that I genuinely enjoyed reading on this very subject!

Also, [Lluis Revilla](https://fosstodon.org/@Lluis_Revilla) has a lot of
great writing on this subject. I recommend following them and reading
their great [data-driven posts](https://llrs.dev/).
