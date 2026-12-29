---
title: Теосфера - Пророки
---

# Пророки: Теосфера

[← К выбору сфер](/prophets/)

<div id="gallery" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:20px;margin-top:20px;"></div>

<script>
const cards = [
  ["01-thales.webp", "Фалес Милетский"],
  ["02-newton.webp", "Исаак Ньютон"],
  ["03-ampere.webp", "Андре-Мари Ампер"],
  ["04-boyle.webp", "Роберт Бойль"],
  ["05-mendeleev.webp", "Дмитрий Менделеев"],
  ["06-galileo.webp", "Галилео Галилей"],
  ["07-einstein.webp", "Альберт Эйнштейн"],
  ["08-pythagoras.webp", "Пифагор Самосский"],
  ["09-descartes.webp", "Рене Декарт"],
  ["10-euler.webp", "Леонард Эйлер"],
  ["11-planck.webp", "Макс Планк"],
  ["12-dalambert.webp", "Жан Лерон Д’Аламбер"],
  ["13-gauss.webp", "Карл Фридрих Гаусс"],
  ["14-maxwell.webp", "Джеймс Клерк Максвелл"],
  ["15-pascal.webp", "Блез Паскаль"],
  ["16-kelvin.webp", "Лорд Кельвин"],
  ["17-leibniz.webp", "Готфрид Лейбниц"],
  ["18-hooke.webp", "Роберт Гук"],
  ["19-dirac.webp", "Поль Дирак"],
  ["20-faraday.webp", "Майкл Фарадей"],
  ["21-joule.webp", "Джеймс Джоуль"],
  ["22-kepler.webp", "Иоганн Кеплер"],
  ["26-archimedes.webp", "Архимед Сиракузский"],
  ["27-xenophanes.webp", "Ксенован Колофонский"]
];

const el = document.getElementById("gallery");
cards.forEach(([f, t]) => {
  const path = "/prophets/theos/" + f.replace(/\.png$/i, ".webp");
  el.innerHTML += `<div class="card-item"><a href="${path}" target="_blank"><img src="${path}" alt="${t}" loading="lazy"></a><div class="card-caption">${t}</div></div>`;
});
</script>
