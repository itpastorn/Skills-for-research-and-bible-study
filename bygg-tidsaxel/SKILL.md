---
name: "bygg-tidsaxel"
description: "Bygger en interaktiv tidsaxel (HTML + JSON) över en persons liv eller en rörelse ur bifogade böcker, med avgörande händelser och första möten markerade. Används vid /bygg-tidsaxel eller \"bygg en tidsaxel över X\"."
---

# Bygg tidsaxel

Gör en interaktiv tidsaxel över en person eller rörelse **enbart ur de källor Lars ger** (epub/pdf). Förlagor: tidsaxlarna över C. Peter Wagner och jesusrörelsen (november 2026).

## 0. Innan du börjar

- **Källor:** böckerna är bifogade eller ligger i målmappen. Saknas källor, fråga först och föreslå lämpliga biografier. Helst behövs en akademisk och en memoar eller familjekrönika, och ange vad var och en tillför. Bygg inte ur webben eller minnet utan att Lars uttryckligen ber om det.
- **Målmapp:** sökvägen anges i anropet och är ämnesmappen där källorna ligger. Den måste vara kopplad till chatten. Annars levererar du som artifact och säger att mappen behöver kopplas. Själva tidsaxeln hamnar i undermappen `tidsaxlar/` i målmappen (se steg 7); källorna ligger kvar i målmappen.
- **Källornas karaktär:** notera för varje bok om det är akademisk historik, memoar/förstapersonsvittnesbörd, hagiografi eller familjekrönika. Det styr formuleringar och konflikthantering.
- Lägg upp en uppgiftslista: extrahera → kurera → bygg → kontrollera → leverera.

## 1. Gör om källorna till text och dela upp dem

- Kopiera varje källa till en egen tom katalog och kör Python med `-I`.
- pdf: `pdftotext -layout`. epub: packa upp och gör om `text/*.html` till ren text (ta bort taggar, `html.unescape`).
- Hitta kapitelgränser med grep, så att varje del täcker sammanhängande kapitel. Hoppa över förlagets endorsements, register och litteraturlistor. Slutnoter kan innehålla årtal; ta med dem om de är korta.
- Dela upp texten i bitar om **cirka 30–40 000 ord**.

## 2. Extrahera med subagenter (en per bit, parallellt, i bakgrunden)

Skriv `brief.md` en gång och låt varje agent läsa den. Agentens prompt anger bara textfil, källnyckel, kapitelinnehåll och utfil (`ev-<id>.json`). **Kontrollera att prompten inte innehåller oersatta platshållare innan du startar.**

Innehåll i `brief.md`:

```
Läs din tilldelade textfil I SIN HELHET (varje rad, i delar vid behov).
Källor: <nyckel> = <fullständig titel> – <karaktär: akademisk/memoar/...>.
Mål: (a) avgörande händelser och vändpunkter (omvändelse, kallelser, flyttar,
tjänster, examina, äktenskap, barn, teologiska skiften, grundanden, konflikter,
sjukdom, viktiga böcker, död), (b) FÖRSTA mötet med eller kontakten med varje ny
betydelsefull person (mentorer, kolleger, vänner, kritiker, familj). Var
uttömmande; ta med även måttligt viktiga poster.
Skriv ENBART en JSON-array till utfilen med Write. Svara sedan "klart N poster"
plus dateringsosäkerheter och motsägelser du hittat.
Post: {"year":1950,"year_end":null,"date":"hösten 1950 eller null","approx":false,
 "kind":"event"|"meeting"|"both","title":"svensk rubrik, max ca 8 ord",
 "desc":"1–2 meningar svensk parafras om varför det spelade roll",
 "people":["Fullständigt namn"],"places":["Ort"],"source":"<nyckel>",
 "page":"sidnummer ur sidhuvud/sidfot eller null",
 "evidence":"ORDAGRANN engelsk fras ur texten, under 12 ord, utan utelämningstecken",
 "importance":1|2|3}
3 = avgörande vändpunkt, 2 = betydande, 1 = mindre.
Regler: endast fakta ur texten. Hitta aldrig på datum. Härlett år → approx true och
förklara härledningen i desc. Saknas år → year null. Memoarer: skriv "enligt X" om
tolkningar, syner och upplevelser. Idiomatisk svenska; behåll engelska namn på
organisationer, böcker och sånger. Facktermer utan svensk motsvarighet behålls på
originalspråk. Använd inte "döpa/dop" om namngivning ("fick namnet", "kallades");
om vattendop i bokstavlig mening är "dop" rätt.
```

