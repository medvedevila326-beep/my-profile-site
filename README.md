<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><meta name="theme-color" content="#10111a">
<title>Мой сайт</title>
<style>
:root{--bg:#0d0e16;--card:#191b29;--line:#2b2e42;--text:#f7f6ff;--muted:#aaaabd;--purple:#8c7cff}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 50% -10%,#30265d 0,transparent 42%),var(--bg);color:var(--text);font:16px/1.5 system-ui,-apple-system,Segoe UI,sans-serif}
.topbar{height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 18px;position:sticky;top:0;z-index:5;background:#0d0e16d9;backdrop-filter:blur(12px);border-bottom:1px solid #ffffff10}.logo{font-weight:900;letter-spacing:1px}.logo span{color:var(--purple)}
.chest-wrap{position:relative}.chest{border:1px solid #6c5735;background:linear-gradient(145deg,#b77b35,#70451f);border-radius:13px;width:48px;height:42px;font-size:25px;box-shadow:0 5px 16px #0007;cursor:pointer}.chest:active{transform:scale(.94)}
.pop{display:none;position:absolute;right:0;top:52px;width:min(260px,calc(100vw - 36px));padding:14px;border:1px solid #65513c;border-radius:16px;background:#211b19;box-shadow:0 12px 30px #0009;font-size:14px}.pop.show{display:block}.pop strong{display:block;color:#ffd18b;margin-bottom:4px}
.wrap{width:min(100% - 32px,680px);margin:auto;padding:22px 0 42px}.intro{text-align:center;padding:34px 18px 26px}.eyebrow{color:#c3baff;font-size:12px;font-weight:800;letter-spacing:2px;text-transform:uppercase}.intro h1{font-size:clamp(30px,8vw,44px);line-height:1.12;margin:10px 0}.intro p{color:var(--muted);max-width:440px;margin:0 auto}.hint{display:inline-block;margin-top:22px;color:#c9c4ff;font-size:13px;animation:bob 1.8s infinite}@keyframes bob{50%{transform:translateY(5px)}}
.hero,.panel{background:linear-gradient(145deg,#1b1e2d,#141621);border:1px solid var(--line);border-radius:22px;padding:22px;box-shadow:0 18px 50px #0004}.profile{text-align:center}.avatar{width:104px;height:104px;border-radius:50%;margin:0 auto 12px;display:grid;place-items:center;background:linear-gradient(135deg,#9c8cff,#4b3ca8);font-size:40px;font-weight:800;border:4px solid #ffffff20}.profile h2{font-size:28px;margin:8px 0}.muted{color:var(--muted)}section{margin-top:18px}h3{font-size:19px;margin:0 0 12px}.tiles{display:grid;grid-template-columns:repeat(2,1fr);gap:11px}.tile{min-height:110px;padding:15px;border-radius:17px;background:var(--card);border:1px solid var(--line)}.tile strong{display:block;margin:7px 0 2px}.tile span{font-size:13px;color:var(--muted)}.links{display:grid;gap:10px}.link{display:flex;justify-content:space-between;align-items:center;padding:14px 15px;border-radius:15px;background:var(--card);border:1px solid var(--line);color:var(--text);text-decoration:none}.link small{color:var(--muted)}footer{text-align:center;color:#777b91;font-size:12px;padding:24px 0 4px}
@media(min-width:560px){.wrap{padding-top:30px}.tiles{grid-template-columns:repeat(3,1fr)}.intro{padding:48px 18px 34px}}
</style>
</head>
<body>
<header class="topbar"><div class="logo">MY<span>.</span>PAGE</div><div class="chest-wrap"><button class="chest" id="chest" aria-label="Открыть приветствие">🧰</button><div class="pop" id="pop"><strong>Привет! 👋</strong>Рад видеть тебя на моём сайте. Пролистай вниз — там всё обо мне!</div></div></header>
<main class="wrap">
  <div class="intro"><div class="eyebrow">Добро пожаловать</div><h1>Мой личный сайт</h1><p>Здесь собраны мои интересы, проекты и ссылки. Листай вниз, чтобы посмотреть!</p><div class="hint">↓ Листай вниз ↓</div></div>
  <section class="hero profile" id="about"><div class="avatar">Я</div><div class="eyebrow">Это я</div><h2>Твоё имя</h2><p class="muted">Напиши здесь немного о себе: чем увлекаешься, какие игры любишь и что создаёшь.</p></section>
  <section><h3>Мои интересы</h3><div class="tiles"><div class="tile">🎮<strong>Игры</strong><span>Мои любимые игры</span></div><div class="tile">💻<strong>Технологии</strong><span>Сайты и программы</span></div><div class="tile">✨<strong>Творчество</strong><span>Мои идеи и проекты</span></div></div></section>
  <section><h3>Обо мне</h3><div class="panel"><p class="muted">Здесь можно рассказать о себе, своих увлечениях, достижениях и планах.</p></div></section>
  <section id="links"><h3>Мои ссылки</h3><div class="links"><a class="link" href="#" onclick="return false"><span>✈️ Telegram</span><small>Добавить ссылку →</small></a><a class="link" href="#" onclick="return false"><span>▶️ YouTube</span><small>Добавить ссылку →</small></a><a class="link" href="#" onclick="return false"><span>📷 Другая соцсеть</span><small>Добавить ссылку →</small></a></div></section>
  <footer>© 2026 · Мой личный сайт</footer>
</main>
<script>const chest=document.getElementById('chest'),pop=document.getElementById('pop');chest.addEventListener('click',()=>pop.classList.toggle('show'));document.addEventListener('click',e=>{if(!e.target.closest('.chest-wrap'))pop.classList.remove('show')});</script>
</body></html>
