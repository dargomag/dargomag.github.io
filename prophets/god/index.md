---
title: Пророки
---

<style>
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 20px;
}
.card-item {
  border: 1px solid #d4af37;
  border-radius: 8px;
  padding: 10px;
  background: #fdfbf7;
  text-align: center;
}
.card-item img {
  width: 100%;
  height: auto;
  border-radius: 4px;
  display: block;
}
.card-caption {
  margin-top: 8px;
  font-weight: bold;
  font-size: 0.95em;
}
</style>

# Пророки Дарго

[← На главную](/)

Почему пророки? Потому что все те законы, что названы именами этих ученых мужей, выражают волю Всевышнего. Потому что все их открытия действительны во всей Вселенной, во всех странах и континентах, для всех людей, независимо от расы, цвета кожи, политических убеждений и вероисповеданий. Были действительны не только вчера, но будут действительны и завтра, и через тысячелетия. 

А эти ученые мужи "всего лишь" увидели повторяющиеся закономерности, сформулировали их и представили нам.

<div class="cards-grid" id="gallery"></div>

<script>
const list = [
  ["01-thales.png", "1. Фалес Милетский"],
  ["02-newton.png", "2. Исаак Ньютон"],
  ["03-ampere.png", "3. Андре-Мари Ампер"],
  ["04-boyle.png", "4. Роберт Бойль"],
  ["05-mendeleev.png", "5. Дмитрий Менделеев"],
  ["06-galileo.png", "6. Галилео Галилей"],
  ["07-einstein.png", "7. Альберт Эйнштейн"],
  ["08-pythagoras.png", "8. Пифагор Самосский"],
  ["09-descartes.png", "9. Рене Декарт"],
  ["10-euler.png", "10. Леонард Эйлер"],
  ["11-planck.png", "11. Макс Планк"],
  ["12-dalambert.png", "12. Жан Лерон Д’Аламбер"],
  ["13-gauss.png", "13. Карл Фридрих Гаусс"],
  ["14-maxwell.png", "14. Джеймс Клерк Максвелл"],
  ["15-pascal.png", "15. Блез Паскаль"],
  ["16-kelvin.png", "16. Лорд Кельвин"],
  ["17-leibniz.png", "17. Готфрид Лейбниц"],
  ["18-hooke.png", "18. Роберт Гук"],
  ["19-dirac.png", "19. Поль Дирак"],
  ["20-faraday.png", "20. Майкл Фарадей"],
  ["21-joule.png", "21. Джеймс Джоуль"],
  ["22-kepler.png", "22. Иоганн Кеплер"],
  ["23-pasteur.png", "23. Луи Пастер"]
];

  
const grid = document.getElementById("gallery");
list.forEach(([file, title]) => {
  grid.innerHTML += `
    <div class="card-item">
      <a href="/prophets/${file}" target="_blank">
        <img src="/prophets/${file}" alt="${title}" loading="lazy">
      </a>
      <div class="card-caption">${title}</div>
    </div>`;
});
</script>

