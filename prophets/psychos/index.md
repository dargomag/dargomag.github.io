---
title: Психосфера — Пророки
---

# Пророки: Психосфера

[← К выбору сфер](/prophets/) 

<div class="cards-grid" id="gallery"></div>

<script>
const cards = [
  ["24-aristotle.webp", "Аристотель Стагирит"],
  ["39-avicenna.webp", "Авиценна (Абу Али ибн Сина)"]
];
const el = document.getElementById("gallery");
cards.forEach(([f, t]) => {
  const path = "/prophets/psychos/" + f.replace(/\.png$/i, ".webp");
  el.innerHTML += `<div class="card-item"><a href="${path}" target="_blank"><img src="${path}" alt="${t}" loading="lazy"></a><div class="card-caption">${t}</div></div>`;
});
</script>

