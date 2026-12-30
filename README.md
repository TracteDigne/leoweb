# leoweb

Kopia av allergiguidenleonor.se som en enkel statisk webbplats, gjord med Leonors tillåtelse. Privat provversion.

- `index.html`: hela sidan
- `stil.css`: färger, typsnitt och layout
- `typsnitt/`: typsnitten (DM Serif Display och Poppins), laddas inte från Google
- `bilder/`: bilder

## Kvar att göra

- Byt bilderna i `bilder/` mot originalen (de här är tagna från skärmen, med låg upplösning).
- Lägg tillbaka logotypen när originalfilen finns (nu står namnet som text).
- Koppla de två formulären (boka möte och köp bok) till en tjänst. De går att prova men skickar inget än (se skriptet i `index.html`).
- Be Leonor bekräfta Swish-numret (070-424 47 87, taget från hennes nuvarande sida).
- Lägg till Facebook-länken (adressen gick inte att läsa från den gamla sidan).
- Ta bort `noindex` i `index.html` när sidan ska publiceras.

## Vid ändringar

Ändra numret efter `stil.css?v=` i `index.html` varje gång `stil.css` ändras, så att besökare inte får gamla stilar.
