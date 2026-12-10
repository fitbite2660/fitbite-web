# Revenue models and price benchmarks for amateur team-sport / league platforms in Europe (focus: Belgian zaalvoetbal)

Conventions and caveats (read first):
- FX rates are approximations I assumed, not sourced: 1 GBP = EUR 1.15, 1 USD = EUR 0.86, 1 NOK = EUR 0.085, 1 AUD = EUR 0.56. Converted values are rounded.
- In this session WebFetch was blocked for many domains (twizzit.com, help.spond.com, shop.veo.co, franchise-uk.co.uk did not resolve). All findings come from search-engine extracts of the cited pages, not from full-page reads. Treat exact numbers as "as quoted in the page extract" and verify on the vendor page before using them in a pitch or a financial model.
- "As of" dates: research done 9 Dec 2026. Older data is marked with its year.
- Spain and Brazil are out of scope here (other researchers cover them); Leverade and Timpik show up only as business-model benchmarks.

## 1. Pricing of club/team-management and league software in Europe (what clubs, league organisers and teams pay; payment fees)

### Takeaway
Club software in the Benelux/France costs roughly EUR 0.30 to 5.50 per member per year, or EUR 4 to 25 per team per month. Free tiers are common for single teams, and the "free app + payment fee" model (Spond) sets the price expectation for team organisers. Payment-based models take about 2.5% + EUR 0.20 (Spond, EU, processor cost included) up to 4 to 6% (US-style TeamSnap/LeagueApps). Federation-paid models, where the club pays nothing, also exist (Clubee, Leverade federation plans).

