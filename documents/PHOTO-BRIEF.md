# Fotografický brief

Cíl: web, který působí jako moderní přírodní architektonické a řemeslné studio.
Každá fotografie má na webu konkrétní důvod, ne dekorativní. Pokud důvod nemá, nepatří tam.

## 1. Jazyk fotografie

**Světlo:** přirozené denní. Nejlépe měkké světlo (mírná oblačnost, ráno, podvečer). Boční světlo odhaluje strukturu dřeva a kamene. Vyhněte se tvrdému poledni a použití blesku.

**Barva:** zemité, tlumené tóny. Dřevo v přirozené barvě, zeleň přirozená a ne neonová, nebe nenasycené. Bez HDR, bez silných vinět a filtrů. Web navíc jemně sjednocuje všechny fotografie (`--grade` v `style.css`).

**Kompozice:** architektonická. Rovné linie, jasná geometrie, klid kolem hlavního motivu. Alespoň jeden záběr ze série ukazuje měřítko (člověk, ruka, dítě zezadu).

**Materiál:** realistická povrchová struktura. Letokruhy, hrany, patina kovu, mech na kameni. Neostrá, neutrální pozadí, žádné pózování.

**Lidé:** při práci. Ruce, záda, boční pohled, ne pózování do objektivu. Děti jen se souhlasem rodičů a bez rozpoznatelných obličejů. Cizí lidé na fotografii jen se souhlasem.

## 2. Co do webu nepatří

- Fotobankový vzhled: usměvaví modeli v nových montérkách, přesvětlené „lifestylové“ záběry, bílé pozadí.
- Technicky nevěrohodné konstrukce: plovoucí trámy, nerealistické rozpětí, chybějící kotvení, přesné „renderované“ spoje, nesmyslná statika.
- Umělé inteligence generované fotografie. Selhávají právě v detailech spojů, kování a statice a kazí důvěryhodnost řemesla. Nejde je ani označit jako realizaci.
- Cizí reálné realizace vydávané za vaše.
- Značky, loga, jiné firmy na pracovním oblečení, vozidlech a nářadí.
- Clipart, ilustrace, emoji, ikony nářadí.

## 3. Seznam fotografií podle sekcí

Priorita: **A** = potřeba před spuštěním, **B** = brzy po spuštění, **C** = později.

### Úvodní obrazovka

| Soubor | Poměr | Motiv a kompozice | Důvod | Priorita |
|---|---|---|---|---|
| `hero.jpg` | 3:2 (min. 2400 × 1600) | Hotová dřevěná pergola nebo přístřešek v přírodní zahradě, široký záběr, měkké světlo. Hlavní motiv v centrálních 60 % šířky, aby se při ořezu na mobil (4:5) neztratil. Spodní třetina klidná, leží tam nadpis. | První dojem: dřevo, zeleň, prostor, měřítko | A |

### Materiály (tři detaily pod úvodem)

| Soubor | Poměr | Motiv | Důvod | Priorita |
|---|---|---|---|---|
| `material-drevo.jpg` | 4:5 | Detail opracovaného masivního dřeva (dub, akát): struktura, hrana, spoj. Boční světlo. | Důkaz řemeslné kvality na první pohled | A |
| `material-kov.jpg` | 1:1 | Kov: svar, kování nebo patina vedle dřeva. | Druhý hlavní materiál firmy | B |
| `material-kamen-voda.jpg` | 4:5 | Kámen, voda a dřevo v jednom prostoru, okolo zeleň. | Návrh celého prostoru, ne jedné věci | B |

### Služby

| Soubor | Poměr | Motiv | Důvod | Priorita |
|---|---|---|---|---|
| `sluzby-zahrady.jpg` | 4:3 | Přírodní zahrada, promyšlená kompozice (výsadba, kámen, cesta). Záběr v celku. | Ukazuje návrh, ne jen údržbu | B |
| `sluzby-konstrukce.jpg` | 4:5 | Akátová nebo dubová konstrukce: pergola, sloupek, spoj. Svislý záběr. | Nosný příklad dřevěných konstrukcí | A |
| `sluzby-hriste.jpg` | 4:5 | Přírodní herní prvek ze dřeva, buď prázdný, nebo s dítětem zezadu. | Hlavní odlišení od běžných hřišť | A |
| `sluzby-kulickove-drahy.jpg` | 4:3 | Kuličková dráha, detail žlabů a převodů nebo dítě u dráhy. | Interaktivní, hravý prvek | B |
| `sluzby-pohyb.jpg` | 4:3 | Pohybový nebo zážitkový prvek v terénu: lezení, rovnováha. | Propojení s pohybem a rekreologií | B |
| `sluzby-vyroba.jpg` | 4:5 | Dílna: ruce při práci se dřevem nebo kovem, CNC, rozpracovaný kus. | Zakázková výroba je vidět v procesu | A |

