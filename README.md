**Teny malagasy** · [English](README-en.md)

<p align="center">
  <a href="https://getartcraft.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/artcraft-logo-white.svg">
      <img alt="ArtCraft" src="docs/brand/artcraft-logo.svg" width="200">
    </picture>
  </a>
</p>

<p align="center">
  <img src="assets/app-icon/hicolor/256x256/apps/ai.storyteller.wordcraft.png" width="128" height="128" alt="Kisarin’ny WordCraft: pejin-drakitra sy penina eo ambony efamira manga">
</p>

<h1 align="center">WordCraft</h1>

<p align="center">
  <b>Fanoratana sy famolavolana rakitra: rindrankajy maoderina fanodinana lahatsoratra, misokatra ny loharanony ary nosoratana manontolo tamin’ny Rust.</b>
</p>

<p align="center">
  Rindrankajy fanodinana lahatsoratra haingana sy misokatra loharano, mora zatra: bara misy vakizoro,
  endrika, tabilao, fanarahana fanovana, fanondroana sy fampitambarana taratasy. Mamaky sy manoratra .docx izy,
  mandeha mivantana amin’ny macOS, Windows, Linux ary BSD, ary amin’ny mpitety tranonkala amin’ny alalan’ny WebAssembly.<br>
  <i>Avy amin’ny ekipan’ny ArtCraft.</i>
</p>

<p align="center">
  <img alt="Nosoratana tamin’ny Rust" src="https://img.shields.io/badge/nosoratana%20tamin%27ny-Rust-2b47b5?style=flat-square&logo=rust&logoColor=white">
  <img alt="Mandeha amin’ny macOS, Windows, Linux, BSD ary tranonkala" src="https://img.shields.io/badge/mandeha%20amin%27ny-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20BSD%20%C2%B7%20Web-3b5bdb?style=flat-square">
  <img alt="Fahazoan-dalana: MIT na Apache-2.0" src="https://img.shields.io/badge/fahazoan--dalana-MIT%20%2F%20Apache--2.0-2b47b5?style=flat-square">
  <img alt="Azo fehezin’ny mpiasa mandeha ho azy amin’ny MCP" src="https://img.shields.io/badge/mpiasa%20mandeha%20ho%20azy-MCP%20%C2%B7%20CLI-3b5bdb?style=flat-square">
  <br>
  <a href="https://sonarcloud.io/project/overview?id=storytold_wordcraft"><img alt="Nohamarinin’i SonarCloud" src="https://img.shields.io/badge/Nohamarinin%27i-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white"></a>
  <a href="https://coderabbit.ai"><img alt="Nodinihin’i CodeRabbit" src="https://img.shields.io/coderabbit/prs/github/storytold/wordcraft?style=flat-square&label=Nodinihin%27i%20CodeRabbit&logo=coderabbit"></a>
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin’ny vondrom-piarahamonina ArtCraft ao amin’ny Discord" src="https://img.shields.io/badge/Midira%20ao%20amin%27ny%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="https://getartcraft.com/apps/wordcraft"><b>WordCraft ao amin’ny getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Ny Crafting Apps rehetra</a>
</p>

<br>

<p align="center">
  <img src="docs/images/hero.png" alt="WordCraft mampiseho ny vakizoro Fandraisana ambonin’ny rakitra roa pejy mitondra ny lohateny The Open Studio Handbook. Mitanisa ny lohateny ny tontonana Fitetezana eo ankavia, asehon’ny galeria mivantana ny topi-mason’ny endrika mahazatra, Lohateny 1, Lohateny sy Zana-dohateny, ary voafantina ny teny iray ao amin’ny andininy voalohany." width="100%">
  <br><sub><b>The Open Studio Handbook</b>, santionany efa ao amin’ny WordCraft, mampiseho ny bara misy vakizoro, galeria Endrika misy topi-maso mivantana, fitaovam-pandrefesana ary tontonana Fitetezana.</sub>
</p>

