When we started this project, we took over hundreds of plays from TextGrid Repository and were happy to have texts already marked-up in TEI. However, this TEI mark-up had been done automatically, converting proprietary XML into TEI. The result is *very* problematic, to say the least. Over time, we had to go through a lot of hassle to clean up the TEI, and this process is still not finished. So here are the different steps we have to undertake:

1. After fiddling around with the corpus for some time and primarily using a stripped-down [intermediary format](https://dlina.github.io/Introducing-Our-Zwischenformat/) for our research, we started an all-new clean-up process from scratch on January 6, 2017 ([commit](https://github.com/dracor-org/gerdracor/commit/6febfa8fd5dcf4b1ae599ec576b6427148986776)).

2. The original TEI files had a bunch of superfluous ```<div>``` wraps around acts and scenes, which we got rid of on August 6, 2017 ([commit](https://github.com/dracor-org/gerdracor/commit/4c6fae36da9536b8e4360aeea0ee077b67b7f8ea)).

3. The third step is still on-going since September 17, 2017, and comprises several sub-steps per play:

- add subtitle to ```<titleStmt>``` if available
- shift ```<castList>``` from ```<body>``` to ```<front>```
- add ```<set>``` info from zeno.org, because this info has gone missing 😱 during the original conversion into TEI (the TextGrid Repository does not have this info, which is really bad)
- verse plays are mostly okay when it comes to correct line wraps (```<l>```), but plays in prose are very problematic: short speeches (those shorter than about 80 or so characters) were not wrapped in ```<p>```…```</p>```, but in ```<l>```…```</l>```, and changing that is not entirely automatisable due to some anomalies (it's still easy enough, but takes a lot of time)
- only around half of the stage directions are marked-up correctly; the rest is wrapped in ```<hi>```…```</hi>```, which makes them undistinguishable from emphasised text parts or text parts in foreign languages, which have the exact same wrapping: this adds just another big problem, because this is not automatisable and will have to be decided on a passage-per-passage basis; btw, I decided to get rid of all ```<hi>``` and convert them to ```<stage>``` if they are stage directions, or to ```<emph>``` if they are emphasised text parts (this makes it easier to check if all cases of ```<hi>``` have been taken care of eventually)

4. Speaker IDs: This is actually our main business when it comes to network analysis. I check all speaker IDs and read/re-read plays or parts of plays to attach the right speaker IDs to all speeches. This is time-consuming and will eat up the better part of 2018, but it will give us some super-quality network data. A little hint: All texts that have been treated already can easily be recognised on https://ger.dracor.org/ as they feature a subtitle in the list of plays (if the play has none but is already cleaned you'll find a dash "–" instead). Also, after correcting all IDs, I add gender info to ```<person>```s listed in ```<particDesc>``` (FEMALE, MALE, UNKNOWN).

There are also other minor things that are corrected during the process, but by and large this is the clean-up process to bring us the versatile, superbly marked-up corpus we need for our future research and want to offer to the community to toy around with.

This overview was last updated on January 7, 2018.