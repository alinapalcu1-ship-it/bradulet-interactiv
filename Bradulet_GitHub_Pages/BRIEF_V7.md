# Brăduleț – V7 Premium Adaptive Edition

## Obiectiv
O singură aplicație, cu aspect și logică de afișare distincte pentru telefon/tabletă, calculator și tablă interactivă. Se păstrează cele opt activități, personajele și decorurile originale, numerația 1–5, instrucțiunile ElevenLabs și muzica V5 cu o singură pistă.

## Reguli de proiectare
- Telefon vertical: scenă pe întreaga suprafață disponibilă a browserului, fără letterbox de format 16:9. Meniu de 4 x 2, layout nativ cu zone separate pentru cerințe, obiecte, navigare. Poezia fără titlu, subtitrări sau instrucțiuni vizibile; controale compacte, numele autorului discret. Culorile identificate prin obiecte, nu prin citire. Feedback vocal, textul de feedback rămâne accesibil cititorului de ecran.
- Telefon orizontal: folosirea lățimii pentru personaje și răspunsuri, meniu într-un rând, atelier cu brad și comenzi alăturate.
- Tabletă verticală: layout de telefon cu ținte și margini mai generoase.
- Calculator: scenă cinematografică logică 1366 x 768, încadrată integral în viewport, fără tăiere laterală. Nu se modifică asseturile.
- Tablă interactivă: profil distinct pentru ecranul orizontal, mărirea butoanelor și distanțelor, reducerea textelor redundante; alegere manuală deoarece browserul nu poate identifica sigur toate tablele Samsung. Scalarea se raportează la viewport, nu la rezoluția fizică declarată de hardware.
- Ninsoare: fulgi mai mari, variații de dimensiune și opacitate, câteva siluete de fulgi cu șase brațe; număr redus pe telefon. Se respectă modul Calm și reduced motion.
- Audio: se păstrează playerul unic V5 cu fade-out înainte de schimbarea sursei, fade-in ulterior și ducking. Nu se adaugă nicio melodie sau replică.
- Modurile se aleg din Colțul profesorului → Interfață: Automat / Telefon-tabletă / Calculator / Tablă interactivă. Setarea persistă local.

## Instalare
1. Dezarhivează pachetul V7. Copiază index.html, sw.js și folderul assets în Documents/GitHub/bradulet-interactiv/Bradulet_GitHub_Pages (nu la rădăcina repository-ului). Acceptă înlocuirea fișierelor. Nu șterge directorul assets existent și nu șterge fișierele audio.
2. În GitHub Desktop: Commit to main, Push origin. Verifică publicarea în Actions. Testează întâi într-o fereastră privată pentru a evita cache-ul vechi.

## Verificări de acceptare (de efectuat în browser și pe dispozitive)
- Telefon: 360 x 800, 390 x 844, respectiv orientare orizontală 844 x 390; tabletă 768 x 1024; calculator 1366 x 768 și 1920 x 1080; tablă 3840 x 2160 sau rezoluția CSS raportată efectiv de browser.
- Acasă: toate cele opt intrări vizibile și accesibile, titlul complet, fără tăiere.
- Poezie: personajul și comenzile integral vizibile; fără suprapunerea textelor.
- Vocabular: toate șase obiectele la explorare, apoi toate opțiunile la identificare.
- Mare/mic: ambele obiecte vizibile și distanțate.
- Culori: 2–4 variante vizibile, fără a acoperi bradul; butonul Mai departe nu se suprapune răspunsurilor.
- Numărare: 1–5 globuri, ambele mulțimi de asociere, resetare.
- Puzzle: 2/3/4/6 piese, atingere în doi pași și drag; fără piese ascunse.
- Decorare: toate podoabele, bradul integral, comenzile și sliderul de dimensiune; drag și două atingeri.
- Dans: trei personaje vizibile și comenzi distincte.
- Verifică selectarea și memorarea profilului, rotirea telefonului, navigarea, vocea și schimbarea muzicii fără suprapunere.

## Stadiul verificării
Au fost verificate sintaxa JavaScript, existența resurselor din lista cache și structura arhivei. Lansarea locală în Chromium/Playwright a fost blocată cu ERR_BLOCKED_BY_ADMINISTRATOR. Nu au fost validate vizual rezoluțiile de mai sus, redarea audio sau hardware-ul fizic. Versiunea este o actualizare funcțională propusă pentru testare, nu o certificare de compatibilitate. Baza este build-ul V4 plus corecția V6 (care include V5), nu proiectul sursă TypeScript.
