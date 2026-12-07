# bulgaria-wikidata — note per Claude Code

## Contesto
- Adattamento alla Bulgaria del progetto `ilselvaggio/italia-wikidata`: mappa Leaflet (GitHub Pages) che confronta gli elementi Wikidata di ogni oblast con gli oggetti OpenStreetMap che hanno il tag `wikidata`.
- Repository: `ivanbranco/bulgaria-wikidata`, **pubblica**, con GitHub Pages attivo (ramo `main`, cartella root).
- L'utente usa GitHub Desktop e **non programma**: rispondi in italiano, in modo conciso, con istruzioni passo passo. Quando modifichi un file, spiega cosa hai cambiato e perché.
- Prima di intervenire, verifica lo stato reale dei file (queste note possono essere superate).

## Come funziona
1. `update.py --region KEY|KEY1,KEY2|all [--max-minutes N]`
   - Scarica da Overpass gli oggetti OSM con tag `wikidata` dentro il rettangolo del confine della regione (da `regions_boundaries.geojson`); se il confine manca, usa `area(...)`. Risultato in `osm/osm_KEY.json`, riusato come cache se il download fallisce.
   - Server Overpass (`OVERPASS_ENDPOINTS`): overpass-api.de, overpass.private.coffee, maps.mail.ru, overpass.kumi.systems. Se esiste la variabile d'ambiente `OVERPASS_URL` (indirizzo completo), quel server viene provato per primo.
   - Controllo età dati: se `timestamp_osm_base` supera `OVERPASS_MAX_AGE_DAYS`, prova il server successivo; se nessuno è aggiornato usa i dati meno vecchi e lo segnala.
   - Interroga Wikidata (SPARQL, `P131*` sulla regione, solo elementi con coordinate e non dismessi).
   - Scrive `data_overpass/data_KEY.geojson`: per ogni elemento `status` = `done` o `missing`, più `group`/`subgroup`/`subcategory` da `category_config.json`. I tipi non mappati vanno in "Other".
   - Aggiorna `metadata.json` e `history.json`. Salta una regione se Wikidata restituisce meno dell'80% degli elementi della volta precedente.
   - User-Agent: `BulgariaWikidataBot/1.3 (https://github.com/ivanbranco/bulgaria-wikidata)`.
2. `index.html`: titolo "Bulgaria OpenStreetMap-Wikidata Overview", interfaccia in inglese (`en-GB`). Legge `regions.json`, `metadata.json`, `regions_boundaries.geojson`, `history.json` e `data_overpass/data_KEY.geojson`. I nomi dei gruppi devono coincidere con `category_config.json`; "Other" compare sia in `update.py` sia in `index.html`. I confini ignorano le feature `Point`. Footer: "Overview by: Michael Wild", "Fork by: ivanbranco", link alla repository.
3. `.github/workflows/weekly_update.yml` ("Weekly Bulgaria Wikidata Update"): cron `0 0 * * 1` (lunedì), `workflow_dispatch` con input `region` (default `all`), esegue `python -u update.py --region ... --max-minutes 300`, passa i Secret `OVERPASS_CH_KEY` e `OVERPASS_URL`, commit automatico di `osm/*.json data_overpass/*.geojson metadata.json history.json`.

## File di configurazione
- `regions.json`: 28 oblast. Chiavi: `blagoevgrad`, `burgas`, `varna`, `veliko_tarnovo`, `vidin`, `vratsa`, `gabrovo`, `dobrich`, `kardzhali`, `kyustendil`, `lovech`, `montana`, `pazardzhik`, `pernik`, `pleven`, `plovdiv`, `razgrad`, `ruse`, `silistra`, `sliven`, `smolyan`, `sofia_city`, `sofia_province`, `stara_zagora`, `targovishte`, `haskovo`, `shumen`, `yambol`.
  - `name` nel formato «bulgaro (inglese)», es. `Пловдив (Plovdiv)`. `osm` = ID relazione OSM + 3600000000.
- `regions_boundaries.geojson`: esportato da Overpass Turbo. L'ID viene letto da `id`, `@id` o `feature.id`, con prefisso `relation/`.
- `category_config.json`: gruppo → `color` + `subgroups` → tipo → lista di QID. Gruppi in inglese: Administration, Culture and leisure, Religion, Settlements, Fortifications and military, Nature and landscape, Residences and buildings, Infrastructure, Archaeology, Monuments. Include `"Chitalishte": ["Q1638962"]`.
- `blacklist.json`: lista di QID da escludere.

## Server Overpass con chiave
- **overpass.ch** (stesso schema di `ivanbranco/tree-osm-qa`): Secret `OVERPASS_CH_KEY` (solo chiave o indirizzo intero). `update.py` costruisce `https://api.overpass.ch/v1/<CHIAVE>/interpreter` e lo mette per primo se `OVERPASS_CH_OVERPASS=1`. Chiave oscurata nei log (`hide_key`), almeno 2,1 s tra due richieste, nessuna richiesta in parallelo; se HTTP 401/403 o quota esaurita, overpass.ch viene escluso per il resto dell'esecuzione.
- Workflow: input `overpass` (`overpass.ch` predefinito, oppure `public servers only`); le esecuzioni pianificate usano overpass.ch.
- `OVERPASS_URL` (facoltativo, indirizzo completo di un altro server) resta supportato.
- Non scrivere mai la chiave in file o messaggi.

## Possibili attività future
- Rinomina cartelle `osm` → `osm_cache`, `data_overpass` → `data` (da fare in un unico commit in `update.py`, `index.html` e `file_pattern` del workflow). Non necessaria.

## Note operative
- GitHub Actions è gratuito per repository pubbliche; limite di 6 ore per job.
- I workflow pianificati si disattivano dopo 60 giorni senza attività nella repository.
- Un'esecuzione `all` annullata o scaduta non salva nulla: meglio lanciare le regioni singolarmente o a piccoli gruppi.
- Dopo modifiche a `category_config.json` o ai nomi dei gruppi, rigenerare i dati con il workflow.
- Prima di ogni commit, verificare che i file JSON siano validi.
