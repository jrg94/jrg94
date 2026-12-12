# Welcome to My Profile!

This week's code snippet, Rot13 in Dart, is brought to you by [Subete](https://subete.jeremygrifski.com/en/latest/) and the [Sample Programs repo](https://sampleprograms.io/).

```Dart
import 'dart:io';

main(List<String> args) {
  if (args.isEmpty || args[0].isEmpty) {
    print("Usage: please provide a string to encrypt");
    exit(1);
  } else {
    print( rot13(args[0]) );
  }
}

String rot13(String input) {
  int aLower = "a".codeUnitAt(0);
  int aUpper = "A".codeUnitAt(0);
  int nLower = "n".codeUnitAt(0);
  int nUpper = "N".codeUnitAt(0);
  int zLower = "z".codeUnitAt(0);
  int zUpper = "Z".codeUnitAt(0);

  List<String> coded = [];

  input.codeUnits.forEach((char) {
    if ((char >= aLower && char < nLower) ||
        (char >= aUpper && char < nUpper)) {
      coded.add(new String.fromCharCode(char + 13));
    } else if ((char >= nLower && char <= zLower) ||
        (char >= nUpper && char <= zUpper)) {
      coded.add(new String.fromCharCode(char - 13));
    } else {
      coded.add(new String.fromCharCode(char));
    }
  });

  return coded.join();
}
```

Below you'll find an up-to-date list of articles by me on [The Renegade Coder](https://therenegadecoder.com). For ease of browsing, emojis let you know the article category (i.e., blog: :black_nib:, code: :computer:, meta: :thought_balloon:, teach: :apple:)

- :apple: [r/Professors Is Right: College Teaching Is Painful Now](https://therenegadecoder.com/teach/r-professors-is-right-college-teaching-is-painful-now/)
- :black_nib: [You Should’ve Said No](https://therenegadecoder.com/blog/you-shouldve-said-no/)
- :apple: [No, It’s Not Just You: Hackathons Suck Now](https://therenegadecoder.com/teach/no-its-not-just-you-hackathons-suck-now/)
- :black_nib: [Academics Are Turning on AI Companies](https://therenegadecoder.com/blog/academics-are-turning-on-ai-companies/)
- :black_nib: [I’m Dabbling in Dungeons & Dragons](https://therenegadecoder.com/blog/im-dabbling-in-dungeons-dragons/)
- :black_nib: [Staying Relevant Is Holding You Back](https://therenegadecoder.com/blog/staying-relevant-is-holding-you-back/)
- :black_nib: [Nobody Talks About What Actually Makes Japanese Difficult](https://therenegadecoder.com/blog/nobody-talks-about-what-actually-makes-japanese-difficult/)
- :apple: [The Other Side of Letters of Recommendation](https://therenegadecoder.com/teach/the-other-side-of-letters-of-recommendation/)
- :black_nib: [Yet Another Consequence of Car-Centric Infrastructure](https://therenegadecoder.com/blog/yet-another-consequence-of-car-centric-infrastructure/)
- :apple: [What’s More Important: Having Knowledge or Knowing How to Access Knowledge?](https://therenegadecoder.com/teach/whats-more-important-having-knowledge-or-knowing-how-to-access-knowledge/)

Also, here are some fun links you can use to support my work.

- [Patreon](https://www.patreon.com/TheRenegadeCoder)
- [Discord](https://discord.gg/Jhmtj7Z)
- [Mailing List](https://therenegadecoder.com/about/newsletter)
- [YouTube](https://www.youtube.com/@TheRenegadeCoder)

[![An image of @jrg94's Holopin badges, which is a link to view their full Holopin profile](https://holopin.me/jrg94)](https://holopin.io/@jrg94)

***

This document was automatically rendered on 2026-12-12 using [SnakeMD](https://www.snakemd.io).