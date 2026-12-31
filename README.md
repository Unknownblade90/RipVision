![RipVision](brand/ripvision-pasica.png)

# RipVision 1.4

### Show a card. Your stream shows the hit. 🎴

**RipVision** turns a card-opening stream into a show: hold a card up to your camera and its name, rarity and price appear on screen in a moment, with effects for the big pulls, team battles, pull games and a prize wheel your viewers can verify.

## [⬇️ Download RipVision 1.4 for Windows](https://github.com/Unknownblade90/RipVision/releases/latest/download/RipVision-1.4-windows.zip)

Free · no account · no Python needed · unzip and run `RipVision.exe`

[VirusTotal report: 0 of 64 vendors flagged the file (31 December 2026)](https://www.virustotal.com/gui/file/0ac97542456dc4427ab37217a82e7ef7dfb5f84f11e6f3970cbfbb1bd9d3aa34)

🌐 **Website:** [ripvision.net](https://ripvision.net) — video, features, cameras and safety report

**Created and designed by Unknownblade**

## New in 1.4

- **Two new card games:** Cyberpunk TCG (Retail and Beta) and Dragon Ball Super Fusion World (27 main sets and starter decks)
- **Prices from Europe or the USA:** choose Cardmarket or TCGplayer for each game, and which price you show
- **English names** for Japanese and Chinese Pokémon sets and cards, with the original name beside them

## Highlights

- five card games: Pokémon, ONE PIECE, Riftbound, Cyberpunk TCG and Dragon Ball Super Fusion World; switch between them with one click
- the cards fill the whole picture, your face sits in a corner
- phone or webcam; phone picture in Full HD, 2K or 4K
- YouTube, Kick and Facebook, also several at once
- five ready-made themes that set up the whole look with one click
- fifteen stream frames and twenty card name frames, you can also import your own
- effects for battles and expensive cards, plus your own effects that are added to OBS
- 1 vs 1 battle, Pull game with a player table, opening queue and a prize wheel with a draw anyone can verify
- sound meter, chat, last cards and recording on one page
- wide or upright stream
- app in English, Slovenian and Croatian

## Download and start

1. Download `RipVision-1.4-windows.zip` with the link above or from **Releases**.
2. Unzip the whole folder to a place of your choice. Do not run the program from inside the ZIP.
3. Double-click **RipVision.exe**. The app opens in your browser at `http://127.0.0.1:8420`. You do not need to install Python.

The program has no digital signature, so Windows may show an "unknown publisher" warning. Choose **More info → Run anyway** only if you downloaded the file from this page.

Close the app with **Close the app** at the top right. It does not close during a stream or a recording. Closing only the browser tab leaves the app running.

## What you need

- Windows 10 or 11
- OBS Studio 28 or newer; you can install it in the first step of the setup guide
- a phone or a webcam for the cards, and optionally one for your face
- internet to download cards and prices, for a phone as a camera and for streaming

## Language

Choose ENG, SLO or HR at the top right. The change is immediate and covers the whole app, including the texts on the stream, the draw proof and the way prices are written. Names of cards, sets and rarities stay in the language of the cards; Japanese and Chinese Pokémon names also get the English name where it is known. Names of people and prizes stay as you type them.

## First setup

The setup guide takes you through seven steps. You can open it again from **Settings**.

| Step | What you do |
| --- | --- |
| **System** | choose the data folder and connect OBS |
| **Platforms** | turn on YouTube, Kick or Facebook and paste the stream key |
| **Cameras** | connect the card camera and the face camera |
| **Cards** | **Download names and prices** |
| **Pictures** | **Download pictures**; the small ones are enough for recognition |
| **Look** | choose a ready-made theme, or a stream frame and a price frame separately |
| **Test** | show a card, check the sound or upload a photo of a card |

## Cards and prices

Choose the game at the top: **Pokémon**, **ONE PIECE**, **RIFTBOUND**, **CYBERPUNK** or **DRAGON BALL**. Each game has its own sets, downloads, prices and sets on the camera. The camera recognizes only cards of the chosen game. During a stream you can switch games faster on the **Live** page.

For ONE PIECE choose English or Japanese cards under **Card language**; for Riftbound English or Simplified Chinese; for Cyberpunk TCG Retail or Beta. Dragon Ball Super Fusion World cards are English. Pick the version printed on your cards. Chinese Riftbound sets have no promo or tournament prize cards, because these often share the picture of the normal card.

### Prices and exchange rate

In **Cards & prices**, under **Prices on the stream**, choose where the price of each game comes from. The change shows at once.

| Source | Prices you can show |
| --- | --- |
| **Cardmarket** (Europe, euros) | lowest offer, average of 1, 7 or 30 days, trend |
| **TCGplayer** (USA, converted to euros) | market, low, mid, high |

- Pokémon, ONE PIECE and Riftbound start with TCGplayer; Cyberpunk TCG and Dragon Ball start with Cardmarket.
- For ONE PIECE, Riftbound and Dragon Ball, a card gets a Cardmarket price only if it can be matched for certain. The others show the TCGplayer price, and the **Live** page says so.
- Cardmarket's price list does not separate languages or conditions: the lowest offer is the cheapest copy in any language and condition. Check expensive cards before you name a price.
- ONE PIECE Japanese uses Cardmarket (non-English edition) and Riftbound Chinese uses CardTrader (lowest offer for a Chinese card). Cards without a reliable price have none.

With **Fresh prices every day** turned on in **Settings**, the prices of the sets on the camera update once a day. You can update them at any time with **Fresh prices** in **Cards & prices**.

The dollar rate is checked at every start and then every 6 hours. The European Central Bank publishes it on working days, so the date is older on weekends and holidays. Without internet the last saved rate is used.

Every version of a card (Alternate Art, Manga, Signature …) is its own card with its own price. Normal and foil versions can be switched on the **Live** page. The most expensive cards sometimes have no market price because they are rarely sold.

Event cards in ONE PIECE often share the picture of booster cards, so keep only the sets you are opening on the camera.

### Downloading

First choose the sets, then what to download. This choice is only for downloading; what the camera recognizes is chosen under **Sets on the camera**.

| Download | What you get |
| --- | --- |
| **Card names and prices** | name, number, rarity, type and price of every card; nothing else works without it |
| **Card pictures** | the pictures the camera uses to recognize a card; small ones are enough |
| **Fresh prices** | new prices only |

**Download everything** gets names and prices first, then pictures. The marks **Names**, **Pictures** and **Recognition** next to each set show what is already there. When a new set comes out, press **Check for new sets**.

## Phone as a camera

### With a QR code (Wi-Fi or mobile data)

1. In **Cameras & OBS** choose **Phone camera** and the picture size.
2. Scan the QR code and open the link in **Chrome**. Brave may stay at Full HD.
3. Allow the camera, keep the page open and the screen on. The app asks how you will hold the phone.

After changing the picture size, scan the code again. The picture travels through VDO.Ninja, no account needed. Do not show the code on stream, because anyone with it can see your camera. If someone else got the code, press **New QR code** under it.

| Picture | Card camera | Face camera |
| --- | --- | --- |
| Full HD | up to 4 GB per hour | up to 1.1 GB per hour |
| 2K | up to 9 GB per hour | up to 3.6 GB per hour |
| 4K | up to 18 GB per hour | up to 7.2 GB per hour |

The stream is at most 1080p. More than Full HD mainly helps with small print and when you zoom in. Full HD is enough for a face in the corner.

### With a USB cable (Android 12 or newer)

This gives the steadiest picture and needs no Wi-Fi.

1. In **Cameras & OBS** choose **Phone on a cable**.
2. **Prepare the phone** (first time only): turn on Developer options and USB debugging. The app shows the steps for Samsung, Xiaomi and other phones. On Samsung, turn off Auto Blocker first if the switch is gray.
3. Choose the quality. The default is **4K · 30 FPS**. 60 FPS is for newer phones; a phone that cannot do it stays at 30.
4. Press **Install and set up**. RipVision downloads the free program Plugcam 0.6.0 (Apache 2.0) from its official page, checks it, installs it, sets it up and starts it. You only confirm the Windows window.
5. Unlock the phone, tick **Always allow** and tap **Allow**.
6. Press **Create scene**.

Only one phone can use the cable. Connect a second phone with the QR code. The quality cannot be changed during a stream or a recording. Turn USB debugging off after the stream if you do not need it.

This option is new and has had limited testing with real phones.

## Webcam

Choose **Webcam** and press **Create scene**. For the card camera RipVision picks the sharpest picture your camera gives smoothly, at its highest frame rate, and shows the size and frame rate next to the camera. If it is below Full HD and your camera can do more, plug it into a USB 3 port, without a hub.

Press **Look again** if a new webcam is not in the list. Some phones also appear as a webcam: Google Pixel with Android 14 or newer, the newest Samsung Galaxy phones, and an iPhone with DroidCam and DroidCam Client for Windows.

## OBS

**Cameras & OBS** guides you step by step: connect OBS, choose the card camera, choose the face camera or **No face camera**, press **Create scene**, check the picture. The picture appears only after the scene is created. Finished steps open with **Change**.

RipVision sets the scene, picture size, stream key and platforms by itself. OBS may be minimized but must stay open. Do not rename the scene RipVision or the sources Card camera, Face camera and RipVision overlay.

## Chat

In **Settings**, press **Show setup** at your platform, enter your channel or stream link and **Save**. The chat is on the **Live** page. A private YouTube stream cannot be shown; use Unlisted. If it says "Sign in to chat", turn off Brave Shields for that page or press **Open in a window**.

## Sound

The sound comes from the microphone OBS uses. Under **Sound on stream** on the **Live** page you see the level and can mute it or choose another microphone. While you speak the bar should reach the yellow part, not the red.

You can also use the phone's microphone: turn on **Use the microphone of this phone** and scan the code again. Mute the other microphone, or viewers hear an echo.

Everything the computer plays also goes to the stream. Turn that off with **Mute** at **Computer sound**.

## During the stream

Everything is on the **Live** page.

- **What are you opening?** switches the game with one click.
- **Sets on the camera** sets what the camera recognizes, up to 12 sets. Fewer sets mean faster and more reliable recognition.
- **Card on stream** shows the recognized card. A card the camera does not recognize can be shown by name or number, for example `Umbreon 161`.
- **Last cards** are below it.
- **Start a new list** clears the scanned cards and the top 3. This cannot be undone.
- **Go live** starts the stream on all platforms that are on, after a checklist and a confirmation.
- **Record** records the same picture and sound to your computer. Nothing is published.

| Key | Action |
| --- | --- |
| `1`–`9` | another version of the card |
| `U` | undo the last card |
| `H` | hide the card now |
| `P` | show a held price |

Keys work when the app window is in front. To hold expensive or doubtful prices until you check them, turn on **Check expensive prices first** in **Settings**.

## 1 vs 1 battle

Two teams open packs, the app adds up the card values and the higher total wins.

1. On the **Live** page press **Set up a battle**, enter the names and press **Start battle**.
2. Show the first team's cards. Each new card is added; the score is at the top of the stream.
3. Switch to the other team with key **T**. You can switch back at any time.
4. Press **End battle** (key **E**). Viewers see the winner, both totals and the best cards.
5. **Hide result** removes it, **Continue battle** resumes.

A card already on stream before the start does not count. A price is saved when the card is shown. **Wrong card**, **Undo** and choosing a version also correct the total. In the list you can change a price, **Move** a card to the other team or **Remove** it. A restart of the app does not delete the battle.

## Effects & games

All effects are on the **Effects & games** page. Only you see the preview. Turn an effect on with its switch and open its settings with **Change**.

| Tab | What you set |
| --- | --- |
| **Battle** | the VS sign, the intro and the winner effect |
| **Top chase card** | effect and sound for expensive cards and for the most expensive card of the stream |
| **List** | who is next to open packs |
| **Wheel** | prize wheel with names and prizes |
| **Pull game** | table of players with their bought pulls |
| **Other** | your own effects; each becomes its own source in OBS |

- **New top card:** a card worth more than all earlier ones on this stream gets a golden light, a fanfare and the sign **NEW TOP CARD** (from 20 €, adjustable).
- **Top 3 cards** of the stream stand in the lower left corner like on a podium.
- **Sound:** six are included, or **Import sound** (MP3, WAV, OGG, M4A, up to 15 seconds). To hear it yourself, turn on **I hear the sounds on this computer too**.

### Pull game

Viewers buy pulls; the table on stream shows the order, whose turn it is and how many pulls they have.

1. Set the **Title of the game**.
2. Set **All pulls**, the number for sale (0 means no limit).
3. Type the players or use **Import list**, for example `Ana Novak, 10` on each line. Up to 200 players.

Turn the game on with the switch in the tab or on the **Live** page. While it is on, card recognition, prices and top cards are paused; you can turn each back on. During the stream use **Start** and **Next**, **One back** to correct a mistake and **Add** when someone buys more pulls. You can finish the game even if not all pulls are sold.

You can choose one of 10 themes or your own colors, one or two columns, the side and the size.

### Cards for the Jackpot wheel

1. In **Effects & games > Pull game** enter the name of the pull game and the number of cards (1 to 200), pick one of 10 designs and press **Save the set**.
2. Press **Save PDF for printing**. Each A4 page has nine cards in real card size (63 × 88 mm). Print at 100 %.
3. In **Prepare the game**, step 4, choose the set.
4. During the game show a card to the camera. The player whose turn it is gets the number.
5. In **Wheel**, at the set press **Use this list**.

**Import background** adds your own design (PNG, JPG, WebP, best 744 × 1039 or larger). Use matte paper or a matte sleeve, because glare can hide the code. Do not mix cards from two sets in one game.

### Opening list

In **Effects & games > List** enter a name and optionally what the person opens. Turn on **Show the list on the stream**; viewers see up to five people. **Finished, next one** moves to the next person. **Import list** adds many people at once from pasted lines, spreadsheet cells, or a CSV or TXT file:

```
Name,Opens
Ana Novak,3 packs
bor99,Elite Trainer Box
```

### Prize wheel

1. In **Effects & games > Wheel** enter the names, one per line (up to 200), or add everyone from the list.
2. Choose the number of prizes (1 to 20) and what each place gets.
3. Choose the rule: the drawn name wins, or the drawn name is out and the last one left gets the main prize.
4. Press **Show on stream**, then **Spin**. **Hide from stream** removes the wheel.

With **Keep spinning by itself until all prizes are given**, press **Start spinning** once; **Pause spinning** and **Continue spinning** control it.

**Fair draw:** before a round the app picks a hidden seed and shows its SHA-512 hash, which you can copy to the chat with **Copy hash for the chat**. When you start, it locks the names and waits for a public random number (drand) that does not exist yet. A word from the chat can be added. After the round the seed is revealed and under **Proofs** you get a file that repeats the whole calculation in a browser. It contains the names from the wheel. **Show proof on stream** shows it to viewers. Without internet you can turn the public random number off; viewers then have to trust that you did not know the result.

## Your own frames and effects

| What | Where | Files |
| --- | --- | --- |
| Stream frame | **Frame & overlay**, **Import frame** | PNG, WebP, GIF, WebM, Lottie with a transparent middle, or a picture with a pure green middle |
| Card name frame | **Frame & overlay**, **Import name frame** | a wide picture without text |
| Effects | **Effects & games**, the import button in each tab | PNG, JPG, WebP, GIF, WebM, MP4, Lottie (`.json`, `.lottie`) |

The largest file is 150 MB. MP4 has no transparency, so it cannot be used for frames or the VS sign. Sound in videos is not played.

## Platforms and stream shape

The app sets everything up in OBS in its own profile `RipVision`. With several platforms at once OBS sends one stream to the app, which splits it without re-encoding, so the app must stay open. Stream keys are kept in the Windows Credential Manager, not in the app folder.

In **Settings** choose **Wide 16:9** or **Upright 9:16** before the stream. Each shape remembers its own frame, face camera, sizes and effect places. For upright, imported frames need 1080 × 1920 pictures. The face camera starts hidden in upright shape.

YouTube shows an upright stream full screen on a phone. Kick does not promise support. Facebook may refuse it, so test with a stream only you can see.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| No camera picture in the app, but the phone shows it | in **Cameras & OBS** press **Create scene** |
| Black camera | unlock the phone and open the camera page; refresh or scan again |
| Picture stays black or freezes | turn off **Sharper and faster video (H.264)** and refresh the phone page |
| Picture stutters | choose a smaller size, turn off VPN on the phone, move closer to the router |
| Picture smaller than chosen | on the phone: gear → **Reset video settings to default**, refresh; or use Chrome |
| New webcam not listed | press **Look again** |
| Port 19350 is busy | close RipVision with **Close the app** and open it again |
| Microphone is silent | check the mute button on the headset and the plug |
| Card not recognized | check the game, card language and sets on the camera, improve the light, keep fingers off the name and art |
| Wrong card | **Wrong card** and choose the right one |
| A button reports an error after an update | close and reopen the app, then press F5 in the browser |

## Backup

Close RipVision and copy `cardstream.db` from your data folder (its location is shown in **Settings**). It holds cards, prices and settings. Do not share it: it contains the private link to your camera. Stream keys are not in it.

## Sources

- **Cards and pictures:** TCGdex; missing English pictures from pokemon-tcg-data
- **ONE PIECE, Riftbound, Cyberpunk TCG and Dragon Ball:** cards and prices from TCGCSV, pictures from TCGplayer
- **European prices:** Cardmarket's public price list
- **English names of Japanese and Chinese Pokémon:** TCGCSV and TCGdex
- **ONE PIECE Japanese:** list and pictures from onepiece-cardgame.com, prices from Cardmarket
- **Riftbound Chinese:** list and CardTrader prices through [OpenRift](https://openrift.app), pictures from the gallery on playriftbound.com
- **Exchange rate:** European Central Bank
- **Phone as a camera:** VDO.Ninja

Card pictures are protected. The app downloads them to your computer and does not include them in the download. RipVision is not affiliated with the card publishers or the services named above.

RipVision was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.

## Licence

Copyright © 2026 Unknownblade. All rights reserved. Free to download and use; no modification, redistribution or sale without written permission. See [LICENSE.txt](LICENSE.txt).
