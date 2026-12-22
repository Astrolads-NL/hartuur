# Hartuur — one-pager

Website voor **Hartuur**, een klant van Astrolads. Op de pagina vragen mensen een gesprek van een uur aan met een van vier gesprekspartners: Janco Alblas, Gert van Santen, Paul Wisman en Guido Rijnja. Het belangrijkste doel van de pagina is dat bezoekers het aanvraagformulier invullen.

## Stack

- Alles staat in één statisch bestand, `public/index.html`, met inline styles en kleine `<style>`- en `<script>`-blokken. De foto's staan in `public/images/`. Er is geen build en geen npm.
- Hosting: het Netlify-project `hartuur` op https://hartuur.netlify.app. Dat is gekoppeld aan GitHub `Astrolads-NL/hartuur`, branch `main`. Elke push naar `main` gaat binnen een paar seconden automatisch live. `netlify.toml` publiceert alleen de map `public/` (`publish = "public"`). Dit bestand en `netlify.toml` komen dus niet online.
- Lokaal bekijken: `open public/index.html`. Het formulier werkt alleen op Netlify.

## Live zetten

```
git add .
git commit -m "Omschrijving"
git push
```

## Formulier (Netlify Forms)

- Het formulier heet `hartuur-aanvraag`.
- Velden: `naam`, `email`, `telefoon` (die drie zijn verplicht), `vraag` en `wie[]` (checkboxes voor de vier heren of "Geen voorkeur"). Er is een honeypot-veld `bot-field` tegen spam.
- Het script onderaan `public/index.html` verstuurt het formulier via `fetch('/')`, url-encoded, en toont daarna in het formulier zelf "Dank je wel!".
- Form detection staat aan in Netlify. Inzendingen vind je onder Netlify → Forms, mailmeldingen stel je in onder Forms → Submission notifications.
- Omdat het veld `email` heet, wordt de afzender bij een mailmelding automatisch het Reply-To-adres.

## Ontwerp

- Fonts (Google Fonts): Newsreader voor koppen, Hanken Grotesk voor tekst en Caveat voor de handgeschreven notities.
- Kleuren:

  | Gebruik | Naam | Kleur |
  |---|---|---|
  | Achtergrond | Ivoor | `#F7F4EE` |
  | Tekst | Inkt | `#1F2A31` |
  | Knoppen en CTA | Terracotta | `#A65A3A` |
  | Accent | Bruin | `#8A6A55` |
  | Formuliersectie | Zand | `#EFE8DC` |
  | Footer | Donker | `#24323C` |

- Breedte: secties hebben `max-width: 1240px` met 48px zijpadding, dus de content is 1144px breed. De footer lijnt daarop uit via `calc((100% - 1144px) / 2)`.
- Het topmenu (`#topbar`) blijft bovenaan staan bij scrollen. De menulinks bewegen bewust níét mee met de muis: het magnetische hover-effect is weggehaald. Zet geen `data-magnetic` meer op elementen. Onder "Wie wij zijn" zit een dropdown (`.dd`) met de vier gesprekspartners (naam en rol, zonder foto). Die opent bij hover of toetsenbordfocus; op touchscreens is hij uit en gaat de link gewoon naar `#wie`.
- Persoonlijke pagina's: `public/janco.html`, `gert.html`, `paul.html` en `guido.html`. Dezelfde huisstijl, profielfoto bovenaan (staand), quote, en per kopje precies één foto (staand of liggend mag allebei), geen losse foto's tussen de kopjes. De foto's scrollen bewust níét mee (geen sticky). Alle tekst staat als gewone alinea's, op elke pagina hetzelfde: geen lijstjes in kolommen, kaartjes, labels of kaders, en geen handgeschreven zinnetjes bij de foto's (alleen "naast je, niet tegenover je" onder de profielfoto bovenaan). De polaroids op de homepage linken ernaartoe. De CTA linkt naar `index.html?met=<naam>#aanmelden`; een klein script op de homepage vinkt die persoon dan aan in het formulier.
- Stijl: "human design", net als astrolads.com en Rijnmond Energie. Dus rustig en warm, met full-width foto's en weinig wisselingen van kleurvlakken.
- Volgorde van de secties:
  1. Nav
  2. Hero met de schets van de stoelen
  3. Bomenfoto
  4. "Waar loop jij mee rond?" met vier bubbels
  5. Bergenfoto met quote
  6. "Met wie praat je?" met polaroids van de vier heren
  7. "Zo werkt het"
  8. Bladfoto
  9. "Wij geloven in de kracht van een goed gesprek", met het boek en de lijstjes wel/niet
  10. "Vraag jouw Hartuur aan", met prijzen en formulier
  11. Footer
- Prijs: alleen €250 (geen aparte bedrijfsprijs meer, geen "particulier"). Er staat bewust geen duoprijs op de site.

