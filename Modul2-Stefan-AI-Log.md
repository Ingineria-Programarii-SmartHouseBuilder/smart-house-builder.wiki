## Corectare elemente vizuale & adaugare feature-uri

### Rol: Frontend, scrum
***
1. [Gemini] Prompt: Dupa ce obiectul este plasat, atunci cand este tras nu urmareste mouse-ul corect si nu apare interfata de validare cu rosu.

* Response:
Trebuie să actualizăm logica generală de coliziune ca să „ignore” obiectul pe care tocmai îl tragem, altfel acesta se va bloca singur pe loc. Apoi, adăugăm un handler de mousedown direct pe iconițele din interfață și îi trimitem lui GridCanvas validarea.

Modifică funcția checkUniversalCollision (adaugă parametrul ignoreId):

`TypeScript`
`const checkUniversalCollision = (col: number, row: number, ignoreId?: string) => {`
  `// 1. Verifică Iconițe (Punct fix)`
  `const hitIcon = placedIcons.some(icon => icon.id !== ignoreId && icon.col === col && icon.row === row);`
  `if (hitIcon) return true;`

  `// 2. Verifică Mobilă (Zonă dreptunghiulară)`
  `const hitFurniture = placedFurniture.some(f => {`
    `if (f.id === ignoreId) return false;`
    `const halfW = f.widthCols / 2;`
    `const halfH = f.heightCols / 2;`
    `return (`
      `col >= f.centerCol - halfW &&`
      `col <= f.centerCol + halfW &&`
      `row >= f.centerRow - halfH &&`
      `row <= f.centerRow + halfH`
    `);`
  `});`
  `if (hitFurniture) return true;`

  `// 3. Verifică Ziduri / Geamuri / Uși (Linii)`
  `const hitWall = lines.some(line => {`
    `if (line.id === ignoreId) return false;`
    `const isVertical = line.start.col === line.end.col;`
    `const isHorizontal = line.start.row === line.end.row;`

    `if (isVertical && col === line.start.col) {`
      `const minRow = Math.min(line.start.row, line.end.row);`
      `const maxRow = Math.max(line.start.row, line.end.row);`
      `return row >= minRow && row <= maxRow;`
    `}`
    `if (isHorizontal && row === line.start.row) {`
      `const minCol = Math.min(line.start.col, line.end.col);`
      `const maxCol = Math.max(line.start.col, line.end.col);`
      `return col >= minCol && col <= maxCol;`
    `}`
    `return false;`
  `});`
  `if (hitWall) return true;`

  `return false;`
`};`
Adaugă prop-ul către GridCanvas:
Caută GridCanvas în block-ul de redare și pasează referința:

TypeScript
<GridCanvas
  isDarkMode={isDarkMode}
  // ... restul props-urilor deja existente
  checkCollision={checkUniversalCollision} 
/>

* Acuratete: ❌ incorect
* Opinie personala: nu a fost de ajutor, nu a reparat problema, nici dupa mai multe follow-up uri similare nu a reusit sa dea cod folositor, a fost mai mult pierdere de timp.

***
2. [Gemini] Prompt: Dupa merge este stricat design-ul paginii, cum pot sa repar asta?

 * Response:
`Din screenshot-ul tău cu interfața, pare că layout-ul de tip Grid sau Flex nu se aplică, iar elementele curg natural unul peste altul.

 Verificări esențiale:

 Bootstrap: În erorile tale anterioare, main.jsx căuta Bootstrap. Verifică dacă în main.jsx (sau main.tsx) ai aceste rânduri la început:

 import 'bootstrap/dist/css/bootstrap.min.css';
 import 'bootstrap/dist/js/bootstrap.bundle.min.js';
 Conflicte de stiluri: Văd că aveai un folder echipa2 și unul Frontend. Dacă ambele au fișiere de CSS globale (ex: index.css sau App.css), e posibil ca stilurile vechi să le suprascrie pe cele noi.`

* Acuratete: ⚠️ partial gresit
* Opinie personala: nu au fost suficiente si a trebuit revenit cu follow up pentru a diagnostica eroarea, a fost destul de mult timp pierdut si a trebuit sa schimb pe Claude ca sa rezolv problema

***

3. [claude] Ce conflicte sunt cu bootstrap, rezolva problemele de aliniere a textului si conflictul styling-ului

Raspuns:
Linia 126–133 — theme obiect eliminat complet
Original: variabile cu clase Tailwind (bg-[#2F2F41], text-white, hover:bg-[#4A4A60] etc.)
Nou: obiect colors cu valori CSS pure ('#2F2F41', '#ffffff' etc.) folosite în style={{}}

Linia 402 — <main> tag
Original: className="flex-1 flex flex-col px-8 py-4 max-w-[1700px] mx-auto w-full gap-6 pb-40"
Nou: style={{ display:'flex', flexDirection:'column', flex:1, padding:'16px 32px', ... }}

Linia 405 — div header row
Original: className="flex flex-col xl:flex-row justify-between items-center gap-6"
Nou: style={{ display:'flex', flexWrap:'wrap', alignItems:'center', justifyContent:'space-between', gap:'16px' }}

Linia 406–408 — buton Back to Wizard
Original: className={\px-10 py-3 rounded-full font-semibold text-sm shadow-sm transition-colors ${theme.btnSecondary} ${theme.textMain}`}**Nou:**style={{ padding:'10px 32px', borderRadius:'999px', border:'none', background: colors.btnSecondary, ... }}`

Linia 411–412 — div stats panel
Original: className={\grid grid-cols-3 items-center px-6 py-4 rounded-3xl shadow-sm ... w-full max-w-2xl ${theme.panel}`}**Nou:**style={{ display:'grid', gridTemplateColumns:'1fr 1fr 1fr', padding:'16px 24px', borderRadius:'24px', ... }}`

Linia 414, 422 — <div> text DEVICES / PROTOCOLS
Original: className={\text-[11px] font-bold mb-1 ${theme.textMuted}`}**Nou:**style={{ fontSize:'11px', fontWeight:700, color: colors.textMuted, marginBottom:'4px', letterSpacing:'0.05em' }}`


* Acuratete: ✅ corect
* Opinie personala: modificarile propuse pentru cod au functionat, a rezolvat conflictele din bootstrap si au 
