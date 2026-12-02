# سيارات الحروف — Letter Cars

لعبة لتعليم الأطفال (حوالي ٥ سنوات) الحروف العربية والإنجليزية. يلعب الطفل ألعاب الحروف، ويجمع القطع النقدية، ويطوّر بها سيارته في الكراج.

A game for children around age 5 to learn the Arabic and English alphabets. They play short letter games, earn coins and upgrade their own car in the garage.

🤍 تصميم: نور الدين صلاح — صدقة جارية عن والديه، غفر الله لهما
Designed by Nour Eldin Salah — a sadaqah jariyah for his parents, may God forgive them.

## العب / Play

▶️ **العب مباشرة في المتصفح / Play in the browser:** https://nourmarzouka.github.io/letter-cars-game/

⬇️ **تحميل للعب بدون إنترنت / Download for offline play:** https://nourmarzouka.github.io/letter-cars-game/portable/LetterCars.html

بدون إنترنت: افتح الملف [`portable/LetterCars.html`](portable/LetterCars.html) في أي متصفح، على الهاتف أو الكمبيوتر.
Offline: open [`portable/LetterCars.html`](portable/LetterCars.html) in any browser, on a phone or a computer.

## ما في اللعبة / What's inside

- **Letter games:** 👂 Listen & choose, 🖼️ Picture & letter, 🎈 Balloons, ✏️ Trace the letter, 🃏 Memory.
- **🏁 Letter race:** the car drives on a road with 3 lanes. A gate with 3 letters comes and waits; the child taps the letter they hear and the car speeds through. There is no timer, and Nono the owl always lets the child reach the flag first.
- **🔧 Garage:** spend coins on
  - 🚗 6 cars: small car, family car, desert jeep, sports car, race car and monster truck
  - 🎨 11 colours, including gold and rainbow (the colour names are spoken, so children learn them too)
  - 🛞 5 kinds of wheels
  - ✨ 7 decorations: flag, letter sticker (shows the newest letter), stars, roof light, spoiler, flame paint and a turbo flame
  - ⚙️ 4 stronger engines; each one makes the car and the road move faster
  A part is bought once and can be put on or taken off at any time.
- **On the road:** tap the car to honk, tap the sun for night (the headlights turn on), and tap the letter signs and birds for a coin.
- **Every sentence is spoken** in children's voices, with full harakat in Arabic. Praise uses only أحسنت، بارع، مجتهد.
- **Parents area:** in the letters book, press and hold «للأهل» to back up, restore or erase progress.

## ⚠️ تنبيه وإخلاء مسؤولية / Disclaimer

صُمّمت هذه اللعبة بعناية، لكنها قد تحتوي على أخطاء في النطق أو الكتابة أو المحتوى، فالأصوات مولّدة بالحاسوب. إن وجدتم خطأً فأخبرونا لنصلحه عبر [GitHub Issues](https://github.com/NourMarzouka/letter-cars-game/issues). تُقدَّم اللعبة كما هي، دون أي ضمان، والمصمّم غير مسؤول عن طريقة استخدامها ولا عن أي عواقب أو أضرار تنتج عن استخدامها. يُستحسن أن يلعب الأطفال تحت إشراف الأهل، وألّا تكون اللعبة بديلًا عن المعلّم.

This game was made with care, but it may contain mistakes in pronunciation, spelling or content; the voices are computer-generated. If you find a mistake, please tell us through [GitHub Issues](https://github.com/NourMarzouka/letter-cars-game/issues) so we can fix it. The game is provided as is, without any warranty, and the designer is not responsible for how it is used or for any consequences or harm resulting from its use. Children should play under parental supervision, and the game is not a replacement for a teacher.

## للمطوّرين / For developers

- `index.html` is the game, and the recorded voices are in `voice/`. Serve the folder, for example with `python -m http.server`.
- The garage items are in `PARTS` and the car drawing is in `carSVG()` / `topCarSVG()` in `index.html`.
- `node tools/list_phrases.js` lists every spoken sentence. Then `python tools/make_voices.py` records any new ones (it needs `pip install edge-tts`).
- `node tools/build_single.js` builds the single offline file `portable/LetterCars.html` (it needs ffmpeg).

The game is built on the same base as [مدينة الحروف / Letter City](https://github.com/Nourmarzouka/letter-city-game). The voices were generated with Microsoft neural text-to-speech, and the font is Baloo Bhaijaan 2 (SIL Open Font License).
