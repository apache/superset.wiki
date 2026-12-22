This page is read by CI. When someone opens a pull request or an issue, the [wiki labeler workflow](https://github.com/apache/superset/blob/master/.github/workflows/wiki-labeler.yml) fetches this page and applies a label if the author's GitHub handle is listed under it.

Edits here take effect within a few minutes, with no pull request needed. The page history is the audit trail. See [Labeling Automation](https://github.com/apache/superset/wiki/Labeling-Automation) for the other pages that drive labels.

## How to edit this page

* Each `## heading` below the line is a label name, exactly as it appears on GitHub.
* Each list item under a heading is one GitHub handle. A leading `@` is optional and case does not matter.
* Anything that is not a heading or a list item is ignored, so notes between entries are fine.
* A label is only applied if it is also on the allowlist in [`.github/scripts/wiki-labels.js`](https://github.com/apache/superset/blob/master/.github/scripts/wiki-labels.js). Adding handles to an existing section needs nothing else. Adding a new section needs a one-line pull request to add the label to that allowlist. This stops a wiki edit from applying labels that trigger other automation, such as `hold` labels.
* The workflow runs when a PR or issue is opened, so adding a handle does not label that person's earlier PRs or issues.

---

## utsc2026

Students in the UTSC 2026 course.

- JusByte
- 7AbdUrRehman7
- jonathan-imanu
- ara1143
- MealadE
- ali-rajan
- NabilAldihni
- amnakhairi0
- alizaasifb
- CodingRookieA
- moizm05
- jchong9
- EkVid
- KristiDodaj
- Kushal-D-Patel
- Haseeb702
- Jain-m3392
- alankritverma01
- Adrit-3001
- IshanAmin1
- rhodwell
- amandajzhu
- mbilal29
- HariBala246
- mallisho
- MegumiKat
- orion222
- ashyng
- MatthewSnelgrove
- auricz
- milen-t050
- JosephSun2003
- JerryHe05
- dujanah
- MichaelWK04
- BobbyAdiSalim
- ansh-patel2005
- KobeChui
- DarthJarJarJar
- HBenipal
- yoloanda
- CherylZ4
- RohithS05
- ZayLinAung
- devCodesApps
- IsaiahH2004
- dauiysuns
- AashirM2004
- Madan015
- teddio496
- lilyxm
- anish422
- neloduka-sobe
- danishmohammed
- danielstevanus88
- adeebnawshad
- zuhair-mzk
- LucasP4321
- eliu0412
- erickweon
- Justinz8
- zsspan
- elizabeth-ilina
- JasjotBenipal
- janeloww
- jarvis492
- Psyduck100
- janifkader
- tabousherif
- MustafaTimbawala
- scientistbodybuilder
- Mark-Onopchenko
- nisithd
- bzyjin
- isavelasq
- peteryan1019
- QJLiAndrew
- SleepySchedule

## preset-io

People who work at Preset. Seeded from the public members of the preset-io GitHub org who opened a PR or issue here in the last 12 months; private members need adding by hand.

- alexandrusoare
- amaannawab923
- aminghadersohi
- Antonio-RiveroMartnez
- ASolarers-Rodriguez
- DamianPendrak
- dpgaspar
- drivaspreset
- eschutho
- fitzee
- gabotorresruiz
- geido
- hughhhh
- kasiazjc
- kgabryje
- mikebridge
- mistercrunch
- msyavuz
- rebenitez1802
- richardfogaca
- rusackas
- sadpandajoe
- sha174n
- Vitor-Avila
- vitor-mechanic

## TechAudit-BI

People who work at TechAudit-BI. Seeded the same way.

- shulepovalidiya
