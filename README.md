# Web de La Moral (Badalona, 1904)

Web aparador de la Cooperativa La Moral i de l'Associació Amics de La Moral. Té dos objectius:

1. **Reserva el teu espai**: lloguer de la sala d'actes i de la sala polivalent.
2. **Fes-te soci dels Amics de La Moral**: alta a l'associació.

Les activitats i els tallers es publiquen a Instagram (@cooperativalamoral). La web no té agenda pròpia i remet sempre
al correu, al telèfon i a Instagram, que és on treballa la secretaria. No cal actualitzar-la per a la feina del dia a dia.

Publicada a `lamoral.nexsocial.org`. Fet amb HTML, CSS i JS, sense dependències al navegador. Un sol script
(`build.mjs`) munta les pàgines a `dist/`. Els dos formularis van a una funció de Vercel (`api/formulari.js`) que els
envia per correu a la secretaria. No es desa res.

## Estructura

| On | Què |
|---|---|
| `src/pages/` | Una pàgina per fitxer, amb un bloc `<!--meta {...} -->` a dalt |
| `src/partials/` | `<head>`, capçalera i peu comuns |
| `data/espais.json` | Sala d'actes i sala polivalent: textos, mides, fotos i condicions |
| `src/assets/css/site.css` | Estil: calç i estuc de la façana, granat de les fusteries, esgrafiat de 1929 |
| `src/assets/img/` | Fotos en webp + jpg, l'esgrafiat extret de la façana i el plànol del teatre |
| `api/formulari.js` | Formularis: sol·licitud d'espai i alta als Amics de La Moral |
| `vercel.json` | Build (`FINAL=1`), capçaleres de seguretat i redireccions de les adreces antigues |

`agenda.html` i `raco-del-soci.html` només redirigeixen les adreces antigues. Es poden esborrar.
`data/activitats.json` i `agenda.js` ja no es fan servir.

## Canvis habituals

- **Telèfon, correu o Instagram**: `src/partials/footer.html`, `src/pages/contacte.html` i la franja final de `src/pages/index.html`.
- **Dades d'una sala**: `data/espais.json`.
- **Textos dels Amics**: `src/pages/amics-de-la-moral.html`.

Fes commit i push: Vercel la publica en un minut.

## Publicació (Vercel)

1. El `vercel.json` ja defineix el build (`FINAL=1 node build.mjs`) i la sortida `dist`.
2. Variables d'entorn perquè funcionin els formularis:
   - `GMAIL_USER` = `lamoralcoop@gmail.com`
   - `GMAIL_APP_PASSWORD` = contrasenya d'aplicació de Google (cal la verificació en dos passos al compte)
   - opcional `FORMULARI_DESTI` si els formularis han d'anar a una altra bústia
3. Domini: `lamoral.nexsocial.org` amb un CNAME cap a Vercel, configurat a IONOS.
4. **La web encara no s'indexa** (`noindex`). Quan es doni per definitiva, canvia el build a
   `FINAL=1 INDEXAR=1 node build.mjs` i, si canvia el domini, afegeix `SITE_URL=https://…`.

Sense les variables de Gmail, els formularis responen «encara no està actiu» i mostren el correu de contacte.

## Local

```bash
node build.mjs            # genera dist/ amb les marques ⚑ visibles (mode revisió)
FINAL=1 node build.mjs    # genera dist/ com en producció
npm run dev               # genera i serveix a http://localhost:4321
```

## Pendent de confirmar amb La Moral

- NIF i domicili de l'Associació Amics de La Moral (política de privacitat, responsable de les altes).
- Avantatges reals dels Amics (preus reduïts, tarifa reduïda de sales, prioritat de places).
- Font exacta del plànol del teatre (catàleg de teatres del Barcelonès).

## Fotos i drets

- Fotos històriques: L'Abans i Museu de Badalona (botiga, 1934, foto Nyssen). La foto de la botiga porta la marca
  d'aigua del Museu de Badalona: cal demanar-ne permís o una còpia neta.
- Façana amb la bandera i junta: Tomeu Ferrer (L'Independent de Badalona).
- Detall de l'esgrafiat de la façana: blog Redescubriendo Barcelona (2019).
- Taula rodona dels 120 anys: Badalona Comunicació.
- Medalla dels Amics de La Moral: perfil d'Instagram de La Moral (cal l'original en alta resolució).

**Abans d'anunciar la web en obert cal el permís dels autors o substituir-les per fotos pròpies.**

## Privacitat

No hi ha galetes, analítica ni recursos de tercers, excepte el mapa d'OpenStreetMap a Contacte. Les tipografies
(Libre Caslon Display, Libre Caslon Text i Public Sans, llicència OFL) se serveixen des del mateix domini.
El formulari d'alta no demana el DNI ni el compte bancari.
