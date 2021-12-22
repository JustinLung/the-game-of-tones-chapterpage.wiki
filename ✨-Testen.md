**Tijdens de testfase hebben wij een aantal testjes gedaan. Denk hierbij aan het optimaliseren van onze website. Hiervoor hebben wij tools gebruikt zoals Lighthouse. Aangezien de website niet op mobiel hoeft te werken, hebben wij de website alleen op desktop getest.**

## 🥅 Score voor aanpassingen
### ⛵ Onboarding pagina
Bij de onboarding pagina, is het te zien dat er een aantal verbeter punten nodig zijn. Denk hierbij aan performance en accessibility. zijn er een aantal punten nodig: 
- Ensure text remains visible during webfont load
- Image elements do not have explicit width and height
- Serve static assets with an efficient cache policy 

![Onboarding score before](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/onboading-score-before.png?raw=true)

### 🔒 Login Pagina
Bij de login pagina, is het ook te zien dat er een aantal verbeter punten nodig zijn.
- Document does not have a meta description
- Form elements do not have associated labels
![Login Score Before](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/login-score-before.png?raw=true)

### 🔵 Main Menu
Bij de Menu pagina, is de performance en de accessibility 100. Het enige verbeterpunt, is de SEO. Dit kan verbeterd worden door:
- Document does not have a meta descriptionDescription text is empty.
![Main Menu Score Before](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/menu-before-score.png?raw=true)

### 📚 Chapter Introduction
Bij de Chapter introduction pagina, is de performance en de accessibility 100. Het enige verbeterpunt, is de SEO. Dit kan verbeterd worden door:
- Document does not have a meta descriptionDescription text is empty.
![Chapter Introduction Before Score](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/chapter-before-score.png?raw=true)

### 📚 Chapter Page
Bij de Chapter pagina, is de performance en de accessibility 100. Het enige verbeterpunt, is de SEO. Dit kan verbeterd worden door:
- Document does not have a meta descriptionDescription text is empty.
![Chapter Page Before Score](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/chapter-page-score-before.png?raw=true)

## 🥅 Score na aanpassingen
Wij hebben als team de aanpassingen toegevoegd en deze verbeterd.

### ⚽ Algemeen
De SEO score voordat wij de verbeteringen hadden toegepast, was 90. Door dit naar 100 te brengen, hebben wij in de nuxt-config.js bestand een meta description tag toegevoegd, zodat deze een score voor 100 krijgt voor elke pagina.

### ⛵ Onboarding pagina
De onboarding pagina had eerst een accessibility score van 97. Dit komt doordat de vue-slick-slider plugin een aria tag had. Dit hebben wij weggehaald zodat de accessibility score 100 wordt.
![Onboarding Score After](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/onboarding-after-score.png?raw=true)

### 🔒 Login Pagina
De Accessibility score van de login pagina, was eerst op 83. Dit komt omdat de label geen for attribute had en de inputs geen id. Dit hebben wij aangepast en is de score nu 100 geworden.
![Login Score After](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/login-after-score.png?raw=true)

### 🔵 Main Menu
De SEO van deze pagina is verbeterd doormiddel van de meta tag in de nuxt-config.js bestand.
![Menu Score After ](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/menu-after-score.png?raw=true)

### 📚 Chapter Introduction
De SEO van deze pagina is verbeterd doormiddel van de meta tag in de nuxt-config.js bestand.
![Chapter Score After](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/chapter-score-after.png?raw=true)

### 📚 Chapter Page
De SEO van deze pagina is verbeterd doormiddel van de meta tag in de nuxt-config.js bestand.
![Chapter Page Score After](https://github.com/JustinLung/the-game-of-tones-chapterpage/blob/main/docs/chapter-page-score-after.png?raw=true)