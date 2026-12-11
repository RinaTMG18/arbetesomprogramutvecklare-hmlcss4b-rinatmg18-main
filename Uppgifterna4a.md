# HTML-4aövningar


**Målsättning:** att öva på taggarna `<a href>`, `<table>`, listor (`<ul>`, `<ol>`, `<dl>`), `<img>` och `<form>`

God dag! Här nedan följer en uppsättning övningar i HTML som ni skall arbeta er genom under kursens gång. Uppgifterna är av olika svårighetsgrad och det lönar sig att göra dem i nummerordning, eftersom de senare delvis bygger på de tidigare. Spara varje övning som en egen fil med ändelsen `.html` och öppna den i en webbläsare för att kontrollera resultatet.

Kom ihåg att följa god sed: alla bilder skall ha ett `alt`-attribut, alla länkar skall ha en begriplig länktext och alla formulärfält skall ha en `label`. Det är ju dessa små detaljer som skiljer en yrkeskunnig webbutvecklare från en amatör.



---



### Uppgift 1 – Länk till en extern sida

Skapa en HTML-fil med rubriken **"Mina favoritlänkar"**. Under rubriken skall du lägga in en länk (`<a href="...">`) till en valfri webbplats som du ofta besöker. Länktexten skall vara beskrivande, alltså inte bara "klicka här".

*På basen av den här uppgiften skall du lära dig hur `<a href>`-taggen fungerar.*

---

### Uppgift 2 – Oordnad lista

Skapa en fil med rubriken **"Min frukost"**. Under rubriken skall du göra en oordnad lista (`<ul>`) med minst fem saker som du brukar äta eller dricka till frukost. Varje punkt skall omslutas av en `<li>`-tagg.

*Det lönar sig att kontrollera i webbläsaren att listan verkligen visas med punkter framför varje rad.*

---

### Uppgift 3 – Ordnad lista

Skapa en fil med rubriken **"Pannkaksrecept"**. Under rubriken skall du göra en ordnad lista (`<ol>`) med de sex steg som behövs för att steka pannkakor. Börja med "Vispa ihop mjöl, mjölk och ägg" och avsluta med "Servera med sylt och grädde".

*Observera att den ordnade listan numrerar stegen automatiskt.*

---

### Uppgift 4 – Enkel tabell

Skapa en fil med rubriken **"Mitt veckoschema"**. Under rubriken skall du göra en tabell (`<table>`) med tre kolumner: **Dag**, **Morgon** och **Eftermiddag**. Fyll i tre rader – en för måndag, en för onsdag och en för fredag. Ange en valfri syssla i varje cell.

*Använd `border="1"` på tabellen till att börja med, så att du ser rutorna.*

---

### Uppgift 5 – Bild med alt-attribut

Skapa en fil med en bild (`<img>`) av valfritt motiv. Bilden skall ha:
- ett `src`-attribut som pekar på bildens adress
- ett beskrivande `alt`-attribut
- ett `width` och ett `height`

*Om du inte har någon egen bild kan du använda adressen `https://picsum.photos/300/200`.*

---

### Uppgift 6 – Beskrivningslista

Skapa en fil med rubriken **"Webbutvecklingens byggstenar"**. Under rubriken skall du göra en beskrivningslista (`<dl>`) med minst tre termer och deras förklaringar. Använd `<dt>` för termen och `<dd>` för förklaringen. Exempel på termer: HTML, CSS, JavaScript.

*Dylika listor används ofta i ordböcker och uppslagsverk.*

---

### Uppgift 7 – Länk som öppnas i ny flik

Skapa en fil med två länkar. Den ena länken skall öppnas i samma flik och den andra i en ny flik (använd `target="_blank"`). Båda länkarna skall peka till varsin webbplats.

*Tänk på att alltid meddela användaren om en länk öppnas i en ny flik – det kan du göra i länktexten eller med `title`-attributet.*

---



### Uppgift 8 – Nästlad lista

Skapa en fil med rubriken **"Skolämnen"**. Under rubriken skall du göra en oordnad lista där varje ämnesgrupp (t.ex. "Språk", "Realia", "Konst- och färdighetsämnen") är en egen `<li>` som i sin tur innehåller en inre oordnad lista med minst två ämnen per grupp.

*På basen av den här uppgiften lär du dig att nästla listor i varandra.*

---

### Uppgift 9 – Tabell med thead och tbody

Skapa en tabell över **vitsord i tre ämnen** för fyra studerande (påhittade namn). Tabellen skall ha:
- en rubrikrad i `<thead>` med `<th>`-celler
- en `<tbody>` med data i `<td>`-celler
- en `<caption>` överst som lyder "Vitsord i årskurs 9"

*Använd CSS eller `border="1"` så att tabellen syns tydligt.*

---

### Uppgift 10 – Bild som klickbar länk

Skapa en fil där en bild är omsluten av en länk, så att man kommer till en webbplats när man klickar på bilden. Bilden skall ha ett beskrivande `alt`-attribut.

