# EdgeLab

Rozbal soubory do kořene repozitáře. V Settings → Pages zvol Deploy from a branch → main → / (root) → Save. Otevři publikovanou adresu v Safari a zvol Sdílet → Přidat na plochu. První spuštění vyžaduje internet. Při aktualizaci změň číslo verze v sw.js.

## Rychlý test

Scan → Celé kolo → Spustit nebo Nahrát screenshot → Tiket z výběru. V demu se obsah souboru nečte a nic se neodesílá. Všechny zápasy, pořadí, kurzy, sestavy a statistiky jsou fiktivní. Zvolený zápas z Dnes nebo ruční zadání nahradí aktuální výběr.

Poissonův model používá průměr vlastních xG a soupeřových xGA ve fotbale, v hokeji góly a inkasované branky. Forma a sestavy slouží pro kontext. Edge v procentních bodech = 100 × (p − 1/kurz). EV = p × kurz − 1. Kelly = max(0, EV / (kurz − 1)). Model není kalibrovaný na skutečné výsledky. U Bet Builderu jsou doplňkové hranice odvozené z průměrů. Společný kurz ani EV těchto kombinací nejsou známé.

## Volitelné API

GitHub Pages hostuje klienta. Pro skutečná data je potřeba vlastní server s OCR a přístupem k datům obou kanceláří a statistikám. Server není součástí balíčku. Ve Více → Nastavení API zadej jeho HTTPS adresu a případně krátkodobý přístupový token. Klient zapomene nastavení po obnovení. Na serveru povol CORS pro svou doménu Pages, POST, OPTIONS a Authorization. Klíče dodavatelů patří pouze na server.

Všechny požadavky jsou POST multipart/form-data s polem action a případně Authorization Bearer. Odpověď je JSON s polem matches.

- today vrací dnešní plné záznamy seřazené podle popularity.
- scan dostane soubor image a vrátí rozpoznané zápasy s home, away, h, league a volitelnými visibleOdds.
- matches dostane pole matches jako JSON řetězec ze skenu nebo ručního zadání. Server spáruje a vrátí plné záznamy jako u today. Každý zápas vrať jednou.

Ukázka plného záznamu

```json
{"matches":[{"home":"Arsenal","away":"Chelsea","h":0,"league":"Premier League","time":"18:30","stats":{"values":[[2,1,1.89,1.16,13,5,6,2,11,54],[1,2,1.16,1.89,12,4,5,2,12,46]],"form":["VVPRV","RPVVP"],"h2h":"2–1–2","lineup":"Nepotvrzeno","goalies":""},"odds":[[1.95,1.91],[3.8,3.9],[4.05,4],[1.85,1.9],[1.98,1.92],[1.74,1.8],[2.25,2.3],[4.15,4],[11.3,11],[1.79,1.8],[1.44,1.43],[3.54,3.61]]}]}
```

h je 0 pro fotbal a 1 pro hokej. values obsahuje domácí a hosty v pořadí ukazatelů podle labels v index.html. odds má 12 dvojic [Tipsport, Betano], chybějící cena je null. Vše za základní hrací dobu.

1. Domácí, remíza, hosté (první tři dvojice).
2. Nad a pod 2,5 gólu (hokej 5,5).
3. Oba dají alespoň jeden gól (hokej dva).
4. Nad 3,5 / 4,5 / 5,5 (hokej 6,5 / 7,5 / 8,5).
5. Domácí 2+, hosté 1+, domácí 3+ (hokej 3+, 2+, 4+).
