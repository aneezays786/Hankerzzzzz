@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');
:root{--bg:#080808;--panel:#111111;--text:#f5f5f5;--muted:#a0a0a0;--accent:#f0f0f0;--line:rgba(255,255,255,.13);--font-body:'DM Sans',sans-serif;--font-head:'Space Grotesk',sans-serif}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--text);font-family:var(--font-body)}a{color:inherit;text-decoration:none}.site-header{height:82px;padding:0 6vw;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);background:rgba(9,9,13,.92);position:relative;z-index:4}.wordmark,.footer-wordmark{font:700 30px var(--font-head);letter-spacing:.13em}.desktop-nav,.header-actions{display:flex;align-items:center;gap:30px;text-transform:uppercase;font-size:11px;letter-spacing:.13em}.desktop-nav a,.header-actions a{color:#d8d3df;transition:color .2s}.desktop-nav a:hover,.header-actions a:hover,.text-link:hover{color:#eeeeee}
.hero{min-height:620px;padding:100px 8vw 34px;position:relative;overflow:hidden;display:flex;align-items:center;background:radial-gradient(ellipse at 77% 47%,rgba(255,255,255,.07),transparent 35%),linear-gradient(125deg,#0a0a0e 0%,#111111 55%,#09090d 100%)}.hero-content{position:relative;z-index:2;max-width:670px}.eyebrow{font-size:10px;letter-spacing:.25em;color:#eeeeee;font-weight:700}.hero h1{font:700 clamp(48px,8vw,104px)/.98 var(--font-head);letter-spacing:-.065em;white-space:pre-line;margin:22px 0}.hero-copy{max-width:450px;color:#b9b3c2;line-height:1.8;font-size:15px}.button{display:inline-flex;align-items:center;gap:35px;padding:16px 22px;font-size:10px;font-weight:700;letter-spacing:.15em;margin-top:25px;transition:.2s}.button-primary{background:#eeeeee;color:#080808;box-shadow:0 0 28px rgba(255,255,255,.10)}.button-primary:hover{transform:translateY(-3px);box-shadow:0 0 40px rgba(255,255,255,.18)}.hero-art{position:absolute;right:9%;top:18%;width:380px;height:380px;border-radius:50%;display:grid;place-items:center;background:radial-gradient(circle,rgba(255,255,255,.07),rgba(255,255,255,.015) 55%,transparent 70%);filter:drop-shadow(0 0 45px rgba(181,138,255,.2))}.hero-monogram{font:700 170px var(--font-head);color:rgba(245,242,250,.13);letter-spacing:-.1em}.orbit{position:absolute;border:1px solid rgba(255,255,255,.22);border-radius:50%;inset:10%;transform:rotate(-25deg) scaleX(.55)}.orbit-b{inset:0;transform:rotate(35deg) scaleX(.75);border-color:rgba(255,255,255,.15)}.hero-glow{position:absolute;width:300px;height:300px;border-radius:50%;filter:blur(90px);opacity:.17;background:#ffffff}.hero-glow-one{right:8%;top:15%}.hero-glow-two{right:28%;bottom:-35%;background:#777777}.hero-bottom{position:absolute;bottom:28px;left:8vw;right:8vw;display:flex;justify-content:space-between;border-top:1px solid var(--line);padding-top:17px;color:#777180;font-size:9px;letter-spacing:.2em}
.section-wrap{padding:90px 8vw}.section-heading{display:flex;align-items:end;justify-content:space-between;margin-bottom:35px}.section-heading h2,.story h2{font:600 clamp(32px,5vw,58px)/1.05 var(--font-head);letter-spacing:-.05em;margin:10px 0}.text-link{font-size:10px;letter-spacing:.16em;font-weight:700;border-bottom:1px solid var(--accent);padding-bottom:8px}.product-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:18px}.product-card{min-width:0}.product-image{position:relative;aspect-ratio:3/4;background:#171717;overflow:hidden}.product-image img{width:100%;height:100%;object-fit:cover;transition:transform .5s}.product-card:hover img{transform:scale(1.05)}.quick-tag{position:absolute;left:13px;top:13px;font-size:9px;letter-spacing:.15em;background:rgba(9,9,13,.7);padding:8px 10px}.product-info{display:flex;justify-content:space-between;gap:12px;padding-top:14px;font-size:13px}.empty-products{border:1px solid var(--line);padding:50px;text-align:center;color:var(--muted)}.empty-mark{font:700 70px var(--font-head);color:#eeeeee}.button-outline{border:1px solid #777;color:var(--text)}.story{display:grid;grid-template-columns:1fr 1.2fr;gap:8vw;align-items:center;background:linear-gradient(110deg,#111019,#0b0a10);border-top:1px solid var(--line);border-bottom:1px solid var(--line)}.story-mark{font:700 clamp(130px,25vw,300px)/.8 var(--font-head);color:transparent;-webkit-text-stroke:1px rgba(255,255,255,.45);text-shadow:0 0 50px rgba(255,255,255,.08)}.story-copy>p:not(.eyebrow){max-width:550px;color:var(--muted);line-height:1.9}.site-footer{padding:55px 8vw 25px;background:#07070a}.footer-top{display:flex;align-items:end;justify-content:space-between;padding-bottom:45px}.footer-top p{color:var(--muted);font-size:11px;letter-spacing:.14em}.footer-bottom{border-top:1px solid var(--line);padding-top:20px;display:flex;justify-content:space-between;color:#777180;font-size:9px;letter-spacing:.16em}
@media(max-width:750px){.site-header{height:70px;padding:0 5vw}.wordmark{font-size:23px}.desktop-nav{display:none}.header-actions{gap:14px;font-size:9px}.hero{min-height:620px;padding:85px 7vw 75px;align-items:flex-start}.hero h1{font-size:clamp(48px,13vw,75px)}.hero-art{width:260px;height:260px;right:-40px;top:48%;opacity:.8}.hero-monogram{font-size:120px}.hero-bottom{left:7vw;right:7vw;font-size:7px}.section-wrap{padding:65px 6vw}.section-heading{align-items:start;gap:15px}.section-heading h2{font-size:35px}.product-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:24px 12px}.product-info{font-size:11px;flex-direction:column;gap:5px}.story{grid-template-columns:1fr;gap:25px}.story-mark{font-size:150px}.footer-top{display:block}.footer-top p{margin-top:18px}.footer-bottom{font-size:8px;gap:15px}}

.product-layout{display:grid;grid-template-columns:1.1fr .9fr;gap:6vw;align-items:start}.main-product-image{width:100%;height:auto;display:block}.product-main h1{font:600 clamp(34px,5vw,58px) var(--font-head)}.product-price{font-size:20px}.product-description{color:var(--muted);line-height:1.8;margin:25px 0}.product-main select,.product-main input,.cart-row input{display:block;background:#171717;color:var(--text);border:1px solid var(--line);padding:12px;margin:8px 0 18px;max-width:100%}.cart-row{display:flex;gap:20px;align-items:center;padding:20px 0;border-bottom:1px solid var(--line)}.cart-row img{width:90px;height:110px;object-fit:cover}.cart-total{font-size:20px;margin:25px 0}@media(max-width:750px){.product-layout{grid-template-columns:1fr}}


/* HANKERZ — subtle dark shine finish */
:root {
  --shine-line: rgba(255,255,255,.16);
  --shine-soft: rgba(255,255,255,.055);
  --shine-glow: rgba(255,255,255,.12);
}

body {
  background-image:
    radial-gradient(ellipse at 50% -18%, rgba(255,255,255,.075), transparent 48%),
    linear-gradient(180deg, #0b0b0b 0%, #080808 58%, #050505 100%);
}

button, .button, a.button, .btn, .product-card, .card,
input, select, .header, .announcement-bar, .footer {
  transition: border-color .25s ease, box-shadow .25s ease,
              transform .25s ease, background-color .25s ease;
}

button, .button, a.button, .btn {
  background-image: linear-gradient(135deg, rgba(255,255,255,.13), rgba(255,255,255,.025) 55%, rgba(255,255,255,.08));
  border: 1px solid rgba(255,255,255,.24);
  box-shadow: inset 0 1px 0 rgba(255,255,255,.18),
              0 5px 18px rgba(0,0,0,.38);
}

button:hover, .button:hover, a.button:hover, .btn:hover {
  border-color: rgba(255,255,255,.58);
  box-shadow: inset 0 1px 0 rgba(255,255,255,.25),
              0 0 22px rgba(255,255,255,.10),
              0 9px 24px rgba(0,0,0,.48);
  transform: translateY(-2px);
}

.product-card, .card {
  background-image: linear-gradient(145deg, rgba(255,255,255,.045), transparent 42%);
  border: 1px solid rgba(255,255,255,.09);
  box-shadow: 0 10px 30px rgba(0,0,0,.28),
              inset 0 1px 0 rgba(255,255,255,.045);
}

.product-card:hover, .card:hover {
  border-color: rgba(255,255,255,.25);
  box-shadow: 0 14px 36px rgba(0,0,0,.42),
              0 0 24px rgba(255,255,255,.055),
              inset 0 1px 0 rgba(255,255,255,.08);
  transform: translateY(-3px);
}

input, select {
  background: linear-gradient(180deg, rgba(255,255,255,.055), rgba(255,255,255,.018));
  border-color: rgba(255,255,255,.15);
  box-shadow: inset 0 1px 5px rgba(0,0,0,.45);
}

input:focus, select:focus {
  outline: none;
  border-color: rgba(255,255,255,.48);
  box-shadow: 0 0 0 3px rgba(255,255,255,.055),
              0 0 18px rgba(255,255,255,.07);
}

img {
  transition: filter .3s ease, transform .4s ease;
}

.product-card:hover img, .card:hover img {
  filter: brightness(1.08) contrast(1.03);
}

hr, .divider {
  border-color: rgba(255,255,255,.12);
}

::selection {
  color: #080808;
  background: #e8e8e8;
}
