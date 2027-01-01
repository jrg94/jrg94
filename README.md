# Welcome to My Profile!

This week's code snippet, Baklava in Forth, is brought to you by [Subete](https://subete.jeremygrifski.com/en/latest/) and the [Sample Programs repo](https://sampleprograms.io/).

```Forth
: baklava
  ( for counter = -10 to 10 )
  11 -10 do
    i                       \ put outermost loop index on the stack
    abs                     \ num-spaces = abs(counter)
    dup spaces              \ output num-spaces " "
    -2 * 21 +               \ num-stars = 21 - 2 * num-spaces
    0 do [char] * emit loop \ for inner-counter = 0 to num-stars - 1, output "*"
                            \ Source: https://rosettacode.org/wiki/Loops/For#Forth
    cr
    loop ;

baklava
bye
```

Below you'll find an up-to-date list of articles by me on [The Renegade Coder](https://therenegadecoder.com). For ease of browsing, emojis let you know the article category (i.e., blog: :black_nib:, code: :computer:, meta: :thought_balloon:, teach: :apple:)

- :black_nib: [Why I Will Continue to Reject Generative AI](https://therenegadecoder.com/blog/why-i-will-continue-to-reject-generative-ai/)
- :thought_balloon: [The Season of Giving: 2025 & 2026](https://therenegadecoder.com/meta/the-season-of-giving-2025-2026/)
- :black_nib: [Mourning What Once Was](https://therenegadecoder.com/blog/mourning-what-once-was/)
- :apple: [r/Professors Is Right: College Teaching Is Painful Now](https://therenegadecoder.com/teach/r-professors-is-right-college-teaching-is-painful-now/)
- :black_nib: [You Should’ve Said No](https://therenegadecoder.com/blog/you-shouldve-said-no/)
- :apple: [No, It’s Not Just You: Hackathons Suck Now](https://therenegadecoder.com/teach/no-its-not-just-you-hackathons-suck-now/)
- :black_nib: [Academics Are Turning on AI Companies](https://therenegadecoder.com/blog/academics-are-turning-on-ai-companies/)
- :black_nib: [I’m Dabbling in Dungeons & Dragons](https://therenegadecoder.com/blog/im-dabbling-in-dungeons-dragons/)
- :black_nib: [Staying Relevant Is Holding You Back](https://therenegadecoder.com/blog/staying-relevant-is-holding-you-back/)
- :black_nib: [Nobody Talks About What Actually Makes Japanese Difficult](https://therenegadecoder.com/blog/nobody-talks-about-what-actually-makes-japanese-difficult/)

Also, here are some fun links you can use to support my work.

- [Patreon](https://www.patreon.com/TheRenegadeCoder)
- [Discord](https://discord.gg/Jhmtj7Z)
- [Mailing List](https://therenegadecoder.com/about/newsletter)
- [YouTube](https://www.youtube.com/@TheRenegadeCoder)

[![An image of @jrg94's Holopin badges, which is a link to view their full Holopin profile](https://holopin.me/jrg94)](https://holopin.io/@jrg94)

***

This document was automatically rendered on 2027-01-01 using [SnakeMD](https://www.snakemd.io).