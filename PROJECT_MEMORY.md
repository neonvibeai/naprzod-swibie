# PROJECT_MEMORY.md — LKS Naprzód Świbie (1952)

## 1. Stack i środowisko
- **Architektura:** Vanilla HTML5 + CSS3 + JavaScript (SPA z przełącznikiem trybów) + Node.js HTTP server (`server.js`) oraz Vercel Serverless Functions (`api/`).
- **Hosting:** Vercel (`https://www.naprzodswibie.pl`, repozytorium `neonvibeai/naprzod-swibie`, gałąź `main`).
- **Uruchamianie lokalne:** `npm start` (`node server.js` na `http://localhost:8090`).

## 2. Struktura widoków i kluczowych plików
- `index.html` — główny szablon aplikacji podzielony na dwa tryby (`body.mode-club` oraz `body.mode-academy`):
  - **Ekran powitalny (Split-Screen Gateway `#portalGateway`):** wybór między **Strefą Klubu (Seniorzy — Klasa B)** a **Szkółką Piłkarską (Akademia)**.
  - **Nawigacja (`#mainHeader`) i Hero (`#hero`):** dynamiczne tło (`#heroBgLayer`), licznik do najbliższego meczu (`#matchCountdown`) oraz szybkie skróty.
  - **Widok Klubu (`[data-view="club"]`):**
    - `#rozgrywki` — Centrum Meczowe Live (ostatni wynik, następny mecz, pełna tabela Klasy B Zabrze, terminarz wszystkich kolejek).
    - `#aktualnosci` — aktualności klubowe i relacje meczowe z modalem artykułu (`#newsModal`).
    - `#druzyna` — kadra seniorów podzielona na rozwijane kategorie (akordeon: Bramkarze, Obrońcy, Pomocnicy, Napastnicy) + sztab.
    - `#historia` — oś czasu historii LKS Naprzód Świbie od 1952 roku.
    - `#wsparcie` — pakiety sponsorskie, Klub 100 oraz baner B2B z linkiem do `https://neonvibesstudio.com`.
  - **Widok Szkółki (`[data-view="academy"]`):**
    - `#o-szkolce`, `#grupy` (Skrzaty, Żaki, Orliki, Młodziki), `#treningi`, `#faq`, `#dolacz` (deklaracja PDF + zapisy).
  - **Wspólne sekcje i modale:** `#kontakt`, stopka z przełącznikiem trybu oraz modal zgłoszeniowy (`#formModal` / `#clubForm`).
- `styles.css` — pełny arkusz stylów (zmienne CSS dla barw zielono-czarno-białych/złotych, animowane piłki 3D SVG w tle, responsywność `< 768px`, kadrowanie zdjęć Hero: Szkółka `50% 15%`, Seniorzy `50% 20%`, `min-height: max(650px, 85vh)` bez dodatkowego przyciemniania).
- `app.js` — logika przełączania widoków, odliczanie do meczu (`updateMatchCountdown`), pobieranie i parsowanie danych z `/api/90minut`, renderowanie tabeli/terminarza (układ `flex-row`: herb obok dwuwierszowej nazwy `Naprzód / Świbie`), akordeon kadry oraz obsługa formularza.
- `assets/` — używane zasoby: `logo-klub.png`, `logo-szkolka.png`, `hero-senior.png`, `hero-academy.png`, `deklaracja-czlonkowska.pdf`.

## 3. Działające integracje i zmienne środowiskowe (tylko nazwy)
- **Formularz kontaktowy i zapisy (`api/contact.js`, `POST /api/contact`):**
  - Wysyłka e-maili przez bibliotekę `resend` (`new Resend(process.env.RESEND_API_KEY)`).
  - Nadawca (`from`): `LKS Naprzód Świbie <kontakt@naprzodswibie.pl>`.
  - Odbiorca (`to`): `naprzodswibie@o2.pl`.
  - Odpowiedź (`reply_to` / `replyTo`): adres e-mail podany przez użytkownika w formularzu (`#formEmail`).
- **Wyniki i tabela na żywo (`api/90minut.js`, `GET /api/90minut`):**
  - Pobiera i parsuje tabelę oraz wszystkie kolejki z `90minut.pl` (`liga15135.html`, dekodowanie `iso-8859-2`, cache `s-maxage=180`).
- **Zmienne środowiskowe:** `RESEND_API_KEY`.

## 4. Ustalenia projektowe i reguły pracy
- **Zasada nadrzędna:** Ignoruj stare pomysły, pracuj wyłącznie na obecnym kodzie. Nie uruchamiaj `npm run build` ani `git push` po drobnych poprawkach wizualnych — sprawdzam zmiany na żywo przez `npm run dev`.
- W kafelkach meczowych nazwa `Naprzód / Świbie` jest zawsze w osobnym bloku pionowym po prawej stronie herbu (`flex-row`, bez zawijania słowa „Świbie" pod herb).
- Na urządzeniach mobilnych (`< 768px`) nie przyciemniaj zdjęć w tle dodatkowymi gradientami i zachowuj punkt kadrowania `50% 15%` (Szkółka) oraz `50% 20%` (Seniorzy).
