# Sprint 1

## Model
JetBrains AI Assistant

## Prompt 
Ajuta-ma sa implementez aceste clase 
(screenshot din diagrama C4 cu clasele de implementat)

## Asteptari
Din moment ce ValidationResult avea deja  o implementare, ma asteptam ca AI assistantul sa inteleaga din context ca este nevoie de celelalte 4 clase. Am vrut sa testez capacitatea Assistantului de a intelege din context (restul proiectului) nevoile la care ma refer prin promptul dat, deoarece a fost prima data cand am folosit JetBrains AI, asa ca am fost cat mai sec in mod intentionat. Ma asteptam sa nu intelaga exact care sunt nevoile mele, doar din diagrama UML, adica sa nu isi  dea seama exact ce ar trebui sa faca metodele si fie sa halucineze, fie sa imi puna intrebari aditionale pentru a stii la ce implementare ma asteptam.

## Raspuns

Sigur — ai deja , ValidationResult, SetupBuild și un mock al engine-ului, deci îți lipsește în principal logica reală a regulilor. IValidationRule

Din diagramă reiese că ai nevoie de:
* IValidationRule
* EcosystemMatchRule
* HubRequirementRule
* CompatibilityEngine

Mai jos îți las o implementare simplă și curată, compatibilă cu ce ai deja.

1. IValidationRule
Dacă fișierul tău e exact ca mai jos, e ok:

```
package gr.A4.SmartHouseBuilder.engine;


import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;


public interface IValidationRule {
   ValidationResult validate(SetupBuild build);
}

```

2. EcosystemMatchRule

Această regulă verifică dacă toate device-urile au același ecosistem ca cel țintă din SetupBuild.
package gr.A4.SmartHouseBuilder.engine;

```
import gr.A4.SmartHouseBuilder.model.PlacedDevice;
import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;


public class EcosystemMatchRule implements IValidationRule {


   @Override
   public ValidationResult validate(SetupBuild build) {
       if (build == null) {
           return new ValidationResult(false, "ERROR", "SetupBuild este null.");
       }


       if (build.getTargetEcosystem() == null || build.getTargetEcosystem().isBlank()) {
           return new ValidationResult(false, "ERROR", "Ecosistemul țintă lipsește.");
       }


       if (build.getDevices() == null || build.getDevices().isEmpty()) {
           return new ValidationResult(true, "INFO", "Nu există device-uri de verificat.");
       }


       String target = build.getTargetEcosystem().trim();


       for (PlacedDevice placedDevice : build.getDevices()) {
           if (placedDevice == null || placedDevice.getDevice() == null) {
               return new ValidationResult(false, "ERROR", "Există un device invalid în listă.");
           }


           String ecosystem = placedDevice.getDevice().getEcosystem();
           if (ecosystem == null || !target.equalsIgnoreCase(ecosystem.trim())) {
               String deviceName = placedDevice.getDevice().getName() != null
                       ? placedDevice.getDevice().getName()
                       : "necunoscut";


               return new ValidationResult(
                       false,
                       "ERROR",
                       "Device-ul '" + deviceName + "' nu este compatibil cu ecosistemul țintă '" + target + "'."
               );
           }
       }


       return new ValidationResult(true, "INFO", "Toate device-urile sunt compatibile cu ecosistemul țintă.");
   }
}

```

3. HubRequirementRule

Această regulă verifică dacă, atunci când ai device-uri care cer hub / bridge / gateway, există și un hub în setup.
Cum în model nu ai un câmp explicit pentru „hub”, o variantă practică este să consideri că un device de tip SMART_HUB sau cu nume care conține „hub” este hub-ul.

