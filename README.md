# Prompting pentru dezvoltare: cum cerem, verificăm și îmbunătățim codul generat de AI

## Context

Acest repo documentează procesul folosit pentru a construi, cu ajutorul unui model AI, un **verificator de conformitate statutară** — un instrument care analizează textul unui statut de organizație studențească și verifică automat respectarea unei liste de 80 de cerințe (structurate pe 13 capitole), pe baza unei detecții de concepte/cuvinte-cheie în text.

Instrumentul face parte dintr-un proiect mai amplu, **HubONG**, o platformă de monitorizare a sănătății organizaționale (implicare + conformitate) pentru organizațiile membre ale unei federații studențești.

Fișierul `index.html` conține aplicația completă (HTML + CSS + JavaScript, fără dependențe externe în afară de un font din Google Fonts).

---

## 1. Cum am cerut (prompting inițial)

Cerința de bază transmisă modelului a fost, în esență:

> "Vreau un instrument web, într-un singur fișier HTML, care să primească textul unui statut de organizație și să-l verifice automat față de o listă fixă de cerințe (checklist), grupate pe capitole. Pentru fiecare cerință, aplicația trebuie să arate un status — prezent / parțial / lipsă — și, dacă e posibil, articolul din statut unde a fost găsită cerința. La final vreau un scor procentual de conformitate."

Elemente cheie cerute explicit:
- un singur fișier, ușor de folosit (fără server, fără instalare)
- listă de cerințe fixă, definită de mine (checklist-ul de guvernanță asociativă)
- rezultat pe capitole, cu scor agregat
- interfață clară, simplu de citit de o persoană non-tehnică (coordonator de federație)

## 2. Cum am verificat codul generat

Verificarea nu s-a limitat la "rulează, deci e bine". Pașii urmați:

1. **Testare cu text real** — am lipit texte de statute reale ale unor organizații studențești și am comparat manual rezultatul aplicației cu o verificare făcută de mine "pe hârtie".
2. **Verificarea logicii de scor** — am urmărit dacă statusul (prezent/parțial/lipsă) reflectă corect proporția de concepte găsite, nu doar prezența unui singur cuvânt cheie izolat.
3. **Citirea codului, nu doar rularea lui** — am cerut explicații pentru părțile mai puțin evidente (ex. algoritmul de potrivire fuzzy bazat pe distanța Levenshtein, motivul pentru care există un "stemmer" simplificat pentru limba română).
4. **Verificarea reproductibilității** — am rulat aceeași verificare de mai multe ori pe același text, ca să mă asigur că rezultatul este *determinist* (adică nu se schimbă aleatoriu de la o rulare la alta).

## 3. Bug găsit și cum a fost corectat

La pasul de verificare a reproductibilității am descoperit o problemă reală: **o versiune anterioară a aplicației introducea un element de rezultat simulat/aleatoriu** în procesul de verificare — statusul unor itemi nu reflecta strict textul analizat, ci includea și o componentă de randomizare (probabil menită inițial să simuleze un "efect de încărcare" vizual).

Asta este o problemă serioasă pentru un instrument menit să producă un scor de conformitate: **un rezultat care nu e determinist nu poate fi de încredere** — aceeași organizație ar putea primi scoruri diferite la verificări succesive ale aceluiași document.

**Corecția cerută:** am cerut explicit ca partea de randomizare să fie eliminată complet din calculul scorului, păstrând doar o pauză scurtă (`delay`) strict pentru feedback vizual (bara de progres pe capitole), fără nicio legătură cu rezultatul efectiv. Codul final calculează fiecare status integral pe baza potrivirii de text (`scoreItem`), înainte de orice pas de afișare — vezi comentariul din cod:

```js
// Pauză scurtă doar pentru feedback vizual (progres pe capitole) —
// nu mai influențează în niciun fel rezultatul, care e calculat integral mai jos.
```

Am reverificat apoi determinismul: aceeași intrare produce, de fiecare dată, exact același scor.

## 4. Cum am îmbunătățit codul generat

Pe lângă corecția bugului de mai sus, alte îmbunătățiri cerute iterativ:

- **Potrivire fuzzy pentru limba română** — cuvintele cheie inițiale prindeau doar forma exactă (ex. doar "membru"), ratând variații gramaticale uzuale (membrii, membrilor, membrului). Am cerut adăugarea unui stemmer simplu și a unei comparații bazate pe distanța Levenshtein, cu praguri diferite în funcție de lungimea cuvântului, ca să evităm și potriviri false între cuvinte scurte, dar diferite.
- **Localizarea articolului relevant** — am cerut ca aplicația să identifice articolul din statut unde a fost găsită fiecare cerință, nu doar dacă a fost găsită, ceea ce ajută la verificarea manuală ulterioară.
- **Evitarea potrivirilor "prea generice"** — am observat că unele cerințe se potriveau oriunde în document doar din cauza unor cuvinte foarte comune (ex. "membru", "organizație"). Am cerut filtrarea acestor cuvinte generice atunci când fraza de căutare are suficiente cuvinte specifice.

## 5. Ce am învățat din acest proces

- Codul generat de AI trebuie **testat cu date reale**, nu doar citit — un bug de determinism nu se vede dintr-o simplă citire a codului, ci doar rulând aceeași verificare de mai multe ori.
- E important să ceri **explicații**, nu doar cod — înțelegerea algoritmului (fuzzy matching, stemming) e ceea ce mi-a permis să identific unde putea apărea o problemă de fiabilitate.
- Prompting-ul iterativ funcționează cel mai bine când feedback-ul e **specific**: nu "nu merge bine", ci "scorul se schimbă la reverificarea aceluiași text, deși textul nu s-a schimbat — elimină orice element aleatoriu din calcul".

---

## Fișiere

- `index.html` — aplicația completă, funcțională, deschisă direct în orice browser.