*Tips: lägg `<img>`-taggen inne i `<a>`-taggen.*

---

### Uppgift 11 – Ankarlänk på samma sida

Skapa en sida med tre sektioner: **"Inledning"**, **"Innehåll"** och **"Sammanfattning"**. Överst på sidan skall du göra tre länkar som hoppar ner till respektive sektion. Använd `id`-attribut på rubrikerna och `href="#id"` på länkarna.

*Sålunda kan man bygga en enkel innehållsförteckning.*

---

### Uppgift 12 – Enkelt formulär

Skapa ett formulär (`<form>`) med följande fält:
- ett textfält för **Namn** (`<input type="text">`)
- ett e-postfält för **E-post** (`<input type="email">`)
- en skicka-knapp (`<button type="submit">`)

Alla fält skall ha en `<label>` kopplad via `for`-attribut och `id`. Formuläret skall skickas med `method="post"` till adressen `/skicka`.

---

### Uppgift 13 – Tabell med colspan

Skapa en tabell över veckans schema där onsdagen är en **ledig dag**. Använd `colspan="2"` för att låta onsdagens "Ledig"-cell sträcka sig över både morgon- och eftermiddagskolumnen. Tabellen skall ha minst fem rader.

*Observera att `colspan`-attributet talar om hur många kolumner en cell skall spänna över.*

---

### Uppgift 14 – Radioknappar och kryssruta

Skapa ett formulär med:
- tre radioknappar för **"Årskurs"** (7, 8, 9) – alla med samma `name`
- två kryssrutor för **"Fritidsintressen"** (t.ex. idrott och musik)
- en skicka-knapp

Varje radioknapp och kryssruta skall ha en egen `<label>`.

*Radioknappar i samma grupp skall ha samma `name`-attribut, annars fungerar de inte som en grupp.*

---


### Uppgift 15 – Tabell med colspan och rowspan

Skapa en tabell över **skolans öppettider** med kolumnerna **Veckodag**, **Morgon**, **Eftermiddag**. Låt lördagen ha `rowspan="2"` för "Stängt" över både morgon och eftermiddag (alltså en cell som spänner över två rader). Tabellen skall innehålla minst sex rader och använda både `<thead>` och `<tbody>`.

---

### Uppgift 16 – Formulär med dropdown

Skapa ett formulär för **anmälan till en skolutflykt**. Formuläret skall innehålla:
- textfält för **Namn**
- en dropdown (`<select>`) för **Avgångsplats** med minst tre alternativ (t.ex. Helsingfors, Åbo, Tammerfors)
- en skicka-knapp

Varje fält skall ha en `<label>`.

---

### Uppgift 17 – Formulär med checkbox och textarea

Skapa ett formulär för **respons på kursen**. Formuläret skall innehålla:
- en `<textarea>` för **"Egna kommentarer"** (4 rader och 40 kolumner)
- en kryssruta för **"Jag godkänner att min respons publiceras"**
- en skicka-knapp

Kryssrutan skall ha en `<label>`.

---

### Uppgift 18 – Bildgalleri med länkar

Skapa en sida med rubriken **"Mitt bildgalleri"**. Under rubriken skall du lägga in tre bilder sida vid sida. Varje bild skall vara omsluten av en länk till en egen sida (t.ex. `bild1.html`, `bild2.html`, `bild3.html`). Alla bilder skall ha `alt`-texter och `width`/`height`.

*Använd `https://picsum.photos/200/150?random=1` och motsvarande för de andra bilderna om du inte har egna.*

---

### Uppgift 19 – Formulär med validering

Skapa ett registreringsformulär med:
- textfält för **Användarnamn** (`required`)
- e-postfält (`type="email"`, `required`)
- lösenordsfält (`type="password"`, `minlength="8"`)
- nummerfält för **Ålder** (`type="number"`, `min="13"`, `max="19"`)
- skicka-knapp

Alla fält skall ha `<label>` och formuläret skall skickas med `method="post"`.

*Observera att `required`-attributet hindrar formuläret från att skickas om fältet är tomt.*

---

### Uppgift 20 – Slutprojekt: Personlig sida

Nu är det dags att kombinera allt du lärt dig! Skapa en personlig sida som innehåller **samtliga** följande delar:

1. En rubrik med ditt namn
2. En profilbild (`<img>`) med `alt`
3. En lista med dina intressen (`<ul>` eller `<ol>`)
4. En tabell med dina tre favoritfilmer (kolumner: Titel, År, Genre)
5. En länk till en favoritwebbplats som öppnas i en ny flik
6. Ett kontaktformulär med fält för Namn, E-post och Meddelande samt en skicka-knapp

Sidan skall vara välstrukturerad och alla taggar korrekt stängda. Det här är den sista uppgiften – gör den rejält!

*På basen av den här uppgiften visar du att du behärskar de grundläggande HTML-taggarna.*
