# Vem bestämmer?

Vem fattar besluten? En fråga och tre–fyra kort: kommunen, regionen, riksdagen, regeringen, EU eller domstolen. 15 frågor i tre nivåer, frågan skrivs och läses upp.

![Vem bestämmer?](public/kort.png)

**Spela:** https://vembestammer.skolappar.org · **På Skolappar:** [skolappar.org/app/vembestammer](https://www.skolappar.org/app/vembestammer) · öppen källkod (MIT)

## Om appen

Vem bestämmer? tränar var olika beslut fattas i samhällskunskap åk 7–9 (Lgr22 SH.7-9.3.3 och SH.7-9.3.4). Varje uppgift visar en tecknad scen och en fråga, och eleven trycker på rätt instans bland tre eller fyra kort.

Nivå 1 – kommun och region: skollunch, bibliotek, kollektivtrafik, vårdcentral och cykelbana. Nivå 2 – riksdag och regering: lagar, statsbudget, utrikespolitik, förordningar och statsministern. Nivå 3 – EU och domstolen: GDPR, roaming, kemikalier i leksaker, brottmål och prövning av kommunala beslut.

Rätt svar på första försöket ger en stjärna. Fel kostar inget: efter ett fel kommer en ledtråd, efter två visas rätt svar med en förklaring. Frågan står skriven och läses upp med förinspelad röst, så appen fungerar med ljudet avstängt. Allt ritas i kod – inga bildfiler, inga konton, ingen reklam, inga länkar ut.

## Läroplanen

Vem bestämmer? följer Lgr22 och tränar det här centrala innehållet:

- **Samhällskunskap, åk 7–9 – Beslutsfattande och politiska idéer:** Sveriges politiska system med Europeiska unionen, riksdag, regering, Sametinget, regioner och kommuner. Sveriges grundlagar. (SH.7-9.3.3)
- **Samhällskunskap, åk 7–9 – Beslutsfattande och politiska idéer:** Var olika beslut fattas och exempel på hur besluten påverkar individer, grupper och samhället i stort. Individers och gruppers möjligheter att påverka den demokratiska processen. (SH.7-9.3.4)

## Om Skolappar

Vem bestämmer? är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Vem bestämmer? körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
