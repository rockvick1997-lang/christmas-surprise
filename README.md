# Christmas Surprise

An interactive Christmas greeting that runs in any modern browser.

**[Open it](https://rockvick1997-lang.github.io/christmas-surprise/)**, turn your sound on, and wipe the glass.

There is a New Year one too: **[Your 2027, from the stars](https://rockvick1997-lang.github.io/christmas-surprise/2027/)** ([how it works](2027/README.md)).

![Santa, a snowman and a golden bell under a glass bauble that holds a snowy village](preview.jpg)

## What it does

- **Frosted window:** wipe it with a finger or mouse; water drips and the scene appears
- **Bell:** a draggable pendulum with its own clapper, which rings when the two collide
- **Snow lettering:** 2,300 particles gather into words and shapes while a carol plays
- **Live scene:** the church clock and sky follow the viewer's own time, and the moon shows its current phase
- **Santa:** flies in by sleigh, pops out of the snow, waves, follows the pointer with his eyes and, when touched, laughs and says Merry Christmas aloud
- **Santa's voice:** a real recording, cleaned up and deepened with pitch and formant shifting, warmth and a little room echo
- **Names:** put them after `#` in the address (`#Rahul`, or `#Col-Vikas,-Maam-&-Samarth`); they appear in gold script on the frosted glass and again in the snow. `names.html` makes the link for you
- **Snowman and sleigh:** the snowman tips his hat, and a tiny sleigh crosses the moon inside the bauble
- **Christmas tree:** its lights switch on branch by branch, follow the carol, and change colour when touched
- **Living details:** chimney smoke, northern lights at night, presents that throw sparks, and a background that shifts with the pointer
- **Fireworks:** they close the carol, then Santa wishes you a happy new year
- **Ornaments:** each one plays a note

Add a name to the address to personalise it: `/#Asha`, or `/#Mary-Ann` for two words.

## How it is built

One HTML file with no libraries; the fonts and Santa's recorded line are embedded in it. HTML Canvas and SVG draw the scene, the Web Audio API generates the carol, bell and effects, and motion is reduced for people who ask their device for that.

**Visit counts:** the live page sends anonymous totals to [GoatCounter](https://www.goatcounter.com) (opened, wiped the glass, touched Santa, rang the bell). It sets no cookies and never sends the names in the address. If you publish your own copy, change or empty `COUNTER` in `index.html`.

`android/` holds the source of a small WebView wrapper that shows the same page full-screen, offline, with no permissions. To build it, copy `index.html` to `android/assets/`.

## Run it locally

Open `index.html`, or run `python3 -m http.server 8000` and visit <http://localhost:8000>.

## Credits

AI-assisted. The carol is the traditional "We Wish You a Merry Christmas". Fonts: Pinyon Script, Cormorant Garamond, Great Vibes and Cinzel, under the SIL Open Font License.
