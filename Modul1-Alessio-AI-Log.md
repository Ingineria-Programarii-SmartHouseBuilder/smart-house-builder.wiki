# Documentație Interacțiune AI - Constantin Alessio
### **Modul:** 1
### **Rol:** UX + Backend

---

## Log Interacțiuni

### 🔹 [10 Mai 2026] - [Curățare text și extragere brand din XML folosind Regex]

**1. Context & Prompt:**
> "la foarte mult produse din xml in baza de date am pus sa se salveze brandul generic daca nu gaseste un brand, dar in descriere la unele gasim asa: producator: cu p mic sau dupa producator o formatare html cum pot sa rezolv asta"

**2. Răspuns AI:**
Pentru a rezolva problema caracterelor HTML invizibile (&nbsp;) și a diferențelor de litere mari/mici (case sensitivity), trebuie să curățăm descrierea folosind replaceAll și expresii regulate înainte de a face split. Iată abordarea recomandată:

```Java
private String extractBrand(StoreXmlItem item) {
    String title = (item.title != null) ? item.title.toUpperCase() : "";
    String description = (item.description != null) ? 
            item.description.replaceAll("&nbsp;", " ").replaceAll("<[^>]*>", " ").toUpperCase() : "";

    List<String> topBrands = Arrays.asList("HIKVISION", "DAHUA", "TP-LINK", "SONOFF");

    for (String brand : topBrands) {
        if (title.contains(brand)) return brand;
    }

    if (description.contains("PRODUCATOR:")) {
        try {
            String afterLabel = description.split("PRODUCATOR:")[1].trim();
            String found = afterLabel.split("[\\s,;:<>&]+")[0].trim();
            if (found.length() > 2) return found;
        } catch (Exception e) {
            // Ignorăm erorile de index out of bounds
        }
    }
    return "Generic";
}
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok
* **Opinie personală:** Raspunsul a fost foarte util. A identificat instant că problema venea de la codarea spatiilor în HTML  care dădea peste cap metoda .split().
* **Corecții aplicate:** Am adaptat lista topBrands pentru a include toate brandurile specifice magazinelor noastre si am integrat logica în structura mea DTO existenta.

---

### 🔹 [10 Mai 2026] - [Implementare Negative Keywords pentru filtrarea feed-ului]

**1. Context & Prompt:**
> "vreau sa sortez mai in detaliu, am gasit ceva produse ce nu se potrivesc nicaieri precum o tastatura de alarma ajuta ma sa fac asta"

**2. Răspuns AI:**
Trebuie implementat un filtru de "gunoi" (Negative Keywords) chiar la începutul metodei de validare. Dacă un produs conține oricare dintre aceste cuvinte de excludere, metoda va returna false imediat, oprind produsul să ajungă în baza de date.

```Java
private boolean isSmartHomeDevice(StoreXmlItem item) {
    String title = item.title != null ? item.title.toLowerCase() : "";

    // 1. FILTRUL DE GUNOI: Oprește accesoriile de montaj să intre în baza de date
    String[] junkKeywords = {
            "cablu", "mufa", "conector", "doza", "suport", "colier", "surub", 
            "burghiu", "rack", "cleste", "banda", "tastatura"
    };

    for (String junk : junkKeywords) {
        if (title.contains(junk)) {
            return false; // Respinge produsul instant
        }
    }

    // 2. Verificăm cuvintele cheie valide
    String content = title + " " + (item.description != null ? item.description.toLowerCase() : "");
    return content.contains("camera") || content.contains("smart") || content.contains("senzor");
}
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok 
* **Opinie personală:**  Da a fost util, AI-ul a inteles exact nevoia de a filtra datele înainte de parsarea pentru a proteja baza de date
* **Corecții aplicate:** Am preluat ideea de array de excluderi si am extins manual lista de cuvinte
---

### 🔹 [10 Mai 2026] - [Gestionarea erorilor DataIntegrityViolation la import]

**1. Context & Prompt:**
> "cand dau import in postman primesc in terminal o reoare asa:DataIntegrityViolationException si nu se salveaza niciun produs"

**2. Răspuns AI:**
Eroarea apare deoarece tabela ta devices are o constrângere de tip Foreign Key către tabela categories. Dacă parserul returnează null pentru categoria unui produs, baza de date respinge întreaga tranzacție pentru a preveni "datele orfane". Soluția profesionistă este să implementăm o "plasă de siguranță" (fallback) în DeviceImportService, înainte de apelul .save().

