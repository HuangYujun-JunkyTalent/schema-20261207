# The logos of the title slide, where each file comes from, and how the slide embeds them

The four files are the original downloads of 2026-10-17, renamed.
On 2026-11-19 the four files were downloaded again from the links below, the LIDS file out of the zip of its folder, and each is identical byte for byte to its file here.
None of the files has been edited.

| file | logo | downloaded from | linked by |
|---|---|---|---|
| `mit-logo-black.png` | the MIT logo in black, the RGB file `mit_logo_std_rgb_black.png` of the MIT brand downloads | [the file in the Dropbox of CEE](https://www.dropbox.com/scl/fi/1al0vga8utps044e0n94h/mit_logo_std_rgb_black.png?rlkey=admyqw8kjmr9bdvjz5uvmbwwf&dl=0) | [CEE Brand Assets](https://cee.mit.edu/resources/cee-brand-assets), under MIT Logo Files |
| `mit-cee-logo-colour.png` | the word mark of MIT Civil and Environmental Engineering in colour, `MITCEE_logo.png` | [the file in the Dropbox of CEE](https://www.dropbox.com/scl/fi/5q29to0ig4yqxfhd97dn8/MITCEE_logo.png?rlkey=rpp7fyeaoeojmnn18zq1zgaot&dl=0) | [CEE Brand Assets](https://cee.mit.edu/resources/cee-brand-assets), under MIT CEE Logo Files |
| `mit-lids-logo-and-wordmark-black.png` | the logo and word mark of LIDS in black, `PNG Files/Lids logo and wordmark-black.png` | [the logo folder of LIDS](https://www.dropbox.com/scl/fo/talnr5u99sot0ncd00gmd/AG40XtoXW8NOfd3IQ5XqDZE?rlkey=76ragyntq9vbg7in33jl0o9e4&dl=0) | [LIDS Logo & Branding](https://lids.mit.edu/lids-portal/logo-branding) |
| `mit-idss-logo-colour.png` | the logo of IDSS in colour, `IDSS_Square.png` | [the file on the IDSS site](https://idss.mit.edu/files/2026/04/IDSS_Square.png) | the header of [the IDSS home page](https://idss.mit.edu/) |

The MIT brand downloads at [brand.mit.edu/downloads](https://brand.mit.edu/downloads) need a Touchstone login.
The RGB folder of their zip of the MIT logo holds PNG and SVG files.

## The title slide embeds a smaller copy of each file

The cells `title-logo-cee`, `title-logo-lids`, `title-logo-idss` and `title-logo-mit` of the page `title-slide-1` of `schema.drawslides.xml` hold the logos as data URIs, because the draw.io editor shows only a picture that sits inside the file.
The mode `place-logos` of the command line of DrawSlidesCode wrote the cells from the four files, with the command that the how-to on placing the logos of the skill `deck-skeleton` of DrawSlidesCode gives.
The cells `thank-you-logo-cee`, `thank-you-logo-lids`, `thank-you-logo-idss` and `thank-you-logo-mit` of the page `thank-you-1` of `schema.drawslides.xml` hold the same files on the slide of the acknowledgements, in place of the older logos of the Keynote deck.
The same mode placed them, with the options `--left`, `--right`, `--centre-y` and `--height`.
To replace a logo, replace its file and run the same command again.
