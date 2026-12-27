# Piano editoriale Micio Design

Regole per chi scrive (persona o sistema automatico):

- Ogni articolo va in `_src/content/articoli/AAAA-MM-GG-slug.md` con front matter: title, slug, category, date, description, (pillar: true solo per i pilastri), image e image_png se c'è un'illustrazione in `_src/static/img/`.
- Tipi: A = confronto prodotti (5-8 prodotti reali, tabella con prezzo indicativo e data, pro/contro, un consiglio chiaro, link Amazon.it di ricerca o prodotto); P = problema risolto passo per passo; I = informativo.
- Lunghezza: A e P 1.200-1.800 parole, I 900-1.400. Tono: pratico, diretto, niente elenchi di virtù, niente consigli medici (dove serve il veterinario, dirlo e basta).
- Ogni articolo linka il pilastro della sua categoria e almeno un altro articolo del sito; i link Amazon usano `https://www.amazon.it/s?k=...` o il link prodotto; il builder aggiunge il tag affiliato quando configurato.
- Illustrazione: per ogni articolo di tipo A o P creare un SVG schematico 1200x700 nello stile dei pilastri (palette: #fbfaf7 fondo, #24201b inchiostro, #c2651d ambra, #4e7a66 salvia, #e7e2d9 linee; font Outfit) e il PNG corrispondente.
- Dopo la scrittura: `python3 _src/build.py`, controllo link interni, commit e push su main. Aggiornare lo stato qui sotto.

Stato: [ ] da scrivere · [x] pubblicato

## Pilastri (G)

- [x] 1 Lettiera per gatti in appartamento: la guida completa · lettiera · 2026-10-17
- [x] 2 Mensole, tiragraffi e percorsi · spazio-verticale · 2026-10-18
- [x] 3 Balcone e finestre a prova di gatto · balcone-e-finestre · 2026-10-18
- [x] 4 Il gatto d'appartamento felice: acqua, cibo, gioco e routine · vita-quotidiana · 2026-10-19
- [x] 5 Gatto e casa: piante, bambini, altri animali · convivenze · 2026-10-19
- [x] 6 Arredare e pulire una casa con gatti · arredo-e-pulizia · 2026-10-20

## Razze in appartamento (2 a settimana dalla settimana 3, in aggiunta alla coda)

Nuova categoria `razze` da aggiungere in config.json (nome "Razze in appartamento", intro: come vive ciascuna razza in casa). Ogni scheda, tipo I, 900-1.200 parole: carattere in casa, spazio verticale richiesto, bisogno di gioco e compagnia, pelo e pulizia, adatta a monolocale sì/no, con cosa attrezzare la casa, link alle guide. Niente salute né prezzi dei cuccioli. Illustrazione: silhouette della razza nello stile del sito finché non arriva la foto Wikimedia (con riga di attribuzione obbligatoria: autore, Wikimedia Commons, licenza).

- [x] R1 Maine Coon in appartamento: spazio, mensole e gioco per un gigante · razze · 2026-11-07
- [x] R2 Il gatto europeo (soriano) in casa: il più adattabile di tutti · razze · 2026-11-08
- [x] R3 Siamese in appartamento: compagnia, voce e noia · razze · 2026-11-14
- [x] R4 Britannico a pelo corto: il gatto da divano che ha bisogno di muoversi · razze · 2026-11-15
- [x] R5 Persiano in casa: pelo, spazi bassi e routine · razze · 2026-11-21
- [x] R6 Ragdoll in appartamento: il gatto da interno per definizione · razze · 2026-11-22
- [x] R7 Bengala in casa: energia, altezza e arricchimento · razze · 2026-11-28
- [x] R8 Sacro di Birmania in appartamento · razze · 2026-11-29
- [x] R9 Norvegese delle foreste: un arrampicatore in casa · razze · 2026-12-05
- [x] R10 Scottish Fold in appartamento · razze · 2026-12-06
- [x] R11 Sphynx in casa: caldo, pulizia e compagnia · razze · 2026-12-12
- [x] R12 Abissino in appartamento: il gatto che non sta mai fermo · razze · 2026-12-13
- [x] R13 Certosino in casa: il gatto silenzioso che caccia dal davanzale · razze · 2026-12-19
- [x] R14 Siberiano in appartamento: un saltatore con il pelo da inverno russo · razze · 2026-12-20

## Calendario uscite (aggiornato il 27/12/2026)

Ogni lunedì alle 6:47 escono 7 articoli, nell'ordine della coda. Gli articoli segnati "non prima di" restano in coda fino a quella data.

### Lunedì 28/12/2026
- Gatta in calore in appartamento: come riconoscerlo e gestirlo
- Un secondo gatto: quando sì e quando no
- Gatto e ospiti: il gatto che si nasconde
- Il miglior trasportino per gatti (e come farglielo amare)
- Zaini per gatti: i migliori e quando usarli
- Gatto in auto per lunghi viaggi
- Vacanze: cat sitter, pensione o gatto a casa

### Lunedì 04/01/2027
- Cucce riscaldate e lettini da termosifone
- Il gatto dorme con me: pro, contro e igiene
- GPS per gatti: ha senso in appartamento
- Gattaiole con microchip per porta e finestra
- Casa nuova col gatto: il trasloco senza stress
- Lettiera autopulente: vale la pena? Pro, contro e 5 modelli
- Odore della lettiera in casa: 9 cause e come eliminarlo

### Lunedì 11/01/2027
- Tappetini per lettiera: quali trattengono davvero la sabbia
- Gatto che vomita sul divano o sul tappeto: come pulire e quando preoccuparsi
- Spazzole e guanti per peli di gatto: quale scegliere
- Rulli e spazzole levapelucchi: i migliori per i peli di gatto
- Pipì di gatto sul pavimento in legno o sulle fughe: come pulire
- Gatto che graffia la carta da parati o i muri: soluzioni
- Protezioni per divano antigraffio: cover, nastri e angolari

### Lunedì 18/01/2027
- Reti per finestre per gatti: quali e come montarle senza forare
- Gatto caduto dalla finestra: cosa fare e come evitarlo
- Fermi e limitatori per finestre a prova di gatto
- Fontanelle per gatti in acciaio o ceramica: le migliori
- Quanta acqua deve bere un gatto al giorno
- Ciotole per gatti: materiali, forma e i modelli migliori
- Tiragraffi a muro e orizzontali: per gatti che graffiano in basso

### Lunedì 25/01/2027
- Dove mettere il tiragraffi in casa (e quanti ne servono)
- Cucce per gatti da appartamento: chiuse, a igloo, sopraelevate
- Il gatto non usa la cuccia: perché e come convincerlo
- Gatto anziano in casa: come adattare lettiera, cibo e spazi
- Gatto sovrappeso in appartamento: gioco, porzioni e routine
- Distributori di cibo umido con refrigerazione: funzionano?
- Gatto e allergia: vivere insieme riducendo i sintomi in casa

### Lunedì 01/02/2027
- Purificatori d'aria per peli e allergeni del gatto
- Gatto e lavori di casa: ristrutturazione, imbianchino, traslochi
- Come tagliare le unghie al gatto a casa senza stress
- Tagliaunghie per gatti: i migliori e come usarli
- Gatto in affitto: cosa dice la legge e come proteggere la casa

Dopo l'ultima settimana: aggiungere nuovi articoli alla coda in base ai dati di Search Console. Stagionali in coda: festa del gatto (febbraio), viaggi (marzo), primavera e muta (marzo), tappetini refrigeranti (maggio), albero tiragraffi (settembre).

Stagionalità da Google Trends (Italia, 5 anni, controllata il 27/12/2026): gatta in calore picco gennaio-febbraio; trasportino luglio-agosto; lettiera agosto-novembre; cuccia ottobre-novembre; tiragraffi novembre-dicembre; fontanella giugno-settembre (volumi bassi, usare "fontanella per gatti"). Pubblicare 2-4 mesi prima del picco.

## Coda, in ordine di pubblicazione (5 a settimana)

- [x] 7 A Le migliori lettiere autopulenti del 2026 · lettiera · 2026-10-20
- [x] 8 A Lettiere chiuse: le 7 migliori e come scegliere · lettiera · 2026-10-21
- [x] 14 A I migliori tiragraffi alti e stabili · spazio-verticale · 2026-10-22
- [x] 21 A Rete per gatti sul balcone: le migliori e come montarla · balcone-e-finestre · 2026-10-23
- [x] 27 A Le migliori fontanelle per gatti silenziose · vita-quotidiana · 2026-10-24
- [x] 9 A Lettiere per gatti grandi e Maine Coon · lettiera · 2026-10-26
- [x] 10 A Sabbia agglomerante, vegetale o silicio: quale conviene · lettiera · 2026-10-27
- [x] 16 P Mensole per gatti a parete: misure, distanze, montaggio · spazio-verticale · 2026-10-28
- [x] 22 P Rete balcone senza forare: sistemi a pressione e a morsetto · balcone-e-finestre · 2026-10-29
- [x] 29 A Distributori automatici di cibo: i migliori per gatti · vita-quotidiana · 2026-10-30
- [x] 46 P Eliminare l'odore di pipì di gatto e pulire divano e tessuti: detergenti enzimatici e pulitori a confronto (query reale da Search Console: "pulitore tessuti gatti") · arredo-e-pulizia · 2026-11-02
- [x] 11 P Dove mettere la lettiera in un bilocale · lettiera · 2026-11-03
- [x] 12 P Il gatto fa i bisogni fuori dalla lettiera: le 9 cause · lettiera · 2026-11-04
- [x] 15 A Tiragraffi per gatti grandi: cosa deve avere · spazio-verticale · 2026-11-05
- [x] 23 P Finestra a vasistas: il pericolo per i gatti e le protezioni · balcone-e-finestre · 2026-11-06
<!-- Priorità novembre 2026: gruppo divano e pulizia (segnali da Search Console). Vedi _src/piano-seo.md -->
- [x] 66 A Il miglior detergente enzimatico per urina di gatto: come funziona e quale scegliere · arredo-e-pulizia · kw: miglior detergente enzimatico urina gatto (query reale Search Console 07/11) · 2026-11-09
- [x] 67 P Pipì di gatto sul materasso: come togliere macchia e odore · arredo-e-pulizia · kw: odore urina gatto materasso · 2026-11-10
- [x] 45 P Il gatto graffia il divano: cosa fare davvero · arredo-e-pulizia · kw: gatto graffia divano · 2026-11-11
- [x] 44 A Divano antigraffio per gatti: i tessuti che resistono davvero (microfibra, tessuti tecnici, pelle) · arredo-e-pulizia · kw: divano antigraffio gatti, tessuto divano gatti · 2026-11-12
- [x] 49 P Come togliere i peli di gatto da divano, vestiti e lenzuola · arredo-e-pulizia · kw: togliere peli gatto divano · 2026-11-13
- [x] 25 A Zanzariere a prova di gatto: quali resistono alle unghie e come montarle · balcone-e-finestre · kw: zanzariera per gatti · 2026-11-16
- [x] 68 A Protezioni per finestre a vasistas per gatti: i modelli in vendita e come sceglierli · balcone-e-finestre · kw: protezione vasistas gatti (query reale 'finestre vasistas gatti', 6 impressioni al 11/11) · 2026-11-17
- [x] 61 P Odore di gatto in casa: da dove viene e come eliminarlo · arredo-e-pulizia · kw: eliminare odore gatto casa · 2026-11-18
- [x] 62 I Prodotti per la pulizia pericolosi per i gatti: candeggina, ammoniaca, fenoli, oli essenziali · arredo-e-pulizia · kw: candeggina gatti, detersivi sicuri gatti · 2026-11-19
- [x] 47 A I migliori aspirapolvere per peli di gatto · arredo-e-pulizia · kw: aspirapolvere peli gatto · 2026-11-20
- [x] 28 P Il gatto beve poco: 8 modi per farlo bere di più · vita-quotidiana · kw: gatto beve poco (gruppo fontanelle: prima pagina con clic da Google, 18/11) · 2026-11-23
- [x] 69 P Fontanella per gatti: come pulirla e ogni quanto cambiare il filtro · vita-quotidiana · kw: pulire fontanella gatti, filtri fontanella gatto · 2026-11-24
- [x] 70 A Fontanella per gatti senza fili o a batteria: le migliori · vita-quotidiana · kw: fontanella gatti senza fili · 2026-11-25
- [x] 63 P Pulire i tappeti con un gatto: peli, vomito e pipì · arredo-e-pulizia · kw: pulire tappeto pipì gatto · 2026-11-26
- [x] 64 P Arredare una casa piccola con un gatto: 12 idee salvaspazio · arredo-e-pulizia · kw: arredare casa piccola con gatto · 2026-11-27
- [x] 65 I Casa a misura di gatto senza rinunciare al design · arredo-e-pulizia · kw: casa a misura di gatto, arredamento cat friendly · 2026-11-30
- [x] 50 P Tende e gatti: come salvarle · arredo-e-pulizia · kw: gatto si arrampica sulle tende · 2026-12-01
- [x] 18 P Il gatto non usa il tiragraffi: come convincerlo · spazio-verticale · kw: gatto non usa tiragraffi · 2026-12-02
- [x] 48 A Robot aspirapolvere e gatti: quali funzionano · arredo-e-pulizia · kw: robot aspirapolvere peli gatto · 2026-12-03
- [x] 31 A Giochi intelligenti e puzzle alimentari: i migliori · vita-quotidiana · 2026-12-04
- [x] 13 A Mobili copri-lettiera: i migliori e come arieggiarli · lettiera · kw: mobile copri lettiera · 2026-12-07
- [x] 17 A Alberi per gatti da soffitto: i migliori a pressione · spazio-verticale · 2026-12-08
- [x] 24 P Come costruire un catio sul balcone · balcone-e-finestre · 2026-12-09
- [x] 37 I Piante tossiche per gatti: l'elenco completo · convivenze · 2026-12-10
- [x] 32 P Gatto annoiato in casa: 15 idee che funzionano · vita-quotidiana · 2026-12-11
- [x] 38 I Piante sicure per gatti: 25 specie da tenere in casa · convivenze · 2026-12-14
- [x] 19 P Percorsi per gatti in una casa in affitto, senza forare · spazio-verticale · 2026-12-15
- [x] 26 A Gatto sul balcone d'inverno: cucce e ripari · balcone-e-finestre · 2026-12-16
- [x] 33 I Giocare col gatto: quanto, quando e con cosa · vita-quotidiana · 2026-12-17
- [x] 39 I Gatto e neonato in casa: come preparare l'arrivo · convivenze · 2026-12-18
- [x] 20 A Amache da finestra: le migliori e quanto reggono · spazio-verticale · 2026-12-21
- [x] 30 A Ciotole rialzate e antiscivolo: servono davvero · vita-quotidiana · 2026-12-21
- [x] 34 P Il gatto miagola di notte: cause e soluzioni · vita-quotidiana · 2026-12-21
- [x] 40 P Due gatti in appartamento: come farli andare d'accordo · convivenze · 2026-12-21
- [x] 35 A Telecamere per gatti: le migliori per vederlo da fuori · vita-quotidiana · 2026-12-21
- [x] 36 I Lasciare il gatto solo: per quanto e come organizzarsi · vita-quotidiana · 2026-12-21
- [x] 41 P Gatto e cane in casa: l'inserimento passo per passo · convivenze · 2026-12-21
- [ ] 101 P Gatta in calore in appartamento: come riconoscerlo e gestirlo · convivenze · kw: gatta in calore cosa fare; FAQ: si può sterilizzare una gatta in calore?
- [ ] 42 I Un secondo gatto: quando sì e quando no · convivenze
- [ ] 43 I Gatto e ospiti: il gatto che si nasconde · convivenze
- [ ] 51 A Il miglior trasportino per gatti (e come farglielo amare) · vita-quotidiana
- [ ] 52 A Zaini per gatti: i migliori e quando usarli · vita-quotidiana
- [ ] 53 I Gatto in auto per lunghi viaggi · vita-quotidiana
- [ ] 54 I Vacanze: cat sitter, pensione o gatto a casa · vita-quotidiana
- [ ] 55 A Cucce riscaldate e lettini da termosifone · vita-quotidiana
- [ ] 57 I Il gatto dorme con me: pro, contro e igiene · vita-quotidiana
- [ ] 58 A GPS per gatti: ha senso in appartamento · vita-quotidiana
- [ ] 59 A Gattaiole con microchip per porta e finestra · balcone-e-finestre
- [ ] 60 I Casa nuova col gatto: il trasloco senza stress · vita-quotidiana

<!-- Coda di gennaio-marzo 2027, aggiunta il 27/12/2026: rafforza i gruppi che Google già premia (pulizia/odori, finestre, acqua/fontanelle, tiragraffi, lettiera). -->
- [ ] 71 A Lettiera autopulente: vale la pena? Pro, contro e 5 modelli · lettiera · kw: lettiera autopulente opinioni
- [ ] 72 P Odore della lettiera in casa: 9 cause e come eliminarlo · lettiera · kw: odore lettiera gatto casa
- [ ] 73 A Tappetini per lettiera: quali trattengono davvero la sabbia · lettiera · kw: tappetino lettiera gatto
- [ ] 74 P Gatto che vomita sul divano o sul tappeto: come pulire e quando preoccuparsi · arredo-e-pulizia · kw: gatto vomita tappeto pulire
- [ ] 75 A Spazzole e guanti per peli di gatto: quale scegliere · arredo-e-pulizia · kw: spazzola peli gatto
- [ ] 76 A Rulli e spazzole levapelucchi: i migliori per i peli di gatto · arredo-e-pulizia · kw: rullo peli gatto
- [ ] 77 P Pipì di gatto sul pavimento in legno o sulle fughe: come pulire · arredo-e-pulizia · kw: pipì gatto parquet
- [ ] 78 P Gatto che graffia la carta da parati o i muri: soluzioni · arredo-e-pulizia · kw: gatto graffia muro
- [ ] 79 A Protezioni per divano antigraffio: cover, nastri e angolari · arredo-e-pulizia · kw: protezione divano gatto
- [ ] 80 A Reti per finestre per gatti: quali e come montarle senza forare · balcone-e-finestre · kw: rete finestra gatti
- [ ] 81 I Gatto caduto dalla finestra: cosa fare e come evitarlo · balcone-e-finestre · kw: gatto caduto dalla finestra
- [ ] 82 A Fermi e limitatori per finestre a prova di gatto · balcone-e-finestre · kw: fermo finestra gatto
- [ ] 83 A Fontanelle per gatti in acciaio o ceramica: le migliori · vita-quotidiana · kw: fontanella gatti acciaio
- [ ] 84 P Quanta acqua deve bere un gatto al giorno · vita-quotidiana · kw: quanta acqua beve un gatto (collegare lo strumento acqua)
- [ ] 85 A Ciotole per gatti: materiali, forma e i modelli migliori · vita-quotidiana · kw: ciotole per gatti
- [ ] 86 A Tiragraffi a muro e orizzontali: per gatti che graffiano in basso · spazio-verticale · kw: tiragraffi orizzontale
- [ ] 87 P Dove mettere il tiragraffi in casa (e quanti ne servono) · spazio-verticale · kw: dove mettere tiragraffi
- [ ] 88 A Cucce per gatti da appartamento: chiuse, a igloo, sopraelevate · vita-quotidiana · kw: cuccia per gatti
- [ ] 89 P Il gatto non usa la cuccia: perché e come convincerlo · vita-quotidiana · kw: gatto non usa la cuccia
- [ ] 90 I Gatto anziano in casa: come adattare lettiera, cibo e spazi · vita-quotidiana · kw: gatto anziano casa (collegare lo strumento età)
- [ ] 91 P Gatto sovrappeso in appartamento: gioco, porzioni e routine · vita-quotidiana · kw: gatto sovrappeso cosa fare
- [ ] 92 A Distributori di cibo umido con refrigerazione: funzionano? · vita-quotidiana · kw: distributore cibo umido gatti
- [ ] 93 P Gatto e allergia: vivere insieme riducendo i sintomi in casa · convivenze · kw: allergia gatto casa
- [ ] 94 A Purificatori d'aria per peli e allergeni del gatto · arredo-e-pulizia · kw: purificatore aria gatto
- [ ] 95 I Gatto e lavori di casa: ristrutturazione, imbianchino, traslochi · convivenze · kw: gatto lavori in casa
- [ ] 96 P Come tagliare le unghie al gatto a casa senza stress · vita-quotidiana · kw: tagliare unghie gatto
- [ ] 97 A Tagliaunghie per gatti: i migliori e come usarli · vita-quotidiana · kw: tagliaunghie gatto
- [ ] 98 I Gatto in affitto: cosa dice la legge e come proteggere la casa · arredo-e-pulizia · kw: gatto in affitto
- [ ] 99 P Primavera e gatto: muta, finestre aperte e balcone · balcone-e-finestre · kw: gatto primavera muta (pubblicare non prima di marzo)
- [ ] 56 A Tappetini refrigeranti: il gatto e il caldo · vita-quotidiana (pubblicare non prima di maggio)
- [ ] 100 I Festa del gatto (17 febbraio): 10 idee per festeggiarlo in casa · vita-quotidiana · kw: festa del gatto 17 febbraio (pubblicare non prima di febbraio)
- [ ] 102 I Viaggiare con il gatto: hotel, case vacanza e cosa portare · vita-quotidiana · kw: viaggiare con il gatto (pubblicare non prima di marzo)
- [ ] 103 A Albero di Natale tiragraffi: modelli e idee per gatti · tiragraffi · kw: tiragraffi albero di natale (pubblicare non prima di settembre)
