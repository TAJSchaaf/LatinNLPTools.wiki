# Accuracy of Token, Lemma, and POS-tag prediction
<b id="docs-internal-guid-916683ac-7fff-b89e-2869-7058b2467596" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
% accuracy | Tokens (Glosses) | Tokens (LLTB) | Lemmas (Glosses) | Lemmas (LLTB) | POS (Glosses) | POS (LLTB)
-- | -- | -- | -- | -- | -- | --
Stanza | 99.39 | 97.45 | 77.94 | 73.21 | 67.06 | 79.74
CLTK | 99.39 | 97.45 | 77.94 | 73.21 | 67.06 | 79.74
UD-Pipe | 99.39 | 97.66 | 68.83 | 69.37 | 63.08 | 67.83
TreeTagger | 99.39 | 97.66 | 69.13 | 72.30 | 54.61 | 60.26

</div></b>

# Comparison of Processing Speed
<b id="docs-internal-guid-c23b9496-7fff-4ced-506d-5e6d81a019c2" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
Total run time in seconds | Glosses (666 tokens) | LLTB (25,000 tokens)
-- | -- | --
Stanza | 2.64 | 20.83
CLTK | 46.98 | 935.98
UD-Pipe | .08 | 4.55
TreeTagger | .75 | 1.08

</div></b>

# Comparison of features for usability
<b id="docs-internal-guid-541497d7-7fff-a5f6-50e8-c73521ef9d6f" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
Model | Terminal installation only? | Language model downloaded with library? | Clear download requirements? | Multi-programming language functionality? | UPOS
-- | -- | -- | -- | -- | --
Stanza | TRUE | TRUE | TRUE | FALSE | TRUE
CLTK | TRUE | TRUE | FALSE | FALSE | TRUE
UD-Pipe | FALSE | FALSE | TRUE | TRUE | TRUE
TreeTagger | FALSE | FALSE | TRUE | TRUE | FALSE

</div></b>