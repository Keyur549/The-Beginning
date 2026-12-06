# જ્ઞાન શોધ - The Beginning

Gujarati real-time Quiz-Bingo game. Host projector par Wheel ghumave, Question aave, Players potana phone par 5x5 Card ma sacho jawab dabave. Line / Full House / Score / Zone na Winners nakki thay ane ant ma Scratch Card + Certificate male.
Stack: Node.js + Express + Socket.IO (backend), `host.html` ane `player.html` (frontend). Render par deploy karay.

## Game flow
1. Host `/host` (athva `/admin`) par login kari **Room** banave (Room Code `GYAN` + 4 akshar). Lobby ma Room QR / link dekhay, Players Join kare. Host "Join Timer" (5 min, +1 min) mukhi shake.
2. Game **7 Round** nu che, darek Round ma **5 Question** (kul 35). Round na naam `config.json` `roundNames`: શરૂઆત, ગુજરાતની ઓળખ, ઉખાણાં અને કહેવત, લાઇટનિંગ, ઇમોજી રાઉન્ડ, હું કોણ છું?, ગ્રાન્ડ ફિનાલે. Host Lobby ma (athva game chaalu hoy tyare) Round na naam badli shake.
3. Darek Round ni shuruat ma ~7.5 sec no Round Intro aave.
4. **Card = 25 jawab.** Darek Round na 5 jawab ma thi random amuk j Card par aave (`cardCounts` = `[3,3,3,4,4,4,4]`, sum 25). Etle Round 1-3 ma 3-3 ane Round 4-7 ma 4-4 jawab. Kya jawab ane kya khana ma - darek Player mate random. Koi Round na badha 5 jawab Card par nathi hota.
5. Host **Spin** dabave: te Round na baaki Question ma thi random ek Question nikde (Wheel). Pachhi Question (photo/audio sathe) projector ane Player phone par aave ane **Timer** chaalu thay.
6. Player Card par jawab wala khana par tap kare (ek Question mate ek j khanu, khanu pachhi badli shakatu nathi - sivay Second Try). Timer puru thay tyare Question **Lock**.
7. Host Timer **Pause / Resume / Skip** kari shake. Default 30 sec; Host 10-60 sec ma set kari shake (buttons: 10, 15, 20, 30, 45). **Undo Spin**: jyaare sudhi koi Player e Claim na kari hoy tyare sudhi chhello Spin pacho khenchi shakay.
8. Round na 5 Question puru thay pachhi Host **Mystery Box** shuru kare, pachhi **Next Round**. Chhella Round pachhi "Box Opening" screen aave.
9. Host **Result Reveal** kare: Winners ek pachhi ek (Next Winner) dekhay, pachhi Dashboard, Scratch Card Reveal ane Excel / Certificates.

Card na khana na rang: green = sacho, red = khoto, yellow = e jawab puchhayo hato pan Player e dabavyo nathi (chukai gayo).

## Scoring (Final Score)
Game ma Score ne **Final Score** kahe che (Scratch Card ma Net Score).

`Final Score = (sacha x 2) - (khota x 1) + Mystery Box points + Bonus Streak + Comeback Booster`

| Item | Points | Config / code |
|---|---|---|
| Sacho jawab | +2 | `correctPts` |
| Khoto jawab | -1 | `wrongPts` |
| Mystery Box | 0 thi 5 (Round 7 ma x2) | `boxPool`, `lastRoundMult`, `boxSec` |
| Bonus Streak | +10 athva -5 | server.js `STREAK_WIN` / `STREAK_LOSE` |

### Mystery Box
- Darek Round pachhi Player **1 Box** pasand kare. `boxPool` = `[0,1,2,3,3,4,5]` (7 Box, 7 j hovu joie). Darek Player ane darek Round mate points random ratio ma goth-vay che ane pasand karya pachhi j khulle.
- **Chhella (7mo) Round** na Box na points **x2** (`lastRoundMult`; Host 1-5 vachche set kari shake). Eg. Box 5 nikle to Round 7 ma 10.
- Pasand karva mate **10 sec** (`boxSec`). Time puro thay ane Player e na chuntyo hoy to server **random Box** aapi de.
- Host Lobby ma Box points (7 numbers, -50 thi 50) ane Round na naam editable; je Round na Box koi e khola nathi tena fakt navi values lagu padse.

### Life Lines (darek Player, darek Life Line game ma ek j var)
Fakt Question chaalu (Timer chaalu, Pause nahi) hoy tyare. Host "Life Line" ne badha mate Off kari shake.

| Life Line | Su kare |
|---|---|
| Hint | Jawab no **pehlo akshar** ane jo ek thi vadhu shabd hoy to shabd ni sankhya (jem ke "પહેલો અક્ષર: «ગ» · 2 શબ્દ") |
| 50-50 | Card na **2 khana** highlight kare: ek ma sacho jawab, biju random khali khanu |
| Bonus Streak | Juo niche |
| Second Try | Je Question ma khanu dabavyu hoy te **mark kadhi nakhay** (e Question mate) ane fari bijuu khanu pasand kari shako |

