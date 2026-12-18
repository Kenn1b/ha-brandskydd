<img src="https://raw.githubusercontent.com/Kenn1b/kenn1b/main/assets/logo.svg" width="72" align="right" alt="Kenn1b">

# 🔥 Brandskydd för Home Assistant

En blueprint som **bryter strömmen till valda uttag när en röksensor larmar**. Med alla tända ljus i december är det skönt att veta att torktumlaren, diskmaskinen och laddarna slås av om något händer.

[![Importera blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FKenn1b%2Fha-brandskydd%2Fblob%2Fmain%2Fblueprints%2Fbrandskydd.yaml)

> ⚠️ **Det här är ett komplement, aldrig en ersättning för riktiga brandvarnare.** Lägg aldrig till uttag som inte får tappa strömmen, som NAS, router, kyl/frys eller medicinsk utrustning.

## Så fungerar det

1. **En röksensor larmar.** Du får en notis med knappen **Falsklarm – kvittera**. På Android går den genom larmkanalen och på iPhone som en kritisk notis, så den hörs även när telefonen är på ljudlös.
2. **Nedräkning, 1 minut som standard.** Du kvitterar i notisen eller på dashboarden om det var vid spisen det osade.
3. **Ingen kvitterade och det larmar fortfarande:** uttagens läge sparas och strömmen bryts. Du får en notis om vilka uttag som stängdes av.
4. **Strömmen hålls bruten.** Om något annat försöker slå på ett uttag, t.ex. en elprisautomation, stängs det av direkt igen.
5. **Återställning.** Ett tryck på dashboarden ger uttagen tillbaka exakt det läge de hade före larmet. Det som var av förblir av.

Den kan också ignorera larm under ett automatiskt **månadstest** av brandvarnarna, till exempel första söndagen i månaden kl. 15.

## Krav

- Röksensorer i Home Assistant (en `binary_sensor` som blir `on` vid rök), t.ex. via Zigbee.
- Smarta uttag (`switch`) på det som ska stängas av.
- Home Assistant-appen på telefonen.
- Home Assistant 2024.10 eller senare.

## Installation

1. **Skapa två hjälpare** enligt [`input_boolean.yaml`](input_boolean.yaml): *Brandskydd väntar på kvittens* och *Brandskydd ström bruten*. Det går antingen i gränssnittet under **Inställningar** → **Enheter & tjänster** → **Hjälpare** → **Skapa hjälpare** → **Växel**, eller i `configuration.yaml`.
2. **Importera blueprinten** med knappen ovan, eller under **Inställningar** → **Automationer och scener** → **Blueprints** → **Importera blueprint** med adressen
   `https://github.com/Kenn1b/ha-brandskydd/blob/main/blueprints/brandskydd.yaml`
3. **Skapa en automation från blueprinten** och välj röksensorer, uttag, telefon och de två hjälparna.
4. **Lägg till dashboardkortet** från [`dashboard-kort.yaml`](dashboard-kort.yaml) som ett manuellt kort. Raderna syns bara när något händer.

## Inställningar

| Inställning | Beskrivning |
|-------------|-------------|
| Röksensorer | En eller flera röksensorer |
| Uttag att bryta | De uttag som ska stängas av vid brand |
| Telefon för notiser | Telefonen som får larmet |
| Hjälpare | De två växlarna från steg 1 |
| Tid att kvittera | 0,5–10 minuter, standard 1 minut |
| Ignorera månadstest | Ignorera larm första söndagen i månaden mellan två tider (standard 14:59–15:10) |

## Testa

Du kan prova utan rök. Öppna **Verktyg** (hette *Utvecklarverktyg* före 2026.8) → **Tillstånd**, välj din röksensor och sätt tillståndet till `on` (det skrivs bara över tills sensorn rapporterar igen).

- Kvittera i notisen: inget stängs av.
- Låt bli att kvittera: uttagen stängs av och raden "Strömmen bruten" syns på dashboarden.
- Tryck på raden: uttagen återställs.

## Bra att veta

- Läget före larmet sparas i en tillfällig scen (`scene.brandskydd_fore_larm`). Startas Home Assistant om medan strömmen är bruten går läget förlorat. Då får du en notis vid återställningen om att slå på uttagen manuellt.
- Har du automationer som slår på uttagen, t.ex. vid närvaro, kan du lägga till villkoret att `input_boolean.brandskydd_strom_bruten` ska vara `off`. Blueprinten stänger ändå av dem igen, men så slipper de blinka till.