### Realizace (galerie)

| Soubor | Poměr | Motiv | Priorita |
|---|---|---|---|
| `realizace-1.jpg` | 4:3 | Celek zahrady nebo konstrukce v prostoru | A |
| `realizace-2.jpg` | 4:5 | Detail dřeva a spoje | A |
| `realizace-3.jpg` | 4:5 | Herní prvek v terénu | B |
| `realizace-4.jpg` | 4:3 | Kov a dřevo, výroba v dílně | B |
| `realizace-5.jpg` | 1:1 | Přístřešek nebo pergola | B |
| `realizace-6.jpg` | 16:9 | Široký krajinářský záběr, prostor a terén | C |

Dokud nejsou k dispozici vaše realizace, zůstávají tu ilustrační fotografie se štítkem. Jakmile pořídíte vlastní, přepište `data-source="own"` a štítek zmizí.

### Postup spolupráce

| Soubor | Poměr | Motiv | Důvod | Priorita |
|---|---|---|---|---|
| `proces-dilna.jpg` | 4:5 (na mobilu se ořízne na 16:10, hlavní motiv držte ve středu) | Lidé při práci s přírodními materiály: ruce s nástrojem, hoblování, broušení. Bez obličejů. | Postup je abstraktní, fotografie ho ukotví v práci rukama | A |

### O nás

| Soubor | Poměr | Motiv | Důvod | Priorita |
|---|---|---|---|---|
| `o-nas.jpg` | 4:5 | Portrét zakladatele při práci, v dílně nebo na pozemku, přirozené světlo. **Vždy vlastní fotografie**, na webu je nastavena jako `data-source="own"`. | Osobní důvěra | A |

### Sdílení

| Soubor | Rozměr | Motiv | Priorita |
|---|---|---|---|
| `og.jpg` | 1200 × 630 | Nejlepší záběr z `hero.jpg`, jednoduchá kompozice bez textu | B |

Sekce Pro koho pracujeme a Kontakt jsou záměrně bez fotografií: nesou je typografie a prázdný prostor.

### Minimální startovní sada (8 fotografií)

`hero`, `material-drevo`, `sluzby-konstrukce`, `sluzby-hriste`, `sluzby-vyroba`, `proces-dilna`, `realizace-1` a `o-nas`. Zbytek může zůstat jako ilustrační nebo prázdný a doplní se postupně.

## 4. Kontrola věrohodnosti před použitím každé fotografie

- **Dřevo:** viditelné kotvení sloupků (patky, kotvy), spoje odpovídají zatížení, trámy mají rozumné rozpětí, střecha přístřešku má sklon pro odvod vody.
- **Hřiště:** rozumné výšky, dopadová plocha, žádné ostré hrany a nebezpečné mezery. Je to i otázka bezpečnosti zákazníků.
- **Zahrada:** zeleň odpovídá středoevropskému klimatu a regionu. Žádné palmy ani tropické rostliny.
- **Světlo a barva:** stejná denní doba a podobné barevné ladění v rámci jedné sekce.
- **Autenticita:** záběr nesmí vypadat jako reklama ani jako 3D vizualizace.

## 5. Odkud fotografie brát

1. **Vlastní fotografování (nejlepší).** I mobil s čistým objektivem, dobrým světlem a rovným horizontem postačí. Fotografujte při práci a každou realizaci hned po dokončení, ráno nebo podvečer.
2. **Fotograf na půl dne.** Jeden den s dílnou, pozemkem a hotovou realizací vám vytvoří většinu startovní sady.
3. **Ilustrační fotografie z bezplatných bank (Unsplash, Pexels).** Jen jako dočasná náhrada. Před použitím ověřte licenci a že konstrukce je věrohodná. Autora a zdroj zapište do dialogu „Zdroje fotografií“ v patičce. Ilustrační fotografie nikdy nevydávejte za svou realizaci.

Poznámka: do webu jsem žádné cizí fotografie nevkládal. V mém prostředí nemám přístup k fotografickým bankám a bez ověřené licence a věrohodnosti konstrukcí by to nebylo správné řešení.

## 6. Technické parametry

- Formát: WebP nebo JPG v sRGB, kvalita zhruba 75 až 82.
- Rozměry: delší strana 1600 px (hero 2400 px).
- Velikost: do 250 kB na fotografii, hero do 400 kB.
- Název souboru: malá písmena, bez diakritiky, jak je v tabulce.
- Z metadat odstraňte GPS polohu.
- Popisek `alt`: stručně popište, co je vidět, a u ilustračních fotografií dodejte „(ilustrační fotografie)“.
- Ohnisko záběru: pokud se při ořezu ztrácí motiv, nastavte u fotografie `style="--focus: 30% 60%"` (vodorovně a svisle).
