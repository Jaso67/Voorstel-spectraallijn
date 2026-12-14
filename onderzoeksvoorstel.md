# Onderzoeksvoorstel: oplossend vermogen van een tralie-monochromator

Dec 14, 2026 · @B

## Wetenschappelijke samenvatting

Een tralie-monochromator scheidt twee spectraallijnen alleen als hun golflengteverschil groter is dan Δλ = λ/R. De theorie geeft als bovengrens R\_theor = m·N\_tot, met m de orde en N\_tot het aantal belichte tralielijnen. In de praktijk is het gemeten R kleiner, maar welke factor dan de grens bepaalt, is niet vanzelfsprekend. Wij onderzoeken hoe het gemeten oplossend vermogen afhangt van de orde m, het aantal belichte lijnen en de breedte van de ingangsspleet, en vergelijken dat met m·N\_tot.

We gebruiken de monochromatoropstelling met een Na-lamp en een Hg-lamp. Het Na-doublet (589,0 en 589,6 nm) vraagt R ≈ 990, de gele Hg-lijnen (577,0 en 579,1 nm) vragen R ≈ 275. Met een verstelbaar diafragma direct voor het tralie stellen we de bundelbreedte W in, en daarmee N\_tot = N·W. We vergelijken tralies van 300 en 600 lijnen/mm met een stukje cd (ongeveer 625 lijnen/mm). De camera legt het lijnprofiel vast: de intensiteit als functie van de positie dwars op de lijn. Uit de breedte van dat profiel volgt de kleinste scheidbare δλ en daarmee R\_gemeten = λ/δλ.

Een Python-simulatie berekent het verwachte lijnprofiel uit drie bijdragen: de diffractie aan het belichte deel van het tralie, het beeld van de spleet en de pixelgrootte. Zo voorspellen we bij welke W en spleetbreedte s het doublet net gescheiden wordt.

We verwachten dat R evenredig is met m·W zolang de bundel smal is, en dat R bij brede bundels afvlakt op een plateau dat door de spleet en de camera wordt bepaald. Voor de cd verwachten we een lager R, door een minder regelmatige spoorafstand en een niet volmaakt vlak oppervlak.

## Beschrijving van het voorgestelde onderzoek

**Onderzoeksvraag.** Hoe hangt het gemeten oplossend vermogen R = λ/δλ van een tralie-monochromator af van de orde m, het aantal belichte tralielijnen N\_tot en de spleetbreedte s, en wanneer bereikt het de theoretische grens m·N\_tot?

**Theorie.** Een lijn op de camera heeft een eindige breedte door drie bijdragen. Elk geeft een eigen grens aan R:

```latex
R_{\mathrm{diff}} = m N W, \qquad R_{\mathrm{spleet}} \approx \frac{m N f_1 \lambda}{s}, \qquad R_{\mathrm{pixel}} \approx \frac{m N f_2 \lambda}{p}
```

Hierin is N het aantal lijnen per mm, W de bundelbreedte op het tralie, f₁ en f₂ de brandpuntsafstanden en p de pixelgrootte (cos-factoren weggelaten). Met de volle bundel (W ≈ 25 mm) is m·N\_tot ≈ 15 000, dus dan begrenzen de spleet en de camera R, niet het tralie. Daarom maken we W klein en instelbaar. De kleinste bijdrage bepaalt R; de simulatie combineert ze exact door convolutie.

**Opstelling.** De standaard monochromatoropstelling: lamp, ingangsspleet in het brandpunt van f₁, tralie op draaitafel, f₂ en de Thorlabs-camera in het brandvlak. Nieuw is een verstelbaar diafragma (tweede spleet) direct voor het tralie, evenwijdig aan de tralielijnen. Daarmee is N\_tot = N·W. W meten we met een schuifmaat, s met de micrometer van de spleet. Beide kalibreren we met de diffractie van de uitlijnlaser.

**Proof of concept.** Met f₁ = f₂ = 200 mm (aanname) gelden de volgende voorspellingen voor het Na-doublet:

