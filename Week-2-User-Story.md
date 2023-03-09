<h6>EN</h6>
<p>In this chapter, I will discuss the User Story that I have chosen for my project and how I addressed it to improve the functionality of my web application.</p>

<br>

<h6>NL</h6>
<p>In dit hoofdstuk zal ik de User Story bespreken die ik heb gekozen voor mijn Project en hoe ik deze heb aangepakt om de functionaliteit van mijn webapplicatie te verbeteren.</p>


<br>
<br>
<br>


<h2> ES Modules </h2>

<h6>EN</h6>
<p>ES modules are a way to structure and organize JavaScript code in different files. It offers benefits such as reusability, better security, and easier maintenance of the codebase.</p>

<br>

<h6>NL</h6>
<p>ES modules zijn een manier om JavaScript-code te structureren en te organiseren in verschillende bestanden. Het biedt voordelen zoals herbruikbaarheid, betere beveiliging en eenvoudiger onderhoud van de broncode.</p>

<br>

!https://via.placeholder.com/1920x1080.png?text=Placeholder+Image!

<br>
<br>
<br>


<h2> Implementing, ES Modules </h2>

<h6>EN</h6>
<p>To implement modules in my own project, I started with the explanation on MDN <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules">JavaScript Modules</a>. There, it is explained what JavaScript modules are and how you can implement them in your own project using examples. To start with, you add the script tag below to your HTML file.</p>

<br>

<h6>NL</h6>
<p>Voor het implementeren van modules in mijn eigen project ben ik aan de slag gegaan met de uitleg op MDN <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules">JavaScript Modules</a>. Daar wordt uitgelegd wat JavaScript Modules zijn en hoe je deze aan de hand van voorbeelden kunt implementeren in je eigen project. Om te beginnen, voeg je de onderstaande scripttag toe aan je HTML bestand.</p>

<br>

```
<script type="module" src="./js/app.js"></script>
```

<br>
<br>

<h6>EN</h6>
<p>Without having to add the JavaScript file router.js to my HTML file, I load it in the script of the JavaScript file app.js by adding the following line to it. The use of import is a characteristic of using JavaScript Modules, which allows you to write separate scripts and import them into other scripts where they are needed.</p>

<br>

<h6>NL</h6>
<p>Zonder dat ik het JavaScript bestand router.js hoef toe te voegen aan mijn HTML bestand, laadt ik deze in het script van het JavaScript bestand app.js door onderstaande regel hieraan toe te voegen. Het gebruik van import is een kenmerk van het gebruik van JavaScript Modules, waarmee je afzonderlijke scripts kunt schrijven en importeren in andere scripts waar ze nodig zijn.</p>

<br>

```
import '../js/router.js';
```

<br>
<br>

<h6>EN</h6>
<p>In addition to importing entire JavaScript files, as I have shown in the example above, it is also possible with JavaScript modules to make only certain functions available to other JavaScript files. By placing the word "export" before the function, I make this function available for other JavaScript files.</p>

<br>

<h6>NL</h6>
<p>Naast het importeren van hele JavaScript bestanden, zoals ik heb laten zien in het bovenstaande voorbeeld, is het met JavaScript Modules ook mogelijk om bijvoorbeeld alleen bepaalde functies beschikbaar te maken voor andere JavaScript bestanden. Door het woord "export" vóór de functie te plaatsen, maak ik deze functie dus beschikbaar voor andere JavaScript bestanden.</p>

<br>

```
export function example () {
  console.log("I am the example.");
}
```

<br>
<br>

<h6>EN</h6>
<p>After exporting the function, you need to import it in the file where you want to use it using the word "import" in combination with the following syntax. Below, I show how you can import the function and potentially call it in an example.</p>

<br>

<h6>NL</h6>
<p>Nadat je de functie hebt geëxporteerd, moet je deze importeren in het bestand waar je hem wilt gebruiken door het woord "import" te gebruiken in combinatie met de volgende syntaxis. Hieronder laat ik zien hoe je de functie kunt importeren en eventueel aanroepen in een voorbeeld.</p>

<br>

```
import { example } from "./example_functions.js";

example();
```

<br>
<br>





