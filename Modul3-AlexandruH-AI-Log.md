Task: Front end pentru pagina personala a utilizatorului, cu sidebar, light-dark mode.


Prompt: Vreau sa fac un proiect React care sa aiba ca rezultat o pagina web care sa semenme cu cea din poza. proiectul este mai mare iar eu trebuie sa ma ocup de pagina personala de pe site. Am facut un proiec tin VS code cu numele react 1 si e de tip react. asa vreau sa arate pagina pentru inceput




AI: mi-a dat doua fisiere Mysetups JSSX si CSS pe care sa le pun in folderul src.
Avantaje: A fost rapid si a generat o baza a paginii.
Dezavantaje: Font-ul era stricat, si culorile nu erau aceleasi ca in design

Prompt: site-ul o sa aiba varianta de light mode si dark mode. vreau sa ai astea in doua "clase", sa le pot modifica mai incolo daca e nevoie. atesaz o poza dupa care vreau sa fie dark mode ul. vreau si ca butonul de tranzitie din dreapta sus sa fie sa treaca de al light la dark si invers


AI: mi-a dat un fisier zip pe care l-am dezarhivat in proiectul meu.

// au fost probleme cu butonul, trecerea dintre light si dark

Prompt:super. merge. 
acum vreau sa facem si sectiunea de lista de dorinte.
sa pot trece de la o pagina la alta si sa retina selectia de dark/light


AI: am primit tot un fisier zip(App.JS, Mysetups.JSX, Wishlist.JSX, wishList.CSS) pe care l-am dezarhivar in SRC.



Prompt: ultimele doua pagini sunt



//pozele au fost facute de cei de la UX cu design-ul paginii de profil. Au iesit chiar bine

AI: Creez ambele pagini deodată — Activity și Account Settings.
Acum actualizez App.js să includă toate cele 4 pagini:
Acum trebuie să actualizezi și sidebar-ul din MySetups.jsx și Wishlist.jsx ca să funcționeze navigarea spre toate cele 4 pagini. Înlocuiește secțiunea sidebar-nav din ambele fișiere cu:
Îți dau 7 fișiere. Pune-le toate în src/:
Prompt: vad ca nu mai merge butonul de create new setup din stanga din side bar. si cand fac un nou setup nu creste setup counterul

AI: Ambele probleme sunt în Sidebar.jsx — butonul nu are acces la funcția de deschidere a modalului, și contorul e hardcodat.
Reading Sidebar.jsx
Ambele fix-uri sunt simple: mut setupCount și onOpenModal în App.js și le trimit ca props la Sidebar. (...)


Am avut un task in care a trebuit sa imbunatatesc cateva butoane penttru ca textul din interior nu era lizibil. Am dat un prompt ca "am nevoie sa schimb fontul butoanelor de la Sort pentru ca nu se vede textul din interior. micsoreaza fontul cu 10 px si lateste butoanele cat sa dea stretch pe toata zona albastra."
Mi-a dat cod codul modificat pentru butoane doar ca trebuit sa modific manuat de cateva ori niste procente si numarul de pixeli ca sa iasa incadrarea potrivita cu tot cu simpolurile de langa text