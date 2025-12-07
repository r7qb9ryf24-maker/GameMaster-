# GameMaster-
مراجعة الألعاب بواسطة محمد
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GameMaster — مراجعات الألعاب بواسطة محمد</title>
<meta name="description" content="GameMaster: موقع مراجعات الألعاب العالمي بواسطة محمد. تصفح، قيم، وابحث عن الألعاب المفضلة لديك.">
<meta name="keywords" content="ألعاب, مراجعات ألعاب, تقييم الألعاب, GameMaster, محمد">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0f1723; --card:#0b1220; --muted:#9aa4b2; --accent:#7c3aed; --glass: rgba(255,255,255,0.03);
  --radius:14px; color-scheme: dark; font-family: "Inter", sans-serif;
}
*{box-sizing:border-box;}
body{margin:0; padding:20px; background:linear-gradient(180deg,#071022 0%, #021020 100%); color:#e6eef8;}
header{display:flex; justify-content:space-between; align-items:center; margin-bottom:18px;}
.brand{display:flex; gap:12px; align-items:center;}
.logo{width:52px;height:52px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#ff6bd8);display:grid;place-items:center;font-weight:700;color:white;font-size:18px; box-shadow:0 6px 18px rgba(124,58,237,0.18);}
h1{margin:0;font-size:20px;}
.tagline{color:var(--muted);font-size:13px;}
.controls{display:flex; gap:10px; align-items:center;}
.search{position:relative;}
.search input{background:var(--glass); border:1px solid rgba(255,255,255,0.04); padding:10px 38px 10px 12px; border-radius:10px; color:inherit; width:260px;}
.search .ico{position:absolute; left:8px; top:50%; transform:translateY(-50%); opacity:.8;}
.btn{background:linear-gradient(90deg,var(--accent),#ff6bd8); padding:10px 14px; border-radius:10px; color:white; border:0; font-weight:600; cursor:pointer;}
.lang-switch{cursor:pointer; font-weight:600; color:var(--accent);}
main{display:grid; grid-template-columns:320px 1fr; gap:20px;}
aside{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent); padding:16px;border-radius:12px; min-height:200px; border:1px solid rgba(255,255,255,0.03);}
.filters label{display:block;font-size:13px;color:var(--muted);margin:8px 0 6px;}
select,input[type="checkbox"]{width:100%;padding:8px;border-radius:8px;background:transparent;border:1px solid rgba(255,255,255,0.04);color:inherit;}
.reviews-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(260px,1fr)); gap:16px;}
.card{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);border-radius:12px;padding:12px;border:1px solid rgba(255,255,255,0.03); display:flex; flex-direction:column; height:100%; cursor:pointer;}
.thumb{height:140px;border-radius:10px;background-size:cover;background-position:center;margin-bottom:10px; flex-shrink:0; box-shadow:inset 0 0 30px rgba(0,0,0,0.35);}
.meta{display:flex;justify-content:space-between;align-items:center; gap:8px;}
.title{font-weight:600;margin-bottom:6px;}
.excerpt{color:var(--muted);font-size:14px;margin-bottom:10px;flex-grow:1;}
.rating{display:flex;gap:6px;align-items:center;}
.star{width:18px;height:18px;display:inline-block;}
footer{margin-top:18px;color:var(--muted);font-size:13px;text-align:center;}
.modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center;padding:20px; z-index:60;}
.modal{background:linear-gradient(180deg,#071428,#03101a);border-radius:12px;padding:18px;max-width:920px;width:100%;border:1px solid rgba(255,255,255,0.04);}
.modal header{display:flex;justify-content:space-between;align-items:center;}
.close{background:transparent;border:0;color:var(--muted);font-size:18px;cursor:pointer;}
.review-body{display:grid;grid-template-columns: 320px 1fr; gap:16px;margin-top:12px;}
.muted{color:var(--muted); font-size:13px;}
@media(max-width:900px){main{grid-template-columns:1fr;} .review-body{grid-template-columns:1fr;} .search input{width:160px;}}
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo" aria-hidden="true">GM</div>
    <div>
      <h1>GameMaster</h1>
      <div class="tagline">مراجعات الألعاب بواسطة محمد</div>
    </div>
  </div>
  <div class="controls">
    <div class="search" title="بحث">
      <svg class="ico" xmlns="http://www.w3.org/2000/svg" width="18" height="18" fill="none" viewBox="0 0 24 24"><path stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35"/><path stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" d="M11 18a7 7 0 1 1 0-14 7 7 0 0 1 0 14z"/></svg>
      <input id="q" placeholder="ابحث عن لعبة..." aria-label="بحث عن مراجعات">
    </div>
    <div class="lang-switch" id="langSwitch">EN</div>
  </div>
</header>

<main>
<aside aria-labelledby="filtersTitle">
  <h3 id="filtersTitle">تصفية و فرز</h3>
  <div class="filters">
    <label for="platform">المنصة</label>
    <select id="platform">
      <option value="all">الكل</option>
      <option>PC</option>
      <option>PlayStation</option>
      <option>Xbox</option>
      <option>Switch</option>
      <option>Mobile</option>
    </select>

    <label for="genre">النوع</label>
    <select id="genre">
      <option value="all">الكل</option>
      <option>أكشن</option>
      <option>مغامرات</option>
      <option>تقمّص أدوار</option>
      <option>استراتيجية</option>
      <option>سباقات</option>
    </select>
  </div>
</aside>

<section>
  <div class="reviews-grid" id="list">
    <div class="muted" style="text-align:center">جارٍ تحميل الألعاب...</div>
  </div>
  <footer>
    © <span id="year"></span> GameMaster — موقع الألعاب بواسطة محمد
  </footer>
</section>
</main>

<div class="modal-backdrop" id="modal">
  <div class="modal">
    <header>
      <strong id="modalTitle">تفاصيل اللعبة</strong>
      <button class="close" id="closeModal" aria-label="إغلاق">✕</button>
    </header>
    <div class="review-body">
      <div id="modalThumb" class="thumb"></div>
      <div>
        <div class="title" id="modalGameTitle"></div>
        <div class="muted" id="modalPlatform"></div>
        <div id="modalContent"></div>
        <a id="modalLink" href="#" target="_blank" style="color:var(--accent); font-weight:600;">رابط رسمي</a>
      </div>
    </div>
  </div>
</div>

<script>
const API_KEY = '279be1ed36e34be4a9e1be3fd3bfcd20'; // مفتاحك مدمج
let lang = 'ar';
const listEl = document.getElementById('list');
const yearEl = document.getElementById('year');
yearEl.textContent = new Date().getFullYear();

async function fetchGames(query='') {
  try{
    const url = `https://api.rawg.io/api/games?key=${API_KEY}&page_size=20&search=${query}&lang=${lang}`;
    const res = await fetch(url);
    const data = await res.json();
    renderGames(data.results);
  } catch(e){
    listEl.innerHTML = '<div class="muted">فشل تحميل الألعاب. تحقق من API Key أو الاتصال بالإنترنت.</div>';
  }
}

function renderGames(games){
  if(!games || games.length===0){
    listEl.innerHTML = '<div class="muted" style="text-align:center">لا توجد ألعاب.</div>';
    return;
  }
  listEl.innerHTML = '';
  games.forEach(g=>{
    const card = document.createElement('div');
    card.className='card';
    card.innerHTML=`
      <div class="thumb" style="background-image:url('${g.background_image}')"></div>
      <div class="meta">
        <div>
          <div class="title">${g.name}</div>
          <div class="muted">${g.released || ''}</div>
        </div>
      </div>
      <div class="excerpt">تقييم: ${g.rating} / ${g.rating_top}</div>
    `;
    card.addEventListener('click',()=>openModal(g));
    listEl.appendChild(card);
  });
}

function openModal(g){
  document.getElementById('modalTitle').textContent = g.name;
  document.getElementById('modalThumb').style.backgroundImage = `url('${g.background_image}')`;
  document.getElementById('modalGameTitle').textContent = g.name;
  document.getElementById('modalPlatform').textContent = `تاريخ الإصدار: ${g.released || 'غير محدد'} | منصة: ${g.platforms ? g.platforms.map(p=>p.platform.name).join(', ') : 'غير محددة'}`;
  document.getElementById('modalContent').textContent = g.description_raw || '';
  document.getElementById('modalLink').href = g.website || '#';
  document.getElementById('modal').style.display='flex';
}

document.getElementById('closeModal').addEventListener('click', ()=>{
  document.getElementById('modal').style.display='none';
});

document.getElementById('q').addEventListener('input', e=>{
  const val = e.target.value.trim();
  fetchGames(val);
});

document.getElementById('langSwitch').addEventListener('click', ()=>{
  lang = (lang==='ar') ? 'en' : 'ar';
  document.getElementById('langSwitch').textContent = (lang==='ar') ? 'EN' : 'AR';
  fetchGames(document.getElementById('q').value);
});

// تحميل أولي
fetchGames();
</script>
</body>
</html>
