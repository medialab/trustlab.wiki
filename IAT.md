IAT
===

## Synopsis
The `iat` application is an instance of the [Implicit Association test](https://implicit.harvard.edu/implicit/education.html). In Trustlab, it runs as part of a wider experiment, that comes in four (previously, eight) "treatments".

Throughout the platform (in IAT models, in the configuration files...), those treatments are named in the following fashion: **A1a**, **A1b**, **A2a**, **A2b**... The meaning of the naming is as follow:

- First letter (**A**1a — either **A** or **B**) sets the player's role in the Trust Game (with strategic method).

- Following number (A**1**a — either **1** or **2**) determines the set of words used in IAT.

- Last letter (A1**a** — either **a** or **b**) used to determine a way of shuffling the IAT trials. **It is now obsolete** and the code base will be (or already is) updated accordingly.

#### Why is the last letter obsolete?

Because Trustlab's IAT started with a weighted way to shuffle/configure trials, but it is now random and done on the fly. This means whatever the order given as parameter to IAT.js, you'll get a randomization of the displayed result.

## Technical breakdown

#### Randomization

IAT.js randomizes two things:

- **The "siding" of the control words for trials** (i.e. you will start with "Trustworthy or Media" VS "Untrustworthy", followed by "Trustworthy" VS "Untrustworthy or Media"... and the next time you play, it might be starting with "Trustworthy" VS "Untrustworthy or Media" followed by "Trustworthy or Media" VS "Untrustworthy"). 

- **The order the trials in each set**. In a data json file (`iat_1.json` for instance), it loads up the content of the `trials.<letter>.displayed` array. It shuffles the array before unloading its content as a user's test by `shift`ing the array members. It implies that redundant entries in the array **will be shown several times**, and it is an intended way to weight the experiment behavior.

IAT.js ensures in the process that:

- **You get logical pairs of trials sets**, following one after the other (i.e. if you encounter "Trustworthy or Media" VS "Untrustworthy" it **will** be followed by its opposite, "Trustworthy" VS "Untrustworthy or Media", not by another one).
- **You always get "message screens" and test trials in order** ("Trustworthy VS Untrustworthy", "Component VS Incompetent", "Honest VS Dihonest") at the very beginning of the series of related tests. This means you'll always start the IAT with "Trustworthy VS Untrustworthy", then have 6 randomized series built with "Trustworthy/Untrustworthy", then you'll get "Component VS Incompetent", etc...