| Tralie | m | W\_krit voor Na (mm) | W\_krit voor Hg-geel (mm) | Afstand doublet op camera (µm) |
| --- | --- | --- | --- | --- |
| 300 lijnen/mm | 1 | 3,3 | 0,92 | 36 |
| 300 lijnen/mm | 2 | 1,6 | 0,46 | 72 |
| 600 lijnen/mm | 1 | 1,6 | 0,46 | 72 |
| 600 lijnen/mm | 2 | 0,82 | 0,23 | 143 |
| cd (\~625/mm) | 1 | 1,6 | 0,44 | 75 |

De kritische bundelbreedtes liggen tussen 0,2 en 3,3 mm en zijn met een spleet goed in te stellen. Het doublet ligt 7 tot 28 pixels uit elkaar (bij p = 5,2 µm), dus de camera kan het meten. De spleet moet dan wel smaller zijn dan ongeveer 36 µm (300/mm, m = 1) tot 72 µm (600/mm, m = 1).

**Meetplan.** Per instelling maken we drie opnames.

| Serie | Wat varieert | Wat vast staat | Lijnen | Aantal opnames |
| --- | --- | --- | --- | --- |
| A: bundelbreedte | W in 7 stappen, 0,3 tot 6 mm | s ≈ 20 µm | Na en Hg; 300 en 600/mm; m = 1 en 2 | 7 × 4 × 3 = 84 per lamp |
| B: spleetbreedte | s in 6 stappen, 20 tot 200 µm | volle bundel | Na en Hg; 600/mm; m = 1 | 6 × 2 × 3 = 36 |
| C: cd | W in 4 stappen | s ≈ 20 µm | Na; m = 1 (en 2 als het licht genoeg is) | 12 tot 24 |

Een opname met aflezing kost ongeveer 2 minuten, dus de opnames samen kosten ruim 7 uur. Tralie wisselen en opnieuw uitlijnen kost ongeveer 45 minuten per keer. De cd ijken we eerst met de laser (d uit de eerste-orde hoek). We gebruiken een hele cd met een masker, zodat we niet hoeven te knippen; het belichte stuk is klein genoeg om vlak te zijn.

**Analyse.** Per opname middelen we de pixelrijen over de lijnhoogte tot een profiel I(x). We kalibreren de dispersie in de opstelling zelf met de bekende afstand van de gele Hg-lijnen (2,11 nm). Zo valt de onzekerheid in f₂ weg. Op het profiel fitten we (scipy curve\_fit) het gesimuleerde model van twee lijnen met vaste golflengteverhouding; vrije parameters zijn positie, amplitude en breedte. Uit de gefitte breedte volgt δλ en R\_gemeten. De onzekerheid komt uit de fit en de spreiding over de drie herhalingen. Daarnaast bepalen we de dipdiepte tussen de twee pieken; bij een dip onder 81% van het maximum noemen we het doublet gescheiden (Rayleigh-criterium).

We plotten R\_gemeten tegen m·N·W voor alle tralies en ordes in één figuur. Bij kleine W verwachten we een rechte lijn door de oorsprong met helling 1 (Rayleigh); die helling toetsen we met een gewogen lineaire fit en een χ²-test. Het plateau bij grote W vergelijken we met de voorspelde R\_spleet uit serie B.

**Simulatie.** In Python berekenen we het lijnprofiel als de traliefunctie \[sin(N\_tot·δ/2)/sin(δ/2)\]², met δ het faseverschil tussen naburige lijnen. Dat profiel convolueren we met het spleetbeeld (breedte s·f₂/f₁) en integreren we over de pixels. Voor Na tellen we twee lijnen op met intensiteitsverhouding D2:D1 ≈ 2:1. De simulatie levert de voorspelde W\_krit en s\_krit, en het model voor de fit.

**Verwacht resultaat.** Een grafiek van R tegen m·N·W met een lineair, diffractiebegrensd deel en een plateau, plus de grens W\_krit waarbij het Na-doublet zichtbaar splitst. Voor de cd verwachten we dezelfde trend met een lager plateau.

