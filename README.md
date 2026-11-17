<p align="center">
  <a href="https://environment.arafatcodes.dev"><img src="docs/readme/banner.jpg" width="100%" alt="One day in six scenes, from brushing at 07:00 to the parcel at 19:20, then the same day multiplied by 365"></a>
</p>

<h1 align="center">A Day Like Any Other</h1>

<p align="center">A quiet browser game about what one ordinary day costs the planet</p>

<p align="center">
  <img src="docs/readme/badge_award.svg" alt="award: 3rd place">
  <img src="docs/readme/badge_js.svg" alt="made with JavaScript">
  <img src="docs/readme/badge_gsap.svg" alt="motion: GSAP 3.13">
  <img src="docs/readme/badge_lang.svg" alt="languages: English, Bengali, Chinese">
</p>

<p align="center"><b><a href="https://environment.arafatcodes.dev">Play it at environment.arafatcodes.dev</a></b></p>

<hr>

<h3 align="center">About</h3>

<table align="center">
  <tr>
    <td>
      <table>
        <tr><td>🏆 <b>Award</b></td><td>3rd place, Innovation Award</td></tr>
        <tr><td>🎓 <b>Competition</b></td><td>Career Planning Competition<br>Tongji University &amp; SICE</td></tr>
        <tr><td>🎮 <b>Engine</b></td><td>JavaScript, SVG, GSAP and Web Audio</td></tr>
        <tr><td>🌐 <b>Languages</b></td><td>English, বাংলা, 中文</td></tr>
        <tr><td>⏱️ <b>Length</b></td><td>About five minutes</td></tr>
        <tr><td>👤 <b>Made by</b></td><td>Md. Arafat Hosen</td></tr>
      </table>
    </td>
    <td align="center">
      <img src="docs/readme/cast.jpg" width="160" alt="The two characters you can play, a boy and a girl">
    </td>
  </tr>
</table>

<p align="justify">
I made this game because I worry about the environment, and the more I paid attention, the more I noticed
that most of the harm I do is not dramatic at all. It happens while I brush my teeth, finish breakfast or wait
for a ride. None of those moments feel wrong, and that is exactly why they repeat every single day. I wanted
people to live through those moments themselves and then see, without a lecture, what one ordinary year of
them really looks like.
</p>

<p align="justify">
The game was my entry for the Innovation Award of the Career Planning Competition held by Tongji University
and SICE. The competition asked for a game based project about the environment, and A Day Like Any Other
won 3rd place.
</p>

<p align="justify">
You pick a boy or a girl and play through one day. The tap keeps running while a phone notification pulls your
attention away. Breakfast is too big to finish. The car comes in five seconds and the bus in thirty. Lunch
arrives in a bag and a box with plastic film and chopsticks, and in the evening a parcel brings one T-shirt with a box and a
polybag to sort. Each scene plays out first, and you can only act when the moment arrives, with the easy
choice softly glowing. After the last bin the colour drains away, the sound stops, and your day is multiplied
by 365.
</p>

<hr>

<h3 align="center">Screenshots</h3>

<table align="center">
  <tr>
    <td align="center"><img src="docs/readme/wash.jpg" width="260" alt="Brushing with the tap running"><br><sub>07:00 Brushing</sub></td>
    <td align="center"><img src="docs/readme/breakfast.jpg" width="260" alt="A plate too big to finish"><br><sub>07:30 Breakfast</sub></td>
    <td align="center"><img src="docs/readme/commute.jpg" width="260" alt="Car in 5 seconds or bus in 30"><br><sub>08:10 Commute</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/readme/lunch.jpg" width="260" alt="Takeout lunch at the desk"><br><sub>12:45 Lunch</sub></td>
    <td align="center"><img src="docs/readme/parcel.jpg" width="260" alt="Sorting the parcel box and polybag"><br><sub>19:20 Parcel</sub></td>
    <td align="center"><img src="docs/readme/reveal.jpg" width="260" alt="Five grey piles, one for each task"><br><sub>× 365</sub></td>
  </tr>
</table>

<h3 align="center">On a Phone, in Three Languages</h3>

