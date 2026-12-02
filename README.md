# Web-Tresci – treści strony 11. FMP

Treści strony 11. Forum Matematyków Polskich edytowane w Sveltia CMS: strony, ważne daty, opłaty,
komitety, partnerzy, poprzednie Fora, nagrody i prelegenci (Markdown i YAML) oraz obrazy.
Program (sesje, referaty, sale) nie jest tutaj: przychodzi z backendu.

- Panel redakcji: <https://ptm-zjazd.github.io/Web-Core/admin/>. Kod panelu i jego konfiguracja
  są w repozytorium `Web-Core` (`public/admin/config.yml`), nie tutaj. Dzięki temu token redaktora nie
  pozwala zmienić żadnego kodu działającego na stronie.
- Stronę buduje `Web-Core`. Po każdej zmianie na `main` workflow `przebuduj-strone.yml` uruchamia build
  w `Web-Core`. Nowa wersja jest na stronie po kilku minutach.
- Wpis niezgodny ze schematem (np. brak tytułu) zatrzymuje build. Strona zostaje wtedy w poprzedniej
  wersji, a błąd widać w Actions repozytorium `Web-Core`.
- Surowy HTML w Markdownie jest przy budowie usuwany (rehype-sanitize).

## Struktura

| Katalog | Zawartość |
|---|---|
| `strony/` | „O wydarzeniu” na stronie głównej (`o-wydarzeniu`), Edukacja (`edukacja`), Pobyt (`pobyt`, `miejsce`, `dojazd`, `noclegi`, `gdansk`, `na-miejscu`), O Forum (`o-forum`, `komitet-naukowy`, `komitet-organizacyjny`, `organizatorzy`, `kontakt`): wstęp, nagłówek i treść (Pobyt), zestawienie (etykieta – tekst), listy (etykieta – wartość – dopisek, z linkiem, np. „Otwórz w mapach” – bez osadzonej mapy), obrazy w `strony/obrazy/`. Linki w treści piszemy od korzenia strony, np. `/program/edukacja/` |
| `strony-tekstowe/` | strony ze stopki: Polityka prywatności, Deklaracja dostępności, O stronie – tytuł, zdanie pod nim, „Ostatnia zmiana”, sekcje (kotwica, nagłówek do spisu treści, treść: akapity, listy „- ”, linki `[tekst](adres)`; tabelka klucz–wartość); pola `_en` – wersja angielska |
| `wazne-daty/terminy.yml` | terminy – jedno źródło: oś czasu na głównej (z linkiem na karcie), „Najbliższy termin”, zgłaszanie sesji, terminy, tabela opłat, blankiet i schodki zwrotu w Rejestracji, „Na miejscu” w menu w czasie Forum |
| `oplaty/oplaty.yml` | kategorie i stawki (puste – „XX zł”), co obejmuje opłata, uwagi, blankiet przelewu (wzór, bez numeru rachunku), schodki zwrotu przy rezygnacji; daty przez identyfikatory z Ważnych dat |
| `komitety/` | komitet naukowy i organizacyjny (osoby; strona sortuje alfabetycznie) |
| `partnerzy/partnerzy.yml` | organizatorzy (PTM i UG z linkiem – trafiają do stopki), patroni i sponsorzy |
| `os-czasu/os-czasu.yml` | O Forum: oś czasu „Fora i zjazdy od 2006 roku” (data, typ, nazwa, krótka nazwa, kiedy, miasto, link); 11. Forum strona dopisuje z Ważnych dat |
| `nagrody/nagrody.yml` | `ogloszeni` – czy pokazywać laureatów (strona Nagrody i strona główna) |
| `prelegenci/` | wykłady plenarne i laureaci nagród (`rodzaj`, `nagroda`, `nagrodaKrotka`, `grupaNagrody`, `wystapienie` – identyfikator wykładu w programie): biogram w treści pliku, zdjęcia w `prelegenci/obrazy/` |
| `noclegi/noclegi.yml` | Pobyt › Noclegi: propozycje (rodzaj, nazwa, gdzie, cena, link) i rezerwacja (hasło, termin) |
| `o-gdansku/o-gdansku.yml` | Pobyt › O Gdańsku: zdjęcia miejsc (nazwa, opis, jedno ze zdjęć strony, kadr) i „Dalej od centrum” |