Spara agenternas rapporter om dateringsosäkerheter och motsägelser i `reports.md`. De används i steg 3, i datafilen (steg 6) och i slutredovisningen.

## 3. Kontrollera och kurera (gör detta själv, delegera inte)

1. **Kontroll av citat:** läs in alla `ev-*.json` och ge varje post ett id (`<fil>.<index>`). Normalisera texterna: radbrytningar med bindestreck, blanksteg, ’‘“” → raka tecken, gemener. Kontrollera sedan att varje `evidence` finns i källtexten. Töm de fraser som inte hittas.
2. **Översikt:** skriv en kompakt lista sorterad på år (`id|år~|vikt+typ|titel|personer`) och läs den i sin helhet.
3. **Grupper av dubbletter:** samma händelse i flera kapitel eller böcker. Det första id:t i gruppen är primärt och behåller titel och desc. Vid sammanslagning:
   - Årtal tas från den primära källan med följande prioritet: akademisk källa med år, därefter säker datering före ungefärlig, därefter saknat år.
   - `importance` blir gruppens högsta värde. Innehåller gruppen både händelse och möte blir `kind` = `both`.
   - `people` och `places` slås ihop och dubbletter tas bort (normalisera blanksteg).
   - `sources` = `[{source, page, evidence}, …]` för alla medlemmar.
   - Ger källorna olika årtal skrivs `conflict`: "Källorna daterar olika: A 1967; B ca 1966." Lägg till manuella noter om motsägelser som agenterna rapporterat.
4. **Dateringar:** ge odaterade poster ett år när en annan post daterar samma sak (`approx: true`, och redovisa härledningen i desc). Gissa aldrig.
5. **Stryk** ren trivia som saknar betydelse för personen eller rörelsen. Resten filtreras på sidan med vikt.
6. Sortera: poster med år först, i årsordning med störst vikt först inom samma år, och odaterade sist. Spara resultatet som `merged.json`.

## 4. Konfiguration och bygge

`config.json`:

```json
{"title": "Francis Schaeffer – tidsaxel",
 "h1": "Francis Schaeffer (1912–1984) – tidsaxel",
 "sub": "Avgörande händelser och nya möten enligt <i>Titel</i> (Ort: Förlag, år) …",
 "note": "Sammanställd av Claude (AI-agent) åt Lars Gunther, <datum>. Uppgifterna bygger enbart på … ; årtal markerade \"ca\" är härledda. <Källornas karaktär.> <Om eraindelningen är egen.> <Vad som inte ingår.> Sökning visar alla viktnivåer.",
 "eras": [["Uppväxt", 1900, 1929], ["…", 1930, 1954], ["…", 1955, 2030]],
 "sources": {"duriez": {"label": "Duriez", "group": "g0"},
             "hankins": {"label": "Hankins", "group": "g1"}}}
```

- **Eror:** följ bokens kapitel om det går. Startåret 1900 visas som "–slutår" och slutåret ≥ 2030 som "startår–". Överlappar källans eror, dra en gräns och nämn den i noten.
- **Källgrupper:** `g0` blå, `g1` röd, `g2` lila. Källor med samma `group` delar filterknapp, och knappens text sätts med `"chip"`. Med bara en grupp visas inget källfilter.

Kör `python3 -I build.py config.json merged.json <namn>-tidsaxel.html` med skriptet nedan (spara det i en egen skriptkatalog):