### Cited Findings
**Twizzit (Belgium, market leader in Flemish clubs)**
- Official price list, per member per year, excl. VAT: Smash EUR 3.75 (basic admin and communication), Hattrick EUR 4.75 (pro admin and communication, basic finance), Homerun EUR 5.50 (pro admin, communication and finance). One-off guided onboarding EUR 195 excl. VAT. — [Twizzit pricing](https://twizzit.com/v2/site/pricing)
- Per SoftwareWatcher, these prices assume a 3-year contract. A 1-year contract costs 10% more, and you pay for at least 100 members (so the minimum is about EUR 375 to 550/yr per organisation). — [SoftwareWatcher](https://www.softwarewatcher.nl/twizzit)
- The yearly invoice is based on the maximum number of unique members in the past 12 months. An older ("v1") version of the T&Cs links annual price increases to the Belgian health index. — [Twizzit T&C archive v1](https://twizzit.com/v2/knowledgebase/algemene-voorwaarden/archief/algemene-voorwaarden-v1)
- Twizzit says it has "more than 4,300 clubs & verenigingen" on the platform. — [Twizzit blog](https://twizzit.com/v2/blog)
- GetApp lists "Starting from 3.75 /user per year", which matches the official Smash tier. — [GetApp](https://www.getapp.com/all-software/a/twizzit/)

**Spond (Norway; free app, monetised through payments)**
- Spond Club transaction fee for EUR countries (Belgium, France, Germany, Ireland, Netherlands): 2.5% + EUR 0.20 per transaction, Stripe costs included. — [Spond help: transaction fee](https://help.spond.com/club/en/articles/58192-what-is-the-transaction-fee-in-spond-club)
- By default the club covers the fee. Clubs can choose to pass it on to members. — [Spond Club payments FAQ](https://help.spond.com/en/articles/29621-faqs-requesting-and-receiving-payments-in-spond-club)
- The fee is charged per product in a payment request, so a request with several products carries several fees. — [Spond app payment costs](https://help.spond.com/app/en/articles/118091-payments-costs-in-the-spond-app)
- Bancontact is supported for Belgian members in the Spond app, but Bancontact, iDEAL, Revolut Pay etc. cannot be used for instalments or subscriptions. — [Payments in Spond Club](https://help.spond.com/club/en/articles/177554-payments-in-spond-club)
- Norway: 2.99% + NOK 2 (about EUR 0.17), plus NOK 27 (about EUR 2.30) per paid membership fee for clubs integrated with the Norwegian Sports Federation (NIF). UK: Stripe processing of 2.5% + 20p. — [Spond help](https://help.spond.com/club/en/articles/58192-what-is-the-transaction-fee-in-spond-club); [Spond VAT & fees](https://help.spond.com/club/en/articles/600536-vat-and-fees-what-clubs-need-to-know)
- US Spond Club fee, from a third party: 3.29% + USD 1.00. — [PositionIsEverything](https://www.positioniseverything.net/tools/spond/)
- Spond AS statutory accounts: 2025 total operating revenue NOK 137.6m (about EUR 11.7m), up from NOK 117.5m (about EUR 10.0m) in 2024. Sales revenue was NOK 136.3m (about EUR 11.6m). — [Proff.no](https://www.proff.no/regnskap/spond-as/oslo/dataprogramvare-og-utvikling/IGIB35U009O)
- Spond made a 2025 operating loss of NOK 33.6m (about EUR 2.9m) — [Purehelp](https://www.purehelp.no/m/company/account/spondas/998209218) — and a pre-tax loss of NOK 35.0m — [1881.no](https://www.1881.no/data-programvare-og-utvikling/data-programvare-og-utvikling-oslo/data-programvare-og-utvikling-oslo-sentrum/spond-as_103693487S1/)
- Stripe case study: Spond reports 40% annual payment growth across 19 countries. — [Stripe customer story](https://stripe.com/en-ee/customers/spond)

**Belgian payment-rail costs (floor for any take-rate model)**
- Stripe Belgium: Bancontact costs EUR 0.35 per successful charge, plus 2% if currency conversion is needed. — [Stripe BE local payment methods](https://stripe.com/en-be/pricing/local-payment-methods)
- Mollie Bancontact: a flat EUR 0.39 per transaction per an older Mollie announcement — [Emerce](https://www.emerce.nl/wire/mollie-introduceert-vast-tarief-bancontact). Mollie's current page also shows 1.40% + EUR 0.25, so the sources conflict. — [Mollie Bancontact](https://www.mollie.com/gb/payments/bancontact)
- Mollie EEA consumer cards: 1.80% + EUR 0.25. — [Mollie pricing](https://www.mollie.com/pricing)

**SportEasy (France)**
- Club "Classic" offer as of 13 Nov 2026: EUR 0.45 per member per month billed monthly, or EUR 0.33 billed annually (about EUR 4 to 5.40 per member per year). The page does not say whether this excludes VAT. — [La Fabrique du Net](https://www.lafabriquedunet.fr/logiciels/gestion/logiciel-gestion-club-sportif)
- A French comparison site gives a free team app (up to 30 members) with Team Premium at EUR 69/yr. Another quotes EUR 39.60 incl. VAT per month (billed annually) for a club of 100 to 250 members, with prices on request below 100 members. Which of the two Hackceleration pages carries which figure is not clear from the search extract. — [Hackceleration club software](https://hackceleration.com/fr/labs/meilleur/logiciel-club-sportif); [Hackceleration gestion adhérents](https://hackceleration.com/fr/labs/meilleur/gestion-adherents-clubs)
- An older App Store listing shows Team Premium at EUR 9.99/month for all members. This is likely outdated. — [App Store](https://apps.apple.com/fr/app/sporteasy/id599931266?l=en&uo=2)

**TeamSnap (US, also used in the UK)**
- Single team: Free (rosters under 15). Premium USD 10.83/month billed annually (about EUR 9.30) or USD 18.99 monthly (about EUR 16.30). Ultra USD 13.75/month annually (about EUR 11.80) or USD 25.99 monthly (about EUR 22.35). Club and league pricing is quote-only. — [TeamSnap teams](https://www.teamsnap.com/teams); [GetDues, Nov 2026](https://getdues.com/blog/teamsnap-pricing-2026-cost-and-alternatives)
- Processing fees from third parties, which conflict: 4.4% + 30 US cents on in-app registration payments, or about 5% for "Classic Payments" (PayPal 2.9% + 30c plus a 2% TeamSnap fee). — [SecondSlide](https://go.secondslide.io/teamsnap-pricing/); [GetDues payments comparison](https://getdues.com/blog/best-sports-team-payment-apps-2026). Which site states which figure is not clear from the extract.

**LeagueApps (US league/registration platform)**
- No core subscription. LeagueApps charges a quoted percentage of each payment plus a one-time setup fee. — [Futures app comparison](https://www.thefuturesapp.com/news/youth-sports-software-pricing)
- Third-party (competitor) estimates of the effective take: about 4% to 5.5%, and up to 5.9% per registration. — [Waresport](https://www.waresport.com/solutions/leagueapps-alternative)
- Live example: a USD 18 processing fee on a USD 600 team fee (3%) passed to the registrant. — [MESports LeagueApps page](https://mideastsports.leagueapps.com/leagues)
- Admins can add a percentage or flat fee to each payment. — [LeagueApps support](https://support.leagueapps.com/hc/en-us/articles/360039864313-Custom-Team-Registration-Settings); [LeagueApps blog (2012)](https://leagueapps.com/blog/sports-league-registration-processing-fees/)

**Leverade (Spain; league/federation software, shown only as a model benchmark)**
- Capterra, data dated 2020: plans at USD 9, 49 and 79/month (about EUR 8, 42 and 68), and federation plans of USD 200 to 9,000/month (about EUR 170 to 7,700). — [Capterra](https://www.capterra.com/p/138788/LEVERADE/)
- Current pricing is "on request" — [Appvizer](https://www.appvizer.es/ocios/gestor-ligas/leverade). Federations can set licence, registration and sanction prices and collect them by card or transfer. — [Leverade help](https://help.leverade.com/es/articles/2614776-que-es-leverade)

**Sportlink / AllUnited (Netherlands)**
- Sportlink Club.Boekhouding: EUR 55 per club plus EUR 0.33 per member per year, plus EUR 10 one-off. — [Sportlink](https://www.sportlink.nl/producten/club-boekhouding/)
- Sportlink Club.Finance (member admin and fee collection): EUR 0.33 per member per year plus EUR 55 fixed. — [Sportlink zwem](https://www.sportlink.nl/voorzwemverenigingen/)
- Sportlink Club.Dataservice: EUR 125 one-off plus EUR 1.10 per member per year. — [Sportlink Dataservice](https://www.sportlink.nl/ons-aanbod/club-dataservice/)
- Comparison sites: Sportlink costs EUR 200 to 800/yr depending on size and modules. AllUnited costs EUR 250/yr for small clubs, rising to EUR 1,000+, or EUR 1.04 to 2.09 per relation per year. — [Verenigingsplanner](https://www.verenigingsplanner.nl/kennisbank/verenigingssoftware-vergelijking-2025); [Ledenboek](https://ledenboek.nl/beste-verenigingssoftware)

**Clubee (Luxembourg)**
- Clubs affiliated with a licensing federation use Clubee for free, because the federation umbrella covers it. Paid packages exist, but prices appear only on the site. — [Clubee club page](https://get.clubee.com/club); [Clubee T&C](https://get.clubee.com/terms-conditions)

### Inferences
- A typical Belgian zaalvoetbal team has about 16 registered players (LZV: 16,868 players over 1,052 teams, see section 6). Twizzit-style per-member pricing would then mean about EUR 60 to 88 per team per year. SportEasy Team Premium (EUR 69/yr) and TeamSnap Premium (about EUR 110/yr) land in the same range, so EUR 5 to 9 per team per month is the ceiling the market already accepts for team software.
- Payment fees in the EU are thin. Spond's 2.5% + EUR 0.20 already includes Stripe's cost, and Bancontact costs EUR 0.35 to 0.39 per transaction. On a EUR 5 per-player match payment, the payment rail alone eats 7 to 8%. A take-rate model only works on larger tickets, such as a team's season fee, or with a fixed service fee per payment.
- Spond shows that "free + payments" can reach about EUR 11.7m in revenue, but only at multi-country scale, and it was still loss-making in 2025.
- Federation-paid (B2B2C) is a proven model in Europe (Clubee, Leverade federations). In Belgium the natural counterparts would be the LZV Cup, the VZVB or the provincial leagues (see section 6).

### Gaps
- Twizzit's own payment-processing fee (Twizzit Pay/online payments) was not found.
- Clubee's paid-package prices and the current official SportEasy pricing page could not be read, because the pages were not fetchable.
- LeagueApps and TeamSnap league pricing is quote-only. No authoritative take rate was found.
- No public figure for Twizzit's revenue or paying-club count.

## 2. Private amateur league operators as a business ("run the league yourself")

### Takeaway
UK and French operators charge about EUR 25 to 52 per team per match (about EUR 3 to 5 per player). The Leisure Leagues franchise model claims roughly GBP 1,000 (about EUR 1,200) gross profit per team per year. Centre-owning operators (Goals, Powerleague) run EUR 40 to 50m revenue businesses with historical EBITDA margins near 30%. Their economics rest on owning the pitch, which a Belgian founder renting municipal halls does not have.

### Cited Findings
**Powerleague (UK)**
- Sunday 5-a-side leagues: GBP 25 per team per game, i.e. GBP 5 per player (about EUR 29 per team). The page appears to describe a summer league about 232 days old. — [Powerleague Sunday leagues](https://www.powerleague.com/5-a-side-sunday-leagues)
- Third-party guides: about GBP 36 per team per week at Gateshead (about EUR 41) — [MatchWire](https://matchwire.org/powerleague-gateshead-5-a-side-football/). Birmingham charges GBP 45 per game (about EUR 52) — [FootyPedia Birmingham](https://footypedia.org/powerleague-birmingham-football-padel-guide/). At Enfield, teams should expect GBP 350 to 2,000 per season (about EUR 400 to 2,300) — [FootyPedia Enfield](https://footypedia.org/powerleague-enfield-prices-pitch-faq/)
- Powerleague Fives Ltd turnover: GBP 42.19m (about EUR 48.5m) for the year to 31 Dec 2025. Four of its last five sets of accounts were filed late. An "Insolvency" filing entry is dated 16 Dec 2020, with no details in the extract. — [Endole](https://open.endole.co.uk/insight/company/03867954-powerleague-fives-limited); [Corpium](https://corpium.co.uk/company/03867954-powerleague-fives-limited)
- The persons-with-significant-control entries for Powerleague Group and Patron Capital ceased on 30 May 2025, indicating an ownership change. — [Companies House PSC](https://find-and-update.company-information.service.gov.uk/company/03867954/persons-with-significant-control)

**Goals Soccer Centres (UK)**
- Revenue was about GBP 33 to 35m (about EUR 38 to 40m) in 2013 to 2017. Operating income fell from GBP 11.81m (2013) to GBP 6.03m (2017), and there was a GBP 6.08m net loss in 2015. — [Morningstar income statement](https://tools.morningstar.co.uk/uk/stockreport/default.aspx?tab=10&vw=is&SecurityToken=0P00014FWB%5D3%5D0%5DE0WWE$$ALL&Id=0P00014FWB&ClientFund=0&CurrencyId=BAS)
- Preqin lists revenue of GBP 42.6m and EBITDA of GBP 12.36m (about 29% margin), year not stated. Preqin says the business earns through direct bookings for leagues, tournaments and events, mostly pay-per-use, plus food and drink. — [Preqin](https://www.preqin.com/data/profile/asset/goals-soccer-centres-plc/51116)
- Northwind 5s bought the assets out of administration in 2019. This is a single, unverified mention. — [Growjo](https://growjo.com/company/Goals_Soccer_Centres)

**Other UK league fees**
- Bolton Arena charges about GBP 22 per match (about EUR 25). Bristol Horfield (playfootball.net) charges a GBP 45 weekly match fee (about EUR 52). — [Bolton Arena](https://www.boltonarena.com/activity/business-5-a-side-leagues); [PlayFootball Bristol Horfield](https://www.playfootball.net/venues/bristol-horfield/join-a-league/3161/bristol-horfield-5-a-side)

**Leisure Leagues (UK franchise; asset-light, rents pitches)**
- Most leagues charge an entry fee, with some reduced or free. A late cancellation costs the match fee plus a 5-0 loss. — [Leisure Leagues FAQ](https://www.leisureleagues.net/faqs)
- Franchise economics: a one-off fee of GBP 4,995 to 5,995 + VAT (about EUR 5,700 to 6,900), covering a 5-year term in one source. On top comes a per-team weekly charge to the franchisor: GBP 4 per team (about EUR 4.60, covering website, insurance and support) on a newer page, or GBP 3 + VAT on older pages. Franchisees set their own match fees. — [Leisure Leagues Franchise: financial side](https://leisureleaguesfranchise.net/the-financial-side-of-franchising/); [Why franchise](https://leisureleaguesfranchise.net/why-franchise/); [Startups.co.uk](https://startups.co.uk/blog/leisure-leagues-the-franchise-opportunity/); [Franchise UK](https://www.franchise-uk.co.uk/franchise/leisure-leagues/)
- Franchisor worked example (marketing material): 8 teams give GBP 8,476 annual gross profit, 12 teams GBP 12,714, 24 teams GBP 24,648, 48 teams GBP 49,296 and 96 teams GBP 98,592 (about EUR 113,000). That is about GBP 1,030 to 1,060 per team per year. Other listings cite GBP 500 to 700 profit per team per year. A resale site assumes 96 teams and 24 hours/week for up to GBP 83,600 gross profit. — [Leisure Leagues Franchise](https://leisureleaguesfranchise.net/the-financial-side-of-franchising/); [Point Franchise](https://www.pointfranchise.co.uk/leisure-leagues-franchise-15329/); [Franchise Fame](https://franchisefame.com/uk/sport-franchises/leisure-leagues-franchise/)

**UrbanSoccer and Le Five (France)**
- UrbanSoccer Betsson League: entirely online registration via MyUrban, with at least 10% of the total paid upfront and an option to pay in 3 interest-free instalments. Matches are weekly and refereed (2 x 25 min). Prices depend on centre, day, time slot and championship. — [UrbanSoccer Betsson League](https://www.urbansoccer.fr/betssonleague/); [CGV championnats](https://www.urbansoccer.fr/mentions-legales/sommaire-cgv/cgv-championnats/); [Betsson League 2026](https://www.urbansoccer.fr/betsson-league-2026-fais-toi-plaisir-sur-le-terrain/)
- Scale: about 1,100 teams in the Betsson League each week, and 100,000 players per week across a network of about 300 pitches. — [UrbanSoccer x Betsson](https://www.urbansoccer.fr/betsson-partenaire-majeur-urbansoccer/); [Sport Buzz Business](https://www.sportbuzzbusiness.fr/betsson-nouveau-partenaire-officiel-paris-sportifs-des-complexes-urbansoccer.html)
- Student offer: one hour of 5-a-side from EUR 5 for under-26s. — [UrbanSoccer -26](https://www.urbansoccer.fr/foot/offre-26-ans/)
- Le Five LIGUE5 for under-26s: EUR 5 per player per match, refereed and filmed, with no need to gather 10 players yourself. — [Le Five Ligue5 -26](https://www.fivepizzacup.com/actualites/ligue5-26-ans)
- Le Five Paris 13 pitch rental: EUR 10 per player off-peak (EUR 100 per pitch-hour) and EUR 14 per player evenings and Sundays (EUR 140 per pitch-hour). — [Le Five Paris 13](https://www.lefive.fr/paris_13/foot-5)

### Inferences
- The going rate for a refereed league match in the UK and France is about EUR 3 to 5 per player, or EUR 25 to 52 per team. Le Five's EUR 5 per player includes referee and video, which sets the bar for a premium Belgian offer.
- Leisure Leagues is the closest analogue to a solo founder renting halls. Its own figures imply about EUR 1,200 gross profit per team per year at UK prices, before the franchisee's own time. With 20 to 40 teams that is EUR 2,000 to 4,000/month gross at UK price levels. Belgian prices are lower (section 6), so expect less.
- Centre owners (Goals, Powerleague) make their margin from pitch ownership and food and drink, not from league software. Goals' falling operating income and 2019 administration show that even this model is fragile.

### Gaps
- No current Leisure Leagues per-match fee; it is set per franchisee.
- No UrbanSoccer per-team season price; it is shown only per centre.
- No league income per team for Goals or Powerleague.
- Companies House filings could not be opened directly.
- Socca and "Fútbol 7" companies were not researched (Spain out of scope).

## 3. Player-finding / pickup-game platforms (price per game, commission, subscription, traction)

### Takeaway
Pickup platforms charge players about EUR 2.30 to 12 per game, set by the organiser. The platform itself captures only a small service fee: Playtomic charges 20% capped at about EUR 1.14, and Footy Addicts passes through 4.3% + 20p. The only clearly large winner is Playtomic, a padel booking SaaS plus marketplace with about EUR 29m net revenue on EUR 346m GMV. Football-specific pickup apps stayed small (Fubles, Footy Addicts) or went dormant (Timpik).

### Cited Findings
**Footy Addicts (London)**
- Per-player prices on listings: GBP 2 (Regents Park cash) to GBP 10.66 (about EUR 2.30 to 12.25). Typical listings are GBP 5.50 to 9.60, and some are free. Some listings are old (2021 GBP 3; Dec 2024 GBP 7). — [Footy Addicts Swiss Cottage](https://footyaddicts.com/football-games/352200-6-a-side-football-swiss-cottage-leisure-centre-london); [Paddington](https://footyaddicts.com/football-games/346691-7-a-side-football-paddington-recreation-ground-london); [Pimlico](https://footyaddicts.com/football-games/438361-6-a-side-football-pimlico-academy-london); [Regents Park](https://footyaddicts.com/football-games/408923-9-a-side-football-regents-park-the-hub-london)
- Transaction fee, payment gateway included: 4.3% + 20p (about EUR 0.23), from a blog post about 875 days old. Organisers are paid out weekly. — [Footy Addicts blog](https://blog.footyaddicts.com/organise-football-games/)
- Footy Addicts introduced minimum wallet top-ups (GBP 5/25/50) because payment gateways charged it more than it passed on to organisers. The top-ups were needed "to ensure they break even on payments". — [Footy Addicts support](https://footyaddicts.uservoice.com/knowledgebase/articles/1952971-charged-more-than-cost-of-the-game-why)
- Funding: one crowdfunding round in March 2020, USD 460k raised in total (about EUR 400k). — [Caplight](https://www.caplight.com/company/footyaddicts)

**Fubles (Italy, "social network del calcetto")**
- Business model: a convention with sports centres, getting paid only when a match is actually played. Plus sponsorship (e.g. Kellogg's), advertising, premium packages for sports centres, and branded events (Adidas, Konami). — [EconomyUp](https://www.economyup.it/startup/lanno-doro-di-fubles-come-e-cresciuta-la-startup-del-calcetto-grazie-a-centri-sportivi-e-brand/); [StartupItalia](https://startupitalia.eu/economy/economia-digitale/200-mila-partite-giocate-dallitalia-allaustralia-intervista-al-ceo-di-fubles-social-network-del-calcetto/)
- 2016: 40,000 matches generating more than EUR 2.5m in business volume (GMV, not revenue). Revenue grew more than 85%, with EBITDA above 25% of revenue. More than 600,000 registered players. — [Calcio e Finanza 2017](https://www.calcioefinanza.it/2017/05/19/fubles-chiude-2016-ricavi-crescita-dell85-record-utili/); [Engage](https://www.engage.it/tecnologia/fubles-fatturato-in-crescita-dell85-nel-2016.aspx)
- An earlier interview gave prior-year revenue of EUR 200k. — [Millionaire](https://www.millionaire.it/fubles-il-nostro-sogno-nel-calcetto/)
- 2024 revenue: EUR 104,604 (Fubles S.r.l., Milan). — [Fatturato Italia](https://www.fatturatoitalia.it/fubles_srl-06769730968)

**Timpik (Spain, shown only as a model)**
- Model (2016): commission charged to players matched to teams and venues, plus revenue from deals with clubs for which it fills matches. — [Crónica Global 2016](https://cronicaglobal.elespanol.com/creacion/vida-tecky/20161011/timpik-el-trivago-de-los-deportes/162233804_0.html)
- Plans included fees for sports businesses and a premium user account. Old traction: 28,000 athletes and 8,000 events. — [Loogic](https://loogic.com/tag/timpik/)

**Playtomic (padel/racket; open-match model)**
- A service fee applies to private reservations, open matches and tournament sign-ups. It is refunded if you withdraw from an open match or the match is cancelled. — [Playtomic legal conditions](https://playtomic.com/legal-conditions)
- UK open matches: 20% fee on open-match spots, minimum 24p and maximum 99p (about EUR 0.28 to 1.14). Premium removes the fee. — [Padel Underground](https://padelunderground.co.uk/culture/playtomic-explained/)
- Premium: zero booking, match and cancellation fees, billed via the app store. — [Playtomic Premium](https://playerhelp.playtomic.com/hc/en-gb/articles/19831696399633-Premium-Plan-Unlimited)
- A club FAQ mentions a 4% fee on some bookings, waived for Premium. — [Hollandse Club](https://www.hollandseclub.org.sg/playtomic-faq)
- Club software, from a third party: EUR 59 to 279 per month plus a commission on online payments. — [PadelFast](https://www.padelfast.com/blog/padel-booking-platforms-compared)
- Through Sept 2025: EUR 29m net revenue (+38%) on EUR 346m transactions (+51%). More than 4.7m players, about 6,000 partner clubs, 66 countries. Revenue comes from club SaaS, marketplace commissions and subscriptions. More than EUR 110m raised in total. — [PadelNation](https://padelnation.uk/blog/2025/10/29/playtomic-invites-its-community-to-become-investors-through-crowdcube/); [Fitt Insider](https://insider.fitt.co/press-release/playtomic-raises-over-e5-1-million-thanks-to-the-support-of-its-community/)

**New wave of 5-a-side organiser apps (UK; mostly free)**
- Squadcard: player cards, ratings and stats free for players. A Squad Pro subscription, paid once per squad, is needed to start a squad; the price was not shown. — [Squadcard](https://squadcard.app/five-a-side-app)
- Capo: free for organisers, with fantasy-style stats and in-app match payments/season passes — [Capo](https://caposport.com/). Megs: "no subscription", just a small per-match fee when payments go through the app — [Megs](https://megs.club/). FairSides: fully free — [FairSides](https://fairsides.com/)

### Inferences
- Fubles is the clearest European warning. It went from about EUR 2.5m GMV and 600k registered players (2016) to about EUR 105k revenue in 2024, roughly EUR 8,700/month, in a calcetto market far bigger than Belgian zaalvoetbal.
- If Playtomic's EUR 29m and EUR 346m cover the same period, its net take is about 8.4% of GMV. That is achieved with SaaS for clubs plus marketplace fees, not with player fees alone.
- Football pickup fees in practice are EUR 0.20 to 1.15 per player per game. At that rate, EUR 1,000/month needs about 1,000 to 4,000 paid player-slots per month, i.e. 100 to 400 full 10-player games.
- Because new UK entrants (Capo, FairSides, Megs) are free for organisers, a subscription for a "team organiser app" is hard to charge. The money sits in payments, season passes or a premium tier for the organiser (Squadcard's model).

### Gaps
- No Footy Addicts accounts (revenue/profit) or Plei data found.
- No current Timpik status; whether it still operates is unknown.
- No official Playtomic Premium price, and Playtomic's football (not padel) traction is not broken out.
- No MeetUp-style football group pricing found.

## 4. Add-on revenue streams (video/livestream, stats/fantasy, sponsorship, merchandise, insurance, referee booking)

### Takeaway
Video is the most mature paid add-on. AI cameras cost about EUR 860 to 1,550 up front plus EUR 40 to 240/month (Veo, Pixellot), or EUR 3,300 to 5,500/yr all-in (Spiideo). Le Five shows that operators bundle "filmed and refereed" into the per-player match price. Sponsorship at scale exists (Betsson naming the UrbanSoccer league), but the deal value is undisclosed. Insurance and referees are pass-through costs in Belgium (about EUR 13 to 16 per member per year; EUR 16 to 25 per referee per match), not profit centres.

### Cited Findings
**Video**
- Veo US: camera USD 999 (about EUR 860), subscriptions USD 84 to 250/month depending on team size. Veo Australia: camera AUD 1,799, subscriptions AUD 80 to 275/month. — [Veo US shop](https://us.shop.veo.co/); [Veo AU shop](https://au.shop.veo.co/)
- A base subscription is required for each camera. — [Veo support](https://support.veo.com/hc/en-us/articles/4450464075025)
- Veo in EUR (third-party, conflicting):
  - Camera EUR 999 excl. VAT, subscription EUR 45 to 165/month (Oct 2026) — [TactiCam](https://tacticam.app/en/blog/camera-veo-prix-alternative/)
  - Camera EUR 1,299; Starter EUR 79/month monthly or EUR 50 on an annual contract; Team EUR 130 or 84; Club EUR 179 or 100 (June 2026) — [Veo-fans price list](https://www.veo-fans.blog/veo_pricelist_202606/)
  - Germany, monthly billing: Starter EUR 105.91, Team EUR 177.31, Club EUR 236.81; camera EUR 1,545.81 (Nov 2026) — [Vereinsinnovation](https://vereinsinnovation.de/veo-cam-3-videoanalyse-fussball/)
  - France: EUR 39 to 84/month on an annual commitment; camera about EUR 1,199 — [Filmermonsport](https://filmermonsport.fr/camera-veo-3-avis-prix-et-abonnement/)
- Pixellot (UK blog): GBP 849 one-off (about EUR 975) plus GBP 57/month for Lite or GBP 109/month for the club plan (about EUR 66 to 125). — [The Football Hub](https://www.the-football-hub.org/post/match-day-recording-should-you-invest)
- Pixellot (US review): camera USD 849 to 949, with Team plans at USD 69 to 119/month and Club plans at USD 139 to 155/month. — [Pixellot review](https://pixellot.myprosandcons.com/); [GameCode](https://gamecode.ai/insights/articles/veo-vs-pixellot-vs-spiideo/)
- Spiideo: about GBP 3,000/yr for one team including the camera (about EUR 3,450), or GBP 4,800/yr for a club (about EUR 5,500) — [The Football Hub](https://www.the-football-hub.org/post/match-day-recording-should-you-invest). Another estimate: about USD 3,800/yr (one team) to USD 6,100/yr (club), with streaming extra — [GameCode](https://gamecode.ai/insights/articles/veo-vs-pixellot-vs-spiideo/)
- Le Five markets "foot à 5 avec vidéos et statistiques". Under-26 LIGUE5 matches are filmed and refereed for EUR 5 per player. — [Le Five](https://www.lefive.fr/paris_13/foot-5); [Ligue5 -26](https://www.fivepizzacup.com/actualites/ligue5-26-ans)

**Stats, player cards, fantasy**
- Squadcard (player cards free; Squad Pro paid), Capo (fantasy-style stats, free for organisers) and FiveStats (ratings computed from match video, sold as in-app tokens) all monetise lightly or not at all. — [Squadcard](https://squadcard.app/five-a-side-app); [Capo](https://caposport.com/); [FiveStats App Store](https://apps.apple.com/pl/app/fivestats-5-a-side-stats/id6760805486)
- Aerial Fantasy (Women's Super League fantasy app) announced its shutdown because it could not afford to continue. Brands were hesitant to back an unofficial game. — [ESPN](https://www.espn.com/soccer/story/_/id/48172925/popular-wsl-fantasy-football-app-set-shut-down)

**Sponsorship and advertising**
- Betsson France signed a 3-year partnership with UrbanSoccer (announced late 2023/early 2024). The amateur "Urban League" was renamed "Betsson League", with branding around pitches and clubhouses and prizes such as trips. The deal value was not disclosed. — [UrbanSoccer](https://www.urbansoccer.fr/betsson-partenaire-majeur-urbansoccer/); [Le Journal des Entreprises](https://www.lejournaldesentreprises.com/breve/urbansoccer-noue-un-partenariat-avec-betsson-2077149); [Sport Buzz Business](https://www.sportbuzzbusiness.fr/betsson-nouveau-partenaire-officiel-paris-sportifs-des-complexes-urbansoccer.html)
- UrbanSoccer sells brand partnerships openly. — [UrbanSoccer partenariats](https://www.urbansoccer.fr/partenariats/)
- Fubles earned from sponsors (Kellogg's), advertising and branded tournaments (Adidas, Konami). — [EconomyUp](https://www.economyup.it/startup/lanno-doro-di-fubles-come-e-cresciuta-la-startup-del-calcetto-grazie-a-centri-sportivi-e-brand/)

**Insurance (Belgium)**
- Sporta federation tariff: zaalvoetbal is in category B at EUR 13 per member per year, with a minimum of 10 members to affiliate — [Sporta tarieven](https://www.sportafederatie.be/aansluiten/tarieven). The Dec 2025 handbook gives EUR 13.90 for category A — [Sporta verzekeringshandleiding](https://sportateam.be/userfiles/media/default/verzekeringen/verzekeringshandleiding.pdf). Sportateam lists zaalvoetbal from EUR 15.90 per person per year, insurance included — [Sportateam](https://www.sportateam.be/sportclub-of-groep-op-naam-1-jaar)
- AVZA futsal league: collective insurance through Ethias at EUR 140 per team, plus EUR 5 per player or board member. — [AVZA](http://www.avza.be/index.php/over-ons/lid-worden)
- The LZV Cup's EUR 297 per team per season includes insurance (section 6). — [LZV Cup](https://www.lzvcup.be/)

**Referees (Belgium)**
- VZVB: a fixed EUR 16 referee fee per home match — [VZVB overview](https://docplayer.nl/59131679-Vlaamse-zaalvoetbalbond-vzvb.html). The West-Vlaanderen provincial guide (2025) splits referee costs 50/50 between the teams, payable before kick-off, and the home team pays the hall — [VZVB leidraad West-Vlaanderen](https://assets.vlaamsezaalvoetbalbond.com/documents/Provinciale%20leidraad%20West-Vlaanderen.pdf)
- Bedrijfssport Waasland: a referee booked through the league costs EUR 25 per match. — [BSW zaalvoetbal 2024-25](https://bedrijfssportwaasland.be/bsw-zaalvoetbal-2024-2025/)
- The LZV Cup plays all matches without a referee. — [Brussel Blogt 2017](https://www.brusselblogt.be/2017/08/04/zaalvoetballen-kan-ook-zonder-scheidsrechter.html); [SquadUp](https://squadup.be/nl/guides/ploeg-zoekt-spelers.html)

### Inferences
- Video is the most credible premium add-on for a Belgian league. One Veo Starter on an annual plan costs about EUR 50/month plus about EUR 1,000 to 1,300 hardware. Spread over a hall with 4 to 6 matches per evening, filming costs under EUR 1 per player per match. Reselling at EUR 1 to 2 per player per filmed match, or bundling it into a premium league tier (the Le Five model), could cover the camera with roughly 50 to 100 filmed matches per month. This assumes the hall allows mounting, which is unverified.
- Insurance and referees are commodity pass-throughs at about EUR 13 to 16 per player per year and EUR 16 to 25 per match. A platform can embed them for convenience but should not expect margin.
- Large sponsorship (betting brands) needs national scale: UrbanSoccer has 1,100 teams and 100k players per week. Also, Belgian gambling advertising restrictions apply; this is outside this research and needs checking. A solo Belgian platform should model local sponsors at small amounts. No source gave a benchmark price per local sponsor.

### Gaps
- No merchandise revenue benchmarks found for amateur league platforms.
- No dedicated referee-booking marketplace in Europe (pricing or commission) found.
- No disclosed sponsorship deal values (Betsson/UrbanSoccer undisclosed).
- No price for Squadcard Squad Pro or Capo season passes.
- Hall policies on fixed cameras in Belgian municipal halls not researched.

## 5. Known failure patterns of sports-community startups in Europe

### Takeaway
The recurring pattern: players and team organisers will not pay subscriptions, while payment margins on EUR 3 to 10 tickets are eaten by processing costs. Marketplaces need dense local liquidity. Even category leaders consolidate (Teamer closed in Oct 2026) or stay loss-making at scale (Spond).

### Cited Findings
- **Teamer (UK)**: closed permanently on 5 Oct 2026. Its owner, Pitchero Group, chose to focus on Pitchero and PitcheroGPS. Premium subscriptions were cancelled in September, new sign-ups were switched off, and no data export was offered. Organisers got 6 months of free Pitchero. — [Medalyst](https://medalyst.io/teamer-alternative); [Capo blog](https://caposport.com/blog/teamer-alternative-five-a-side); [ClubZap](https://clubzap.com/blog/6-best-teamer-alternatives-for-sports-clubs-and-teams-in-2026/)
- **Fubles (Italy)**: grew to more than 600k registered players and about EUR 2.5m GMV (2016), with revenue +85% and EBITDA above 25%. Revenue was EUR 104,604 in 2024. — [Calcio e Finanza](https://www.calcioefinanza.it/2017/05/19/fubles-chiude-2016-ricavi-crescita-dell85-record-utili/); [Fatturato Italia](https://www.fatturatoitalia.it/fubles_srl-06769730968)
- **Footy Addicts (UK)**: payment gateways charged it more than it passed on, so it introduced minimum top-ups of GBP 5/25/50 "to break even on payments". Total funding was only USD 460k. — [Footy Addicts support](https://footyaddicts.uservoice.com/knowledgebase/articles/1952971-charged-more-than-cost-of-the-game-why); [Caplight](https://www.caplight.com/company/footyaddicts)
- **Spond (Norway)**: NOK 137.6m revenue in 2025 but a NOK 33.6m operating loss, despite a payments-led model in 19 countries. — [Proff](https://www.proff.no/regnskap/spond-as/oslo/dataprogramvare-og-utvikling/IGIB35U009O); [Purehelp](https://www.purehelp.no/m/company/account/spondas/998209218)
- **Goals Soccer Centres (UK)**: operating income halved between 2013 and 2017, followed by administration and an asset sale to Northwind 5s in 2019 (single source). — [Morningstar](https://tools.morningstar.co.uk/uk/stockreport/default.aspx?tab=10&vw=is&SecurityToken=0P00014FWB%5D3%5D0%5DE0WWE$$ALL&Id=0P00014FWB&ClientFund=0&CurrencyId=BAS); [Growjo](https://growjo.com/company/Goals_Soccer_Centres)
- **Powerleague (UK)**: an "Insolvency" entry in its filing history dated Dec 2020, late accounts in four of the last five years, and an ownership change in 2025. — [Corpium](https://corpium.co.uk/company/03867954-powerleague-fives-limited); [Companies House PSC](https://find-and-update.company-information.service.gov.uk/company/03867954/persons-with-significant-control)
- **Aerial Fantasy (UK)**: shut down for lack of funds, partly because brands avoid unofficial games. — [ESPN](https://www.espn.com/soccer/story/_/id/48172925/popular-wsl-fantasy-football-app-set-shut-down)
- **Masterscout**: shut its Football-Index-style platform over liquidity concerns. — [UpperMatch](https://uppermatch.com/masterscout-shutters-football-index-style-platform-over-liquidity-concerns/)
- **Timpik (Spain)**: the latest coverage found is from 2016 (28,000 athletes, 8,000 events). There is no evidence of current activity. — [Loogic](https://loogic.com/tag/timpik/); [Crónica Global](https://cronicaglobal.elespanol.com/creacion/vida-tecky/20161011/timpik-el-trivago-de-los-deportes/162233804_0.html)
- **Free competitors** (FairSides, Amator, Capo, Megs) explicitly offer "no subscription". — [FairSides](https://fairsides.com/); [Megs](https://megs.club/); [Capo](https://caposport.com/)
- **Seasonality**: UrbanSoccer's championship sessions run in fixed blocks (spring session January to end of September, autumn session June to end of September per the extract; another page says about 4 months). — [UrbanSoccer Betsson League](https://www.urbansoccer.fr/betssonleague/)

### Inferences
- **Willingness to pay**: amateur players already pay EUR 3 to 14 per game for the pitch or hall. An extra platform fee above about EUR 0.50 to 1 per player per game meets resistance, and paid team apps have free substitutes.
- **Chicken-and-egg**: Fubles and Footy Addicts plateaued, while Playtomic succeeded by selling SaaS to venues first, which brought the supply. For Belgium, the supply side is the league organisers (LZV Cup, VZVB, provincial leagues, company-sport leagues) and the halls. Selling to them before players is the lower-risk route.
- **Seasonality**: indoor leagues run about September to May (LZV: about 22 match days, per a regional news headline — [N-Nieuws](https://nnieuws.be/artikel/alsnog-22-wedstrijddagen-grootste-zaalvoetbalbond-lzv-cup)). Model revenue over about 9 active months, with summer near zero.
- **Consolidation risk**: even well-funded UK players fold or merge (Teamer into Pitchero), so a small platform must avoid relying on a single partner.

### Gaps
- No founder postmortems from Belgian or Dutch sports-community startups found.
- Plei status and metrics not found.
- No quantitative churn or retention data for amateur team apps.

## 6. Belgian zaalvoetbal context: what could a Belgian platform realistically earn per month?

### Takeaway
The biggest Flemish recreational league, the LZV Cup, has about 1,052 teams paying about EUR 297 per season. That is a total league-fee pool of only about EUR 312k/yr (about EUR 26k/month) for Flanders' largest amateur zaalvoetbal body. Realistic solo-founder revenue in the first 1 to 2 years is likely in the hundreds to low thousands of euros per month, unless the founder runs leagues directly (higher revenue, but operational and labour-heavy) or signs a federation/league-wide B2B deal.

### Cited Findings
- **LZV Cup (Liefhebbers Zaalvoetbal Cup)**: a full season costs a team EUR 297, "less than EUR 15 per team member", insurance included. The organisation claims this is half what other futsal federations charge. — [LZV Cup](https://www.lzvcup.be/)
- **LZV fee history**: about 10 years ago the membership fee was EUR 197. — [KW.be](https://kw.be/sport/andere-sporten/zaalvoetbalbond-lzv-cup-hervat-de-competitie/)
- **LZV scale**:
  - 1,052 teams and 16,868 affiliated players listed in Aug 2026 — [SquadUp guide](https://squadup.be/nl/guides/ploeg-zoekt-spelers.html)
  - 2003: 8 clubs; 2017: 550 clubs; later 806 to 907 to about 1,000 clubs and more than 15,000 players — [Sport in de Kijker](https://sportindekijker.be/liefhebbers-zaalvoetbal-cup-telt-al-meer-dan-15-000-spelers-en-bijna-1-000-clubs/); [Brussel Blogt 2017](https://www.brusselblogt.be/2017/08/04/zaalvoetballen-kan-ook-zonder-scheidsrechter.html); [N-Nieuws](https://nnieuws.be/artikel/kris-verbert-liefhebbers-zaalvoetbal-cup-met-900-clubs-die-het-zonder-scheids-doen)
- **VZVB (Vlaamse Zaalvoetbalbond)**: EUR 45 admin/membership per club per year plus EUR 25 competition fee per team, and a EUR 16 referee fee per home match (document undated). — [VZVB](https://docplayer.nl/59131679-Vlaamse-zaalvoetbalbond-vzvb.html)
- **Futsal Brabant (2026-27)**: EUR 40 for a team, EUR 20 from the second team, plus per-player licence costs. — [LVZM / Futsal Brabant](https://www.lvzm.be/)
- **Bedrijfssport Waasland (company league, 2024-25)**: EUR 100 registration per team. The home team arranges hall and referee; a referee booked through the league costs EUR 25 per match. — [BSW](https://bedrijfssportwaasland.be/bsw-zaalvoetbal-2024-2025/)
- **Dutch comparison**: WRZV Zwolle charges EUR 1,525 per team per season (2025-26), plus EUR 150 registration for new teams. — [WRZV](https://www.wrzvzaalvoetbal.nl/senioren/inschrijven)
- **Belgian rule**: under the KBVB federal regulations (book M), the home club pays the hall and both clubs split the referee cost. — [KBVB Boek M](https://belgianfootball.s3.eu-central-1.amazonaws.com/s3fs-public/rbfa/docs/pdf/reglement/bondsreglement_reglement_federal/KBVB_bondsreglement_Boek_M.pdf)
- **Hall rental in Flanders**:
  - EUR 5 to 60 per hour for a weekly group of ten, depending on municipality and user category. A third of a hall costs EUR 3 to 5/hour for a Hasselt youth club and EUR 15 for ten friends from Genk (Sept 2026). — [SquadUp: sporthal huren](https://squadup.be/nl/guides/sporthal-huren-prijs.html)
  - Provincial domain De Ster: full hall EUR 20/hour, 2/3 hall EUR 16, 1/3 hall EUR 9 — [Oost-Vlaanderen De Ster](https://oost-vlaanderen.be/ontspannen/recreatiedomeinen/de-ster/sporten/zaalsporten.html)
  - Dutch municipal halls for comparison: EUR 37 to 82/hour for clubs and EUR 56 to 126/hour for commercial users (2026) — [Utrecht](https://www.utrecht.nl/wonen-en-leven/vrije-tijd/sport/sportlocaties/prijzen); [Hardenberg](https://www.hardenberg.nl/sport/accommodaties/huurtarieven)
- **Local player-finding competitor**: SquadUp (squadup.be) publishes Dutch-language guides on "ploeg zoekt spelers" and hall prices in Flanders. It looks like a Belgian player/team-finding initiative already active in 2026; its business model was not researched. — [SquadUp](https://squadup.be/nl/guides/ploeg-zoekt-spelers.html)

### Inferences
These are scenario estimates built from the benchmarks above. They are not sourced forecasts, and the assumptions are stated.
- **A. SaaS for teams/leagues** (Twizzit/SportEasy-like, about EUR 50 to 80 per team per season): 50 paying teams give EUR 250 to 400/month (annualised); 200 teams give EUR 800 to 1,350/month. LZV teams pay only EUR 297 for the whole season including insurance, so a EUR 50+ software add-on is a 17%+ surcharge. Expect resistance and a low conversion share from a free tier.
- **B. B2B/federation licence** (Clubee/Leverade model): sell competition management to the LZV Cup, VZVB or provincial and company leagues. Leverade's 2020 federation range (about EUR 170 to 7,700/month) is an upper reference. For bodies with fee pools of about EUR 26k/month (LZV), a realistic licence is more like EUR 300 to 1,500/month, an assumption of roughly 1 to 6% of the fee pool. This is one deal, with a long sales cycle.
- **C. Payment take-rate**: on EUR 300 team season fees, a 1 to 2% margin above Stripe/Mollie cost (EUR 0.35 to 0.39 Bancontact) gives EUR 3 to 6 per team per season. Even 1,000 teams would be only about EUR 250 to 500/month. On per-player match payments (EUR 3 to 5), fixed fees make margins near zero (the Footy Addicts lesson).
- **D. Run your own leagues** (Leisure Leagues/Le Five model). Assume a EUR 40 to 50 per team match fee (EUR 4 to 5 per player, matching Le Five LIGUE5 and Powerleague GBP 5 per player), a hall at EUR 20 to 40/hour, and a referee at EUR 16 to 25 or none (LZV style). Contribution per match is then about EUR 15 to 60. A 10-team double round robin (90 matches) gives about EUR 1,350 to 5,400 per league-season, about EUR 150 to 600/month over 9 months. Three to five leagues give about EUR 500 to 3,000/month gross, before the founder's time, no-show losses and hall-booking risk. This is in line with, but below, the Leisure Leagues claim of about EUR 1,200 per team per year at UK prices.
- **E. Player marketplace / pickup fees** (Playtomic/Footy Addicts model, EUR 0.25 to 1 per player-slot): 100 games/week x 10 players x EUR 0.50 gives about EUR 2,150/month. That needs Fubles-level liquidity in one region, and Fubles itself is at about EUR 8,700/month revenue nationally in Italy (2024).
- **F. Add-ons**: filmed matches at EUR 1 to 2 per player could net a few hundred EUR/month per camera-equipped hall after the Veo subscription (about EUR 50 to 100/month). Local sponsorship has no benchmark data. Insurance and referees are pass-through.
- **Overall**: for a solo founder in Belgium, a realistic year-1 to year-2 range is about EUR 300 to 2,000/month from software/marketplace models. It reaches about EUR 2,000 to 5,000/month only with directly operated leagues or a league-wide B2B contract. These are inferences, not sourced figures.

### Gaps
- No count of Belgian recreational zaalvoetbal teams outside the LZV Cup (VZVB, BZVB, KBVB futsal, Walloon and Brussels leagues, company-sport leagues). The total addressable team count for Belgium is therefore unknown.
- Whether LZV teams also pay hall rent on top of EUR 297 is likely (the home-team-pays-hall norm), but not confirmed for LZV specifically.
- No data on what share of Belgian amateur teams already use Twizzit, Spond or other tools.
- Gambling-advertising restrictions in Belgium (relevant to Betsson-style sponsorship) were not researched.
- SquadUp's model, traction and pricing are unknown.