> [!NOTE]
> **Vondrom-piarahamonin’ny mpanakanto avy amin’ny sehatra rehetra ny ArtCraft.** Ao ny
> mpanao hosodoko, mpaka sary, mpanao sarimihetsika, mpanao kisary, mpamolavola, mpanao
> sarimiaina, mpankafy ary izay vao nandray pensilihazo tamin’ny herinandro lasa. Raha
> mamorona ianao, dia anisantsika. **[Miarahabà anay ao amin’ny Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#topi-maso">Topi-maso</a> ·
  <a href="#nahoana-no-wordcraft">Nahoana no WordCraft?</a> ·
  <a href="#izay-efa-miasa">Izay efa miasa</a> ·
  <a href="#fanombohana-haingana">Fanombohana haingana</a> ·
  <a href="#ho-anny-mpiasa-mandeha-ho-azy">Ho an’ny mpiasa mandeha ho azy</a> ·
  <a href="#rafitra">Rafitra</a> ·
  <a href="#drafitra-fampandrosoana">Drafitra fampandrosoana</a> ·
  <a href="#fisintomana">Fisintomana</a> ·
  <a href="#ny-fianakaviana-crafting-apps">Ny fianakaviana Crafting Apps</a> ·
  <a href="#fahazoan-dalana-sy-fankasitrahana">Fahazoan-dalana sy fankasitrahana</a>
</p>

## Topi-maso

WordCraft mihitsy no hita amin’ny sary rehetra eto ambany. Ny fitaovany fitsapana ny
seha-pampiasa no nandrafitra azy ireo ivelan’ny efijery
(`cargo run -p wordcraft-ui-egui --example ui_shot`).

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/review.png" alt="Misokatra ny vakizoro Fandinihana ary mandeha ny fanarahana fanovana: ampidirina amin’ny loko volomparasy ny hoe forty ary voatsipika ny hoe thirty. Andian-teny telo misy fanehoan-kevitra no asongadina, ary tsipika mitsitapitapy no mampifandray azy amin’ny boaty fanehoan-kevitra eo ankavanan’ny pejy" width="100%"><p align="center"><sub><b>Fandinihana.</b> Araho ny fanovana, apetraho eny amin’ny sisim-pejy ny fanehoan-kevitra, ekeo na lavina ny fanovana ary hamarino ny tsipelina sy ny fitsipi-pitenenana rehefa manoratra.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/references.png" alt="Vakizoro Fanondroana, misy pejy roa mifanila: lisitry ny votoatiny misy tsipika teboka sy laharan-pejy amin’ny voalohany, ary tabilao voarafitra, lisitra misy laharana sy rohy amin’ny faharoa" width="100%"><p align="center"><sub><b>Fanondroana.</b> Lisitry ny votoatiny, fanamarihana ambany pejy, loharano amin’ny APA, MLA, Chicago na IEEE, fanondroana voalahatra ary soratra fanazavana.</sub></p></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/design.png" alt="Ny vakizoro Famolavolana dia mampiseho andiana endrika azo zahana mialoha. Misy endri-tsoratra misy ranjony ny rakitra, lohateny volomparasy misy tsipika manify eo ambany ary marika DRAFT hatsatra mitongilana ao ambadiky ny soratra" width="100%"><p align="center"><sub><b>Famolavolana.</b> Lohahevitra, andiana endrika, elanelan’andininy, mari-drano, lokon’ny pejy sy sisiny.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/dark.png" alt="WordCraft amin’ny endrika maizina, misokatra ny vakizoro Fampidirana ary hita ny mariky ny fandrafetana: ¶ amin’ny faran’ny andininy sy teboka manondro ny elanelan-tsoratra" width="100%"><p align="center"><sub><b>Endrika maizina</b> miaraka amin’ny mariky ny fandrafetana sy ny vakizoro Fampidirana: tabilao, sary, endrika, rohy, loha sy tongotry ny pejy, saha ary tandindona.</sub></p></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/layout.png" alt="Vakizoro Fandaminana amin’ny fijery 80%: litera E mirefy andalana telo no manomboka ny andininy voalohany, faribolana manga antitra misy soratra manodidina azy no eo akaikin’ny fizarana faharoa, tapahina ho art-ist eo amin’ny faran’ny andalana ilay teny, ary misy laharan’andalana eo amin’ny sisiny ankavia sy sisin-pejy manga manify" width="100%"><p align="center"><sub><b>Fandaminana.</b> Litera voalohany lehibe, soratra manodidina ny sary sy endrika, fisarahan-teny ho azy, laharan’andalana ary sisim-pejy.</sub></p></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/backstage.png" alt="Pejy fanombohan’ny vakizoro Rakitra misy fiarahabana, topi-mason’ny modely banga, bokin’ny atrikasa, taratasy, CV sy tatitra, ary lisitry ny rakitra nosokafana vao haingana" width="100%"><p align="center"><sub><b>Rakitra.</b> Manomboha amin’ny modely, sokafy ny rakitra vao nampiasaina, ovao ny toetrany ary aondràna ho PDF na endrika hafa.</sub></p></td>
</tr>
</table>

## Nahoana no WordCraft?

- **Mora zatra.** Ahitana vakizoro, vondrona ary hitsin’ny fitendry mahazatra. Manohy
  lisitra ny Enter, mampidina ny ambaratongany ny Tab, manamafy ny teny eo amin’ny
  fanondro ny Ctrl/⌘+B, mampiseho mivantana ny topi-mason’ny endrika ny galeria,
  mamerina ny asa farany ny F4, manamarina tsipelina ny F7, ary manitatra safidy ny F8.
- **Manohana ny rakitrao.** Manokatra sy mitahiry `.docx` (OOXML), `.odt`, `.rtf`, `.html`,
  `.md`, `.tex` (LaTeX) ary `.txt`; manokatra `.doc` 97–2003; manondrana PDF misy soratra
  azo fidina, rohy sy tsoratadidy.
- **Haingana.** Tehirizina ny fandaminana ny andininy. Rehefa manoratra ao anaty rakitra
  misy pejy 188 ianao, dia eo amin’ny 1,4 ms ny fandaminana azy indray; ny pejy ilaina
  ihany no aseho.
- **Azo ampiasaina amin’ny sehatra maro.** Kaody Rust iray ho an’ny macOS, Windows, Linux,
  BSD ary tranonkala. Mampiasa [egui](https://github.com/emilk/egui) mivantana amin’ny GPU
  izy, tsy mampiasa Electron na Tauri.
- **Natao ho an’ny mpiasa mandeha ho azy koa.** Baiko manana famantarana (`id`) ny asa
  tsirairay. Baiko 422 no iombonan’ny bara misy vakizoro, hitsin’ny fitendry, fikarohana
  baiko, rindran-baiko, fantsona fanaraha-maso JSON ary mpizara MCP.
- **Manaja ny fiainana manokana.** Miasa tsy misy aterineto ny fanamarinana ny tsipelina,
  ny fitsipi-pitenenana ary ny asa hafa.
- **Loharano misokatra.** MIT na Apache-2.0. Novolavolaina avy amin’ny famaritana ampahibemaso
  sy fandinihana, tsy naka kaody tamin’ny vokatra hafa; noforonina ho an’ny tetikasa na
  manana fahazoan-dalana misokatra ny loharano rehetra.

## Izay efa miasa

| Sehatra | Asa lehibe |
|---|---|
| **Fanoratana** | Fanoratana haingana miaraka amin’ny IME, marika teny nalaina araka ny fiteny, fanitsiana mandeha ho azy, lisitra miforona ho azy (`* `, `1. `), tsipika; fisafidianana teny, fehezanteny sy andininy; fisafidianana amin’ny fitarihana; fandikana mitahiry endrika; fanafoanana sy famerenana; fikarohana sy fanoloana amin’ny regex |
| **Fandrafetana** | Endri-tsoratra, habe, soratra matevina, misompirana, misy tsipika ambany na afovoany, soratra kely ambany na ambony, sorabaventy, fanasongadinana, loko, elanelan’ny tarehintsoratra, fandikana sy famafana fandrafetana, fanovana sorabaventy sy sora-madinika |
| **Andininy** | Fampilaharan-tsoratra, fanitrihana (azo tarihina amin’ny fitaovam-pandrefesana), elanelana, elanelan’andalana, fijanonan’ny Tab misy tsipika mpitari-maso, sisiny, lokon’ny lafika, fitazonana miaraka amin’ny andininy manaraka, fisorohana andalana tokana misaraka eo amin’ny loha na faran’ny pejy |
| **Endrika** | Endrika efa ao anatiny, galeria misy topi-maso mivantana, tontonana Endrika, famoronana, fanitsiana sy fanavaozana endrika, andiana endrika, lohahevitra |
| **Lisitra** | Marika, fanisana, ambaratonga maro, fanombohana indray, famaritana sanda, endrika manokana |
| **Tabilao** | Fampidirana amin’ny alalan’ny harato, fanakambanana sy fizarana, endrika misy andalana mifandimby loko, sisiny, loko lafika, famerimberenana lohateny isaky ny pejy, andalana azo zaraina amin’ny pejy maro, fandaharana, raikipohy, fanovana soratra ho tabilao na tabilao ho soratra |
| **Pejy** | Sisim-pejy, fitodika, habe, tsanganana, fisarahan-pejy, tsanganana na fizarana, loha sy tongotry ny pejy (pejy voalohany, pejy tsy ankasa sy ankasa), laharan-pejy, mari-drano, sisin’ny pejy, laharan’andalana, fampilaharan-tsoratra mitsangana, litera voalohany lehibe, fisarahan-teny ho azy |
| **Singa** | Sary (fanovana habe, fanapahana, fanovana loko, famirapiratana sy fifanoheran-doko, fangaraharana, fanesorana lafika, endriky ny sary, fihodinana), endrika, boaty misy soratra, singa malalaka misy soratra manodidina azy amin’ny endrika efamira, eny ambony sy ambany, na ao aoriana na eo anoloan’ny soratra |
| **Fanondroana** | Lisitry ny votoatiny, fanamarihana ambany pejy sy any amin’ny farany, teny nalaina sy lisitry ny loharano (APA, MLA, Chicago, IEEE), soratra fanazavana, lisitry ny sary, fanondroana mifampita, fanondroana voalahatra, lisitry ny loharano ara-pitsarana |
| **Fandinihana** | Tsipelina sy fitsipi-pitenenana misy soso-kevitra (anglisy sy poloney, arakaraka ny fitenin’ny ampahan-tsoratra), rakibolana misy teny mitovitovy hevitra, fanisana teny, fanehoan-kevitra eny amin’ny sisim-pejy na anaty tontonana, fanarahana sy fanekena na fandavana fanovana, fampitahana rakitra, famerana fanitsiana, fanamarinana ny fahazoan’ny rehetra mampiasa ary fizahana ny rakitra |
| **Fandefasana taratasy** | Fampitambarana taratasy avy amin’ny CSV, saha ampidirina, adiresy, andalana fiarahabana, fitsipika, topi-maso, famoahana ho rakitra; valopy sy etikety |
| **Fijery** | Endrika fanontana na tranonkala, volavolan-tsoratra, fomba famakiana, fifantohana, fanovana haben’ny fijery, pejy iray na maromaro, sakan’ny pejy, tontonana fitetezana, fitaovam-pandrefesana, tsipika mpitari-drafitra, endrika maizina; seha-pampiasa amin’ny Malagasy, English, 简体中文, 繁體中文, 日本語, Português (Brasil), Español, Українська, Српски / Srpski, Eesti, Türkçe, Русский, Italiano, Deutsch, Polski, Čeština, Magyar, Français, Български, Tiếng Việt, 한국어, Svenska, Hrvatski, Nederlands, Dansk, Română, العربية (fitodika miankavanana miankavia), Slovenščina na Bosanski; manaraka ny fitenin’ny rafitra raha tsy misy safidy voatahiry |
| **Rakitra** | Famaky sy fanoratra `.docx`, fampidirana `.doc` 97–2003, fanondranana PDF, fampidirana sy fanondranana `.odt`, `.rtf`, `.html`, `.md`, `.tex` ary `.txt`, ary sary avy amin’ny pejy |

Ao amin’ny [ROADMAP.md](ROADMAP.md), [fanombanana ny fitovian’ny fiasa](docs/target-app-parity.md)
ary [lisitry ny fiasa](docs/parity-checklist.md) novokarina ho azy ny antsipirian’ny sehatra tsirairay.

## Fanombohana haingana

```sh
git clone https://github.com/openmalagasy/wordcraft
cd wordcraft
cargo run --release -p wordcraft -- --sample        # Sokafy amin’ny app ny rakitra santionany
cargo run --release -p wordcraft -- report.docx     # Sokafy ny rakitra iray
```

Avy amin’ny [craft-i18n](https://github.com/storytold/craft-i18n) ny fandikana ny seha-pampiasa,
ny angon’ny tsipelina ary ny fisarahan-teny. Azo ampidirina ireo rehefa manangona ny app.
Alao manokana ilay commit voasoratra ao amin’ny `craft-i18n.rev` (mety tsy ho tafiditra
amin’ny fanaovana clone fotsiny), safidio ilay commit, ary tondroy amin’ny `CRAFT_I18N_DIR`
ny lalana feno mankany aminy. Raha tsy ampidirina ireo dia anglisy ny seha-pampiasa.
Ny fanamarinana ny tsipelina anglisy dia mampiasa rakibolana Hunspell anglisy napetraka
na ny lisitry ny teny ao amin’ny craft-proof. Ny fitsipika ho an’ny bolgara, tiorka sy
rosiana ihany no ampiasaina amin’ny fisarahan-teny:

```sh
git clone https://github.com/storytold/craft-i18n ../craft-i18n
git -C ../craft-i18n fetch origin "$(cat craft-i18n.rev)"
git -C ../craft-i18n checkout --detach "$(cat craft-i18n.rev)"
CRAFT_I18N_DIR="$PWD/../craft-i18n" cargo run --release -p wordcraft -- --sample
```

Rindran-baiko:

```sh
wordcraft-cli convert report.docx report.pdf        # docx, pdf, odt, rtf, html, md, tex, txt, png
wordcraft-cli convert report.docx report.pdf --strict   # Mivoaka amin’ny kaody 1, tsy misy rakitra, raha misy soratra na sary tsy tafiditra
wordcraft-cli text report.docx                      # Soratra tsotra
wordcraft-cli inspect report.docx                   # Firafitra amin’ny JSON
wordcraft-cli run --template sample \
  --cmd 'select.text={"text":"Membership"}' --cmd format.bold --save out.docx
wordcraft-cli run --script job.json                 # Baiko avy amin’ny rakitra, avy eo tehirizina ho docx sy pdf
```

Manaraka ny [RFC-0018](https://github.com/storytold/craft-contrib/blob/main/rfcs/0018-cli-conventions.md)
ny `wordcraft-cli`. Jereo ny `wordcraft-cli --help` na ny `--help` an’ny zana-baiko raha mila
ny safidy rehetra. Kaody 0 no averina raha nahomby ny baiko, 1 raha tsy nahomby, 2 raha diso ny
fampiasana, ary 128 ampiana ny laharan’ny famantarana raha famantarana no nampitsahatra ny
fandaharana. Voamarina alohan’ny fanokafana rakitra ireo safidy diso. Ny hafatra `error: <message>`
dia alefa amin’ny `stderr`, ary ny vokatra amin’ny `stdout`. Miasa amin’ny zana-baiko rehetra ny
`--version` sy `-V`; tsy misy zana-baiko `version`. Mampiasa ny `WORDCRAFT_PASSWORD` ny `--password`
raha tsy omena mivantana ny tenimiafina; tsy asehon’ny `--help` izany ary tsy isaina raha banga.
Ny `WORDCRAFT_REGION` no mamaritra ny haben’ny taratasy. Ny fonosana Linux (deb, rpm ary tar.gz)
sy FreeBSD dia mametraka ny pejy `man` sy ny famenoana baiko ho an’ny bash, zsh ary fish.

Raha tiana hanomboka amin’ny pejy vaovao ny **Lohateny 1** tsirairay, dia omeo toetran’andininy
amin’ny endrika `camelCase` ny `styles.modify`. Refesina amin’ny teboka ny elanelana.
Tsy miova kosa ny toetra tsy voafaritra.

```sh
wordcraft-cli run --file book.docx \
  --cmd 'styles.modify={"style":"Heading1","para":{"spaceBefore":12,"pageBreakBefore":true}}' \
  --save out.docx
```

Jereo ny [toetran’ny tarehintsoratra sy ny andininy](docs/mcp.md#character-and-paragraph-properties)
ho an’ny anaran-tsaha tohanana.

Ny `convert --strict` (raha `.pdf` na `.png` ny vokatra) sy `render --strict` (PNG pejy iray)
dia mandà tsy hamoaka vokatra tsy feno mangina. Kaody 1 no averiny, ary tsy manoratra
rakitra izy raha misy tarehintsoratra tsy hita amin’ny endri-tsoratra misy (iseho ho
boaty banga izany), na raha tsy tafiditra ny sary. Kaody 0 no averina raha voasoratra ny rakitra,
ary 1 raha tsy azo vakina ny rakitra ampidirina na nandà ny fomba `strict`. Fahadisoana amin’ny
fampiasana (kaody 2) ny `--strict` amin’ny karazana vokatra hafa; voamarina alohan’ny famakiana
ny rakitra izany. Rehefa mandà ny fomba `strict`, dia miseho ao amin’ny `stderr` ny andalana
`error: strict: …` iray isaky ny karazana lesoka, arahin’ny andalana JSON. Talohan’ny RFC-0018,
kaody 3 no naverina tamin’izany.

Ny `validate` dia mamerina 0 raha PASS, ary 1 raha FAIL, INCOMPLETE na tsy azo vakina ilay rakitra.
Eo amin’ny andalana voalohany amin’ny tatitra ny valiny (`verdict` raha `--json`).

```sh
wordcraft-cli convert in.docx out.pdf --strict
# error: strict: 1 character cannot be drawn: U+2D30 (×3)
# error: strict: 1 picture(s) left out: word/media/image2.bin (header2.xml): unsupported format
# {"schema":1,"strict":"failed","missing_glyphs":[{"cp":"U+2D30","count":3}],"missing_pictures":[{"part":"word/media/image2.bin","source_part":"word/header2.xml","reason":"unsupported_format"}],"truncated":false,"total_missing_glyphs":1,"total_missing_pictures":1,"glyphs_truncated":false,"pictures_truncated":false}
```

Ny andalana JSON (rafitra 1, mitovy amin’izay averin’ny `file.strictReport`) dia misy:
`schema`, `strict` (`"passed"` na `"failed"`), `missing_glyphs` (singa `{"cp", "count"}`
voalahatra araka ny kaodin’ny tarehintsoratra) ary `missing_pictures` (singa
`{"part", "source_part", "reason"}`: ny ampahany na lasibatr’ilay sary, ny ampahany misy
azy toy ny `word/header2.xml`, ary ny kaodin’ny antony). Ny `source_part` dia mety ho
`background` (sary lafiky ny pejy), `body`, `header`, `footer`, `footnote`, `endnote`,
`comment` na `text box` raha tsy fantatra ny anaran’ilay ampahany (raha tsy avy amin’ny
DOCX ny rakitra), na lalana mankany amin’ny sombin-drakitra toy ny
`word/afchunk1.docx > word/header1.xml` raha anaty DOCX tafiditra ao ny sary. Eo koa ny
`truncated`, ny fitambarana `total_missing_glyphs` sy `total_missing_pictures`, ary ny
`glyphs_truncated` sy `pictures_truncated` isaky ny lisitra. Ireto ny kaodin’ny antony:
`missing_part`, `external_target`, `link_only`, `undecodable` ary `unsupported_format`.
Teny tsotra no ampiasaina ho azy ireo ao amin’ny `stderr`. Rehefa tapaka ny lisitra,
dia lazain’ny andalana `stderr` ny fitambarany, ohatra
`300 characters cannot be drawn (first 256 listed)`.

Singa 256 avy no fara-fetran’ny lisitra. `true` ny `truncated` raha misy lisitra tapaka.
Isain’ny fitambarany ny tarehintsoratra na sary samy hafa rehetra, anisan’izany ireo
mihoatra io fetra io. Izay tarehintsoratra tena aseho ihany no isaina (tsy isaina izay
miafina na voafafa raha tsy ampiasaina ny `--markup`); ekena ny fampiasana endri-tsoratra
fanolo. Ny soratra ao anaty sary WMF na EMF kosa tsy maintsy mampiasa ny endri-tsoratra
tononin’ilay sary. Tsy mandeha ny tarehintsoratra ao amin’ny faritra fampiasa manokana
(Private Use Area) raha tsy misy endri-tsoratra napetraka afaka maneho azy. Miankina
amin’ny endri-tsoratra eo amin’ny rafitra ny vokatra (jereo #5624 ho an’ny andiana
endri-tsoratra raikitra).

Tsy alaina avy any ivelany ny sary misy lasibatra ivelany: taterina fotsiny izy ireo.
Ho an’ny fampidirana DOCX ihany no taterina ny sary nilatsaka tamin’ny fanokafana noho
ny ampahany tsy hita, lasibatra ivelany na rohy tsy arahin’ny dika tafiditra ao. Tsy
voafaritra ny pejin’izy ireny, ka lavina koa ny famoahana PNG amin’ny pejy rehetra raha
misy ampahany tsy hita na sary ivelany ao amin’ilay rakitra, na dia ao amin’ny lohan-pejy
tsy ampiasaina aza. Ny `render --strict` dia mijery fotsiny ny pejy avoakany (`--page`;
tsy misy fiantraikany ny `--scale`), tsy manoratra amin’ny fivoahana mahazatra rehefa
mandà, ary mitatitra amin’ny fomba mitovy. Manaiky `strict: true` ny motera amin’ny
`file.save`, `file.saveAs`, `file.exportPdf` ary `file.exportPng`; ny
`file.strictReport {markup?, page?}` dia mamerina ny tatitra tsy manoratra rakitra.

### Tranonkala

[Andramo amin’ny teny malagasy ny WordCraft](https://openmalagasy.github.io/wordcraft/?lang=mg&sample)
miaraka amin’ny rakitra santionany. Raha hampandeha azy eo amin’ny solosainao, ampiasao
`cd apps/wordcraft-web && trunk serve`, dia sokafy <http://127.0.0.1:8771/?sample>.

## Ho an’ny mpiasa mandeha ho azy

### CLI sy MCP

Azo fehezin’ny olona sy ny mpiasa mampiasa IA ny WordCraft. Angony amin’ny
`cargo build --release -p wordcraft-cli` ny CLI ary ampidirina ao amin’ny fitaovan’ny
mpiasa ho mpizara MCP mampiasa ny fidirana sy fivoahana mahazatra (`stdio`).
Ampiasao ny lalana feno mankany amin’ilay rakitra fanatanterahana, satria tsy
ampidirin’ny fanangonana ao amin’ny `PATH` izy:

```sh
# Ao amin’ny varavarankely misokatra, alefaso ny mpiasa IA ao amin’ny File › Options › Agents.
# Ampiasao ho fototra amin’ny famakiana sy fanoratana ny laha-tahirin’ny mpiasa.
/abs/path/target/release/wordcraft-cli mcp --automation-read-root ~/Documents/ArtCraft/Agents/WordCraft --automation-write-root ~/Documents/ArtCraft/Agents/WordCraft
# Raha tsy mila varavarankely, tsy mahazo mamaky na manoratra ivelan’ireo laha-tahiry roa izy.
/abs/path/target/release/wordcraft-cli mcp --headless --automation-read-root DIR --automation-write-root DIR
```

Mitaky ireo fototra roa ny mpizara ary mandà tsy hanomboka raha tsy misy azy ireo.
Mandefa fangatahana any amin’ny varavarankely misokatra izy raha toa ka ireo
laha-tahiry ho an’ny mpiasa WordCraft no napetraka, satria ao ihany no avelan’ilay
varavarankely hamaky sy hanoratra ny mpiasa.

Anisan’ny fitaovana ny `list_commands`, `execute`, `batch`, `type_text`, `select_text`,
`inspect_document`, `render_page` ary `save_document`. Afaka manamarina ny asany tsy
maka sarin’ny efijery amin’ny `inspect_document` ny mpiasa. Jereo [docs/mcp.md](docs/mcp.md)
ary ny [fifanarahan’ny fantsona fanaraha-maso](docs/control-protocol.md). Ny andian-baiko
voarakitra dia afaka mitahiry sy mamerina izay filaharan’ny baiko ilaina
(`tools.recordMacro`, `tools.macros`).

## Diarin’ny fampandehanana

Soratan’ny app any amin’ny fivoahana mahazatra ho an’ny lesoka (`stderr`) sy any amin’ny
`logs/wordcraft.log` eo akaikin’ny fikirakirany ny diary: `$XDG_CONFIG_HOME/wordcraft/logs/`
amin’ny Linux (raha tsy voafaritra io dia `~/.config/wordcraft/logs/`),
`~/Library/Application Support/WordCraft/logs/` amin’ny macOS ary `%APPDATA%\WordCraft\logs\`
amin’ny Windows. Tsy misy terminal rehefa manomboka avy amin’ny menion’ny solosaina na Dock,
ka io no rakitra ampiarahina amin’ny tatitra momba ny lesoka. Voarakitra ao ny ampahan’ny
`.docx` tsy azo vakina, ny sary na endri-tsoratra tsy tafiditra tamin’ny fanondranana PDF,
ary ny fahatapahana voafehin’ny mpiambina baiko. Isaky ny manomboka ny app, afindra ho
`wordcraft.1.log` ny diary teo aloha, ary io afindra ho `wordcraft.2.log`; tsy very
amin’ny fanombohana manaraka àry ny diarin’ny asa tapaka tampoka. Tsy mihoatra ny 16 MiB ny
haben’ny rakitra iray. Tsy manoratra rakitra ny `--version`; ary `stderr` ihany no
andefasana ny diary raha misy `WORDCRAFT_NO_PREFS` (fitsapan’ny mpiasa). Tsy voarakitra
ny soratra ao anaty rakitra; esorina amin’ny hafatra momba ny fahatapahana koa izay soratra
nalainy tao amin’ny rakitra.

Amin’ny ankapobeny, ny crate an’ny WordCraft dia mirakitra amin’ny ambaratonga `info`,
ary ny hafa amin’ny `warn`. Azo ovaina amin’ny `RUST_LOG` araka ny fomba `env_logger`
izany; ohatra: `RUST_LOG=debug`, `RUST_LOG=warn,wordcraft_docx=trace` na
`RUST_LOG=info,wgpu_core=warn`. Mandrakotra izay anarana rehetra manomboka amin’io andian-tsoratra
io ny toromarika miafara amin’ny `*` (`wordcraft*=debug`). Ao amin’ny
`apps/wordcraft/src/logging.rs` ny mpirakitra diary.

## Rafitra

| Sosona | Crate | Asa |
|---|---|---|
| L0 | `wordcraft-geom` | Venty sy refy |
| L1 | `wordcraft-doc`, `wordcraft-fonts`, `wordcraft-proof` ([`craft-proof`](https://github.com/storytold/craft-libs/tree/main/crates/proof) avy amin’ny craft-libs) | Modelin-drakitra sy fanitsiana; endri-tsoratra sy fampandrafetana litera; tsipelina, fitsipi-pitenenana, fisarahan-teny (angona: `language-data/` ao amin’ny craft-i18n, `CRAFT_I18N_DIR`) |
| L2 | `wordcraft-layout`, `wordcraft-docx`, `wordcraft-formats` | Fizarana andalana sy pejy, tabilao, naoty, famantarana izay singa voatsindry; OOXML; ODT/RTF/HTML/Markdown/TXT |
| L3 | `wordcraft-render`, `wordcraft-pdf` | Fandrafetana ho sary teboka (vello_cpu); PDF ([craft-pdf](docs/shared-pdf.md), Krilla) |
| L4 | `wordcraft-engine` | Fotoam-piasana, fanafoanana fanovana, baiko 422, lisitry ny fiasa momba ny rakitra |
| L5 | `wordcraft-mcp` | Mpizara MCP |
| L6 | `wordcraft-ui-egui` | Seha-pampiasa amin’ny fanodinana lahatsoratra, azo soloina |
| apps | `wordcraft`, `wordcraft-cli`, `wordcraft-web` | Solosaina, rindran-baiko ary mpitety tranonkala |

Mampandeha ny fanamarinana fandrafetana kaody, clippy, fitsapana manodidina ny 800,
fanamarinana ny fanondroana loharano, fanamarinana ny sosona ary fanangonana wasm ny
`cargo xtask ci`. Ao amin’ny [AGENTS.md](AGENTS.md) ny fitsipika ho an’ny mpandray anjara
sy ny mpiasa mandeha ho azy.

## Drafitra fampandrosoana

Ao amin’ny dingana **alfa** ny WordCraft. Manana baiko ho an’ny 97% amin’ny fiasa ao
amin’ny bara misy vakizoro sy menio ao amin’ny lisitry ny fiasa izy
([`docs/parity-checklist.md`](docs/parity-checklist.md)). Raha raisina ny fahafahan’ny
fitaovana, ny fahamarinan’ny rakitra, ny fahamarinan-toerana sy ny sisa, dia tombanana
ho 60% ny fahavononany amin’ny tena asa, 55% amin’ny asa andavanandron’ny matihanina ary
63% amin’ny filàna fototra. Alohan’ny beta, mila fitsapana amin’ny `.docx` tena ampiasaina,
fitazonana ny kisary sy ny SmartArt rehefa sokafana sy tehirizina indray, fampitoviana
bebe kokoa ny fizarana pejy, fizahana ny fahamarinan-toerana ary fanontana mivantana amin’ny
rafitra. Jereo ny [ROADMAP.md](ROADMAP.md) sy ny [lisitry ny mbola tsy ampy](docs/gaps.md).

## Fisintomana

**Sintomy ao amin’ny GitHub ny WordCraft.** Ao amin’ny [kinova farany](https://github.com/storytold/wordcraft/releases/latest)
ireo rakitra voatanisa etsy ambany, ary ao amin’ny [kinova rehetra](https://github.com/storytold/wordcraft/releases)
ny kinova teo aloha sy ny fanamarihana momba azy. Ny `<ver>` amin’ny anaran-drakitra dia
soloin’ny laharan’ny kinova, ary `SHA256SUMS.txt` no mitanisa ny hasin’ny fanamarinana ny
rakitra tsirairay.

### Windows

| Kinova | Fampidirana | Azo alefa tsy mila fampidirana |
|---|---|---|
| x64 (Intel/AMD 64 bit) | `wordcraft-<ver>-windows-x64.msi` | `wordcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon sy solosaina ARM hafa) | `wordcraft-<ver>-windows-arm64.msi` | `wordcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bit) | `wordcraft-<ver>-windows-x86.msi` | `wordcraft-<ver>-windows-x86-portable.zip` |

Rakitra fampidirana iray no manana safidy roa. Amin’ny ankapobeny dia ho an’ny
kaontinao ihany no ampidirana ny app, ao amin’ny `%LOCALAPPDATA%\Programs\ArtCraft\WordCraft`,
ka tsy mila zon’ny mpitantana. Raha fidinao ny “Everyone on this computer” eny amin’ny
pejy voalohany, dia ampidirina ao amin’ny `C:\Program Files\ArtCraft\WordCraft` izy
(`Program Files (x86)` ho an’ny kinova 32 bit) ary mitaky mpitantana. Dika iray ihany
no azo ampidirina. Esory aloha ny teo aloha raha ovaina izay mpampiasa hahazo mampiasa
azy. Voasonia ny rakitra fampidirana sy fanatanterahana.

**Raha tsy misokatra amin’ny Windows ny app:** amin’ny kinova 64 bit misy karatra sary
mahazaka DirectX 12, dia DirectX 12 ihany no atombony amin’ny ankapobeny. Ny famelana
an’i wgpu hanomboka OpenGL koa dia mety hampikatso mpamily karatra sary sasany
(`atio6axx.dll` an’ny AMD) alohan’ny hisehoan’ny varavarankely, ka miseho vetivety ao
amin’ny Task Manager ny app dia mikatona. Ny `WGPU_BACKEND` dia manolo ny safidy mahazatra
mba hamantarana lesoka (ohatra `dx12` na `vulkan`). Ao amin’ny PowerShell, avy ao amin’ny
laha-tahirin’ilay rakitra fanatanterahana:

```powershell
$env:WGPU_BACKEND = "vulkan"
& .\wordcraft.exe
Remove-Item Env:WGPU_BACKEND                     # avereno ny safidy mahazatra amin’ny fanombohana manaraka
```

Ny fanerena `gl` dia mety hamerina ilay fahatapahana amin’ny rafitra voakasika.
Tsy miova ny safidy mahazatra amin’ny macOS, Linux ary tranonkala.

Mampiasa OpenGL ny kinova **32 bit** na dia misy karatra sary mahazaka DirectX 12 aza.
Amin’ny Windows 32 bit, tsy mahomby avy hatrany ny fanamboarana ny fizotry ny
fandrafetana sary DirectX 12, ka mihidy alohan’ny hisehoan’ny varavarankely ny app.
Mbola afaka manolo ny safidy ny `WGPU_BACKEND=vulkan` (na `dx12`).

**Raha mikatona vantany vao miseho ny varavarankely ary misy “Parent device is lost” ao amin’ny diary:**
ny FXC, fitaovana fanangonana tafiditra ao amin’ny Windows, no ampiasain’ny WordCraft
hanangonana ny kaody fandrafetana sary DirectX 12. Tsy mila `dxcompiler.dll` na `dxil.dll`
izy, ary tsy raharahainy ny dika napetraky ny app hafa ao amin’ny `PATH` (#603).
Ny `WGPU_DX12_COMPILER` (`fxc`, `dxc`, `auto`) no manova izany; raha `dxc` no ampiasaina,
dia tsy maintsy eo akaikin’ny `wordcraft.exe` ny `dxcompiler.dll` **sy** `dxil.dll`
mifanaraka aminy. Misoroka tanteraka ny DirectX 12 koa ny `WGPU_BACKEND = "vulkan"`.

**Raha miadana amin’ny solosaina Windows tranainy ny app:** raha tsy mahita karatra
sary misy mpamily mety ny DirectX 12 (ohatra Intel andiany fahefatra amin’ny Windows 11),
dia ny mpandrafitra sary mampiasa ny processeur amin’ny sary tsirairay ihany no atolony.
Mampiasa OpenGL ho azy ny WordCraft amin’izay. Raha tsy manana fitaovana azo ampiasaina
ny OpenGL, dia afaka mampiasa WARP, mpandrafitra sary amin’ny alalan’ny rindrankajy ao
amin’ny DirectX 12 izy. Voarakitra ao amin’ny diary ny safidy (andalana manomboka amin’ny
`graphics:`). Ny `WGPU_BACKEND` mbola afaka manolo izany, ohatra
`$env:WGPU_BACKEND = "gl"` na `"dx12"`.

### macOS

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| App ho an’ny Apple silicon sy Intel | `wordcraft-<ver>-macos-universal.dmg` | Voasonia sy nohamarinin’i Apple |
| Rindran-baiko ho an’ny Apple silicon sy Intel | `wordcraft-cli-<ver>-macos-universal.zip` | Voasonia sy nohamarinin’i Apple |

### Linux

| Endrika | x86_64 | aarch64 (ARM64) | Fanamarihana |
|---|---|---|---|
| AppImage | `wordcraft-<ver>-linux-x86_64.AppImage` | `wordcraft-<ver>-linux-aarch64.AppImage` | Azo alefa mivantana; havaozina amin’ny [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (rakitra `.zsync`) |
| Flatpak | `wordcraft-<ver>-linux-x86_64.flatpak` | `wordcraft-<ver>-linux-aarch64.flatpak` | Miasa anaty tontolo voafetra; `flatpak install --user <file>` |
| Debian/Ubuntu | `wordcraft-<ver>-linux-x86_64.deb` | `wordcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `wordcraft-<ver>-linux-x86_64.rpm` | `wordcraft-<ver>-linux-aarch64.rpm` | |
| Tahiry voafehy | `wordcraft-<ver>-linux-x86_64.tar.gz` | `wordcraft-<ver>-linux-aarch64.tar.gz` | Azo vahana na aiza na aiza |

Ho an’ny RISC-V (riscv64): `wordcraft-<ver>-linux-riscv64.tar.gz`, fonosana nangonina
ho an’ny glibc 2.39 na vaovao kokoa (Ubuntu 24.04, Debian 13 ary ny manaraka).

**Famakiana mafy** (Fandinihana › Famakiana mafy) dia mampiasa mpamoaka feo napetraka
ao amin’ny rafitra: `espeak-ng` aloha, avy eo `espeak`; raha tsy misy izy roa, dia
Speech Dispatcher. Ny `.rpm` dia manoro `espeak-ng`. Ny `.deb` dia manoro `espeak-ng`
na `speech-dispatcher`, ka mampiditra iray amin’izy ireo ny mpitantana fonosana.
Raha AppImage na tahiry voafehy no ampiasainao, dia ampidiro ny iray amin’ireo raha
mbola tsy misy (`sudo apt install espeak-ng`, `sudo dnf install espeak-ng`,
`sudo pacman -S espeak-ng`). Mbola tsy mamaky mafy ny Flatpak: tsy mahazo mampiasa
feo izy ary tsy misy `espeak-ng`, `espeak` na Speech Dispatcher ao anatiny.

**Wayland:** amin’ny tontolon’ny solosaina mampiasa Wayland, dia mandeha amin’ny alalan’ny
XWayland ny app raha misy io, satria amin’ny X11 ihany no anohanan’ny winit (tahirin’ny
varavarankely) ny fitarihana rakitra ao amin’ny varavarankely. Raha te hampiasa Wayland
mivantana (ohatra mba hahazava kokoa ny soratra amin’ny fampitomboana tsy isa manontolo,
nefa tsy afaka mitarika sy mandatsaka rakitra), dia safidio ny
**Rakitra › Safidy › Safidy mandroso › Mpizara fampisehoana Linux › Wayland**.
Mihatra amin’ny fanombohana manaraka ilay safidy. Ny **X11 (XWayland)** na **Ho azy**
no mamerina azy. Azo atao laharam-pahamehana ny fari-piainan’ny rafitra
`WORDCRAFT_WAYLAND`: `1` ho an’ny Wayland mivantana, `0` ho an’ny XWayland:

```sh
WORDCRAFT_WAYLAND=1 wordcraft
```

Mila fahazoana ireo tahirin-kaody X11 ny XWayland, nefa tolo-kevitra fotsiny izy ireo
amin’ny fonosana, ary tsy ampidirin’ny tahiry voafehy: libX11, libX11-xcb, libXcursor,
libXi ary libxkbcommon-x11 (amin’ny Debian sy Ubuntu: `libx11-6`, `libx11-xcb1`,
`libxcursor1`, `libxi6` ary `libxkbcommon-x11-0`). Raha tsy misy izy ireo dia sokafana
amin’ny Wayland mivantana ny app, na inona na inona safidy, ary voarakitra ireo tsy hita.

**Arch Linux (AUR).** Ny vondrom-piarahamonina no mikarakara ireto fonosana telo ireto.
Tsy mamoaka mivantana ao amin’ny AUR ny tetikasa. Misafidiana iray:

| Fonosana | Izay ampidiriny | Safidio raha |
|---|---|---|
| [`wordcraft-bin`](https://aur.archlinux.org/packages/wordcraft-bin) | Ny rakitra famoahana etsy ambony, efa voaangona (x86_64, aarch64) | Tianao ny kinova farany tsy mila manangona kaody (io no haingana indrindra) |
| [`wordcraft`](https://aur.archlinux.org/packages/wordcraft) | Ny kinova farany, angonina avy amin’ny kaody amin’ny `cargo` | Tianao ny manangona ny famoahana |
| [`wordcraft-git`](https://aur.archlinux.org/packages/wordcraft-git) | Ny sampana `main` ankehitriny, angonina avy amin’ny kaody | Tianao ny fanovana mbola tsy navoaka ary ekenao raha misy kinova tsy mandeha indraindray |

Ohatra: `yay -S wordcraft-bin` na `paru -S wordcraft-bin`.

#### Fonosana karakarain’ny vondrom-piarahamonina

Mpikambana ao amin’ny vondrom-piarahamonina no mikarakara ireto fonosana ireto, fa tsy
ny ekipan’ny WordCraft. Amin’ny Gentoo, ny [overlay `::snakebyte`](https://github.com/switch87/snakebyte-overlay)
dia mamono ny kinova Linux ho `app-office/wordcraft-bin` (efa voaangona) sy
`app-office/wordcraft` (angonina avy amin’ny kaody):

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'app-office/wordcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/wordcraft
emerge --ask app-office/wordcraft-bin
```

### FreeBSD

Mitaky FreeBSD 15.1 na vaovao kokoa ny rakitra efa voaangona; tsy tohanan’ireo kinova
ireo ny FreeBSD 14.x.

| Kinova | Rakitra |
|---|---|
| x86_64 | `wordcraft-<ver>-freebsd-x86_64.tar.gz` |
| aarch64 | `wordcraft-<ver>-freebsd-aarch64.tar.gz` |

### Tranonkala (WebAssembly)

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| Tranonkala tsy mila motera mpizara | `wordcraft-web-<ver>.zip` | Mandeha amin’ny mpitety tranonkala maoderina; azo ampiantranoina amin’ny mpizara rakitra tsotra |

## Ny fianakaviana Crafting Apps

Anisan’ny **Crafting Apps** ny WordCraft: fitaovana famoronana maimaim-poana sy
misokatra loharano avy amin’ny ekipan’ny [ArtCraft](https://getartcraft.com/).
Samy nosoratana tamin’ny Rust hatrany am-piandohana izy ireo ary samy miasa mahaleo tena.

| | Rindrankajy | Ampiasaina amin’ny | Kaody | Fanazavana |
|:-:|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Fanitsiana sary: sosona, saron-tsary, soratra ary rakitra PSD tena izy | [GitHub](https://github.com/storytold/photocraft) | [Tranonkala](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Fanaovana sary vektora | [GitHub](https://github.com/storytold/vectorcraft) | [Tranonkala](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Fanitsiana lahatsary, loko ary feo | [GitHub](https://github.com/storytold/filmcraft) | [Tranonkala](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Tahirin-tsary sy fanodinana sary RAW | [GitHub](https://github.com/storytold/lightcraft) | [Tranonkala](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Famakiana, fandaminana ary fiarovana PDF | [GitHub](https://github.com/storytold/pdfcraft) | [Tranonkala](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Sary mihetsika sy vokatra hita maso | [GitHub](https://github.com/storytold/effectcraft) | [Tranonkala](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Fandaminana pejy sy famoahana | [GitHub](https://github.com/storytold/designcraft) | [Tranonkala](https://getartcraft.com/apps/designcraft) |
| <img src="https://raw.githubusercontent.com/storytold/figcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | Famolavolana seha-pampiasa sy fanamboarana santionany azo andramana | [GitHub](https://github.com/storytold/figcraft) | [Tranonkala](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/wordcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png" alt="" width="32" height="32"> | **WordCraft** | Fanodinana lahatsoratra sy famoronana rakitra | [GitHub](https://github.com/storytold/wordcraft) | [Tranonkala](https://getartcraft.com/apps/wordcraft) |
| <img src="https://raw.githubusercontent.com/storytold/soundcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.soundcraft.png" alt="" width="32" height="32"> | **SoundCraft** | Firaketana sy fanitsiana feo | [GitHub](https://github.com/storytold/soundcraft) | [Tranonkala](https://getartcraft.com/apps/soundcraft) |
| <img src="https://raw.githubusercontent.com/storytold/deckcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.deckcraft.png" alt="" width="32" height="32"> | **DeckCraft** | Famelabelarana sy andian-tabilao fampisehoana | [GitHub](https://github.com/storytold/deckcraft) | [Tranonkala](https://getartcraft.com/apps/deckcraft) |
| <img src="https://raw.githubusercontent.com/storytold/cadcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.cadcraft.png" alt="" width="32" height="32"> | **CADCraft** | Famolavolana amin’ny alalan’ny solosaina | [GitHub](https://github.com/storytold/cadcraft) | [Tranonkala](https://getartcraft.com/apps/cadcraft) |
| <img src="https://raw.githubusercontent.com/storytold/gridcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.gridcraft.png" alt="" width="32" height="32"> | **GridCraft** | Takelaka kajy sy angona | [GitHub](https://github.com/storytold/gridcraft) | [Tranonkala](https://getartcraft.com/apps/gridcraft) |
| <img src="https://raw.githubusercontent.com/storytold/texturecraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.texturecraft.png" alt="" width="32" height="32"> | **TextureCraft** | Fandokoana ny endrika ivelan’ny singa 3D | [GitHub](https://github.com/storytold/texturecraft) | [Tranonkala](https://getartcraft.com/apps/texturecraft) |
| <img src="https://raw.githubusercontent.com/storytold/craft-anything/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.craft-anything.png" alt="" width="32" height="32"> | **Craft Anything** | Jereo ny fiasan’ny rindrankajy iray, dia mamoròna ny anao | [GitHub](https://github.com/storytold/craft-anything) | [Tranonkala](https://getartcraft.com/apps/craft-anything) |
| <img src="https://raw.githubusercontent.com/tangency-labs/solidcraft/main/assets/icons/app/linux/exports/hicolor/64x64/apps/io.tangencylabs.solidcraft.png" alt="" width="32" height="32"> | **SolidCraft** | CAD 3D mifototra amin’ny masontsivana, avy amin’ny Tangency Labs (rindrankajin’ny vondrom-piarahamonina) | [GitHub](https://github.com/tangency-labs/solidcraft) | |
| <img src="https://raw.githubusercontent.com/storytold/anicraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.anicraft.png" alt="" width="32" height="32"> | **AniCraft** | Sarimiaina vektora amin’ny lafiny roa | [GitHub: AniCraft](https://github.com/storytold/anicraft) | [Tranonkala](https://getartcraft.com/apps/anicraft) |
|  | **ArtCraft** | Famokarana sary sy lahatsary ampian’ny IA | [GitHub: ArtCraft](https://github.com/storytold/artcraft) | [Tranonkala](https://getartcraft.com/) |
| <img src="https://raw.githubusercontent.com/storytold/craft-launcher/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.artcraft-launcher.png" alt="" width="32" height="32"> | **ArtCraft Launcher** | Fitadiavana sy fampidirana ireo Crafting Apps | [GitHub: ArtCraft Launcher](https://github.com/storytold/craft-launcher) | [Kinova navoaka](https://github.com/storytold/craft-launcher/releases) |
| <img src="https://raw.githubusercontent.com/storytold/fontcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.fontcraft.png" alt="" width="32" height="32"> | **FontCraft** | Fitadiavana, fampitahana ary fitantanana endri-tsoratra | [GitHub: FontCraft](https://github.com/storytold/fontcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/loopcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.loopcraft.png" alt="" width="32" height="32"> | **LoopCraft** | Gadona, lamina ary hira | [GitHub: LoopCraft](https://github.com/storytold/loopcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/materialcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.materialcraft.png" alt="" width="32" height="32"> | **MaterialCraft** | Akora vokarina araka ny fitsipika | [GitHub: MaterialCraft](https://github.com/storytold/materialcraft) | [Tranonkala](https://getartcraft.com/apps/materialcraft) |
| <img src="https://raw.githubusercontent.com/storytold/stencilcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.stencilcraft.png" alt="" width="32" height="32"> | **StencilCraft** | Famolavolana modely ho an’ny fanapahana sy fanomanana azy | [GitHub: StencilCraft](https://github.com/storytold/stencilcraft) |  |

Ny [**ArtCraft**](https://getartcraft.com/) kosa no atrikasa fanaovana sary sy lahatsary
ampian’ny IA ho an’ny mpanakanto te hifehy tsara ny vokatra amboariny.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin’ny vondrom-piarahamonina ArtCraft ao amin’ny Discord" src="https://img.shields.io/badge/Midira%20ao%20amin%27ny%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Andao hiara-hamorona</h3>

<p align="center">
  Ao amin’ny Discord no mifaneraseran’ny mpanakanto isan-karazany: mpanao hosodoko,
  mpaka sary, mpanao kisary, mpanapa-dahatsary, mpandrafitra soratra ary izay mbola
  mikaroka ny zavatra tiany hamboarina. Zarao izay ataonao, mangataha fanampiana,
  lazao izay tsy mandeha na izay tianao ho vitan’ireto fitaovana ireto. Tongasoa
  ianao, na inona na inona sehatra iasanao ary na firy taona na firy no nanaovanao azy.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Ny Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/wordcraft">WordCraft</a>
</p>

## Fiainana manokana

Jereo ny [politikan’ny WordCraft ho an’ny solosaina momba ny fiainana manokana](PRIVACY.md)
mba hahafantaranao izay tehirizin’ny app eo amin’ny solosainao sy ny fomba hijereny raha
misy fanavaozana.

## Fahazoan-dalana sy fankasitrahana

Azo isafidianana ny fahazoan-dalana [MIT](LICENSE-MIT) na [Apache-2.0](LICENSE-APACHE)
ho an’ny WordCraft. Copyright (c) 2026 ny ekipan’ny ArtCraft sy ireo mpandray anjara
amin’ny WordCraft. Ao amin’ny [NOTICE](NOTICE) ny fanamarihana takina.

Samy mitazona ny fahazoan-dalana misokatra manokana ho azy ny endri-tsoratra, kisary, sary
ary loharano hafa ampidirina. Voatanisa miaraka amin’ny mpanoratra, loharano ary fahazoan-dalana
ny tsirairay ao amin’ny [ATTRIBUTION.md](ATTRIBUTION.md).

Ho an’ny tsipelina anglisy, tadiavina aloha ny rakibolana Hunspell mifanaraka ao
amin’ny laha-tahiry Dictionaries. Raha tsy misy io ary nampidirina ny angon’ny fiteny
tamin’ny fanangonana, dia ampiasaina ny rakibolana SCOWL 2026 mifanaraka amin’ny tenim-paritra.
Raha tsy tafiditra kosa ny angon’ny fiteny, dia ampiasaina ny rakibolana Hunspell ao
amin’ny rafitra na ny lisitry ny teny Moby Hyphenator II nosoratan’i Grady Ward, izay
ao amin’ny sehatra iombonana. Ny fisarahan-teny anglisy dia mampiasa ny lisitra Moby
sy ny lamina azo tamin’io lisitra io. Ny tsipelina poloney dia mampiasa ny rakibolana
Hunspell `pl_PL` napetraka eo amin’ny rafitra, fa tsy miaraka amin’ny WordCraft.
Toy izany koa ny rosiana, portogey, tseky, italiana, kroaty ary tiorka. Jereo
[docs/spelling-dictionaries.md](docs/spelling-dictionaries.md) ho an’ny fampidirana
azy. Ny fisarahan-teny poloney dia mampiasa ny lamina TeX nataon’i Hanna Kołodziejska,
Bogusław Jackowski sy Marek Ryćko (safidy MIT). Noforonina manokana ho an’ny WordCraft
ny soratra amin’ny rakitra santionany sy ny modely.

Marika ara-barotra an’ny ekipan’ny ArtCraft ny anarana, soratra famantarana sy logo ao amin’ny
[`docs/brand/`](docs/brand/), ka tsy saron’ity fahazoan-dalana ity. Araka ny
[`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt), azo ampiasaina tsy ovaina
izy ireo, ary ao anatin’ity tahiry ity sy WordCraft ihany. Tsy maintsy esorina amin’ny fork
sy amin’ny kinova novaina ireo marika ireo.

<p align="center">
  <a href="https://getartcraft.com/"><img alt="ArtCraft" src="docs/brand/artcraft-mark.svg" width="28"></a><br>
  <sub>Noforonin’ny ekipan’ny <a href="https://getartcraft.com/">ArtCraft</a> sy ny vondrom-piarahamonina.</sub>
</p>
