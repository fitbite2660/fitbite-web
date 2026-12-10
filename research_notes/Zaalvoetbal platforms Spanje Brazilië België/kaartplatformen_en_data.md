# Kaartplatformen voor zaalvoetbal/futsal en databronnen om er één te bouwen voor België

Research date: 10 December 2026. Method note: WebFetch could not reach metadata.vlaanderen.be, lzvcup.be, opendata.brussels.be or arenaapp.app.br from this session (the hosts are outside the session's allowed network). Fetching was then stopped, as instructed. All findings below come from web-search result pages and their summaries, not from full page reads. Numbers should be checked on the live pages before they are reused in a final report.

## 1. Which platforms use a map as the core interface for futsal/football (Spain, Brazil, Europe, Belgium), what is on the map and who pays?

### Takeaway
Map-first court finders exist in Brazil (Minha Quadra, NaRede, Kourt, Arena App) and Spain (Playtomic, Timpik, plus municipal open-data apps). Almost all of them earn from venues through a booking commission (about 0–5% in Brazil) or a SaaS subscription (about €100–350/month at Playtomic). Player-side fees exist too (Playtomic €0.29 per online payment; Footy Addicts builds platform cost into a £2–8 per-player game price). In Belgium, several small player-matching apps exist (Gaùcho, SquadUp, myfootball.be, FootyScout, Freekick), but none was found that combines halls, leagues, open games and players on one map.

### Cited Findings

**Brazil**
- **Minha Quadra**: a map search to find, compare and book futsal courts online, with real-time availability. Its futsal page listed 25 futsal arenas in 2 cities, with prices from R$110/hour. Covers football, futsal and other sports. — [minhaquadra.com.br/esportes/futsal](https://www.minhaquadra.com.br/esportes/futsal/); [app.minhaquadra.com.br](https://app.minhaquadra.com.br/)
- **Arena App** ("Reserva a quadra. Pega o jogo."): for players there is a map, search by sport and Pix payment. For arenas, the free plan charges **5% per paid booking** and the "Profissional" plan charges **0% commission** (the subscription price was not in the snippet). — [arenaapp.app.br](https://arenaapp.app.br/) (search summary only; direct fetch blocked)
- **NaRede**: find futsal and other courts, filter by sport and city, and see the address, map and contact for each court. Players can rent with Pix and build teams ("Monte Times e Jogue"). Has a mode for court owners to receive bookings. Commission % not found. — [naredeapp.com.br](https://naredeapp.com.br/); [naredeapp.com.br/encontrar-quadras](https://naredeapp.com.br/encontrar-quadras)
- **Kourt**: says it launched "the first collaborative map of sports courts in Brazil" in 2024 and maps public and private courts. It matches players by level and sport, offers tournament and ranking tools, and has a match section (/partidas). Its courts page showed "116 quadras encontradas" and the homepage claimed "150+ quadras mapeadas" (both snapshots, dates unknown). Arena owners get an agenda, finances, customers, QR check-in, subscription plans and reports in one dashboard; plan prices not found. — [kourt.com.br/sobre](https://kourt.com.br/sobre); [kourt.com.br/quadras](https://kourt.com.br/quadras); [kourt.com.br/partidas](https://www.kourt.com.br/partidas); [App Store: Kourt](https://apps.apple.com/br/app/kourt/id6756223369)
- **Appito**: book a society, futsal or football court, in some cases paying the rent in the app. — [Apple App Store story](https://apps.apple.com/br/story/id1328907509)
- **Aluga.com.br**: a classifieds-style category for futsal court rental. — [aluga.com.br](https://m.aluga.com.br/aluguel/esporte--lazer-e-jogos/quadras-de-esporte/quadra-de-futsal-149514)

**Spain**
- **Playtomic** (Madrid; mainly padel/tennis/pickleball): players pay a **€0.29 commission on every online payment** (introduced "since March 1", date in the 2024 era). An older article reported a 4% fee on a €30 booking (old). A 2026 comparison says sports centres pay a **monthly subscription of about €100–€350**, depending on plan and number of courts. The same comparison says Playtomic's futsal coverage is limited. — [padelindoorcenter.com](https://padelindoorcenter.com/novedades-en-la-app-de-playtomic/); [bookrgo.app 2026 guide](https://bookrgo.app/blog/reservar-pistas-futbol-baratas); [bookrgo.app padel apps 2026](https://bookrgo.app/en/blog/mejores-apps-reservar-pistas-padel); [marketing4ecommerce](https://marketing4ecommerce.net/asi-es-playtomic-la-empresa-espanola-lider-en-reserva-de-instalaciones-deportivas-en-la-que-ha-invertido-rafa-nadal/)
- **Playtomic traction (2025)**: about $400M in transactions (+51% YoY) and about $34M net revenue (+38% YoY). A September 2025 figure was €346M in transactions and €29M net revenue. CB Insights lists 2025 revenue as $33.77M. One source gives 6,700+ partner clubs, 4M registered users and 66 countries. UK players booking rose from 76,695 (Jan 2025) to 172,564 (Dec 2025), and UK "Open Matches" (join games with strangers across clubs) doubled to about 90,000/month. — [insider.fitt.co](https://insider.fitt.co/?p=21118); [CB Insights](https://www.cbinsights.com/company/playtomic/financials); [Playtomic UK release](https://padel-22.prowly.com/447213-uk-padel-participation-more-than-doubled-in-2025-as-sport-breaks-into-the-mainstream); [Playtomic raised 56M€](https://marketing4ecommerce.net/playtomic-cierra-una-ronda-de-56me-con-la-que-impulsar-su-app-de-reserva-de-pistas-deportivas/)
- **Timpik** (Spain): a 2018 article said it took **10% of each payment** and had a virtual wallet. 2026 comparisons list Timpik as free for players, suited to futsal and mainly for finding players, without court-management tools. The 10% figure is probably outdated. — [MuyPymes 2018](https://www.muypymes.com/2018/06/18/preparate-para-el-mundial-con-estas-aplicaciones-deportivas-ii); [bookrgo.app 2026](https://bookrgo.app/blog/reservar-pistas-futbol-baratas)
- **Munimad (Madrid)**: an app built on Madrid's municipal open data that shows the city's sports teams, futsal included. — [datos.gob.es Munimad](https://datos.gob.es/en/aplicaciones/munimad-deportes-de-madrid)

**UK / Europe**
- **Footy Addicts** (UK, "find games near me"): players pay per game, with listed prices of about **£2–£8 per person**. The price covers VAT (20%), payment processing, pitch hire, operating costs and grassroots reinvestment. A Footy Addicts blog puts the payment gateway fee at **4.3% + 20p**. A third-party blog says hosts who charge give the platform a small percentage, and free games are possible. It formerly used a top-up wallet. — [Footy Addicts: What do I pay for?](https://footyaddicts.uservoice.com/knowledgebase/articles/1998847-what-do-i-pay-for); [Payment fee logic](https://footyaddicts.uservoice.com/knowledgebase/articles/1870441-payment-fee-logic); [Charged more than cost](https://footyaddicts.uservoice.com/knowledgebase/articles/1952971-charged-more-than-cost-of-the-game-why); [byfarthegreatestteam.com](https://www.byfarthegreatestteam.com/posts/footy-addicts-the-way-to-play-unlimited-football/); [App Store](https://apps.apple.com/us/app/footy-addicts-play-football/id980967349)
- **Playfinder** (UK/IE facility booking): earns a booking fee added to the facility price. A third-party, unverified estimate puts it at $1–5 per booking. — [Idea Usher](https://ideausher.com/blog/develop-a-sports-booking-app-like-playfinder/); [Dealroom](https://app.dealroom.co/companies/playfinder)
- **Fubles** (IT): no results found.

**Belgium (existing players, likely competitors or partners)**
- **Gaùcho**: free; find or organise a football/futsal match near you in Belgium (pickup games, not fixed teams). — [gauchoapp.be](https://gauchoapp.be/en/)
- **SquadUp**: free iOS/Android app to organise a futsal match with open spots and give the hall. Its guide says Facebook groups are still the main channel for "ploeg zoekt speler / speler zoekt ploeg". It says no Flanders-wide matching platform exists yet, and that "Matchmaking Vlaanderen" is being developed for Sport Vlaanderen (undated, so check). — [squadup.be futsal](https://squadup.be/en/find-futsal-players-nearby.html); [squadup.be ploeg zoekt spelers](https://squadup.be/nl/guides/ploeg-zoekt-spelers.html)
- **myfootball.be**: free player/club classifieds that also cover zaalvoetbal/futsal. — [myfootball.be](https://myfootball.be/)
- **FootyScout**: Flanders/Brussels amateur players-to-clubs, a free PWA in beta, focused on field football. — [footyscout.app](https://www.footyscout.app/); [news article](https://www.footyscout.app/nieuws/speler-zoekt-voetbalploeg)
- **Freekick.be**: says it is "het grootste voetbalnetwerk van België". — [freekick.be](https://freekick.be/nl/home)

### Inferences
- The proven monetisation pattern is **venue-side**: a free tier with about a 5% booking commission, or a paid tier with 0% commission plus a subscription (Arena App, Playtomic €100–350/month). Player fees are small (€0.29 per transaction) or bundled into per-game prices (Footy Addicts). For a Belgian zaalvoetbal map, most sporthallen are municipal and booked through the gemeentelijke sportdienst, so booking commissions will be hard early on. Sponsored pins and featured listings for private halls, plus organiser or league tools, are more realistic first revenue streams.
- The Belgian market has fragmented player-matching apps but apparently **no map combining halls + leagues + open games + players**. That combined layer is the gap.
- Kourt's model ("collaborative map" plus matches plus tournament tools for arenas) is the closest analogue to the intended Belgian product.

### Gaps
- Arena App Professional plan price, NaRede and Kourt commissions and subscription prices: the pages could not be fetched.
- "Quadra Livre" (named in the brief) did not appear in any results, so its existence and model are unverified.
- Fubles, and NL/FR players (e.g. Urban Soccer, Le Five map views): not researched within the tool budget.
- Exact Spanish "pistas de fútbol sala cerca de mí" map products beyond Playtomic, Timpik and Munimad were not found.

## 2. Directory/listing business models for sports facilities (featured listing fees, lead fees, booking commissions, sponsored pins), with concrete numbers

### Takeaway
Published numbers range from about $12–24/month for a basic or featured league listing (SoccerWire), to $200–250/month per location for featured placement on a venue-type platform (Worka, a workspace platform), to €3,495/year for a VIP directory package and $24,000+/year for supplier lead-generation directories. Booking platforms use commissions of about 0–10% or SaaS fees of about €100–350/month.

### Cited Findings
- SoccerWire league directory: **basic listing $12/month, featured listing $24/month** (featured listings appear above non-featured ones in search). — [soccerwire.com](https://www.soccerwire.com/?p=35699)
- Worka featured listings (workspace venues, a loose analogy): **$200–$250 per month per location**. — [intercom.help/worka](https://intercom.help/worka/en/articles/16947996-featured-listings)
- Sports Venue Business directory: VIP sponsor package **€3,495 / £3,180 / $4,195 for 12 months** (2022 rate card). — [Media Pack 2022](https://sportsvenuebusiness.com/wp-content/uploads/2022/02/Sports-Venue-Business-Media-Pack-2022.pdf)
- Sports Venue Calculator (B2B leads for suppliers of sports facility builders): **from $24,000/year**. — [sportsvenuecalculator.com/for-businesses](https://sportsvenuecalculator.com/for-businesses/)
- Booking commissions: Arena App **5% per paid booking** on the free plan, 0% on Pro ([arenaapp.app.br](https://arenaapp.app.br/)); Timpik **10%** (2018, [MuyPymes](https://www.muypymes.com/2018/06/18/preparate-para-el-mundial-con-estas-aplicaciones-deportivas-ii)); Playtomic **€0.29 per online payment** paid by players ([padelindoorcenter.com](https://padelindoorcenter.com/novedades-en-la-app-de-playtomic/)) plus a **€100–350/month** club subscription ([bookrgo.app](https://bookrgo.app/en/blog/mejores-apps-reservar-pistas-padel)); Playfinder about $1–5 booking fee per booking (unverified, [Idea Usher](https://ideausher.com/blog/develop-a-sports-booking-app-like-playfinder/)).
- Other pricing pages seen but not detailed: PlayEasy ([go.playeasy.com/pricing-page](https://go.playeasy.com/pricing-page)), FindSportClub ([G2](https://www.g2.com/products/findsportclub-com-register/pricing)), SlopitchCentral "promote your business" ([slopitchcentral.com](https://slopitchcentral.com/en/promote-your-business)).

### Inferences
- For a Belgian niche map, a realistic price ladder is: free basic pin (needed for coverage); about €10–25/month "featured" for private halls, futsal clubs or leagues (in line with SoccerWire); local sponsor pins or banners per region. Commissions only become possible once online booking exists. These are analogies, not Belgian market data.

### Gaps
- No Belgian or Benelux published featured-listing prices for sports venues were found.
- No sponsored-pin (map ad) price for sports maps was found.

## 3. Belgian open data on sports infrastructure (Flanders, Brussels, Wallonia), licences and OSM coverage

### Takeaway
**Wallonia** has the best open dataset: **Cadasport** (SPW), CC BY 4.0, CSV/GeoPackage/FileGDB/REST, updated September 2025, with disciplines and accessibility. **Flanders**: the authoritative database is **Spakki** (Sport Vlaanderen), which is not openly accessible (local authorities only). A "Sportaccommodaties in Vlaanderen via POI-service" dataset (updated quarterly) exists, but download/WFS availability is unclear and its licence was not confirmed. **Brussels**: only a City of Brussels dataset ("Infrastructures sportives gérées par la Ville de Bruxelles") was found; contents and licence not verified. **OSM** has a clear tagging scheme (leisure=sports_centre for the building, leisure=pitch + sport=futsal for the courts), but completeness for Belgian halls is unknown.

### Cited Findings

**Flanders**
- Sport Vlaanderen publishes "Sportaccommodaties in Vlaanderen via POI-service" (EN: "Sports facilities in Flanders via POI service"). It includes sporthallen among the venue types, covers location, address and detail links, and is updated quarterly. The data.europa.eu snippet showed an empty distribution list. — [metadata.vlaanderen.be record](https://metadata.vlaanderen.be/srv/api/records/6e1686a2-4c8c-4a30-93da-0bff7cae21b6); [data.europa.eu](https://data.europa.eu/data/datasets/72a8e602-6a4d-46b1-a776-c8c6fcc041c3?locale=en)
- The general POI WFS (Digitaal Vlaanderen) is at `https://geo.api.vlaanderen.be/POI/wfs`, with the licence "Gebruiksrecht geografische webdiensten". The sports layer name was not identified. — [Geopunt catalogus WFS POI](https://www.geopunt.be/catalogus/webservicefolder/8fb25692-9b81-4cbd-9d92-4653bfbad7a8); [wfs.michelstuyts.be](https://wfs.michelstuyts.be/service.php?id=393&lang=en)
- A roughly 5-year-old Digitaal Vlaanderen feedback thread says sports-facility POIs could be viewed on Geopunt but **not downloaded/WFS**, and that users should contact the source agency. This may be outdated. — [feedback.informatievlaanderen.be](https://feedback.informatievlaanderen.be/t/poi-data-beschikbaar-via-wfs/275)
- **Spakki** is Flanders' sports infrastructure database, accessible via the Spakki portal "op dit moment enkel voor lokale besturen". Owners and operators are to get access to their own parts later. — [sport.vlaanderen Spakki](https://www.sport.vlaanderen/nl/wij-helpen-bij-sportinfrastructuur/spakki/)
- A parliamentary answer (Schriftelijke vraag nr. 590, Bart Van Opstal, 16 January 2026) says the Spakki database is not integrally accessible. Publicly relevant data for all of Flanders can be consulted on the Sport Vlaanderen website, and several "Mijn Gemeente" apps can search and visualise sports infrastructure per municipality. — [docs.vlaamsparlement.be](https://docs.vlaamsparlement.be/files/pfile?id=2282190)
- The Vrijetijdsmonitor publishes counts of sportaccommodaties, but they are not comparable with Spakki because the counting method changed in November 2022. — [vlaanderen.be vrijetijdsmonitor](https://www.vlaanderen.be/vrijetijdsmonitor/nl/alle-themas/infrastructuur/aantal-sportaccommodaties)

**Brussels**
- opendata.brussels.be has the dataset "Infrastructures sportives gérées par la Ville de Bruxelles" (City of Brussels only, not all 19 municipalities). Fields and licence were not verified (fetch blocked). — [opendata.brussels.be dataset](https://opendata.brussels.be/explore/dataset/infrastructures-sportives-gerees-par-la-ville-de-bruxelles/?flg=fr-fr)
- The City of Brussels lists its sports halls and stadiums online and in a Guide du Sport 2024–2025 PDF. — [brussels.be sports halls](https://www.brussels.be/sports-halls-and-stadiums); [Guide du Sport 2024-2025](https://www.brussels.be/sites/default/files/bxl/Guide%20du%20Sport%202024-2025v2.pdf)
- sport.brussels / be.brussels host a regional directory of clubs and facilities (FR/NL/EN). No open dataset or licence was found. — [be.brussels faire du sport](https://be.brussels/fr/loisirs-evenements-sports/faire-du-sport)

**Wallonia**
- **Cadasport** (SPW) is the cadastre of sports infrastructure. It geolocates public sports facilities run by local authorities or associations, with accessibility and disciplines. **Licence CC BY 4.0**, updated September 2025, CSV in EPSG:31370, plus GeoPackage, FileGDB and REST service listed on data.europa.eu. — [Géoportail Wallonie Cadasport](https://geoportail.wallonie.be/catalogue/6e98d3fb-974e-4e1a-8e79-d3256fc20dd5.html); [data.europa.eu Cadasport](https://data.europa.eu/data/datasets/https-geodata-wallonie-be-id-6e98d3fb-974e-4e1a-8e79-d3256fc20dd5?locale=en); [metawal record](https://metawal.wallonie.be/geonetwork/srv/api/records/b5936bab-c5b9-444f-b20e-ffa961480a12)
- An older (2021) OpenDataSoft copy on SPI Digital Wallonia has coordinates and site types, including "salle de sport" entries such as halls omnisports in Visé, Flémalle, Huy and Tilff. — [spi-digitalwallonia.opendatasoft.com](https://spi-digitalwallonia.opendatasoft.com/explore/dataset/infrastructures-sportives/)
- ODWB has "FWB AGS Centres Sportifs locaux 2024" (a list of recognised local sports centres; coordinates not verified). — [odwb.be](https://www.odwb.be/explore/dataset/fwb-ags-centres-sportifs-locaux-2024-version-open-data/)

**OpenStreetMap**
- OSM wiki (sport=futsal): use **leisure=sports_centre** for a whole building with an indoor court and **leisure=pitch** for individual courts. Put sport=* on the pitches, not on the building. Multi-sport values are semicolon-separated (e.g. `sport=futsal;basketball;volleyball`). Indoor surfaces are parquet or synthetic. — [OSM wiki Tag:sport=futsal](https://wiki.openstreetmap.org/wiki/Tag:sport=futsal); [Tag:building=sports_centre](https://wiki.openstreetmap.org/wiki/Tag:building=sports_centre); [Key:sport](https://wiki.openstreetmap.org/wiki/Key:sport)
- Real example: an OSM node "Indoor" tagged `leisure=sports_centre` + `sport=paddle_tennis;futsal`. — [openstreetmap.org/node/8664595509](https://www.openstreetmap.org/node/8664595509)

**Comparable foreign open data (for benchmarking)**
- Madrid: open datasets "Instalaciones deportivas básicas municipales" (location, transport, contact, hours, surfaces, georeferenced) and "Centros deportivos municipales (polideportivos)". The 2026 Carta de Servicios counts 647 installations. Málaga publishes a dedicated "Instalaciones deportivas – Fútbol sala" dataset. — [datos.gob.es básicas](https://datos.gob.es/catalogo/l01280796-deportes-instalaciones-deportivas-basicas-municipales1); [datos.gob.es polideportivos](https://datos.gob.es/catalogo/l01280796-deportes-centros-deportivos-municipales-polideportivos1); [Madrid Carta 2026](https://www.madrid.es/UnidadesDescentralizadas/Calidad/CARTAS%20SERVICIOS/SistemaCartasServicio/07%20CS_ServiciosDeportivos/DEFINITIVA/Cartel-CS%20ServDeportivos2026.pdf); [datos.gob.es Fútbol sala (Málaga)](https://datos.gob.es/en/catalogo/l01290672-instalaciones-deportivas-futbol-sala)

### Inferences
- **Quickest fill strategy**: (1) Wallonia from Cadasport (CC BY 4.0, commercial reuse allowed with attribution); (2) Flanders and Brussels from an OSM Overpass extract of `leisure=sports_centre` and `building=sports_centre` within Belgium, plus `leisure=pitch` with `sport~"futsal|soccer|multi"` and `indoor=yes`/`covered=yes`. OSM data is ODbL: commercial use is allowed, but attribution is required and derived databases must be share-alike (from general OSM knowledge; ODbL terms were not fetched in this session). (3) Add halls that appear in LZV Cup venue pages, then let halls and clubs claim and correct their pins (crowdsourcing as in Kourt).
- Overpass query sketch (unverified, test on overpass-turbo):
  `area["ISO3166-1"="BE"]->.be; ( nwr["leisure"="sports_centre"](area.be); nwr["building"="sports_centre"](area.be); nwr["leisure"="pitch"]["sport"~"futsal"](area.be); ); out center tags;`
- Flemish data is the bottleneck: Spakki is closed, and POI download was historically not offered. Ask Sport Vlaanderen directly for a reuse arrangement, or use the POI WFS if the sports layer is exposed (licence "Gebruiksrecht geografische webdiensten" needs checking for commercial use).
- Number of courts per hall is probably not available in any open set. Cadasport has disciplines; OSM can have separate pitch objects but coverage is unknown.

### Gaps
- Confirmed licence and download format of the Flemish "Sportaccommodaties via POI-service" dataset: the metadata page could not be fetched.
- Whether the POI WFS currently exposes a sports layer, and its layer name.
- Field list and licence of the Brussels dataset; no regional (19-municipality) Brussels dataset found.
- Actual OSM coverage count for Belgian indoor halls (taginfo/Overpass not run).
- Exact Cadasport fields (e.g. number of courts, indoor/outdoor flag).

## 4. Can league fixtures (LZV Cup, VZVB, RBFA futsal) be pulled automatically to show "who plays where this week"?

### Takeaway
LZV Cup pages have a predictable, ID-based URL structure (team calendars, team overviews, sporthal detail pages), and each team calendar offers an **iCalendar (iCal) subscribe link**. That makes per-team fixture ingestion technically easy. No terms of use or API were found, so permission from LZV should be asked before scraping. VZVB and RBFA futsal were not researched in detail.

### Cited Findings
- LZV Cup team pages list each team's matches by month (date, time, opponent, score, venue), with a handleiding and an **iCalendar link** to subscribe. Example URL pattern: `https://www.lzvcup.be/teams/calendar/{teamId}`. — [lzvcup.be/teams/calendar/1000](https://www.lzvcup.be/teams/calendar/1000)
- Team overview pattern: `https://www.lzvcup.be/teams/overview/{id}`. — [lzvcup.be/teams/overview/256](https://www.lzvcup.be/teams/overview/256)
- Sporthal detail pattern: `https://www.lzvcup.be/sportshalls/detail/{id}` (example: Sporthal De Veiling, Oostende, with address and contact). Halls are reached via Competities, then region, then "Sporthallen". — [lzvcup.be/sportshalls/detail/399](https://www.lzvcup.be/sportshalls/detail/399)
- LZV Cup regions (news articles, possibly outdated): Oost-Vlaanderen (Aalst, Dendermonde, Gent, Oudenaarde, Waasland); West-Vlaanderen (Brugge, Kortrijk, Middenkust, Roeselare, Waregem); Limburg (e.g. West Limburg). Teams get their calendar and a login for registering players in August. — [Waaskrant](https://www.waaskrant.be/sport/zaalsport/23743-liefhebbers-zaalvoetbal-cup-komt-naar-oost-vlaanderen); [KW.be](https://kw.be/sport/andere-sporten/zaalvoetbalbond-lzv-cup-hervat-de-competitie/)
- Other local leagues publish series and team lists on their own sites (e.g. BZVC reeksindeling 2024-2025; ZVC Leuven Central). — [bzvc.be](https://www.bzvc.be/index.php?kind=ploegen); [zvcleuvencentral.be](https://www.zvcleuvencentral.be/ploegen)

### Inferences
- A workable pipeline: crawl the `/sportshalls/detail/{id}` pages once to geocode LZV halls, then subscribe to the team iCal feeds (each event carries the venue), and aggregate them per hall and per week. This gives a "who plays where this week" layer. Because iCal links are offered for public subscription, consuming them is lower-risk than HTML scraping, but a written OK from LZV Cup vzw is advisable. They could also be a partner: their halls and teams fill the map.

### Gaps
- LZV Cup terms of use, robots.txt and current season (2026–27) number of regions and teams: the site could not be fetched.
- VZVB and RBFA (futsal) fixture data availability and terms: not researched within the tool budget.

## 5. Technical stack and map-provider pricing for a small site

### Takeaway
For a small site, Mapbox GL JS gives **50,000 free web map loads/month** (then $5.00 per 1,000 for 50k–100k loads). Google Maps Platform's Dynamic Maps free cap is about **10,000 loads/month** (since the March 2025 change), then about $7 per 1,000. An open stack (Leaflet or MapLibre with OSM-based tiles) avoids per-load fees entirely.

### Cited Findings
- Mapbox pricing page: GL JS **up to 50,000 map loads/month free**, then **$5.00 per 1,000** for loads 50,001–100,000, with lower rates at higher volume. A map load is counted each time a Map object initialises; interactions inside the map are not counted separately. One third-party guide notes the free tier needs a card on file. A blog claiming $0.50/1,000 contradicts the official rates. — [mapbox.com/pricing](https://www.mapbox.com/pricing); [stratega.co](https://stratega.co/blog/tool-friday-mapbox/); [storerocket.io](https://storerocket.io/learn/how-to-use-mapbox-api-free); [superdupr.com](https://superdupr.com/blog/mapbox-pricing)
- Google Maps Platform: since March 2025 the free usage is a per-SKU monthly cap, about **10,000 free Dynamic Maps loads/month, then about $7 per 1,000**. Another source still cites the older $200 credit (about 28,500 loads) and mentions subscription plans (e.g. "Pro: $1,200/month"). Sources conflict, so verify on Google's page. — [woosmap.com](https://www.woosmap.com/blog/alternative-to-mapbox); [nextbillion.ai](https://nextbillion.ai/feeds/blog/map-pricing); [apievangelist.com (Nov 2026)](https://apievangelist.com/2026/11/18/google-maps-vs-mapbox-a-monthly-plan-or-a-meter-per-api/)
- Free tile API options and free map-view quotas are compared in a 2026 Geoapify overview. A 2026 geospatial-stack overview covers PostGIS, MapLibre, Mapbox, deck.gl, Protomaps and Overture Maps as current options. — [geoapify.com free maps API](https://www.geoapify.com/free-maps-api/); [ttlab blog](https://ttlab.hopto.org/blog/culture/2026-05-16-geospatial-stack-2026-postgis-maplibre-mapbox-deckgl-kepler-protomaps-overture-h3-deep-dive?lang=en)

### Inferences
- Recommended for a Belgian MVP: **MapLibre GL JS or Leaflet** front-end, vector tiles from a free tier (Mapbox 50k loads, or a tile provider such as Geoapify or MapTiler) or **self-hosted Protomaps PMTiles** (no per-load cost), plus **PostGIS** or Supabase for halls, teams and games with geoqueries ("halls within 15 km"). Expected cost at small scale: €0/month for maps. Belgium is small, so a self-hosted Belgium extract is cheap to serve.
- Avoid Google Maps for the base map. The free cap (about 10k loads) is the lowest and per-load prices are the highest. It may still be useful for Places/geocoding only if needed.
- The public OSM tile servers (tile.openstreetmap.org) have a usage policy that discourages heavy commercial use. This comes from general knowledge and was not verified in this session, so a commercial site should use a tile provider or self-host.

### Gaps
- What stack the cited competitors (Kourt, Minha Quadra, Gaùcho, SquadUp) actually use: not discoverable without fetching their sites.
- Exact current MapTiler/Geoapify free quotas: not extracted.