**Mukhya niyam:** jo e Question no jawab **Player na Card par nathi**, to Life Line **vaprai nathi gayi** gani - message aave ane Life Line bachi rahe. (Hint, 50-50, Bonus Streak, Second Try badha mate.)

### Bonus Streak
- Ek j var vaparay, ane Question no jawab Card par hovo joie.
- Window = je Question par chalu karyu + pachhi puchhata **bija 2 Question jena jawab tamara Card par hoy** (Card par na hoy tevaa Question window ma ganata nathi, skip thay). Kul **3**.
- Teen e teen sacha => **+10**. Koi pan khoto athva khali (na dabavelu) => **-5**.
- Jo 3 Question puri thay te pehla game puro thay (window adhuri) to **koi points nahi**.
- Chalu karti vakhte baaki Question ochha hoy (3 puri thavani shakyata na hoy) to chalu nathi thatu.
- Points je Round ma Streak shuru karyu e Round ma jama thay.

### Comeback Booster (Host button)
Host ek Question mate Booster chalu kari shake (5-50%, default 25%). Sauthi ochha Score vala Online Players (jemne ochha ma ochha 3 jawab aapya hoy) ne e Question ma **sacho jawab double (+2 vadhu, kul +4)** ane **khota jawab ni saja nahi (-1 ne badle 0)**. Biji var dabavo to Off.

## Zone
- Host Room banavti vakhte (athva Lobby ma) **Zone ni list** nakki kare. Default list: શક્તિનાથ, ભોલાવ, મંગલદીપ, ઝાડેશ્વર, અંકલેશ્વર (max 24 Zone, ek naam 40 akshar sudhi).
- Player Join karti vakhte **Zone fakt Host ni list ma thi dropdown thi pasand kare**. Free typing nathi; list ma na hoy tevo Zone server ne reject kari de (error: "Host એ આપેલા Zone માંથી જ તમારો Zone પસંદ કરો."). Pacho aavto Player (token) ne chhut.
- Player screen par **Zone vs Zone** live battle batavtu nathi (code ma khali). Host / Projector par Zone-wise progress dekhay.
- **Zone Winner** = jena Players no **sarerash (average) Final Score** sauthi vadhu. Barabar hoy to kul Score vadhu valo. Jo best sarerash **0 ke ochho** hoy to Zone Winner **koi nahi**.

## Winners
Reveal no kram: **1 Line, 2 Line, 3 Line, 4 Line, 5 Line, Full House, 3rd Score, 2nd Score, Overall Champion, Zone Winner.**
- **Line** = 5x5 ma 12 line (5 row, 5 column, 2 diagonal), jema badha khana **green (sacha)** hova joie. Player **Claim** button dabave; Claim ni sachai Claim dabavta j nakki thay.
- "N Line" Claim karo to 1..N-1 Line pan sathe nondhay (darek potani sachai par).
- **Claim time rule:** darek category ma **sauthi pehlano sacho (valid) Claim** jite. Ek var valid thay pachhi te badalto nathi. Khoto Claim pachhi fari karo to navo time ganay. Winner no samay game start thi ganay ane Host ne reveal par dekhay; bilkul sarkho samay hoy to Tie dekhay.
- **Full House** = Card na badha 25 khana green.
- **3rd / 2nd / Overall Champion** = Final Score na kram. Tie: vadhu sacha, pachhi ochha khota, pachhi je pehla Join thayo.

## Host / Projector controls
- **Host Dashboard** + **Projector** overlay (alag screen par). Projector par Round badge, Question, Timer, Wheel, QR, Winner screens, Zone-wise progress.
- Controls: Start, Spin, Pause / Resume, Skip Timer, Question Time, Undo Spin, Start Box, Next Round, Reveal, Next Winner, End.
- Host Tools: Test Players (Bots) - Lobby ma nakli Players add karine pre-test, "Bots play" sathe full dry-run; Kick / Rename Player; Online Players ni sankhya; Life Lines On/Off; Blur-to-Clear photo Questions On/Off; Comeback Booster; Round naam / Box points edit; Colour Theme (Game ane Projector); Zone list edit; Scratch Card note.
- **Backup:** Host nu browser room nu backup rakhe che. Server sleep / restart thay to Host game **Restore** kari shake.
- **Hall of Fame:** Host ne browser ma (localStorage) saved Winners ni yadi; CSV download.

### Certificates ane Excel report
- Result Reveal pachhi darek Winner nu **Certificate**: Host PNG athva badhanu ek **PDF**; Player potana phone par pan potanu Certificate joi / download kari shake.
- Host Certificate edit kare: Title, Event, Signer, Colour, **Logo** ane **Signature** (photo upload athva haath thi sahi).
- **Event Report (PDF)** ane **Excel Report (`quiz-report-<RoomCode>.xlsx`)** (Winners, Zones vagere sheets) Host Dashboard thi download.

