---
title: Биосфера - Пророки
---

# Пророки: Биосфера

[← К выбору сфер](/prophets/) | [На главную](/)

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

<div class="cards-grid" id="gallery"></div>

<script>
const list = [
  ["23-pasteur.webp", "23. Луи Пастер"],
  ["23-pasteur.webp", "23. Луи Пастер"]
];

  
<div class="cards-grid" id="gallery"></div>

<script>
const box = document.getElementById("gallery");
list.forEach(([img, caption]) => {
  const src = "/prophets/theos/" + img.replace(/\.png$/i, ".webp");
  box.innerHTML += `<div class="card-item"><a href="${src}" target="_blank"><img src="${src}" alt="${caption}" loading="lazy"></a><div class="card-caption">${caption}</div></div>`;
});
</script>