Wszystkie wpisy, osoby, uczelnie, terminy i kwoty w tym repozytorium są **przykładowe i zmyślone**
(etap 1 – wygląd strony na danych testowych, nazwy w rodzaju „Prelegent testowy 3”, „Uczelnia testowa 2”).
Przed startem strony podmieniamy je na prawdziwe treści.

Uwaga dla redaktorów: akapit zaczynający się od liczby z kropką (np. „11. Forum…”) Markdown
zamienia w listę numerowaną. Napisz wtedy `11\. Forum…` albo zacznij zdanie inaczej.

## Dostęp dla redaktorów

Redaktor potrzebuje konta GitHub z uprawnieniem *Write* do tego repozytorium (zespół „Redakcja”)
i własnego tokenu:

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** →
   Generate new token.
2. Resource owner: **PTM-Zjazd**. Repository access: **Only select repositories** → `Web-Tresci`.
3. Permissions → Repository permissions → **Contents: Read and write** (Metadata: Read dodaje się sam).
   Nic więcej.
4. Termin ważności: najwyżej 90 dni. Administrator organizacji zatwierdza token.
5. W panelu `/admin/` wybierz „Zaloguj się za pomocą tokenu dostępu” i wklej token.

Token działa tylko na `Web-Tresci`. Nie daje dostępu do kodu strony, backendu ani danych uczestników.
Token bez uprawnienia *Workflows* nie może też zmienić plików w `.github/workflows/`.
Zgubiony token unieważnij od razu w tych samych ustawieniach.

## Sekret do przebudowy strony

Workflow `przebuduj-strone.yml` potrzebuje sekretu **`WEB_CORE_DISPATCH_TOKEN`**:

1. Fine-grained token (najlepiej na koncie administratora technicznego). Resource owner: **PTM-Zjazd**,
   repozytoria: tylko **`Web-Core`**.
2. Permissions → **Actions: Read and write**. Nic więcej, w szczególności bez *Contents*.
3. Web-Tresci → Settings → Secrets and variables → Actions → New repository secret →
   nazwa `WEB_CORE_DISPATCH_TOKEN`.
4. Zapisz w kalendarzu datę wygaśnięcia tokenu. Po wygaśnięciu treści przestaną się publikować
   do czasu podmiany sekretu (nocny build w `Web-Core` nadal działa).

Wyzwalacz to `workflow_dispatch`, nie `repository_dispatch`, bo ten drugi wymaga *Contents: write*
w `Web-Core`.

## Czego nigdy nie commitujemy

- **Danych uczestników**, także testowych: list, eksportów (`*.csv`, `*.xlsx`), katalogu `dane/`.
  W CMS są tylko treści publiczne.
- **Tokenów, haseł i sekretów**, także w treści wpisów.
- **Adresów wdrożeń z kluczami.**

Repozytorium jest publiczne, więc wszystko, co tu trafi, jest od razu widoczne dla każdego.

## Ustawienia do włączenia ręcznie

- [ ] **Ochrona `main`** (Settings → Rules → branch ruleset): zablokuj usuwanie i force push.
      Bez wymogu pull requestów, bo CMS zapisuje bezpośrednio na `main`.
- [ ] **Sekret** `WEB_CORE_DISPATCH_TOKEN` (wyżej).
- [ ] **Bezpieczeństwo** (Settings → Advanced Security): secret scanning i push protection.
- [ ] **Dostęp**: zespół „Redakcja” z uprawnieniem *Write* tylko do tego repozytorium.