```
package gr.A4.SmartHouseBuilder.engine;


import gr.A4.SmartHouseBuilder.model.PlacedDevice;
import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;


public class HubRequirementRule implements IValidationRule {


   @Override
   public ValidationResult validate(SetupBuild build) {
       if (build == null) {
           return new ValidationResult(false, "ERROR", "SetupBuild este null.");
       }


       if (build.getDevices() == null || build.getDevices().isEmpty()) {
           return new ValidationResult(true, "INFO", "Nu există device-uri de verificat.");
       }


       boolean hasHub = false;
       boolean requiresHub = false;


       for (PlacedDevice placedDevice : build.getDevices()) {
           if (placedDevice == null || placedDevice.getDevice() == null) {
               continue;
           }


           String name = placedDevice.getDevice().getName();
           String deviceType = placedDevice.getDevice().getDeviceType();


           if ((name != null && name.toLowerCase().contains("hub")) ||
               (deviceType != null && deviceType.toLowerCase().contains("hub"))) {
               hasHub = true;
           }


           // Heuristică simplă: anumite device-uri pot avea nevoie de hub
           String protocol = placedDevice.getDevice().getProtocol();
           if (protocol != null) {
               String normalized = protocol.toLowerCase();
               if (normalized.contains("zigbee") || normalized.contains("zwave") || normalized.contains("z-wave")) {
                   requiresHub = true;
               }
           }
       }


       if (requiresHub && !hasHub) {
           return new ValidationResult(false, "ERROR", "Există device-uri care necesită hub, dar nu a fost găsit niciun hub în setup.");
       }


       return new ValidationResult(true, "INFO", "Cerința de hub este îndeplinită.");
   }
}
```

4) CompatibilityEngine

Aici engine-ul rulează toate regulile și returnează lista de rezultate.
package gr.A4.SmartHouseBuilder.engine;

```
import gr.A4.SmartHouseBuilder.model.SetupBuild;
import gr.A4.SmartHouseBuilder.model.ValidationResult;
import org.springframework.stereotype.Component;


import java.util.ArrayList;
import java.util.List;


@Component
public class CompatibilityEngine {


   private final List<IValidationRule> rules = List.of(
           new EcosystemMatchRule(),
           new HubRequirementRule()
   );


   public List<ValidationResult> runAllChecks(SetupBuild build) {
       List<ValidationResult> results = new ArrayList<>();


       for (IValidationRule rule : rules) {
           results.add(rule.validate(build));
       }


       return results;
   }
}
```

# Sprint 2

## Model
Claude Code (in IntelliJ)

## Prompt
In partea de frontend, unde si cum pot integra serviciile din bakcend?

## Asteptari
Am vrut sa aflu cum pot integra serviciile realizate in backend in partea de frontend (nu stiam cum sa apelez API endpoint-urile potrivite in ReactRouter)

## Raspuns

Pentru a integra serviciile din backend în frontend, ai mai multe opțiuni:

1. **Axios sau Fetch API** (Recomandat)
Creează un folder pentru servicii în frontend:
``` 
src/
  services/
    api.js           # configurare axios
    layoutService.js # apeluri pentru layout
    deviceService.js # apeluri pentru device
```

Exemplu cu Axios:
``` javascript
// src/services/api.js
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8080/api',
  headers: {
    'Content-Type': 'application/json'
  }
});

export default api;

// src/services/layoutService.js
import api from './api';

export const layoutService = {
  getAllLayouts: () => api.get('/layouts'),
  getLayoutById: (id) => api.get(`/layouts/${id}`),
  saveLayout: (layout) => api.post('/layouts', layout),
  updateLayout: (id, layout) => api.put(`/layouts/${id}`, layout),
  deleteLayout: (id) => api.delete(`/layouts/${id}`)
};
```

2. Folosire în componente:
``` javascript
import { layoutService } from './services/layoutService';
import { useState, useEffect } from 'react';

function LayoutComponent() {
  const [layouts, setLayouts] = useState([]);

  useEffect(() => {
    layoutService.getAllLayouts()
      .then(response => setLayouts(response.data))
      .catch(error => console.error(error));
  }, []);

  return (/* JSX */);
}
```

Vrei să văd structura exactă a frontend-ului tău ca să-ți arăt unde anume să integrezi serviciile?


## Prompt (continuare de la cel anterior)
Da, te rog.

## Asteptari
Sa implementeze complet integrare partii de Backend cu cea de Frontend