<table align="center">
  <tr>
    <td align="center"><img src="docs/readme/phone_start.jpg" width="150" alt="Start screen in Bengali"><br><sub>বাংলা</sub></td>
    <td align="center"><img src="docs/readme/phone_wash.jpg" width="150" alt="Washroom scene in Chinese"><br><sub>中文</sub></td>
    <td align="center"><img src="docs/readme/phone_reveal.jpg" width="150" alt="The yearly piles in Chinese"><br><sub>The year</sub></td>
    <td align="center"><img src="docs/readme/phone_fixes.jpg" width="150" alt="One line fixes in Bengali"><br><sub>The fixes</sub></td>
  </tr>
</table>

<hr>

<h3 align="center">The Day</h3>

<table align="center">
  <tr><th>Time</th><th>Task</th><th>The easy choice</th><th>Counted as</th></tr>
  <tr><td>07:00</td><td>Brushing</td><td>Leave the tap running</td><td>0.1 L for every second</td></tr>
  <tr><td>07:30</td><td>Breakfast</td><td>Bin the leftovers</td><td>150 g a plate</td></tr>
  <tr><td>08:10</td><td>Commute</td><td>Take the car</td><td>1.33 kg CO₂ a ride</td></tr>
  <tr><td>12:45</td><td>Lunch</td><td>Single use takeout</td><td>One piece per item</td></tr>
  <tr><td>19:20</td><td>Parcel</td><td>Box and polybag</td><td>One piece per item</td></tr>
</table>

<hr>

<h3 align="center">Controls</h3>

<table align="center">
  <tr><td align="center">Tap or click</td><td>Choose</td></tr>
  <tr><td align="center">Drag</td><td>Carry rubbish to a bin</td></tr>
  <tr><td align="center"><kbd>Tab</kbd></td><td>Move between choices</td></tr>
  <tr><td align="center"><kbd>Enter</kbd> or <kbd>Space</kbd></td><td>Choose, pick up and drop</td></tr>
</table>

<hr>

<h3 align="center">How It Works</h3>

<p align="justify">
Everything is plain JavaScript with no build step. Each scene is drawn as SVG when it starts, and the person
is a jointed outline figure whose arms and legs use two bone inverse kinematics, so a hand can reach a tap and
a body can sit down on a chair. GSAP timelines play every cutscene, and a phase flag on the page decides when
input is allowed, so nothing can be pressed before its moment. Dragging uses GSAP Draggable with a click to
place fallback. Every sound is synthesised with the Web Audio API, there is no music, and the audio is
suspended during the reveal so the numbers arrive in silence.
</p>

<p align="justify">
The piles are built from your own choices: how long the tap ran, whether food went in the bin, which ride you
took and how many pieces you threw away. Each pile has an eight second replay of the moment it came from.
All text lives in <code>js/i18n.js</code> as plain strings in three languages with no library. Bengali uses
SolaimanLipi and Chinese uses Ma Shan Zheng, cut down to only the characters the game needs, so the whole
site is under half a megabyte.
</p>

<h3 align="center">Built With</h3>

<p align="center">
  <img src="docs/readme/built_with.svg" alt="HTML, CSS, SVG, JavaScript, GSAP, Web Audio, Netlify">
</p>

<hr>

<h3 align="center">Run It</h3>

```bash
git clone https://github.com/arafat0924/environment-game.git
cd environment-game
npx serve .
```

<p align="justify">
You can also just open <code>index.html</code> in a browser, since the game needs no server and no
install. Adding <code>?fast</code> to the address plays everything at double speed with a short bus wait,
which is handy for testing.
</p>

<hr>

<h3 align="center">The Numbers</h3>

<p align="justify">
A typical bathroom tap runs at about 6 litres a minute. One unfinished plate is about 150 g of food. A 7 km
car ride at about 0.19 kg of CO₂ per kilometre comes to about 1.33 kg. Every piece of takeout rubbish and every
parcel wrapper counts as one piece. These are rough everyday estimates chosen to be fair rather than exact measurements, and they
are all in <code>js/reveal.js</code>. The point is not the decimal places. It is that a single day looks
harmless, and a year of the same day does not.
</p>

<p align="justify">
<sub>Fonts: SolaimanLipi and Ma Shan Zheng, both under the SIL Open Font License, see <code>fonts/LICENSES.txt</code>.</sub>
</p>

<hr>

<p align="center">Made with concern for the environment by <b>Md. Arafat Hosen</b> 🌍</p>