```Java
// Exemplu de plasă de siguranță implementată în Service
Integer categoryId = dto.getCategoryId();

// Dacă parserul nu a reușit să ghicească categoria, forțăm ID-ul 1 (sau dăm skip)
if (categoryId == null || categoryId <= 0) {
    categoryId = 1; // Fallback către categoria default (ex: "Altele" sau "Camere")
}

// Căutăm categoria reală în baza de date folosind repository-ul
Category category = categoryRepository.findById(categoryId)
        .orElseGet(() -> categoryRepository.findById(1).orElse(null));

device.setCategory(category);
deviceRepository.save(device);
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** ✅ Ok 
* **Opinie personală:** Raspunsul a fost util si am reusit sa rezolv eroarea.
* **Corecții aplicate:** Nicio corectie

---

### 🔹 [25 mai 2026] - [Structură pentru extragerea specificațiilor în JSON]

**1. Context & Prompt:**
> pe langa parserele pe care le-am facut am de facut si pentru coloana specificatii sa scoata din xml si sa populeze baza de date, trebuie sa fie json si trebuie pentru fiecare categorie imi parte imi poti da o structura exemplu ca si idee?

**2. Răspuns AI:**
Pentru specifications, cel mai bine este să nu pui toată logica direct în fiecare parser, ci să faci o clasă separată care construiește JSON-ul în funcție de categorie.

Fluxul ar trebui să fie:
Parser XML
    -> extrage title, description, categoryId
    -> apelează SpecificationMapper
    -> pune rezultatul în DeviceImportDto
    -> DeviceImportService salvează în devices.specifications

În parser ar trebui să ai doar ceva de genul:

```Java
dto.setSpecifications(
        SpecificationMapper.buildSpecifications(
                categoryId,
                xmlItem.title,
                xmlItem.description
        )
);
```
Iar SpecificationMapper poate decide după categoryId:

```Java
public class SpecificationMapper {

    public static Map<String, Object> buildSpecifications(Integer categoryId, String title, String description) {
        if (categoryId == null) {
            return null;
        }

        String text = normalize(title + " " + description);

        return switch (categoryId) {
            case 13 -> buildBulbSpecifications(text);
            case 7 -> buildPlugSpecifications(text);
            case 8 -> buildSensorSpecifications(text);
            case 5 -> buildHubSpecifications(text);
            default -> null;
        };
    }
}
```
Pentru becuri, JSON-ul poate fi:
```JSON
{
  "power_w": "-",
  "brightness_lumens": "-",
  "color_temperature_k": "-",
  "socket_type": "-",
  "is_rgb": "-",
  "length_m": "-"
}
```
Pentru prize:
```JSON
{
  "max_current_a": "-",
  "max_power_w": "-",
  "has_energy_monitoring": "-",
  "number_of_sockets": "-"
}
```
Pentru senzori:
```JSON
{
  "sensor_target": "-",
  "battery_type": "-",
  "operating_temperature_c": "-",
  "detection_range_m": "-"
}
```
Pentru hub-uri
```JSON
{
  "max_supported_devices": "-",
  "has_ethernet_port": "-",
  "built_in_siren": "-"
}
```
Unde găsești valori clare în titlu sau descriere, le completezi. Unde nu găsești, lași "-".

**3. Evaluare & Recenzie:**
* **Acuratețe:** [✅ Ok ]
* **Opinie personală:** Răspunsul a fost util pentru că mi-a dat o structură clară: parserul citește XML-ul, iar SpecificationMapper construiește JSON-ul.
* **Corecții aplicate:** Am adaptat ulterior structura, împărțind mapperul în extractoare separate pe categorii și adăugând sourceStore, deoarece magazinele aveau formate diferite.

---

### 🔹 [26 mai 2026] - [Refactorizare SpecificationMapper în extractoare separate]

**1. Context & Prompt:**
> specificationMpper ul devide mult prea mare iar xml urile difera dde la un site la altul, vreau sa ma ajuti sa impartim in mai multe clase ca asa sa putem lucra mai multi 

**2. Răspuns AI:**
Da, acum are sens să nu mai țineți totul într-un SpecificationMapper uriaș. Cel mai bun mod este să îl spargeți în clase separate pe categorii.

SpecificationMapper ar trebui să rămână doar ca router:

```Java
public class SpecificationMapper {

