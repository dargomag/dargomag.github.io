---
title: Ноосфера — Пророки
---

# Пророки: Ноосфера

[← К выбору сфер](/prophets/) 

<div id="gallery" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:20px;margin-top:20px;"></div>

<script>
const cards = [
  ["31-moses.webp", "Моисей"],
  ["32-confucius.webp", "Конфуций"],
  ["33-buddha.webp", "Будда"],
  ["34-jesus.webp", "Иисус"],
  ["35-muhammad.webp", "Мухаммед"],
  ["36-durkheim.webp", "Эмиль Дюркгейм"],
  ["37-ibn_khaldun.webp", "Ибн Хальдун"],
  ["38-guido_darezzo.webp", "Гвидо д`Ареццо"],
  ["29-mozart.webp", "Вольфганг Амадей Моцарт"],
  ["30-bach.webp", "Иоганн Себастьян Бах"],
  ["28-edhi.webp", "Абдул Саттар Эдхи"]
  ];
  
const el = document.getElementById("gallery");
cards.forEach(([f, t]) => {
  const path = "/prophets/theos/" + f.replace(/\.png$/i, ".webp");
  el.innerHTML += `<div class="card-item"><a href="${path}" target="_blank"><img src="${path}" alt="${t}" loading="lazy"></a><div class="card-caption">${t}</div></div>`;
});
</script>