```python
"""Bygger en tidsaxelsida. Anrop: python3 -I build.py config.json merged.json ut.html"""
import json, sys
cfg = json.load(open(sys.argv[1], encoding="utf-8"))
data = json.load(open(sys.argv[2], encoding="utf-8"))
if isinstance(data, dict):  # datafil med _about/dating_uncertainties/entries
    data = data["entries"]
for d in data:  # poster utan sammanslagning får en sources-lista
    d.setdefault("sources", [dict(source=d.get("source"), page=d.get("page"), evidence=d.get("evidence"))])

TEMPLATE = r"""<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>__TITLE__</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Serif:wght@500;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#f7f5f0;--fg:#1f1d1a;--muted:#6b665d;--line:#d8d2c6;--card:#fff;
--ev:#9a3b1f;--mt:#1f5f7a;--both:#5b3f8c;--era:#efe9dd}
@media (prefers-color-scheme:dark){:root{--bg:#17161a;--fg:#ece8e1;--muted:#a39d92;--line:#3a3833;--card:#211f24;
--ev:#e0825f;--mt:#6db3d1;--both:#b39be0;--era:#25232a}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:15px/1.55 "IBM Plex Sans",system-ui,sans-serif}
header{max-width:980px;margin:0 auto;padding:32px 20px 8px}
h1{font-family:"IBM Plex Serif",serif;font-weight:600;font-size:30px;margin:0 0 4px}
.sub{color:var(--muted);margin:0 0 14px}
.note{font-size:13px;color:var(--muted);border-left:3px solid var(--line);padding:4px 10px;margin:10px 0}
.controls{position:sticky;top:0;z-index:5;background:var(--bg);border-bottom:1px solid var(--line)}
.controls .in{max-width:980px;margin:0 auto;padding:10px 20px;display:flex;flex-wrap:wrap;gap:8px 14px;align-items:center}
.chip{border:1px solid var(--line);background:var(--card);color:var(--fg);border-radius:999px;padding:4px 12px;font:inherit;font-size:13px;cursor:pointer}
.chip[aria-pressed=true]{border-color:var(--fg);font-weight:600}
.chip .dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-right:6px;vertical-align:1px}
input[type=search]{font:inherit;font-size:13px;padding:5px 10px;border:1px solid var(--line);border-radius:6px;background:var(--card);color:var(--fg);min-width:200px}
select{font:inherit;font-size:13px;padding:4px 6px;border:1px solid var(--line);border-radius:6px;background:var(--card);color:var(--fg)}
.count{font-size:13px;color:var(--muted);margin-left:auto}
main{max-width:980px;margin:0 auto;padding:10px 20px 60px}
.era{margin:26px 0 6px;padding:8px 12px;background:var(--era);border-radius:6px;display:flex;justify-content:space-between;align-items:baseline}
.era h2{font-family:"IBM Plex Serif",serif;font-size:18px;margin:0}
.era span{color:var(--muted);font-size:13px}
.tl{position:relative;margin-left:96px;border-left:2px solid var(--line)}
.item{position:relative;padding:8px 0 10px 22px}
.item .yr{position:absolute;left:-98px;top:9px;width:82px;text-align:right;font-weight:600;font-variant-numeric:tabular-nums;font-size:14px}
.item .yr small{display:block;font-weight:400;color:var(--muted);font-size:11px}
.mk{position:absolute;left:-8px;top:12px;width:14px;height:14px;border-radius:50%;border:2px solid var(--bg)}
.event .mk{background:var(--ev);border-radius:2px;transform:rotate(45deg)}
.meeting .mk{background:var(--mt)}
.both .mk{background:var(--both)}
.imp3 .mk{width:18px;height:18px;left:-10px;top:10px}
.card{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:9px 13px}
.imp3 .card{border-width:2px}
.event.imp3 .card{border-color:var(--ev)} .meeting.imp3 .card{border-color:var(--mt)} .both.imp3 .card{border-color:var(--both)}
.t{font-weight:600;margin:0}
.tag{font-size:11px;text-transform:uppercase;letter-spacing:.04em;font-weight:600;margin-right:6px}
.event .tag{color:var(--ev)} .meeting .tag{color:var(--mt)} .both .tag{color:var(--both)}
.d{margin:3px 0 4px}
.meta{font-size:12.5px;color:var(--muted)}
.ppl button{border:0;background:none;color:var(--mt);font:inherit;font-size:12.5px;padding:0;cursor:pointer;text-decoration:underline dotted}
.ev{font-style:italic}
.srcb{display:inline-block;font-size:11px;font-weight:600;padding:0 6px;border-radius:4px;border:1px solid var(--line)}
.srcb.g0{color:var(--mt)}.srcb.g1{color:var(--ev)}.srcb.g2{color:var(--both)}
.conf{margin-top:5px;font-size:12.5px;color:var(--both)}
.empty{color:var(--muted);padding:30px 0}
footer{max-width:980px;margin:0 auto;padding:0 20px 40px;font-size:12.5px;color:var(--muted)}
@media (max-width:600px){.tl{margin-left:54px}.item .yr{left:-58px;width:46px;font-size:13px}}
</style>
</head>
<body>
<header>
<h1>__H1__</h1>
<p class="sub">__SUB__</p>
<p class="note">__NOTE__</p>
</header>
<div class="controls"><div class="in">
<button class="chip" data-k="event" aria-pressed="true"><span class="dot" style="background:var(--ev);border-radius:1px"></span>Händelser</button>
<button class="chip" data-k="meeting" aria-pressed="true"><span class="dot" style="background:var(--mt)"></span>Nya personer/möten</button>
<button class="chip" data-k="both" aria-pressed="true"><span class="dot" style="background:var(--both)"></span>Både och</button>
__SRCCHIPS__<label style="font-size:13px">Vikt <select id="imp"><option value="1">alla</option><option value="2" selected>betydande +</option><option value="3">bara vändpunkter</option></select></label>
<input type="search" id="q" placeholder="Sök person eller ord …">
<span class="count" id="count"></span>
</div></div>
<main id="main"></main>
<footer>Markörer: ◆ händelse · ● en ny person träder in eller ett första möte · lila = båda. Större markör och kraftigare ram = livsavgörande. Klicka på ett namn för att filtrera på personen.</footer>
<script>
const DATA = __DATA__;
const ERAS = __ERAS__;
const CFG = __CFG__;
const LBL={event:"Händelse",meeting:"Ny person/möte",both:"Händelse + ny person"};
const st={kinds:new Set(["event","meeting","both"]),srcs:new Set(Object.values(CFG.sources).map(s=>s.group)),imp:2,q:""};
const SRC=Object.fromEntries(Object.entries(CFG.sources).map(([k,v])=>[k,v.label]));
const sgrp=x=>(CFG.sources[x]||{group:"g0"}).group;
const esc=s=>String(s??"").replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
function eraOf(y){if(y==null)return "Utan årtal i källan";for(const e of ERAS){if(y>=e[1]&&y<=e[2])return e[0]}return ERAS[ERAS.length-1][0]}
function render(){
  const q=st.q.toLowerCase();
  const items=DATA.filter(d=>st.kinds.has(d.kind)&&(d.sources||[]).some(x=>st.srcs.has(sgrp(x.source)))&&(q?true:d.importance>=st.imp)&&
    (!q||[d.title,d.desc,(d.people||[]).join(" "),(d.places||[]).join(" ")].join(" ").toLowerCase().includes(q)));
  document.getElementById("count").textContent=items.length+" av "+DATA.length+" poster";
  const m=document.getElementById("main");
  if(!items.length){m.innerHTML='<p class="empty">Inga poster matchar filtret.</p>';return}
  let h="",cur=null;
  for(const d of items){
    const era=eraOf(d.year);
    if(era!==cur){if(cur)h+="</div>";const e=ERAS.find(x=>x[0]===era);
      const span=e?(e[1]===1900?"–"+e[2]:e[2]>=2030?e[1]+"–":e[1]===e[2]?String(e[1]):e[1]+"–"+e[2]):"Händelser som källorna inte daterar";
      h+=`<div class="era"><h2>${esc(era)}</h2><span>${span}</span></div><div class="tl">`;cur=era}
    const yr=d.year==null?"?":(d.approx?"ca ":"")+d.year+(d.year_end&&d.year_end!==d.year?"–"+(String(d.year_end).slice(0,2)===String(d.year).slice(0,2)?String(d.year_end).slice(2):d.year_end):"");
    const ppl=(d.people||[]).map(p=>`<button data-p="${esc(p)}">${esc(p)}</button>`).join(", ");
    h+=`<div class="item ${d.kind} imp${d.importance}"><span class="mk"></span>
      <div class="yr">${esc(yr)}${d.date?`<small>${esc(d.date)}</small>`:""}</div>
      <div class="card"><p class="t"><span class="tag">${LBL[d.kind]}</span>${esc(d.title)}</p>
      <p class="d">${esc(d.desc)}</p>
      <div class="meta">${ppl?`<span class="ppl">Personer: ${ppl}</span> · `:""}${(d.places||[]).length?`Plats: ${esc(d.places.join(", "))} · `:""}${(d.sources||[]).map(x=>`<span class="srcb ${sgrp(x.source)}">${SRC[x.source]||x.source}${x.page?" s. "+esc(x.page):""}</span>${x.evidence?` <span class="ev">”${esc(x.evidence)}”</span>`:""}`).join(" · ")}</div>${d.conflict?`<div class="conf">⚠ ${esc(d.conflict)}</div>`:""}</div></div>`;
  }
  m.innerHTML=h+"</div>";
}
document.querySelectorAll(".chip.src").forEach(b=>b.onclick=()=>{const k=b.dataset.s;st.srcs.has(k)?st.srcs.delete(k):st.srcs.add(k);b.setAttribute("aria-pressed",st.srcs.has(k));render()});
document.querySelectorAll(".chip[data-k]").forEach(b=>b.onclick=()=>{const k=b.dataset.k;
  st.kinds.has(k)?st.kinds.delete(k):st.kinds.add(k);b.setAttribute("aria-pressed",st.kinds.has(k));render()});
document.getElementById("imp").onchange=e=>{st.imp=+e.target.value;render()};
document.getElementById("q").oninput=e=>{st.q=e.target.value;render()};
document.getElementById("main").onclick=e=>{const p=e.target.dataset&&e.target.dataset.p;if(p){
  const q=document.getElementById("q");q.value=p;st.q=p;render();window.scrollTo({top:0,behavior:"smooth"})}};
render();
</script>
</body>
</html>
"""

groups = {}
for v in cfg["sources"].values():
    groups.setdefault(v["group"], v.get("chip", v["label"]))
chips = "" if len(groups) < 2 else "".join(
    f'<button class="chip src" data-s="{g}" aria-pressed="true">{lbl}</button>\n' for g, lbl in groups.items())
page = TEMPLATE
for k, v in {"__TITLE__": cfg["title"], "__H1__": cfg["h1"], "__SUB__": cfg["sub"], "__NOTE__": cfg["note"],
             "__SRCCHIPS__": chips, "__ERAS__": json.dumps(cfg["eras"], ensure_ascii=False),
             "__CFG__": json.dumps(cfg, ensure_ascii=False), "__DATA__": json.dumps(data, ensure_ascii=False)}.items():
    page = page.replace(k, v)
open(sys.argv[3], "w", encoding="utf-8").write(page)
print("ok", len(data), "poster")
```

