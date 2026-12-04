# Git-logg

Klistra in utskrifter och svara på frågorna. Det här är din dokumentation av dagens arbete.

## 1. Utgångsläget
Skriv ut `git log --oneline --graph --all` direkt efter att du klonat. Klistra in här:

```
* 5a5841d (HEAD -> main, origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

## 2. Merge utan konflikt
Klistra in `git log --oneline --graph --all` efter merge:

```
*   f8c6d19 (HEAD -> main) Merge branch 'meny-nyheter'
|\  
| * b4c75ff (meny-nyheter) Lägg till kanelbulle på menyn
* | ad6eddc Lägg till telefonnummer
|/  
* 5a5841d (origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

Fråga: Vad är skillnaden mellan en *fast-forward*-merge och en merge som skapar en egen merge-commit? Svara med egna ord:
Fast-forward är när ingen annan commit skapats förutom i nya grenen som återansluts till main (samma linje). Egen merge är när olika commits skapats i olika grenar som sedan återsluts (2 spår som går isär sedan slås ihop).

## 3. Konflikten
Klistra in filen med konfliktmarkörerna, precis som den såg ut innan du löste den:

```
# Öppettider

Vardagar: 07–18
<<<<<<< HEAD
Helger: 10–17
=======
Helger: 09–18
>>>>>>> oppettider-sommar
Röda dagar: stängt
```

Fråga: Vad betyder `<<<<<<< HEAD`, `=======` och `>>>>>>> grennamn`?
HEAD pekar på main eller branchen med senaste commit som man står i: i det här fallet jämförs senaste committen i main från fast-forward-merge (HEAD) med ändringen i den andra branchen. '=======' separerar de två ändringarna så man kan jämföra direkt.

Hur löste du den, och varför blev det så?
Jag skrev in en ny öppettid för helger och löste/committade mergen på det sättet.

## 4. Ångra
Vad är skillnaden mellan `git restore`, `git revert` och `git reset`? Vilken är säkrast när ändringen redan är pushad?
Git restore tar bort ändringar innan commit, revert går tillbaka till gammal commit (men bevarar historiken med ny commit). 
Reset går tillbaka till tidigare commit men uncommittar/kastar alla ändringar, testade det nu och lärde mig den hårda vägen efter att ha kört reset --hard samtidigt som jag skrev detta xD
Om ändringen är pushad är det säkrast med git revert (hash) och push igen, vilket täcker för oavsiktligt dubbel-fel.

## Förklara varför man aldrig ska committa en `.env`:
.env innehåller systemspecifik och känslig data som API-nycklar, committar man dessa syns de för alla,
vilket är big no-no för säkerhet och för att andra inte ska få problem med deras lokala configs.

## 5. Pull request
Länk till din pull request (på ditt eget repo):
https://github.com/Atwan-Sha/Atwan-m5-dag09-git-grenar/pull/1

## 6. Reflektion
Vad är det värsta som kan hända om man kör `git push --force` på en gren som andra använder?
Man skriver över andras arbete och historik utan att det går att återställa.