## Tijdspad

Harde deadlines zijn het voorstel op 20 december en het eindverslag op de vrijdag voor week 5. De exacte TU-dagen vullen we in uit het rooster op Brightspace.

| Wanneer | Activiteit | Deadline |
| --- | --- | --- |
| 14–18 dec | Simulatie v1 (W\_krit, s\_krit), proefmeting: past een diafragma voor het tralie, hoe ziet het doublet eruit op de camera | Zacht: voorstel af op 18 dec |
| 20 dec | Voorstel inleveren | Hard |
| TU-dag 1 | Uitlijnen met laser, W en s ijken, serie B (spleetbreedte) | Zacht: serie B geanalyseerd voor dag 2 |
| TU-dag 2 | Serie A met 600 lijnen/mm, Na en Hg, m = 1 en 2 |  |
| TU-dag 3 | Serie A met 300 lijnen/mm; cd ijken met laser, serie C | Zacht: alle ruwe data binnen |
| TU-dag 4 | Reserve: herhalen van mislukte of afwijkende metingen; analyse en fits |  |
| Daarna | Draft schrijven (RevTex), peer feedback verwerken | Draft volgens rooster |
| Vrijdag voor week 5 | Eindverslag inleveren | Hard |

Knelpunten en buffer. Te weinig licht bij smalle spleet en smalle bundel kan langere belichtingstijden vragen; we plannen daarvoor TU-dag 4 als reserve. Als de cd geen bruikbaar spectrum geeft, vervalt serie C en blijft de hoofdvraag over. Uitlijnen na een traliewissel (circa 45 minuten) is in de dagplanning meegenomen. Extra meetmaandagen vragen we tijdig aan.

## Veiligheidsaspecten

| Risico | Maatregel |
| --- | --- |
| Hete spectraallampen (brandwonden) | Alleen aan de steel vastpakken, lamp laten afkoelen voor verplaatsen, uitzetten als hij niet nodig is |
| UV-straling van de Hg-lamp, fel licht | Niet direct in de lamp of de spleet kijken; lamp afschermen; bundel alleen op scherm of camera |
| Uitlijnlaser (oogletsel) | Bundel op ooghoogte vermijden, geen reflecterende sieraden, nooit in de bundel of de reflectie van het tralie kijken |
| Gebroken lamp (kwik of natrium) | Niet aanraken, ruimte verlaten en direct de assistent waarschuwen |
| Scherpe randen bij de cd | Hele cd gebruiken met een masker in plaats van knippen of breken |
| Schade aan tralies en lenzen | Alleen aan de behuizing vastpakken, niet in het optische vlak aanraken, componenten vastzetten op het breadboard |
| Struikelen en stoten in een verduisterde ruimte | Kabels langs de tafelrand, tafel opgeruimd, niets los op de rand laten staan |

## Aannames om te controleren

Deze punten zijn nog niet bevestigd. Pas de getallen in de beschrijving aan zodra ze bekend zijn. Dit deel hoort niet in het ingeleverde voorstel.

- [ ] Brandpuntsafstanden f₁ en f₂: aangenomen 200 mm. Welke lenzen zijn er, en hoe groot is hun diameter?
- [ ] Camera: aangenomen pixelgrootte 5,2 µm. Welk Thorlabs-model is het (staat in ThorCam)?
- [ ] Is er een tweede verstelbare spleet of een diafragma om voor het tralie te zetten?
- [ ] Heeft de ingangsspleet een micrometer, en wat is de kleinste stand?
- [ ] Mag een cd (met masker) op de draaitafel worden gemonteerd?
- [ ] Is er een 300 lijnen/mm-tralie naast het 600 lijnen/mm-tralie?
- [ ] Welke dagen zijn TU-dagen, en kunnen we op maandagen extra meten?
- [ ] Woordenaantal: samenvatting en beschrijving tellen na de laatste aanpassing (max 300 en 750).
