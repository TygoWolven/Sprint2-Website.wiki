## Code Conventies

**1. Inspringen**

Bij alle code spring je in a.d.h.v. een TAB.

Gebruik dus geen spatie, of dubbele spaties.

```html
            <ul>
                <li>
                    <h3>Boek 7 - Karel de meeuw</h3>
                    <ul>
                        <li>Auteur: Vincent van Gogh</li>
                        <li>Inleverdatum: 12-10-2023</li> 
                        <li>Dit verhaal gaat over Karel, Karel de meeuw. Een eenzame meeuw bij een vuurtoren.</li>  
                    </ul>
                    <img src="./image/book-7.png" alt="Boek-voorkant">
                </li>
                <li>
                    <h3>Boek 1 - The Art City</h3>
                    <p>Wejooaaaa ziek man.</p>
                    <img src="./image/book-1.png" alt="Boek-voorkant">
                </li>
                <li>
                    <h3>Boek 6</h3>
                    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam.</p>
                    <img src="./image/book-6.png" alt="Boek-voorkant">
                </li>
                <li>
                    <h3>Boek 4</h3>
                    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam.</p>
                    <img src="./image/book-4.png" alt="Boek-voorkant">
                </li>
            </ul>

```

**2. Attributen**

Gebruik de selectors zo specifiek mogelijk.

Gebruik dus zelden id's, spreek eerder een class aan.

```css
.child-overview > ul > li {
    background-color: var(--sidebar-color);
    padding: 1em;
    margin: 1em;
    min-width: 30em;
  
    /* In de list items ga ik werken met grid, de grid start hier. */

    display: grid;
    grid-template-columns: 1fr 3fr; 
    grid-template-areas: 
        "titel titel"
        "afbeelding tekst";
}
```

**3. Classnamen**

Bedenk engelse specifieken namen.

Dus niet "ad-btn" maar "advertisement-button".

```html
<section class="copyright">

        <h2>© 2019 Openbare Bibliotheek Amsterdam</h2>
        <p>Powered by Iguana [v. 4.5 SP1 (BETA) build 4.5.02.]</p>

</section>
```

**4. Section Comments**

Geef bij je code uitleg in comments.

Laat dus geen code rondslingeren zonder informatie.

```css
/* Vanaf hier ga ik de scrollbar vormgeven van de website. */

body::-webkit-scrollbar {
    width: 20px;
}

body::-webkit-scrollbar-thumb {
    border-style: solid;
    border-width: 4px;
    border-color: var(--sidebar-color);
    border-radius: 8px;
    background-color: var(--toggle-color);
}

body::-webkit-scrollbar-track {
    border-radius: 6px; 
    background-color: var(--sidebar-color);
}
```
            
**5. Witruimtes**

Begin je een nieuw onderdeel? Gebruik 1 Enter witruimte.

Gebruik niet meer dan 1 Enter, en laat geen plekken zonder witruimte.

```html
<section class="welcome-info">

            <h1>Welkom, Amber!</h1>
            <p>Welkom op uw persoonlijke pagina van de website van OBA.</p>
            <p id="welkom1">Op deze pagina kunt u uw materialen verlengen, uw reserveringen bekijken en uw uitleengeschiedenis raadplegen. Daarnaast kunt u voortaan ook:</p>
            
            <ul>
                <li>Openstaande bedragen betalen via iDEAL.</li>
                <li>Via de <a href="./depositos.html">deposito's</a> een tegoed op uw pas zetten, waarmee u toekomstige boetes, leengeld, etc. kunt afrekenen.</li>
                <li>Uw persoonlijke gegevens aanpassen, zoals uw e-mailadres of uw pincode.</li>
                <li>Een alias kiezen, in te vullen bij uw persoonlijke gegevens.</li>
                <li>Andere leners aan uw eigen account koppelen. Hiermee kunt u toegang krijgen tot een <a href="./familieoverzicht.html">overzicht</a> van uw kinderen, zonder dat u voor elke pas apart hoeft in te loggen. Klik voor meer uitleg bij de optie gerelateerde gebruikers.</li> 
            </ul>

            <p id="welkom2">Klik op een optie in het menu aan de linkerkant van deze pagina om toegang te krijgen tot de gewenste categorie.</p>

        </section>
```



