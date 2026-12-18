# Analizator rachunków

Pilnuje stałych opłat: co miesiąc tworzy listę rachunków, przypomina przed terminem, a asystent AI odhacza zapłacone na podstawie wiadomości tekstowej albo głosowej.

![Analizator rachunków](grafika.png)

## Jak działa

**`rachunki-nowy-miesiac.json`** (co godzinę): od 25. dnia miesiąca tworzy rachunki na kolejny miesiąc z listy stałych opłat. Obsługuje raty z datą końca, opłaty co 2 miesiące i krótszy luty. Nie robi duplikatów i nadrabia, jeśli komputer był wyłączony.

**`rachunki-przypomnienie.json`** (raz dziennie): niezapłacone rachunki zaległe i te z terminem w ciągu 7 dni trafiają w jednej wiadomości na Telegram, posortowane po terminie (🔴 po terminie / DZIŚ, 🟡 jutro, ⚪ data). Ta sama lista idzie do asystenta głosowego.

**`rachunki-asystent-ai.json`**: dwa webhooki dla asystenta AI. Pierwszy zwraca listę niezapłaconych rachunków, drugi oznacza wybrany rachunek jako zapłacony i wysyła potwierdzenie na Telegram. Mówię „zapłaciłem wodę”, asystent dopasowuje rachunek i wywołuje webhook.

## Ciekawsze rozwiązania

- **Webhooki zabezpieczone kluczem** w nagłówku (Header Auth).
- **Przypomnienie nie przepada, gdy komputer jest wyłączony.** Pierwsza wersja odpalała się o 8:00 i przez kilka tygodni nic nie przychodziło, bo komputer o tej porze bywał wyłączony, a Schedule Trigger nie nadrabia pominiętych uruchomień. Teraz wyzwalacz działa co godzinę, a „bramka” w Data Table (`Rachunki_log`, data wysłania) przepuszcza tylko pierwsze uruchomienie dnia po 7:00. Wpis do logu powstaje dopiero po udanym wysłaniu, więc nieudana próba powtórzy się za godzinę.
- **Dni do terminu liczone w strefie Europe/Warsaw** (Luxon: `startOf('day')` + `diff`), żeby rachunek na jutro nie zmienił się w „dziś” przez przesunięcie UTC.
- **Potwierdzenie nie blokuje zapisu.** Gdy Telegram nie odpowie, rachunek i tak zostaje odhaczony, a asystent dostaje prawdziwą informację, że operacja się udała.
- **Ponowienia i gałąź błędu.** Powiadomienie na Telegram ma 3 próby co 5 sekund. Jeśli wszystkie zawiodą, błąd trafia do tabeli `Bledy_powiadomien`, a asystent dostaje odpowiedź `powiadomienie: nie_wyslane` i mówi o tym na głos.
- **Obsługa złego ID.** Gdy asystent poda ID rachunku, którego nie ma w tabeli, webhook odpowiada `status: nie_znaleziono` zamiast udawać sukces.

**Technologie:** n8n · Data Tables · Webhook · Filter · Sort · Aggregate · Code (daty w Luxonie) · Telegram · Retry On Fail · Error Output

Pliki: [`rachunki-nowy-miesiac.json`](rachunki-nowy-miesiac.json) · [`rachunki-przypomnienie.json`](rachunki-przypomnienie.json) · [`rachunki-asystent-ai.json`](rachunki-asystent-ai.json)