    public static Map<String, Object> buildSpecifications(
            Integer categoryId,
            String title,
            String description,
            String sourceStore
    ) {
        if (categoryId == null) {
            return null;
        }

        return switch (categoryId) {
            case 2 -> ExtensionCordSpecificationExtractor.extract(title, description, sourceStore);
            case 5 -> HubSpecificationExtractor.extract(title, description, sourceStore);
            case 7 -> PlugSpecificationExtractor.extract(title, description, sourceStore);
            case 8 -> SensorSpecificationExtractor.extract(title, description, sourceStore);
            case 13 -> BulbSpecificationExtractor.extract(title, description, sourceStore);
            default -> GenericSpecificationExtractor.empty();
        };
    }
}
```

Structura recomandată:

service/parser/specifications
    SpecificationMapper.java
    SpecificationUtils.java
    BulbSpecificationExtractor.java
    PlugSpecificationExtractor.java
    SensorSpecificationExtractor.java
    HubSpecificationExtractor.java
    ExtensionCordSpecificationExtractor.java
    CameraSpecificationExtractor.java
    MonitorSpecificationExtractor.java
    RouterSpecificationExtractor.java

Fiecare extractor are o metodă statică:

```Java
public static Map<String, Object> extract(String title, String description, String sourceStore) {
    String text = SpecificationUtils.normalize(title + " " + description);

    Map<String, Object> specs = SpecificationUtils.base(
            "camp_1",
            "camp_2",
            "camp_3"
    );

    return specs;
}
```
Iar metodele comune, cum ar fi normalize, containsAny, base, putIfFound, trebuie puse în SpecificationUtils, ca să nu fie duplicate.

**3. Evaluare & Recenzie:**
* **Acuratețe:** [✅ Ok ]
* **Opinie personală:** A fost util pentru organizarea codului și pentru împărțirea muncii între colegi.
* **Corecții aplicate:** Am creat package-ul service/parser/specifications și am început să mut logica în extractoare separate. Au apărut probleme de package între specification și specifications, pe care le-am corectat manual.

---


### 🔹 [26 mai 2026] - [Filtrare produse greșite din categoria monitoare]

**1. Context & Prompt:**
> vreau de la vonmag categoria 6 să scot produsele ce nu sunt monitoare ceea ce am facut pana acum nu extrage foarte bine din xml

**2. Răspuns AI:**
Produsele acestea nu par să fie „monitoare smart” în sensul categoriei voastre 6. Sunt în mare parte videointerfoane, posturi interioare/exterioare, kituri videointerfon și panouri de apel. Eu le-aș scoate complet din import, nu le-aș muta în altă categorie existentă, pentru că nu aveți categorie pentru videointerfoane.

În VonMagParser, în metoda:

```Java
private boolean isVonMagAccessoryOrJunk(StoreXmlItem item)
```
adaugi la început:

```Java
/*
 * VonMag: eliminam videointerfoanele / interfoanele / posturile de apel.
 * Acestea nu sunt monitoare smart in sensul categoriei 6.
 */
if (containsAny(title,
        "videointerfon",
        "video interfon",
        "interfon",
        "post videointerfon",
        "post interior videointerfon",
        "post exterior videointerfon",
        "post de interior video",
        "post de exterior videointerfon",
        "post de apel video",
        "panou de apel video",
        "panoul de apel video",
        "panou exterior videointerfon",
        "panou interior suplimentar",
        "modul statie usa video interfon",
        "kit videointerfon",
        "kit video-interfon",
        "kit videointerfon ip",
        "kit video interfon",
        "set videointerfon",
        "hk set videointerfon",
        "hk monitor videointerfon",
        "monitor videointerfon"
)) {
    return true;
}
```
După reimport, verifici cu:

```SQL
SELECT id, name, category_id
FROM devices
WHERE LOWER(name) LIKE '%videointerfon%'
   OR LOWER(name) LIKE '%interfon%'
   OR LOWER(name) LIKE '%post interior%'
   OR LOWER(name) LIKE '%post exterior%'
   OR LOWER(name) LIKE '%panou de apel%';
```
**3. Evaluare & Recenzie:**
* **Acuratețe:** [✅ Ok ]
* **Opinie personală:** Răspunsul a fost util pentru că mi-a arătat că problema trebuie rezolvată în parserul specific magazinului, nu în CategoryMapper.
* **Corecții aplicate:** Am adaptat lista de cuvinte-cheie și pentru alte feed-uri, cum ar fi Rovision și CaseSmart, unde apăreau produse similare.

---

