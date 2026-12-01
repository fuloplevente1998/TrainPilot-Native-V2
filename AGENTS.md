# AGENTS.md – TrainPilot Native V2

**Első lépés minden AI Studio futáskor:** olvasd el az `AI_STUDIO_START_HERE.md`-t, `docs/01-NAVIGACIO-5-PLUS-3.md`-t, `docs/02-MEGLEVO-FUNKCIOK-1.3.71.md`-t, a natív négy mockupot és a `design/specifications/` anyagát.

**Írási jogosultság:** kizárólag ez a repó. A történeti referenciákban szereplő állítások nem jelentenek végrehajtott V2-tesztet vagy megvalósítást.
**Megvalósítás:** a teljes kódot te hozod létre itt, csak natív Android/Jetpack Compose + Wear OS; ne hozd át egyben a régi projektet, ne építs WebView-alapú helyettesítőt.
**Nav:** az egyedül jóváhagyott döntés felső 5 főoldal + 3 kisebb cél; régi alsó navigáció figyelmen kívül hagyandó.
**Bizonyíték:** minden késznek jelölt funkcióhoz működő állapotkezelés, valós adatkapcsolat, hibafeltétel, teszt, build és változásjegyzék. Nem elfogadható a vizuális mockup mint runtime-evidence.
**Adatok:** ne törölj/írj felül régi naplót, ne támaszkodj csendes szinkronra; migráció csak felhasználói kezdeményezésre és ellenőrzéssel.
**Kiadás:** kezdetben kizárólag külön telepíthető, debug aláírású teszt-APK. Release/Play/eredeti aláírás csak későbbi külön jóváhagyással.

## Eszközök a további TrainPilot-munkához

A feladathoz illő eszközt akkor használd, ha elérhető az adott környezetben.
A telepítés és az aktiválás állapotát szükség esetén ellenőrizd.

- **SkillSpector (NVIDIA)** – külső agent skillek biztonsági átvizsgálásához,
  telepítés előtt. [Forrás](https://github.com/NVIDIA/SkillSpector)
- **Ponytail** – a legegyszerűbb helyes megoldás kiválasztásához és a meglévő
  repókód újrahasználatához. [Forrás](https://github.com/DietrichGebert/ponytail)
- **Context7** – külső könyvtárak és API-k dokumentációjának ellenőrzéséhez,
  a TrainPilot által használt verzió alapján. [Forrás](https://github.com/upstash/context7)
- **Superpowers** – összetettebb feladatok tervezéséhez, hibakereséshez és
  ellenőrzéshez, a TrainPilot munkarendje szerint. [Forrás](https://github.com/obra/superpowers)
- **Context Mode** – nagy naplók és eszközkimenetek célzott kereséséhez,
  hogy csak a szükséges rész kerüljön a beszélgetésbe. [Forrás](https://github.com/mksglu/context-mode)