## Raspuns

Perfect! Văd structura frontend-ului. Iată cum să integrezi serviciile din backend:
## Structura recomandată:
``` 
echipa2/src/
  ├── services/
  │   ├── api.ts              # configurare axios
  │   ├── layoutService.ts    # endpoints pentru layout
  │   └── deviceService.ts    # endpoints pentru device (dacă există)
  ├── types/
  │   └── index.ts            # TypeScript types
  └── (restul structurii tale)
```

Implementare:

1. Instalează axios:
``` bash
npm install axios
```

2. Creează fișierele de servicii:
echipa2/src/services/api.ts:
``` typescript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8080/api',
  headers: {
    'Content-Type': 'application/json'
  }
});

export default api;
```

echipa2/src/services/layoutService.ts:
``` typescript
import api from './api';

export interface Layout {
  id?: number;
  name: string;
  gridData: string; // JSON stringified
  devices: any[];
  walls: any[];
}

export const layoutService = {
  getAllLayouts: () => api.get<Layout[]>('/layouts'),
  
  getLayoutById: (id: number) => api.get<Layout>(`/layouts/${id}`),
  
  saveLayout: (layout: Omit<Layout, 'id'>) => api.post<Layout>('/layouts', layout),
  
  updateLayout: (id: number, layout: Layout) => api.put<Layout>(`/layouts/${id}`, layout),
  
  deleteLayout: (id: number) => api.delete(`/layouts/${id}`)
};
```

3. În App.tsx, integrezi astfel:
``` typescript
import { layoutService, Layout } from './services/layoutService';

// În componenta App, adaugă state pentru layouts:
const [layouts, setLayouts] = useState<Layout[]>([]);
const [currentLayoutId, setCurrentLayoutId] = useState<number | null>(null);

// Funcție pentru salvare:
const handleSave = async () => {
  try {
    const layoutData = {
      name: 'My Layout',
      gridData: JSON.stringify({ lines, placedIcons }),
      devices: placedIcons,
      walls: lines
    };
    
    const response = await layoutService.saveLayout(layoutData);
    console.log('Layout saved:', response.data);
    alert('Layout saved successfully!');
  } catch (error) {
    console.error('Error saving layout:', error);
    alert('Failed to save layout');
  }
};

// Conectează butonul Save:
<button 
  onClick={handleSave}
  className={`...`}
>
  <span className="opacity-60"></span> Save
</button>
```

Vrei să implementez aceste fișiere complet pentru tine?

## Prompt
Da te rog

## Asteptari
Sa implementeze complet integrarea partii de Backend cu cea de Frontend

## Raspuns

Perfect! Am integrat serviciile din backend în frontend. Iată ce am implementat:
Structura creată:
``` 
echipa2/src/
  ├── services/
  │   ├── api.ts              ✅ Configurare axios cu baseURL
  │   └── layoutService.ts    ✅ Toate endpoint-urile pentru layouts
  └── types/
      └── index.ts            ✅ TypeScript types pentru Layout, Device, Line
```

Funcționalități adăugate în App.tsx:
* handleSaveLayout() - Salvează layout-ul curent sau îl actualizează dacă există deja
* handleLoadLayout(layoutId) - Încarcă un layout salvat din backend
* handleDeleteLayout(layoutId) - Șterge un layout
* loadAllLayouts() - Încarcă toate layouts-urile salvate

Cum să folosești:
Salvare layout:
Click pe butonul "Save" (devine "Update" după prima salvare)
Layout-ul se trimite la http://localhost:8080/api/layouts
Încărcare layout:
Poți apela handleLoadLayout(layoutId) dintr-o listă de layouts salvate
⚠️ Important:
Asigură-te că backend-ul rulează pe http://localhost:8080 înainte să salvezi!
Dacă vrei să adaug și o interfață pentru a vedea și încărca layouts-urile salvate (o listă cu butoane Load/Delete), spune-mi!

# Sprint 3
Nu am folosit AI pe parcursul acestui sprint