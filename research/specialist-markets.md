# IMD PICKS — markets specialist

Stage 2 of 3 • seven requested events • research date **2026-12-04 UTC**.

This handoff records observed public bookmaker markets and their settlement constraints. It is not the final picks sheet. **No BET is authorized by this report:** independent probability intervals, lineup/injury evidence and final review are not supplied by this seat. Odds-implied probabilities below are arithmetic, not forecasts. The supplied historical calibration record is not evidence about these fixtures and was not used to increase confidence.

The assignment's final output-path instruction takes precedence over its earlier `artifacts/` path: this deliverable is `research/specialist-markets.md`. Earlier accepted work was preserved; Stage 1 was not used or reassessed. Full start timestamps and ESPN identifiers are as supplied; bookmaker month/day/time corroboration is noted separately.

## Reading the evidence

- **AVAILABLE:** an identified outcome, line and price were visible on a directly opened public bookmaker page. This establishes a displayed offer, not an accepted bet, account access, stake limit or continued availability.
- **UNAVAILABLE:** verification was insufficient in the sources inspected; it does not mean no bookmaker offers the market. An unobserved price is **not observed**, never inferred from another selection.
- **EXCLUDED:** deliberately outside the useful comparison, with the reason recorded. This is coverage of relevant market families and visible standard lines, not every player or every possible alternate line at every book.
- **Fact:** source text/price observed. **Calculation:** decimal conversion and reciprocal. **Inference:** market/settlement interpretation, explicitly qualified where needed. **Unknown:** independent probability, bookmaker quote-issuance time, betslip acceptance, customer eligibility, limits and complete market history.
- H / D / A means home / draw / away, in the order printed. 1X / 12 / X2 means home-or-draw / either team / draw-or-away. O / U means over / under. Paired numbers follow those outcome orders; they are separate outcomes, not a combination bet.
- Fractional odds were converted with `decimal = 1 + numerator/denominator`; decimals are rounded to four places. Implied percentages use the unrounded reciprocal `100/decimal`. They include bookmaker margin; mutually exclusive sets need not sum to 100%. For DNB, the reciprocal is a break-even probability conditional on a non-push, not an unconditional win probability.
- **Movement N/O = not observed.** D1–D5 identify repeated-page display differences, discussed under the event. Retrieval times are not price-issuance times. Cached renderings, different book products and different lines can explain differences; no continuous feed or opening-price archive was verified.

### Observation windows

All windows are on **2026-12-04**, in UTC. Each quote row inherits the exact window identified in its Quote/UTC cell. The sources did not expose a reliable bookmaker-issued quote timestamp; that field is **not observed** for every row. The browsing service described the accepted event pages as crawled today; source freshness beyond that cannot be certified.

| Code | Retrieval window UTC | Use |
|---|---|---|
| C | 13:31:14–13:31:19Z | Main football snapshots, BetVictor supplements and NBA core |
| P | 13:31:34–13:31:37Z | Football scorer snapshots; latest Inter and Chelsea core |
| R | 13:34:52–13:34:54Z | Racing–Deportivo Sportsbook; earlier NBA prop comparison |
| N | 13:35:01–13:35:03Z | Latest retained NBA prop snapshot |
| L | 13:42:36–13:42:44Z | BetVictor supplements for events 2, 4 and 5 |

### Period and settlement key

Every quote row has a rule code. **F, D, H1, H+, G, GV, GS and G? all use football regulation time: 90 minutes plus stoppage, excluding extra time and shootouts. B and BP use the full NBA game including overtime.** No quarter/half period is silently substituted.

| Code | Settlement of a completed, valid market |
|---|---|
| F | 1X2, double chance, BTTS or half-goal total as named; full win or full loss, no numerical push or half settlement. |
| D | Draw no bet / Asian 0: chosen team wins = win; match draw = stake refunded; chosen team loses = loss. No half wins/losses. |
| H1 | Three-way Leipzig −1: home selection wins by ≥2; handicap draw wins if Leipzig wins by exactly 1; Mainz +1 selection wins on match draw/Mainz win. No push. |
| H+ | Three-way home +1 / away −1: home selection wins on home win/draw; handicap draw wins on away win by exactly 1; away selection wins by ≥2. No push. |
| G | Named player anytime scorer: at least one qualifying goal; own goals excluded. If the player takes no part, stake void/refund; any participation activates the ordinary market. No half settlement. |
| GV | BetVictor first / last scorer: named player scores the first / last qualifying goal. Own goals excluded; no appearance = void, and first-scorer entry after the first goal = void. Otherwise participation makes it active. No half settlement. |
| GS | Ordinary scorer base plus possible Safe Sub promotion: winning activity can pass to the recorded replacement chain where eligible. Anytime and first-scorer prices are distinct contracts. Exact selection icon/betslip eligibility was not verified. |
| G? | Observed scorer price, but unresolved conflict between event banner and published Safe Sub eligibility. Not a verified settled contract for EV/BET. |
| B | NBA moneyline or specified spread/total/team total; listed half-point lines have no push. |
| BP | NBA named-player statistic, including OT; player must participate, otherwise void. Listed half-point lines have no push. No assumption of starting status or minimum minutes. |