## Question format
Questions `questions.txt` ma (default) athva Host Create Room vakhte textbox ma lakho. Excel / CSV / TXT thi Import pan thay (Column A = Question, B = Answer, C = Image, D = Audio; "Sample Excel Template" download).

```
Round 1
Gujarat ni rajdhani kai? :: ગાંધીનગર
Gujarat no sauthi lambo dariyakinaro kyo? - ગુજરાત
photo wali prashna [img:q1.jpg] :: Jawab
geet olkho [audio:sample.mp3] :: Jawab
(... Round 1 ma kul 5 Question)
Round 2
...
```
- Format: `Question::Answer`, athva `Question - Answer`. (Ek j `:` hoy to te pan chale.)
- `Round 1` ... `Round 7` (athva `રાઉન્ડ 1`) lakhi darek Round ma **barobar 5** Question. Round line vagar 35 Question hoy to krame 5-5 vahenchay. `#` athva `//` thi sharu thati line ignore.
- **Darek jawab alag (unique)** hovo joie - sarkha jawab be Round ma hoy to Create Room ma error aave.
- Photo: `[img:file.jpg]` (file `public/qimg/` ma) athva `[img:https://...]`. Audio: `[audio:file.mp3]` (file `public/qaudio/` ma) athva `[audio:https://...mp3]`. Photo Question ma Blur-to-Clear (dhire dhire spasht) Host On/Off kari shake.

## Scratch Card (Result pachhi)
Host "Scratch Card Reveal" kare tyare darek Player ne potanu **Scratch Card** (ungali thi ghasvu) male: Level ni image + Head + preranadayi lines + 1 tip + Host ni note. Level **Net (Final) Score** par thi nakki thay.

| Level | Image | Tier | Net Score |
|---|---|---|---|
| L1 | `public/scratch/level1.png` | 👑 જ્ઞાન સમ્રાટ | 56+ |
| L2 | `public/scratch/level2.png` | 🌟 જ્ઞાન ચેમ્પિયન | 40-55 |
| L3 | `public/scratch/level3.png` | ⭐ તેજસ્વી તારલો | 28-39 |
| L4 | `public/scratch/level4.png` | 🚀 ઉગતો સિતારો | 14-27 |
| L5 | `public/scratch/level5.png` | 🌱 નવું અંકુર | 1-13 |
| L6 | `public/scratch/level6.png` | 🔥 સંઘર્ષ યોદ્ધા | 0 |
| L7 | `public/scratch/level7.png` | 💪 હિંમતવાન | below 0 |

Image badalva mate same naam thi file replace karo. (Flat upload hoy to project root ma pan chale.)

### `messages.json`
- `levels` = barobar **7** items (upar thi niche, moti `min` thi nani). Darek ma: `min` (ochha ma ochho Final Score; chhella level ma `null`), `emoji`, `tier` (naam), `head` (heading), `texts` (preranadayi lines) ane `spiritual` (adhyatmik lines). Player na naam + Room code thi ek `texts` ane ek `spiritual` line fix thay. First level jena `min` <= Score te lagu; koi na hoy to chhello level.
- `tips`: `manyWrong` (3+ khota), `fewWrong`, `missed` (4+ chukaya jawab), `invalid` (khota Claim), `noClaim` (Line banti hati pan Claim na kari) ane `default` (list). **`{n}`** = sankhya (khota / chukaya jawab vagere) ma badlay. Eman thi ek tip Player ne dekhay.
- `messages.json` ane `player.html` ni andar no built-in **fallback (`SC_DEF`) ma same values** che. `messages.json` na 7 levels / tips structure khoto hoy to Player fallback vapre. Ek badalo to biju pan same rakho.

## Run / Deploy
```
npm install
npm start          # http://localhost:3000
```
- **Render (free):** GitHub repo -> New Web Service -> Build `npm install` -> Start `npm start`. Public URL badha players ne aapo.
- **Ek j event mate:** `ngrok http 3000` (laptop chalu rakhvu padse).
- Darek game ni **alag repo / alag Render service** rakho (ek ma bijani files upload na karo).
- **Host login:** `admin` / `gyan2026`. Badalva mate `server.js` na top par `HOST_ID` / `HOST_PW`, athva environment variables `HOST_ID` / `HOST_PW`.
- **Limitation:** data server ni RAM ma rahe che. Restart/redeploy thay to rooms clear. 500-700 players mate Render free plan nu load-test nathi thayu; moti event pehla 5-10 (pachhi 100-200) players sathe rehearsal karo, ane paid plan vichari juo.
- Players: login nathi. Name + Avatar + Room Code (QR/link) nakhi Join; **Zone Host e aapel list ma thi j pasand karvo (navo Zone type karvano nathi)**. Same Name + same Zone ek room ma ek j var; duplicate name "Name (2)" bane.

## Files
- `server.js` - backend (Express + Socket.IO), badhi game logic
- `host.html` - Host dashboard + Projector (overlay)
- `player.html` - Player screen
- `config.json` / `messages.json` / `layout.json` - settings, Scratch Card messages, layout
- `package.json` - dependencies (express, socket.io)

