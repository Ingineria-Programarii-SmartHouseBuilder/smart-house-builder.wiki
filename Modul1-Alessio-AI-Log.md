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

### 🔹 [DATA] - [TITLU TASK, ex: Generare structură JSON]

**1. Context & Prompt:**
> "Aici introduci textul exact pe care l-ai trimis către AI"

**2. Răspuns AI:**
Aici pui răspunsul primit. Dacă este cod, folosește blocurile de mai jos:

```limbaj_programare
// Lipsește codul aici
// Exemplu: console.log("Hello World");
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** [✅ Ok / ⚠️ Greșit / ❌ Incomplet]
* **Opinie personală:** A fost util răspunsul? A înțeles contextul proiectului?
* **Corecții aplicate:** Ce ai modificat manual la răspunsul AI-ului pentru a-l integra în proiect?

---

sablon wiki pe git:

### 🔹 [DATA] - [TITLU TASK, ex: Generare structură JSON]

**1. Context & Prompt:**
> "Aici introduci textul exact pe care l-ai trimis către AI"

**2. Răspuns AI:**
Aici pui răspunsul primit. Dacă este cod, folosește blocurile de mai jos:

```limbaj_programare
// Lipsește codul aici
// Exemplu: console.log("Hello World");
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** [✅ Ok / ⚠️ Greșit / ❌ Incomplet]
* **Opinie personală:** A fost util răspunsul? A înțeles contextul proiectului?
* **Corecții aplicate:** Ce ai modificat manual la răspunsul AI-ului pentru a-l integra în proiect?

---

sablon wiki pe git:

### 🔹 [DATA] - [TITLU TASK, ex: Generare structură JSON]

**1. Context & Prompt:**
> "Aici introduci textul exact pe care l-ai trimis către AI"

**2. Răspuns AI:**
Aici pui răspunsul primit. Dacă este cod, folosește blocurile de mai jos:

```limbaj_programare
// Lipsește codul aici
// Exemplu: console.log("Hello World");
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** [✅ Ok / ⚠️ Greșit / ❌ Incomplet]
* **Opinie personală:** A fost util răspunsul? A înțeles contextul proiectului?
* **Corecții aplicate:** Ce ai modificat manual la răspunsul AI-ului pentru a-l integra în proiect?

---

sablon wiki pe git:

### 🔹 [DATA] - [TITLU TASK, ex: Generare structură JSON]

**1. Context & Prompt:**
> "Aici introduci textul exact pe care l-ai trimis către AI"

**2. Răspuns AI:**
Aici pui răspunsul primit. Dacă este cod, folosește blocurile de mai jos:

```limbaj_programare
// Lipsește codul aici
// Exemplu: console.log("Hello World");
```

**3. Evaluare & Recenzie:**
* **Acuratețe:** [✅ Ok / ⚠️ Greșit / ❌ Incomplet]
* **Opinie personală:** A fost util răspunsul? A înțeles contextul proiectului?
* **Corecții aplicate:** Ce ai modificat manual la răspunsul AI-ului pentru a-l integra în proiect?

---

### 🔹 [DATA] - [URMĂTORUL TASK]
(Repetă structura de mai sus pentru fiecare interacțiune nouă)