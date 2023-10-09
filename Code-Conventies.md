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

**3. Section Comments**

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
            

