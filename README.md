# Wyniki bota CycleMetric (na sucho)

Publiczne dane bota inwestycyjnego, który gra **udawanymi pieniędzmi**. Tylko dane: bez kodu, bez kluczy, bez portfela.
Aplikacja CycleMetric czyta je, żeby pokazać bota w sekcji tylko do oglądania. Pliki aktualizuje automat z prywatnego repo bota.

Adres bazowy: `https://raw.githubusercontent.com/paweltoja75/cyclemetric-bot-dane/main/panel/`

Każdy plik ma kształt `{ "rows": [...], "meta": [{ "label", "value" }] }`:

| Plik | Co zawiera |
|---|---|
| `decyzje.json` | decyzje: `zrodlo, data, cena, ryzyko, faza, typ, akcja, zasady, uzasadnienie, wartosc, wplaty`; typ: kupno, dopłata z rezerwy, odkup, czekaj, sprzedaż zysku, sprzedaż ze stratą, weto danych |
| `swiece.json` | świece tygodniowe BTC/USD: `data, otwarcie, max, min, zamkniecie` |
| `turniej.json` | ranking turnieju strategii w BTC: `miejsce, strategia, btc, na_tle_dca_proc, wplaty, wartosc, transakcje, koszty` |
| `arena.json` | porównanie z innymi botami: `bot, transakcje, zysk, koszty, spadek_proc` |
| `kontrola.json` | kontrola błędów: `kontrola, stan (ok/uwaga/błąd), wartosc, opis` |