Betfair's ordinary football, scorer and US basketball rules support the regulation-time, overtime and participation treatment. First-scorer entrants appearing only after the first qualifying goal are void under the ordinary rule; an earlier substitution can lose unless an applicable promotion changes the result. Administrative voids for abandonment/postponement remain possible and are distinct from line pushes. [Betfair Sportsbook rules, soccer §33 and basketball §7](https://www.betfair.com/aboutUs/Sportsbook.Rules.And.Regulations/).

BetVictor defines regulation-time football, scorer participation/own-goal rules, DNB/Asian settlement and basketball overtime/participation in its published rules. Whole Asian lines refund on an adjusted tie; quarter lines split the stake equally across adjacent whole/half lines. No such quarter-line quote was verified here. Check jurisdiction-specific betslip terms before treating a displayed quote as executable. [BetVictor football rules](https://helpcentre.betvictor.com/en/articles/198927-football), [BetVictor basketball rules](https://helpcentre.betvictor.com/en/articles/198966-basketball).

Safe Sub requires the selection's qualifying icon; a banner alone does not establish eligibility. The published list includes the Premier League but omits Bundesliga, Serie A and LaLiga. It covers specified anytime and first-scorer markets, can carry through successive replacements, and excludes extra time. This creates a material ambiguity on the LaLiga page. [Betfair Safe Sub terms](https://support.betfair.com/app/answers/detail/a_id/10657/).

### Common football exclusions

For each football event, **EXCLUDED** families are correct score, half-time/full-time, period markets, winning margins, multi-goal scorer ladders, result+BTTS/total combinations, corners, cards, fouls, shots, assists/score-or-assist, tackles and saves. They need additional period, player, disciplinary or joint-distribution evidence and would add unsupported candidates. Ordinary winner, handicaps, goals, BTTS and scorers take priority.

Boosts, Superboost tokens, bet builders and Betfair **Match Odds 90 / 90 Minute Guarantee** are also **EXCLUDED**: eligibility or a distinct promotional settlement is involved. Standard Match Odds quotes below were taken from the ordinary three-way panel, not that promotional panel. No exchange quote is treated as commission-free sportsbook odds.

## 1. Mainz at RB Leipzig

**Bundesliga • 2026-12-05T14:30Z • supplied ESPN ID 401884717.** Home = RB Leipzig; away = Mainz.

### Fixture and evidence

The public bookmaker headings match the requested teams, Bundesliga, date and 14:30 start. The supplied ESPN ID remains requester metadata; the ESPN page returned a verification challenge.

### Market coverage

| Family | Status | Reason / boundary |
|---|---|---|
| 1X2; double chance; DNB; three-way handicap | AVAILABLE | Complete displayed outcome sets below. |
| Match totals; BTTS | AVAILABLE | Four half-goal totals and both BTTS outcomes. |
| Team totals | AVAILABLE / UNAVAILABLE | Leipzig over 1.5 explicitly identified; other team/side mappings not verified in the tabbed rendering, so their prices are not observed. |
| Anytime scorers | AVAILABLE | Four visible selections below; listed names are not confirmed starters. |
| Other Asian handicaps; whole/quarter totals; first/last scorer | UNAVAILABLE | No complete, unambiguous standard selection/line/price observed. |
| Other families | EXCLUDED | Common football exclusions apply. |

### Quotes

| Market / outcome order | Line | Decimal odds | Implied % | Rules | Quote / UTC | Movement |
|---|---|---|---|---|---|---|
| 1X2: H / D / A | none | 1.5333 / 5.0000 / 5.0000 | 65.22 / 20.00 / 20.00 | F | [Betfair][S1] C | D1 |
| Total goals: O / U | 0.5 | 1.0040 / 21.0000 | 99.60 / 4.76 | F | [Betfair][S1] C | N/O |
| Total goals: O / U | 1.5 | 1.0714 / 8.0000 | 93.33 / 12.50 | F | [Betfair][S1] C | N/O |
| Total goals: O / U | 2.5 | 1.3000 / 3.4000 | 76.92 / 29.41 | F | [Betfair][S1] C | N/O |
| Total goals: O / U | 3.5 | 1.8000 / 2.0000 | 55.56 / 50.00 | F | [Betfair][S1] C | N/O |
| BTTS: Yes / No | both score ≥1 | 1.4000 / 2.8000 | 71.43 / 35.71 | F | [Betfair][S1] C | N/O |
| Team goals: Leipzig O | 1.5 | 1.2857 | 77.78 | F | [Betfair][S1] P | N/O |
| Double chance: 1X / 12 / X2 | two results | 1.1818 / 1.1667 / 2.3000 | 84.62 / 85.71 / 43.48 | F | [BetVictor][V1] C | N/O |
| DNB: H / A | 0 | 1.2500 / 3.7000 | 80.00 / 27.03 | D | [BetVictor][V1] C | N/O |
| 3-way: H / handicap draw / A | H −1; A +1 | 2.3000 / 3.8000 / 2.3000 | 43.48 / 26.32 / 43.48 | H1 | [BetVictor][V1] C | N/O |
| Romulo: anytime goal | ≥1 | 2.0000 | 50.00 | G | [Betfair][S1] P | N/O |
| Christopher Nkunku: anytime goal | ≥1 | 2.1000 | 47.62 | G | [Betfair][S1] P | N/O |
| Antonio Nusa: anytime goal | ≥1 | 2.4000 | 41.67 | G | [Betfair][S1] P | N/O |
| Tidiam Gomis: anytime goal | ≥1 | 2.6000 | 38.46 | G | [Betfair][S1] P | N/O |

### Movement

**D1 — display difference:** the same Betfair URL showed Leipzig 1.5000 and Mainz 5.5000 in the earlier retrieval ending 13:26:26Z; C shows 1.5333 and 5.0000. Draw remained 5.0000 in those observations. This is not a verified opening-to-current history. Other movement: not observed.

### Gaps and handoff

The −1 handicap has three outcomes: Leipzig winning by exactly one settles the handicap-draw selection, not a refund. DNB needs a separate draw/push probability. Core quote identification is usable for review; outcome probability and lineup evidence are still missing from this seat.

**Seat-level decision: NO BET pending independent probability and final validation.** No primary forecast, alternative or value tier is asserted by this market inventory.

## 2. Internazionale at Frosinone

**Serie A • 2026-12-05T17:00Z • supplied ESPN ID 401875023.** Home = Frosinone; away = Inter.

### Fixture and evidence

The public Betfair heading matches Frosinone–Inter, Serie A, 5 December, 17:00. ESPN ID verification is unresolved.

### Market coverage

| Family | Status | Reason / boundary |
|---|---|---|
| 1X2; match totals; BTTS | AVAILABLE | Complete displayed sets below. |
| Anytime scorers | AVAILABLE | Four standard prices; boosted prices excluded. |
| Double chance; DNB; three-way handicap | AVAILABLE | Complete BetVictor sets below; other Asian handicaps remain unavailable (price not observed). |
| Team totals; whole/quarter totals | UNAVAILABLE | Team tab identity or a complete priced line was not verified. |
| First/last scorer | AVAILABLE | Two complete standard first/last pairs at BetVictor; boosted offers excluded. |
| Other families | EXCLUDED | Common football exclusions apply. |

### Quotes

| Market / outcome order | Line | Decimal odds | Implied % | Rules | Quote / UTC | Movement |
|---|---|---|---|---|---|---|
| 1X2: H / D / A | none | 5.5000 / 5.5000 / 1.4706 | 18.18 / 18.18 / 68.00 | F | [Betfair][S2] P | D2 |
| Total goals: O / U | 0.5 | 1.0020 / 26.0000 | 99.80 / 3.85 | F | [Betfair][S2] P | N/O |
| Total goals: O / U | 1.5 | 1.0625 / 9.0000 | 94.12 / 11.11 | F | [Betfair][S2] P | N/O |
| Total goals: O / U | 2.5 | 1.2222 / 4.1000 | 81.82 / 24.39 | F | [Betfair][S2] P | N/O |
| Total goals: O / U | 3.5 | 1.6000 / 2.3000 | 62.50 / 43.48 | F | [Betfair][S2] P | D2 |
| BTTS: Yes / No | both score ≥1 | 1.3333 / 3.1000 | 75.00 / 32.26 | F | [Betfair][S2] P | N/O |
| Double chance: 1X / 12 / X2 | two results | 2.6000 / 1.1000 / 1.1538 | 38.46 / 90.91 / 86.67 | F | [BetVictor][V2] L | N/O |
| DNB: H / A | 0 | 4.2000 / 1.2000 | 23.81 / 83.33 | D | [BetVictor][V2] L | N/O |
| 3-way: H / handicap draw / A | H +1; A −1 | 2.6000 / 4.0000 / 2.0000 | 38.46 / 25.00 / 50.00 | H+ | [BetVictor][V2] L | N/O |
| Francesco Pio Esposito: anytime goal | ≥1 | 1.8000 | 55.56 | G | [Betfair][S2] P | D2 |
| Lautaro Martinez: anytime goal | ≥1 | 1.8333 | 54.55 | G | [Betfair][S2] P | N/O |
| Marcus Thuram: anytime goal | ≥1 | 1.8333 | 54.55 | G | [Betfair][S2] P | D2 |
| Ange-Yoan Bonny: anytime goal | ≥1 | 1.8333 | 54.55 | G | [Betfair][S2] P | N/O |
| Lautaro Martinez: first / last | first / last goal | 4.1000 / 4.1000 | 24.39 / 24.39 | GV | [BetVictor][V2] L | N/O |
| Marcus Thuram-Ulien: first / last | first / last goal | 4.8000 / 4.8000 | 20.83 / 20.83 | GV | [BetVictor][V2] L | N/O |

### Movement

**D2 — display differences from C to P:** draw 5.0000→5.5000; over/under 3.5 goals 1.6154/2.2500→1.6000/2.3000; Esposito anytime 1.8333→1.8000; Thuram anytime 1.8000→1.8333. The displayed player order also changed; selections were matched by name, not row position. Feed timestamps are unknown. Other movement: not observed. BetVictor supplement: movement not observed; search snippets are not timestamped opening quotes.

### Gaps and handoff

The published standard scorer rules apply to the ordinary market shown; no lineup, starting status or expected minutes are established here. Inter's short price is not evidence of positive value. Frosinone +1 is three-way: an Inter win by exactly one settles the handicap draw, not a push. First/last prices are distinct contracts even when the displayed odds coincide.

**Seat-level decision: NO BET pending independent probability and final validation.** No primary forecast, alternative or value tier is asserted by this market inventory.

## 3. San Antonio Spurs at Dallas Mavericks

**NBA • 2026-12-05T02:30Z • supplied ESPN ID 401909451.** Home = Dallas; away = San Antonio.

### Fixture and evidence

BetVictor displays 5 December 02:30, matching the request. Betfair displays 02:40 for the same pairing. This unresolved ten-minute discrepancy applies to every Betfair prop below; do not silently replace the requested start. ESPN ID verification is unresolved.

### Market coverage

| Family | Status | Reason / boundary |
|---|---|---|
| Moneyline; spread; match total; team totals | AVAILABLE | BetVictor full-game prices; five additional complete spread pairs recorded. |
| Points; rebounds; assists; made threes; steals; PRA | AVAILABLE | Representative complete standard O/U pairs from Betfair, subject to event-time confirmation. PRA means points + rebounds + assists. |
| Blocks; turnovers; integer spread/total lines | UNAVAILABLE | No complete priced line verified; a blocks heading alone is insufficient. |
| Points+rebounds; points+assists; rebounds+assists | EXCLUDED | Displayed, but overlap the retained single-stat/PRA families; no separate model supports extra candidate sets. |
| Quarter/half markets; milestones; double/triple doubles; first basket; margins; race-to; combos | EXCLUDED | Need period-specific or tail/correlation models; outside the prioritized full-game comparison. |

### Quotes

Betfair BP rows retain the **02:40 versus 02:30 time conflict**. They are displayed quotes, not cleared betting candidates.

| Market / outcome order | Line | Decimal odds | Implied % | Rules | Quote / UTC | Movement |
|---|---|---|---|---|---|---|
| Moneyline: SAS / DAL | none | 1.2500 / 3.5000 | 80.00 / 28.57 | B | [BetVictor][V3] C | N/O |
| Spread: SAS / DAL | −8.5 / +8.5 | 1.8000 / 1.9500 | 55.56 / 51.28 | B | [BetVictor][V3] C | N/O |
| Total points: O / U | 223.5 | 1.9000 / 1.9000 | 52.63 / 52.63 | B | [BetVictor][V3] C | N/O |
| Dallas team points: O / U | 107.5 | 1.8500 / 1.8500 | 54.05 / 54.05 | B | [BetVictor][V3] C | N/O |
| San Antonio team points: O / U | 116.5 | 1.8500 / 1.8500 | 54.05 / 54.05 | B | [BetVictor][V3] C | N/O |
| Alternative spread: SAS / DAL | −3.5 / +3.5 | 1.4000 / 2.7000 | 71.43 / 37.04 | B | [BetVictor][V3] C | N/O |
| Alternative spread: SAS / DAL | −4.5 / +4.5 | 1.4500 / 2.5000 | 68.97 / 40.00 | B | [BetVictor][V3] C | N/O |
| Alternative spread: SAS / DAL | −5.5 / +5.5 | 1.5000 / 2.4000 | 66.67 / 41.67 | B | [BetVictor][V3] C | N/O |
| Alternative spread: SAS / DAL | −6.5 / +6.5 | 1.6000 / 2.2000 | 62.50 / 45.45 | B | [BetVictor][V3] C | N/O |
| Alternative spread: SAS / DAL | −7.5 / +7.5 | 1.7000 / 2.0500 | 58.82 / 48.78 | B | [BetVictor][V3] C | N/O |
| Cooper Flagg points: O / U | 24.5 | 1.8333 / 1.8333 | 54.55 / 54.55 | BP | [Betfair][S3] N | N/O |
| Cooper Flagg rebounds: O / U | 6.5 | 1.6667 / 2.1000 | 60.00 / 47.62 | BP | [Betfair][S3] N | N/O |
| Cooper Flagg assists: O / U | 6.5 | 1.8000 / 1.9091 | 55.56 / 52.38 | BP | [Betfair][S3] N | D3 |
| De'Aaron Fox assists: O / U | 5.5 | 2.1000 / 1.6667 | 47.62 / 60.00 | BP | [Betfair][S3] N | N/O |
| Cooper Flagg made threes: O / U | 1.5 | 1.8333 / 1.8333 | 54.55 / 54.55 | BP | [Betfair][S3] N | D3 |
| Cooper Flagg steals: O / U | 1.5 | 2.2000 / 1.5714 | 45.45 / 63.64 | BP | [Betfair][S3] N | N/O |
| Victor Wembanyama steals: O / U | 1.5 | 2.4000 / 1.4444 | 41.67 / 69.23 | BP | [Betfair][S3] N | N/O |
| Cooper Flagg PRA: O / U | 38.5 | 1.8333 / 1.8333 | 54.55 / 54.55 | BP | [Betfair][S3] N | N/O |

### Movement

**D3 — display differences:** from the earlier retrieval ending 13:30:01Z to N, Flagg assists O/U 6.5 changed 1.8333/1.8333→1.8000/1.9091; Flagg over 1.5 threes changed 1.8000→1.8333. BetVictor movement: not observed. These observations do not establish a continuous price history.

### Gaps and handoff

All player prices require identity, participation and minutes checks; the book listing proves none of those. A [FanDuel editorial preview](https://fanduel.com/research/mavericks-vs-spurs-prediction-nba-odds-spread-best-bets-for-12-4-2026) showed 222.5 in prose and 224.5 in its odds table, so neither is used as the current executable total. Do not mix those numbers with BetVictor's 223.5. The Ireland-labelled BetVictor page was publicly readable; account/jurisdiction eligibility and the applicable betslip rules were not checked.

**Seat-level decision: NO BET pending independent probability and final validation.** No primary forecast, alternative or value tier is asserted by this market inventory.

## 4. Coventry City at Manchester United

**Premier League • 2026-12-05T15:00Z • supplied ESPN ID 401879210.** Home = Manchester United; away = Coventry.

### Fixture and evidence

The public Betfair heading matches Manchester United–Coventry, Premier League, 5 December, 15:00. ESPN ID verification is unresolved.

### Market coverage

| Family | Status | Reason / boundary |
|---|---|---|
| 1X2; match totals; BTTS | AVAILABLE | Complete standard displayed sets below. |
| Anytime / first scorers | AVAILABLE | Displayed quotes; Safe Sub terms require selection-level confirmation (GS). |
| Double chance; DNB; three-way handicap | AVAILABLE | Complete BetVictor sets below; other Asian handicaps remain unavailable (price not observed). |
| Team totals; whole/quarter totals; last scorer | UNAVAILABLE | No unambiguous complete quote verified. |
| Other families | EXCLUDED | Common football exclusions apply. |

### Quotes

| Market / outcome order | Line | Decimal odds | Implied % | Rules | Quote / UTC | Movement |
|---|---|---|---|---|---|---|
| 1X2: H / D / A | none | 1.5500 / 4.6000 / 5.5000 | 64.52 / 21.74 / 18.18 | F | [Betfair][S4] C | D4 |
| Total goals: O / U | 0.5 | 1.0020 / 17.0000 | 99.80 / 5.88 | F | [Betfair][S4] C | N/O |
| Total goals: O / U | 1.5 | 1.1111 / 6.0000 | 90.00 / 16.67 | F | [Betfair][S4] C | N/O |
| Total goals: O / U | 2.5 | 1.4444 / 2.6250 | 69.23 / 38.10 | F | [Betfair][S4] C | N/O |
| Total goals: O / U | 3.5 | 2.2000 / 1.6154 | 45.45 / 61.90 | F | [Betfair][S4] C | D4 |
| BTTS: Yes / No | both score ≥1 | 1.5333 / 2.4500 | 65.22 / 40.82 | F | [Betfair][S4] C | N/O |
| Double chance: 1X / 12 / X2 | two results | 1.1818 / 1.1538 / 2.2500 | 84.62 / 86.67 / 44.44 | F | [BetVictor][V4] L | N/O |
| DNB: H / A | 0 | 1.2500 / 3.6000 | 80.00 / 27.78 | D | [BetVictor][V4] L | N/O |
| 3-way: H / handicap draw / A | H +1; A −1 | 1.1818 / 5.7500 / 9.0000 | 84.62 / 17.39 / 11.11 | H+ | [BetVictor][V4] L | N/O |
| Bryan Mbeumo: anytime / first | ≥1 / first goal | 2.1000 / 5.5000 | 47.62 / 18.18 | GS | [Betfair][S4] P | N/O |
| Bruno Fernandes: anytime / first | ≥1 / first goal | 2.3000 / 6.0000 | 43.48 / 16.67 | GS | [Betfair][S4] P | N/O |
| Matheus Cunha: anytime / first | ≥1 / first goal | 2.6250 / 6.5000 | 38.10 / 15.38 | GS | [Betfair][S4] P | N/O |
| Joshua Zirkzee: anytime / first | ≥1 / first goal | 2.7000 / 7.0000 | 37.04 / 14.29 | GS | [Betfair][S4] P | N/O |

### Movement

**D4 — display differences:** the earlier retrieval ending 13:23:33Z showed United 1.5333 and O/U 3.5 goals 2.1500/1.6667; C shows 1.5500 and 2.2000/1.6154. No quote-issuance timestamps were supplied. Other movement: not observed. BetVictor supplement: movement not observed; search snippets are not timestamped opening quotes.

### Gaps and handoff

A Safe Sub scorer contract can win through a replacement; a probability for the named player alone is not the probability of that promoted contract. Confirm the icon and applicable rules before any EV comparison. The BetVictor handicap is United +1 / Coventry −1: a one-goal Coventry win is the handicap draw, not a refund.

**Seat-level decision: NO BET pending independent probability and final validation.** No primary forecast, alternative or value tier is asserted by this market inventory.

## 5. Liverpool at Chelsea

**Premier League • 2026-12-05T12:30Z • supplied ESPN ID 401879213.** Home = Chelsea; away = Liverpool.

### Fixture and evidence

The public Betfair heading matches Chelsea–Liverpool, Premier League, 5 December, 12:30. ESPN ID verification is unresolved.

### Market coverage

| Family | Status | Reason / boundary |
|---|---|---|
| 1X2; match totals; BTTS | AVAILABLE | Complete standard displayed sets below. |
| Anytime / first scorers | AVAILABLE | Displayed quotes with selection-level Safe Sub confirmation outstanding. |
| Double chance; DNB; three-way handicap | AVAILABLE | Complete BetVictor sets below; other Asian handicaps remain unavailable (price not observed). |
| Team totals; whole/quarter totals; last scorer | UNAVAILABLE | No unambiguous complete quote verified. |
| Other families | EXCLUDED | Common football exclusions apply. |

### Quotes

| Market / outcome order | Line | Decimal odds | Implied % | Rules | Quote / UTC | Movement |
|---|---|---|---|---|---|---|
| 1X2: H / D / A | none | 3.4000 / 3.9000 / 2.0000 | 29.41 / 25.64 / 50.00 | F | [Betfair][S5] P | N/O |
| Total goals: O / U | 0.5 | 1.0040 / 17.0000 | 99.60 / 5.88 | F | [Betfair][S5] P | N/O |
| Total goals: O / U | 1.5 | 1.1250 / 5.5000 | 88.89 / 18.18 | F | [Betfair][S5] P | N/O |
| Total goals: O / U | 2.5 | 1.4444 / 2.6250 | 69.23 / 38.10 | F | [Betfair][S5] P | N/O |
| Total goals: O / U | 3.5 | 2.2500 / 1.6000 | 44.44 / 62.50 | F | [Betfair][S5] P | N/O |
| BTTS: Yes / No | both score ≥1 | 1.4500 / 2.8000 | 68.97 / 35.71 | F | [Betfair][S5] P | D5 |
| Double chance: 1X / 12 / X2 | two results | 1.6667 / 1.2222 / 1.3333 | 60.00 / 81.82 / 75.00 | F | [BetVictor][V5] L | N/O |
| DNB: H / A | 0 | 2.3000 / 1.5714 | 43.48 / 63.64 | D | [BetVictor][V5] L | N/O |
| 3-way: H / handicap draw / A | H +1; A −1 | 1.6667 / 4.0000 / 3.6000 | 60.00 / 25.00 / 27.78 | H+ | [BetVictor][V5] L | N/O |
| Alexander Isak: anytime / first | ≥1 / first goal | 2.0000 / 5.0000 | 50.00 / 20.00 | GS | [Betfair][S5] P | N/O |
| Emmanuel Emegha: anytime / first | ≥1 / first goal | 2.8000 / 7.5000 | 35.71 / 13.33 | GS | [Betfair][S5] P | N/O |
| Danny Welbeck: anytime / first | ≥1 / first goal | 3.0000 / 8.0000 | 33.33 / 12.50 | GS | [Betfair][S5] P | N/O |
| Cole Palmer: anytime / first | ≥1 / first goal | 3.2500 / 8.5000 | 30.77 / 11.76 | GS | [Betfair][S5] P | N/O |

### Movement

**D5 — display difference:** BTTS Yes/No was 1.4444/2.7000 in the earlier retrieval ending 13:23:33Z and 1.4500/2.8000 at P. No opening price or continuous history was observed. Other movement: not observed. BetVictor supplement: movement not observed; search snippets are not timestamped opening quotes.

### Gaps and handoff

Both sides of a player market are not implied by an anytime quote; there is no quoted 'not to score' price here. The listed players and promotional statistics were not treated as verified lineups or event statistics. The BetVictor handicap is Chelsea +1 / Liverpool −1: a one-goal Liverpool win is the handicap draw. BetVictor's Ireland-labelled listing and applicable betslip terms need the same eligibility check as event 3.

**Seat-level decision: NO BET pending independent probability and final validation.** No primary forecast, alternative or value tier is asserted by this market inventory.

## 6. Crystal Palace at Aston Villa

**Premier League • 2026-12-05T15:00Z • supplied ESPN ID 401879215.** Home = Aston Villa; away = Crystal Palace.

### Fixture and evidence

The public bookmaker headings match Aston Villa–Crystal Palace, Premier League, 5 December, 15:00. ESPN ID verification is unresolved.

### Market coverage

| Family | Status | Reason / boundary |
|---|---|---|
| 1X2; double chance; DNB; three-way handicap | AVAILABLE | Complete displayed sets below; note the home +1 handicap sign. |
| Match totals; BTTS | AVAILABLE | Four half-goal totals and both BTTS outcomes. |
| Anytime / first scorers | AVAILABLE | Displayed quotes; GS qualification outstanding. |
| Other Asian handicaps; team totals; whole/quarter totals; last scorer | UNAVAILABLE | No unambiguous complete priced contract verified. |
| Other families | EXCLUDED | Common football exclusions apply. |

### Quotes

| Market / outcome order | Line | Decimal odds | Implied % | Rules | Quote / UTC | Movement |
|---|---|---|---|---|---|---|
| 1X2: H / D / A | none | 1.7000 / 4.1000 / 4.7500 | 58.82 / 24.39 / 21.05 | F | [Betfair][S6] C | N/O |
| Total goals: O / U | 0.5 | 1.0100 / 13.0000 | 99.01 / 7.69 | F | [Betfair][S6] C | N/O |
| Total goals: O / U | 1.5 | 1.1429 / 5.0000 | 87.50 / 20.00 | F | [Betfair][S6] C | N/O |
| Total goals: O / U | 2.5 | 1.5333 / 2.3750 | 65.22 / 42.11 | F | [Betfair][S6] C | N/O |
| Total goals: O / U | 3.5 | 2.5000 / 1.5000 | 40.00 / 66.67 | F | [Betfair][S6] C | N/O |
| BTTS: Yes / No | both score ≥1 | 1.5714 / 2.3750 | 63.64 / 42.11 | F | [Betfair][S6] C | N/O |
| Double chance: 1X / 12 / X2 | two results | 1.1818 / 1.1538 / 2.2500 | 84.62 / 86.67 / 44.44 | F | [BetVictor][V6] C | N/O |
| DNB: H / A | 0 | 1.2500 / 3.6000 | 80.00 / 27.78 | D | [BetVictor][V6] C | N/O |
| 3-way: H / handicap draw / A | H +1; A −1 | 1.1818 / 5.7500 / 9.0000 | 84.62 / 17.39 / 11.11 | H+ | [BetVictor][V6] C | N/O |
| Nicolas Jackson: anytime / first | ≥1 / first goal | 1.8333 / 4.2000 | 54.55 / 23.81 | GS | [Betfair][S6] P | N/O |
| Jean-Philippe Mateta: anytime / first | ≥1 / first goal | 3.0000 / 7.5000 | 33.33 / 13.33 | GS | [Betfair][S6] P | N/O |
| Jorgen Strand Larsen: anytime / first | ≥1 / first goal | 3.0000 / 7.5000 | 33.33 / 13.33 | GS | [Betfair][S6] P | N/O |
| Johan Manzambi: anytime / first | ≥1 / first goal | 3.1000 / 7.5000 | 32.26 / 13.33 | GS | [Betfair][S6] P | N/O |

### Movement

**Movement: not observed.** Different prices at different books are not time-series movement. No opening/closing comparison, liquidity or limit history was verified.

### Gaps and handoff

The displayed three-way contract is Villa **+1**, Palace **−1**. A Palace one-goal win settles the handicap draw; Villa +1 loses in that case, rather than pushing. A reviewer must not substitute a two-way Asian +1 model. Scorer GS and DNB push-probability checks remain outstanding.

**Seat-level decision: NO BET pending independent probability and final validation.** No primary forecast, alternative or value tier is asserted by this market inventory.

## 7. Deportivo at Racing Santander

**LaLiga • 2026-12-05T13:00Z • supplied ESPN ID 401882780.** Home = Racing Santander; away = Deportivo.

### Fixture and evidence

Betfair Sportsbook displays Racing Santander–Deportivo, Spanish LaLiga, 5 December, 13:00; its Exchange event description explicitly names 5 December 2026. ESPN ID verification is unresolved.

### Market coverage

| Family | Status | Reason / boundary |
|---|---|---|
| 1X2; match totals; BTTS | AVAILABLE | Complete standard Sportsbook sets below. |
| Anytime scorers | UNAVAILABLE for verified settlement | Prices are observed and retained separately as evidence, but the Safe Sub banner conflicts with the published competition list (G?). |
| Double chance; DNB; handicaps | UNAVAILABLE | Sportsbook tabs lack complete prices; BetVictor search-index discovery could not be verified by opening its event page. |
| Team totals; whole/quarter totals; first/last scorer | UNAVAILABLE | No unambiguous complete standard quote verified. |
| Exchange; alternate Sportsbet rendering | EXCLUDED | Exchange shows Suspended; Sportsbet shows Live without an unambiguous event date in the retrieved body. |
| Other families | EXCLUDED | Common football exclusions apply. |

### Quotes

The last four rows are **observed prices held out of AVAILABLE status** because G? settlement is unresolved.

| Market / outcome order | Line | Decimal odds | Implied % | Rules | Quote / UTC | Movement |
|---|---|---|---|---|---|---|
| 1X2: H / D / A | none | 2.3750 / 3.7500 / 2.8000 | 42.11 / 26.67 / 35.71 | F | [Betfair][S7] R | N/O |
| Total goals: O / U | 0.5 | 1.0100 / 17.0000 | 99.01 / 5.88 | F | [Betfair][S7] R | N/O |
| Total goals: O / U | 1.5 | 1.1429 / 5.5000 | 87.50 / 18.18 | F | [Betfair][S7] R | N/O |
| Total goals: O / U | 2.5 | 1.5000 / 2.6250 | 66.67 / 38.10 | F | [Betfair][S7] R | N/O |
| Total goals: O / U | 3.5 | 2.3000 / 1.6000 | 43.48 / 62.50 | F | [Betfair][S7] R | N/O |
| BTTS: Yes / No | both score ≥1 | 1.4000 / 2.8000 | 71.43 / 35.71 | F | [Betfair][S7] R | N/O |
| Yassir Zabiri: anytime goal | ≥1 | 1.7273 | 57.89 | G? | [Betfair][S7] R | N/O |
| Pierre-Emerick Aubameyang: anytime goal | ≥1 | 2.2500 | 44.44 | G? | [Betfair][S7] R | N/O |
| Andres Martin: anytime goal | ≥1 | 2.7000 | 37.04 | G? | [Betfair][S7] R | N/O |
| Bil Nsongo: anytime goal | ≥1 | 2.8000 | 35.71 | G? | [Betfair][S7] R | N/O |

### Movement

**Movement: not observed.** One accepted Sportsbook snapshot. Prices on Sportsbet, BetVictor's search snippet and the Exchange are not a movement series.

### Gaps and handoff

The [Exchange event](https://www.betfair.com/exchange/plus/en/football/spanish-la-liga/racing-santander-v-deportivo-betting-36352768) corroborates the full date but marks its displayed markets Suspended. The [Sportsbet event](https://www.sportsbet.com.au/betting/soccer/spain/spanish-la-liga/racing-santander-v-deportivo-11203807) has an unresolved Live/date state, so its prices are not carried forward. The [BetVictor event](https://www.betvictor.com/en-gb/sports/240/meetings/6320610/events/2843176183) failed two direct-open attempts; indexed odds are not promoted to verified current quotes. Betfair's scorer banner says Safe Sub while the published eligibility list omits LaLiga: **no scorer EV/BET until resolved**.

**Seat-level decision: NO BET pending independent probability and final validation.** No primary forecast, alternative or value tier is asserted by this market inventory.

## Final-review handoff

The seven events remain in requester order. A ranking by forecast strength is **not supportable from prices alone**. Core handicap/DNB coverage is available for events 1, 2, 4, 5 and 6; that is evidence coverage, not betting value. Event 3 has an unresolved start-time discrepancy; event 7 has scorer-settlement ambiguity. Those contract-identification risks must be resolved separately from sporting outcome risk.

For **every outcome** in the tables: independent `p [lower, upper]` = **not estimated**; forecast confidence HIGH/MODERATE/LOW = **not assigned**; EV = **not calculated**. For DNB, `win / halfWin / push / halfLoss / loss` probabilities are not estimated; halfWin and halfLoss are structurally zero. Other quoted half-lines have no numerical push/half states, but void rules still apply. Do not equate any reciprocal with an independent p or use it to manufacture zero/positive EV.

The final reviewer needs current lineup/rotation and sporting evidence, then a probability interval for the **exact** quoted contract. Football review must cover xG/xGA, pressing, set pieces, rotation and congestion; NBA review must cover pace, efficiencies, usage, rest/back-to-backs and minutes. None was inferred from bookmaker marketing statistics here.

For a binary valid bet, `EV = p*decimal − 1`. For push/half markets use `EV = win*(decimal−1) + halfWin*(decimal−1)/2 − halfLoss/2 − loss`, with probabilities summing to one. DNB therefore needs win, draw/push and loss separately. No EV/BET is justified without the required split. If proceeding later, apply the requested gates: HIGH PROBABILITY only at p≥0.65 and EV≥+1%; BEST VALUE only at p≥0.40 and EV≥+3%; otherwise NO BET. Negative EV, insufficient evidence or missing usable odds also means NO BET.

No parlay is proposed. BTTS, goal totals and scorers share goal/lineup exposure; NBA team totals, player scoring and PRA share pace, minutes and usage. Multiplying marginal probabilities assumes independence and is not justified for these combinations. Cross-book prices in this inventory are separate observations, not an executable accumulator. No outcome or profit is guaranteed.

## Source and retrieval notes

Each quote's bookmaker link resolves through the registry below. All sources were public pages; no login, paywall or geographic restriction was bypassed. Searches were shared within this single role; primary pages were reopened for bounded quote validation, not represented as separate researchers. ESPN event pages returned verification challenges and were not bypassed. The supplied ESPN identifiers are retained solely for matching the assignment.

[S1]: https://www.betfair.com/betting/football/german-bundesliga/rb-leipzig-v-mainz/e-36353039 "Betfair event quote"
[V1]: https://www.betvictor.com/en-gb/sports/240/meetings/6316510/events/2843182379 "BetVictor event quote"
[S2]: https://www.betfair.com/betting/football/italian-serie-a/frosinone-v-inter/e-36370730 "Betfair event quote"
[V3]: https://www.betvictor.com/en-ie/sports/227/meetings/367476010/events/2843222095 "BetVictor event quote"
[S3]: https://www.betfair.com/betting/basketball/nba/san-antonio-spurs-dallas-mavericks/e-36372524 "Betfair event quote"
[S4]: https://www.betfair.com/betting/football/english-premier-league/man-utd-v-coventry/e-36381287 "Betfair event quote"
[S5]: https://www.betfair.com/betting/football/english-premier-league/chelsea-v-liverpool/e-36381343 "Betfair event quote"
[S6]: https://www.betfair.com/betting/football/english-premier-league/aston-villa-v-crystal-palace/e-36381371 "Betfair event quote"
[V6]: https://www.betvictor.com/en-gb/sports/240/meetings/6323610/events/2843226766 "BetVictor event quote"
[S7]: https://www.betfair.com/betting/football/spanish-la-liga/racing-santander-v-deportivo/e-36352768 "Betfair event quote"
[V2]: https://www.betvictor.com/en-gb/sports/240/meetings/6317710/events/2843217523 "BetVictor event quote"
[V4]: https://www.betvictor.com/en-gb/sports/240/meetings/6323610/events/2843226745 "BetVictor event quote"
[V5]: https://www.betvictor.com/en-ie/sports/240/meetings/6323610/events/2843227015 "BetVictor event quote"

## Agent

- **Role actually run:** Stage 2 markets specialist, one Codex session, with local arithmetic/structure self-checks.
- **Model:** Codex, based on GPT-6; exact deployment identifier is not exposed.
- **Other roles:** no statistics agent, parallel subagent or independent final reviewer was run or claimed in this assignment. Stage 1's accepted report was not used.
- **Gaps:** no independent p intervals, sporting evidence assessment, complete player roster, customer eligibility/limits, accepted betslip, bookmaker-issued timestamps, opening/closing history, resolved NBA timing discrepancy or resolved LaLiga scorer promotion. Table prices can change after retrieval.

