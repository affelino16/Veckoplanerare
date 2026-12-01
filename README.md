# Veckoplanerare

En delad veckoplanerare för ett hushåll. Alla som bor ihop loggar in med sitt eget konto och ser samma vecka: vem som gör vad, vad som ska handlas, vad som ska ätas och vem som är skyldig vem pengar. Ändringar syns direkt hos alla andra, utan att man behöver ladda om sidan.

Byggd i ren HTML, CSS och JavaScript med [Supabase](https://supabase.com) som backend (inloggning, databas, realtid och en Edge Function).

**Live:** <https://affelino16.github.io/Veckoplanerare/> (kräver ett konto i hushållet för att logga in)

## Funktioner

- **Veckovy:** bläddra mellan veckor (med veckonummer) eller hoppa tillbaka till denna vecka.
- **Schema:** en kolumn per person, så att man ser allas vecka sida vid sida.
- **Inköpslista:** gemensam lista där man bockar av varor.
- **Matmeny:** planera vad som ska ätas varje dag i veckan.
- **Utgifter:** lägg in vad du har betalat, så räknar appen ut vem som är skyldig vem (som Splitwise).
- **Betala med Swish:** en knapp öppnar Swish-appen med mottagare och belopp ifyllt, eller visar en Swish-QR-kod. Betalningar kan markeras som gjorda och ångras.
- **Realtid:** allt uppdateras direkt för alla inloggade via Supabase Realtime.
- **Ta bort:** högerklicka (eller håll ned på mobilen) på något du har lagt till.

## Teknik

| Del | Lösning |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript (inga ramverk, inget byggsteg) |
| Inloggning | Supabase Auth (e-post och lösenord) |
| Databas | Supabase Postgres: tabellerna `Profiler`, `Schema`, `Inköpslista`, `Matmeny`, `Utgifter`, `Betalningar` |
| Realtid | Supabase Realtime-kanal |
| Swish-QR | Supabase Edge Function `swish-qr` (Swish tillåter inte anrop direkt från webbläsaren) |

## Köra lokalt

1. Klona repot.
2. Skapa ett Supabase-projekt med tabellerna ovan och slå på Row Level Security.
3. Byt `SUPABASE_URL` och `SUPABASE_KEY` högst upp i `app.js` mot ditt projekts URL och *publishable key*.
4. Starta en lokal server i mappen, till exempel:

   ```sh
   python3 -m http.server 8000
   ```

5. Öppna <http://localhost:8000> och logga in med en användare från ditt Supabase-projekt.

## Filer

- `index.html`: sidans struktur (inloggning och appen)
- `style.css`: utseende
- `app.js`: all logik: inloggning, hämtning och sparande, veckoberäkningar, saldon och Swish
