# A Blurred Line's RTP

ABL uses resources that don't come with the game: 5 chipsets (`ChipSet1/2/3`,
`Basis`, `Inner`) and 17 charsets (`Chara1-4`, `Crown*`, `Future1-3`,
`Men1`, `Women1`, `People7`, `Vehicle`). They are in **Don Miguel's RTP**
(June 2000), which is the one used outside Japan: his translation of RPG
Maker 2000 brought its own translated RTP, with files he added that don't
exist in the Japanese one —`Future1-3`, for example—. EasyRPG's free RTP
**is no good**: it is a replacement with different art and other names
(`Actor1-4` instead of `Chara1-4`). What an RTP is in general: [The
RTP](../../reference/rpgmaker/rtp.md).

It is in the ports repository, as `rtp.zip` at its root, for every
port: `RTP_DIR` points to it unless it is set otherwise. Like the original
game, it isn't ours to redistribute, and it can be there only because that
repository is private. It was taken from `RTPE.EXE` (a RAR
self-extractor), zipping the folder it leaves with its folders at the root
of the archive:

```sh
7z x -oRTP-tmp RTPE.EXE && (cd RTP-tmp/Data/RTP && 7z a -tzip ../../../rtp.zip .) && rm -rf RTP-tmp
```
