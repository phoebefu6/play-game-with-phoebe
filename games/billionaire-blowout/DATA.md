# Billionaire Blowout — Dataset (source of truth)

This file is the human-readable database. The same data is embedded as JSON constants in
`index.html` (a static GitHub Pages site can't call live APIs). To refresh: update figures here,
then mirror them into the `BILLIONAIRES` / `GOODS` constants in the game file and bump the
as-of date shown in-game.

## Billionaires — Forbes Real-Time Billionaires

Ranks 1–10 from Forbes' "Top Ten Richest People" (as of **July 1, 2026**); ranks 11–20 from the
aggregated Forbes real-time top-50 (as of **July 2, 2026**). Net worths in integer US dollars.

| # | id | Name | Net worth | Source of wealth | Icon trait cue |
|---|----|------|-----------|------------------|----------------|
| 1 | musk | Elon Musk | $1,053,000,000,000 | SpaceX, Tesla | toy rocket, smirk |
| 2 | page | Larry Page | $291,000,000,000 | Google | rainbow "G" pin |
| 3 | brin | Sergey Brin | $269,000,000,000 | Google | flying wing drone |
| 4 | bezos | Jeff Bezos | $249,000,000,000 | Amazon | smile-arrow box |
| 5 | dell | Michael Dell | $235,000,000,000 | Dell Technologies | laptop hug |
| 6 | zuckerberg | Mark Zuckerberg | $194,000,000,000 | Meta | VR headset on forehead |
| 7 | ellison | Larry Ellison | $192,000,000,000 | Oracle | sailing yacht cap |
| 8 | huang | Jensen Huang | $173,000,000,000 | Nvidia | black leather jacket |
| 9 | arnault | Bernard Arnault | $147,900,000,000 | LVMH | luxury shopping bags |
| 10 | buffett | Warren Buffett | $147,800,000,000 | Berkshire Hathaway | Cherry Coke can |
| 11 | ortega | Amancio Ortega | $143,000,000,000 | Zara (Inditex) | fabric measuring tape |
| 12 | rwalton | Rob Walton | $132,000,000,000 | Walmart | shopping cart |
| 13 | jwalton | Jim Walton | $129,000,000,000 | Walmart | piggy bank |
| 14 | ballmer | Steve Ballmer | $125,000,000,000 | Microsoft | basketball, mid-cheer |
| 15 | slim | Carlos Slim Helú | $122,000,000,000 | Telecom (América Móvil) | retro telephone |
| 16 | awalton | Alice Walton | $121,000,000,000 | Walmart | framed painting |
| 17 | bloomberg | Michael Bloomberg | $109,000,000,000 | Bloomberg LP | data terminal |
| 18 | cz | Changpeng Zhao | $107,000,000,000 | Binance | gold coin flip |
| 19 | gates | Bill Gates | $106,000,000,000 | Microsoft | book stack |
| 20 | peterffy | Thomas Peterffy | $104,000,000,000 | Interactive Brokers | stock ticker tape |

## Goods catalog — real market prices, snapshot July 2026

`cap` = max quantity purchasable per run (keeps runs strategic; unique items cap at 1).
Sources: ✓ = verified via search on 2026-07-13 (FRED, Rolex.com, Boeing list price coverage,
McDonald's price trackers, Fortune gold/BTC trackers, sale reports); ≈ = widely reported
market price, approximate.

### Tier 1 — pocket change ($1–$100), cap 9,999
| id | Name | Price | Note |
|----|------|-------|------|
| bigmac | Big Mac | $5.91 | ✓ US average, July 2026 |
| latte | Oat-milk latte | $6.25 | ≈ |
| movie | Movie ticket | $13 | ≈ |
| pizza | Large pepperoni pizza | $18 | ≈ |
| book | Hardcover bestseller | $28 | ≈ |
| vinyl | Vinyl record | $35 | ≈ |
| uber | Airport Uber ride | $48 | ≈ |
| lego-small | LEGO city set | $60 | ≈ |
| sneakers | Nike Air Jordans | $90 | ≈ |
| concert | Concert ticket (nosebleeds) | $95 | ≈ |

### Tier 2 — treat yourself ($100–$10K), cap 999
| id | Name | Price | Note |
|----|------|-------|------|
| airpods | AirPods Pro | $249 | ≈ |
| switch | Nintendo Switch 2 | $449 | ≈ |
| ps5 | PlayStation 5 Pro | $699 | ≈ |
| iphone | iPhone 17 Pro | $1,099 | ✓ |
| bike | Carbon road bike | $2,400 | ≈ |
| macbook | MacBook Pro 16" | $2,499 | ≈ |
| birkin | Hermès Birkin bag | $12,000 | ≈ resale entry (tier 3 adjacent) |
| disney | Disney World family week | $6,500 | ≈ |
| peloton | Peloton + 1yr classes | $2,000 | ≈ |
| superbowl | Super Bowl ticket | $8,000 | ≈ |

### Tier 3 — serious money ($10K–$1M), cap 500
| id | Name | Price | Note |
|----|------|-------|------|
| rolex | Rolex Daytona (steel) | $16,900 | ✓ MSRP |
| wedding | Average US wedding | $35,000 | ≈ |
| tesla3 | Tesla Model 3 | $42,500 | ≈ |
| harvard | Year at Harvard (all-in) | $87,000 | ≈ |
| foodtruck | Fully-kitted food truck | $120,000 | ≈ |
| lambo | Lamborghini Urus | $245,000 | ≈ |
| gbar | Gold bar (400 oz) | $1,666,400 | ✓ at $4,166/oz |
| home | Median US house | $403,200 | ✓ FRED Q1 2026 |
| sf90 | Ferrari SF90 Stradale | $530,000 | ✓ MSRP range mid |
| btc10 | 10 Bitcoin | $640,000 | ✓ ~$64,000/BTC |

### Tier 4 — now we're talking ($1M–$100M), cap 200
| id | Name | Price | Note |
|----|------|-------|------|
| diamond | Flawless 10-carat diamond | $2,200,000 | ≈ |
| bugatti | Bugatti Chiron | $3,900,000 | ≈ |
| ranch | Montana cattle ranch | $9,500,000 | ≈ |
| penthouse | NYC penthouse | $25,000,000 | ≈ |
| banksy | Banksy original | $25,000,000 | ≈ auction range |
| island | Private Caribbean island | $35,000,000 | ≈ listings range |
| heli | Airbus ACH160 helicopter | $17,000,000 | ≈ |
| g700 | Gulfstream G700 jet | $80,000,000 | ✓ ~$79–80M |
| vineyard | Napa vineyard estate | $22,000,000 | ≈ |
| hypercar-col | 10-hypercar collection | $45,000,000 | ≈ |

### Tier 5 — empire shopping ($100M+), caps vary
| id | Name | Price | Cap | Note |
|----|------|-------|-----|------|
| yacht | 100m superyacht | $240,000,000 | 50 | ✓ ~$240M average |
| 747 | Boeing 747-8 | $418,400,000 | 50 | ✓ Boeing list price |
| skyscraper | Manhattan skyscraper | $2,400,000,000 | 30 | ≈ |
| cruise | Giant cruise ship | $2,000,000,000 | 30 | ≈ Icon-class build cost |
| sphere | Las Vegas Sphere | $2,300,000,000 | 10 | ≈ build cost |
| f1team | Formula 1 team | $3,000,000,000 | 10 | ≈ valuations |
| nba | NBA team | $6,100,000,000 | 10 | ✓ Celtics 2025 sale |
| nfl | NFL franchise | $8,000,000,000 | 10 | ≈ recent valuations |
| stadium | Build a mega-stadium | $5,000,000,000 | 10 | ≈ SoFi-class |
| carrier | Aircraft carrier | $13,000,000,000 | 10 | ≈ Ford-class |
| monalisa | Mona Lisa | $1,000,000,000 | 1 | ≈ insured value, unique |
| moontrip | Private Moon flyby mission | $2,000,000,000 | 5 | ≈ |

(Full 100-item catalog: the game file extends each tier with additional real-priced items
following the same pattern — see `GOODS` in index.html; this table lists the anchor items
whose prices set each tier's calibration.)

## Refresh procedure
1. Net worths: forbes.com/real-time-billionaires (roster + figures).
2. Volatile prices: gold (goldprice.org), BTC, median home (FRED MSPUS).
3. Update this file → mirror into index.html constants → update the as-of date string.
