# OPL themes

Scripts that build the two themes attached to the releases (Python 3 +
Pillow). Both need the UDPFS build of OPL-RA: Shelf uses its CoverRow
element and horizontal list, Trophy Night its `#Format` and `#LongName`.
Both show an achievement count, how many of a game's achievements you have, with
the `RACountText` element. That needs OPL-RA-udpfs from udpfs-v1.2 on and
[this xeRAbora fork](https://github.com/croissantpigbear/xerabora); without them
nothing shows there.

    python3 make_theme.py OUT_DIR FONTS_DIR    # -> OUT_DIR/thm_TrophyNight
    python3 make_shelf.py OUT_DIR FONTS_DIR    # -> OUT_DIR/thm_Shelf

FONTS_DIR is `fonts/` here: Inter-Medium.ttf, ChakraPetch-Bold.ttf and
ChakraPetch-SemiBold.ttf for Trophy Night, Barlow-Medium.ttf,
BarlowCondensed-Bold.ttf and BarlowCondensed-SemiBold.ttf for Shelf
([Inter](https://github.com/rsms/inter),
[Chakra Petch](https://github.com/cadsondemak/Chakra-Petch) and
[Barlow](https://github.com/jpt/barlow), SIL Open Font License; the
licences are next to them and the themes carry copies).

Copy a `thm_...` folder to the `THM` folder of your OPL device (or the UDPFS
folder) and choose it in OPL's Display settings.