## Bewuste keuzes (niet terugdraaien zonder te overleggen)

- Geen kleine grijze labels boven de secties en geen nummering (01, 02, ...) bij de stappen.
- De vraag-bubbels staan rustig uitgelijnd, niet scheef of verspringend.
- De motto's van de gesprekspartners staan niet op de homepage.
- De CTA-tekst is overal "Vraag jouw Hartuur aan!".

## Logo

- Beeldmerk (open penseelcirkel) staat vóór het woord "Hartuur": terracotta in de topbar (`images/hartuur-beeldmerk.png`, 32px), ivoor in de footer (`images/hartuur-beeldmerk-ivoor.png`, 28px).

## Footer

- Alleen: logo, slogan, `info@hartuur.nl` en "© 2026 Hartuur". Bewust geen telefoonnummer, plaats of privacyverklaring.

## Mobiel (≤ 760px)

- Topbar: logo links, hamburgermenu (`.hamb`) rechts, vanaf 940px en smaller (het volledige menu past daaronder niet meer op één regel). Het menu (`#hoofdnav`) klapt open onder de topbar, met de vier gesprekspartners direct zichtbaar onder "Wie wij zijn". Sluit bij klik op een link, Escape of breder scherm.
- De mobiele regels staan per pagina in een `@media (max-width:760px)`-blok onderaan de `<style>`, met `m-`-classes op de homepage (`m-sec`, `m-foto`, `m-berg-q`, `m-boek`, ...). Omdat de homepage inline styles heeft, gebruiken die regels `!important`.
- Zijmarge 24px. Bomen- en bladfoto 190px hoog. Quote in de bergenfoto verticaal gecentreerd. Boek gecentreerd. Polaroids van de heren zonder verspringing.

## Verhalen en vragen

- `public/verhalen.html`: vier voorbeeldverhalen (bron: 'Hartuur verhalen 141226'), elk met een anker (`#eigenlijk-iets-anders`, `#martin-evelien-en-de-zeilboot`, `#de-gebroken-vaas`, `#over-wrok-passie-en-depressie`). De vier vraagblokjes op de homepage linken er met een boekje-icoon ("Voorbeeld: …") naartoe.
- Beide pagina's hebben brede foto's (`.band`), bewust andere dan op de homepage: Verhalen het bankje aan zee onder de kop en de vlotten tussen verhaal 2 en 3, Vragen de paraplu op de muur onder de kop. De originelen zijn maar 640px breed; ze zijn met AI-upscaling (EDSR x2) naar 1600px gebracht, licht verscherpt en met een fijne korrel, zodat ze over de volle breedte niet wazig ogen.
- De leiderschapsvraag ("autoritaire – slappe – gezellige – leider") staat bewust zo, met streepjes. De verbeterde typefouten in de verhalen zijn door de schrijvers goedgekeurd.
- In het menu staat een tweede dropdown "Vragen & verhalen" met beide pagina's.
- `public/vragen.html`: lange lijst denkbare vragen (bron: 'Hartuur vragen 141226'), bereikbaar via het menu "Vragen & verhalen" (de losse link onder de blokjes is bewust weggehaald).
- "Zo werkt het" heeft een potloodschets van een trap met vier treden (`images/hoe-trap.png`), in de stijl van de stoelen: vier treden voor de vier stappen. Eerder geprobeerd en afgewezen: tafel met kopjes en zandloper, en de foto van Guido aan tafel.

## Nog open

- [x] WhatsApp: alle vier de "App met …"-knoppen openen een chat (wa.me) met een klaargezet berichtje. "Of app ons direct" en "Stuur een WhatsApp" gaan naar #wie, zodat je daar zelf iemand kiest.
- [ ] Mailadres is `info@hartuur.nl` (staat in de footer). Zet de mailmelding van het formulier naar dat adres; de ontvanger moet de bevestigingsmail van Netlify accepteren.
- [ ] De originele landschapsfoto's in hoge resolutie.
- [x] Klaar voor livegang: `noindex` weg, echte titel, meta description, OG-tags (titel/omschrijving) en de favicon (transparante terracotta PNG `images/favicon.png` en `favicon-32.png`; `apple-touch-icon.png` is ivoor op terracotta) op alle pagina's.
- [ ] Deelplaatje (`og:image`) toevoegen zodra het domein vastligt; dat moet een volledige URL zijn.
- [x] Eigen domein gekoppeld (hartuur.nl, DNS bij TransIP): www.hartuur.nl als primary, A-record `@` → 75.2.60.5, CNAME `www` → hartuur.netlify.app. MX/TXT-records voor de mail laten staan.
- [ ] Nakijken of de zin "Kies je er twee? Dan wordt het een duo-gesprek." blijft, nu er geen duoprijs meer op de site staat.
