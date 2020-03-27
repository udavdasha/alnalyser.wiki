# Running parsing of multiple alignment
As long as an alignment frame is filled in the **"Input"** panel, you can press **"(1) Alignment parsing"** button, which is located at the top part of the interface. This will deduce some information from alignment and will put it into separate frames in the **"Parsing"** panel. Now we will inspect each of them in more details.

<img src="https://github.com/udavdasha/alnalyser/blob/master/images/wiki/02_parsing.png" alt="Parsing panel image">

# 'Fixed' alignment frame
This panel will contain the same multiple alignment, but with the _"fixed"_ sequence names. Also, if you had added technical sequences with names "BLOCKS" and "SITE", they will be removed. Fixing consists of 2 steps:
1. **Removement of Jalview additions.**
In case you have manually fixed alignment in _Jalview_ editor it could had added nasty additions in sequence names. For example, your original sequence name was:
`PUV_06780|COG0111|Parachlamydia_acanthamoebae_UV-7`
But it became:
`PUV_06780|COG0111|Parachlamydia_acanthamoebae_UV-7/1-327`
1. Removement of "bad" characters in sequence names.
Several characters are frequently used in the species names but can cause troubled on the step of tree construction. Currently the following characters are removed from sequence name: `[`, `]`, `'`, `,` and `=`.

Briefly, "fixed" alignment is ready to be used in phylogenetic tree construction and will likely be accepted by most used phylogenetic tree construction packages (tested on MEGA5, MEGA6, MEGA7, PHYLIP) and software (tested on PhyML).

# 'Pure names' frame

# Blocks regions frame

# List of IDs frame
