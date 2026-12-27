---
title: Теосфера - Пророки
---

# Пророки: Теосфера

[← К выбору сфер](/prophets/) | [На главную](/)

<div class="cards-grid" id="gallery"></div>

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

<div class="cards-grid" id="gallery"></div>

<script>
const list = [
  ["01-thales.webp", "1. Фалес Милетский"],
  ["02-newton.webp", "2. Исаак Ньютон"],
  ["03-ampere.webp", "3. Андре-Мари Ампер"],
  ["04-boyle.webp", "4. Роберт Бойль"],
  ["05-mendeleev.webp", "5. Дмитрий Менделеев"],
  ["06-galileo.webp", "6. Галилео Галилей"],
  ["07-einstein.webp", "7. Альберт Эйнштейн"],
  ["08-pythagoras.webp", "8. Пифагор Самосский"],
  ["09-descartes.webp", "9. Рене Декарт"],
  ["10-euler.webp", "10. Леонард Эйлер"],
  ["11-planck.webp", "11. Макс Планк"],
  ["12-dalambert.webp", "12. Жан Лерон Д’Аламбер"],
  ["13-gauss.webp", "13. Карл Фридрих Гаусс"],
  ["14-maxwell.webp", "14. Джеймс Клерк Максвелл"],
  ["15-pascal.webp", "15. Блез Паскаль"],
  ["16-kelvin.webp", "16. Лорд Кельвин"],
  ["17-leibniz.webp", "17. Готфрид Лейбниц"],
  ["18-hooke.webp", "18. Роберт Гук"],
  ["19-dirac.webp", "19. Поль Дирак"],
  ["20-faraday.webp", "20. Майкл Фарадей"],
  ["21-joule.webp", "21. Джеймс Джоуль"],
  ["22-kepler.webp", "22. Иоганн Кеплер"]
];

  
<div class="cards-grid" id="gallery"></div>

const box = document.getElementById("gallery");
list.forEach(([img, caption]) => {
  const src = "/prophets/theos/" + img.replace(/\.png$/i, ".webp");
  box.innerHTML += `<div class="card-item"><a href="${src}" target="_blank"><img src="${src}" alt="${caption}" loading="lazy"></a><div class="card-caption">${caption}</div></div>`;
});
</script>