## 5. Kontroll

- Öppna sidan i Playwright (headless Chromium). Det får inte finnas några `pageerror`. Kontrollera att räknaren visar rimliga tal och att filterknapparna fungerar.
- Ta en skärmdump i läget "bara vändpunkter" och **titta på den** med Read. Kontrollera årskolumnens bredd, att eraband och ⚠-noter visas, och att inga platser upprepas.
- Stickprov: de fem till tio viktigaste årtalen ska stämma med källtexten, till exempel genom grep i textfilen.

## 6. Leverans

- Läs artifact-guiden (`pages`) om du inte redan gjort det. Publicera med `publish_files` (`as: index.html`), titel "<Namn> – tidsaxel" och ikon `timeline`.
- Spara `<namn>-tidsaxel.html` och `<namn>-tidsaxel-data.json` i `<målmapp>/tidsaxlar/`, med `device_commit_files` från `/mnt/user-data/outputs/`. Skapa `tidsaxlar/` om den saknas. Lägg aldrig tidsaxeln direkt i ämnesmappen eller i `rapporter/`, `analyzer/`, `transkriberingar/` eller `extracts/`. Finns en äldre version av samma tidsaxel i `tidsaxlar/`, fråga innan den skrivs över. Filnamn får bara innehålla `[a-z0-9-]`; å/ä blir a och ö blir o.
- **Datafilen** är inte en bar array utan ett objekt, så att en AI-läsare förstår filen direkt (JSON saknar kommentarer, därför används nycklar):
  ```json
  {"_about": "Vad filen är, vem som sammanställt den (Claude, AI-agent, åt Lars Gunther, datum), källorna med nyckel, titel, år och karaktär, gallringsgrad, sortering och en förklaring av varje fält (year, year_end, date, approx, kind, title, desc, people, places, importance, sources{source,page,evidence}, conflict).",
   "sources": {"<nyckel>": "Författare, Kort titel (år)"},
   "eras": [...],
   "dating_uncertainties": {
     "per_post": [{"year": 1924, "title": "…", "note": "<conflict-texten>"}],
     "general": ["härledda år, saknade sidnummer, interna motsägelser i en källa, OCR-fel i evidence, poster utan år, var källorna är tunna …"]},
   "entries": [ … merged.json utan interna fält som members … ]}
  ```
  `per_post` genereras ur alla poster med `conflict`; `general` skrivs för hand ur `reports.md` och kureringen. `build.py` läser både bar array och detta objekt.
- Slutsvar på svenska, kort:
  - antal poster och fördelning per typ (händelser, möten, båda, vändpunkter)
  - vad filtren gör
  - de viktigaste dateringsosäkerheterna och motsägelserna mellan källorna
  - källornas karaktär och vad de inte täcker
  - var filerna ligger

  Upprepa inte länken till artifacten, kortet visar den.