# Radar zleceń z AI

Zamiast codziennie przeglądać dziesiątki ofert na portalach dla freelancerów, dostaję na Telegram tylko te, które do mnie pasują, razem ze szkicem odpowiedzi i propozycją stawki.

![Radar zleceń](grafika.png)

## Jak działa

1. **Co 30 minut** sprawdza, czy lokalny model AI (Ollama) działa. Jeśli nie, przebieg kończy się po cichu, a zlecenia czekają na kolejny.
2. **Zbiera zlecenia z trzech źródeł:**
   - maile z ofertami (Freelancer.com, Useme), rozbijane na pojedyncze zlecenia: tytuł, budżet, opis, link;
   - publiczne API Freelancera (projekty z ostatnich 6 godzin w wybranych kategoriach);
   - kanał RSS z działem ogłoszeń na forum n8n (tylko posty „HIRING” z ostatnich 7 dni).
3. **Sprawdza konkurencję.** Dla zleceń z maila dopytuje API Freelancera o liczbę złożonych ofert (mail jej nie podaje). Zlecenia z ponad 40 ofertami odpadają, a liczba trafia do wiadomości.
4. **Odsiewa** zlecenia już widziane i te z budżetem poniżej progu (przeliczanym na USD).
5. **AI ocenia każde zlecenie:** kategoria pracy, czerwone flagi, powód, proponowana stawka i ocena dopasowania 0–10.
6. Do zleceń z oceną **7+** i bez czerwonych flag drugi model pisze **szkic oferty**, a trzeci tłumaczy go na polski, żebym wiedział, co wysyłam.
7. Wynik trafia na Telegram: ocena, źródło, budżet z liczbą ofert, powód, stawka, link i szkic.

## Ciekawsze rozwiązania

- **Model nie może zmyślać.** Prompt szkicu zawiera listę faktów o mnie i zakaz wymyślania czegokolwiek spoza niej.
- **Kategoria i czerwone flagi wyznaczają sufit oceny.** Model najpierw ustala, na czym polega praca (nie po słowach kluczowych z tytułu), potem szuka flag: spam i łamanie regulaminów, wymóg mieszkania poza UE, praca tylko za prowizję lub udziały, wąskie systemy branżowe, praca poza profilem technicznym. Każda kategoria i flaga ma maksymalną ocenę, a model ma się zmieścić pod najniższą z nich.
- **Podwójny bezpiecznik w filtrze.** Lokalny model nie zawsze trzyma się sufitu: w teście dał ogłoszeniu z flagą „NIE PRACA” (podział przychodów zamiast wynagrodzenia) ocenę 8 zamiast najwyżej 2. Dlatego filtr nie ufa samej ocenie i wymaga dwóch warunków naraz: ocena 7+ **oraz** brak flag. Gdy model pomyli się w jednym polu, drugie zatrzymuje zlecenie.
- **Stawka z uzasadnieniem, ale tylko dla mnie.** AI szacuje godziny pracy przy mojej stawce (ok. 25 USD/h) i proponuje kwotę w widełkach budżetu z krótkim argumentem, np. „300 USD - ok. 12 h: diagnoza, konfiguracja, testy”. Przy flagach wpisuje „nie dotyczy” z powodem. Szkic oferty celowo nie zawiera ceny, żebym mógł ją sprawdzić przed wysłaniem.
- **Liczba ofert bez scrapowania.** Link z maila zawiera adres projektu (`seo_url`), po którym publiczne API Freelancera zwraca statystyki ofert. Jeśli projektu już nie ma, zlecenie przechodzi dalej z „ofert: ?”, zamiast zatrzymać przebieg.
- **Wykrywanie zmiany formatu maila.** Jeśli przyszedł mail z ofertami, a parser nie znalazł w nim żadnego zlecenia, dostaję alarm (raz na mail), zamiast cichej awarii.
- **Code node tylko do parsowania** treści maili. Reszta to natywne node'y n8n (HTTP Request, RSS, Remove Duplicates, Filter, IF, Edit Fields, Information Extractor).

**Technologie:** n8n · Ollama · Information Extractor · Basic LLM Chain · Freelancer API · RSS · Gmail · Telegram

Plik: [`radar-zlecen.json`](radar-zlecen.json)
