<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HANKERZZ | Gaming & Tech</title>
  <style>
    :root {
      --orange: #ff5a1f;
      --black: #080808;
      --panel: #141414;
      --text: #f5f5f5;
      --muted: #b8b8b8;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: var(--black);
      color: var(--text);
      font-family: Arial, sans-serif;
    }
    a { color: inherit; text-decoration: none; }

    header {
      position: sticky;
      top: 0;
      z-index: 5;
      background: #090909;
      border-bottom: 1px solid #292929;
    }
    nav {
      max-width: 1150px;
      margin: auto;
      padding: 17px 22px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
    }
    .logo {
      font-size: 25px;
      font-weight: 900;
      letter-spacing: 2px;
    }
    .logo span, .orange { color: var(--orange); }
    .links { display: flex; gap: 25px; color: #ddd; }
    .links a:hover { color: var(--orange); }
    .button {
      display: inline-block;
      padding: 12px 19px;
      border: 1px solid var(--orange);
      background: var(--orange);
      color: white;
      font-weight: bold;
      cursor: pointer;
    }
    .button:hover { background: transparent; color: var(--orange); }

    .hero {
      min-height: 570px;
      display: flex;
      align-items: center;
      background:
        linear-gradient(90deg, #080808 10%, rgba(8,8,8,.8) 55%, rgba(8,8,8,.25)),
        url("https://images.unsplash.com/photo-1593305841991-05c297ba4575?auto=format&fit=crop&w=1800&q=85")
        center/cover;
    }
    .hero-content {
      max-width: 1150px;
      width: 100%;
      margin: auto;
      padding: 70px 22px;
    }
    .eyebrow {
      color: var(--orange);
      text-transform: uppercase;
      font-size: 13px;
      font-weight: bold;
      letter-spacing: 3px;
    }
    h1 {
      max-width: 650px;
      margin: 16px 0;
      font-size: clamp(42px, 7vw, 78px);
      line-height: 1.03;
      text-transform: uppercase;
    }
    .hero p {
      max-width: 510px;
      color: #ddd;
      font-size: 19px;
      line-height: 1.6;
      margin-bottom: 27px;
    }

    .section {
      max-width: 1150px;
      margin: auto;
      padding: 65px 22px;
    }
    .section-title {
      margin: 0 0 26px;
      font-size: clamp(27px, 4vw, 38px);
      text-transform: uppercase;
    }
    .section-title span { color: var(--orange); }

    .categories, .products {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
    }
    .category {
      min-height: 190px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      justify-content: end;
      background: linear-gradient(0deg, #111, #222);
      border: 1px solid #303030;
      transition: .2s;
    }
    .category:hover, .product:hover {
      border-color: var(--orange);
      transform: translateY(-4px);
    }
    .category .symbol {
      color: var(--orange);
      font-size: 35px;
      margin-bottom: auto;
    }
    .category h3 { margin: 12px 0 5px; }
    .category p { margin: 0; color: var(--muted); }

    .product {
      background: var(--panel);
      border: 1px solid #2b2b2b;
      transition: .2s;
    }
    .product-image {
      min-height: 175px;
      display: grid;
      place-items: center;
      background: radial-gradient(circle, #34221b, #151515 70%);
      color: var(--orange);
      font-size: 50px;
    }
    .product-info { padding: 16px; }
    .product-info small { color: var(--orange); }
    .product-info h3 { min-height: 40px; font-size: 16px; }
    .price-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .price { font-size: 20px; font-weight: bold; }
    .add {
      padding: 8px 10px;
      border: 1px solid var(--orange);
      background: transparent;
      color: white;
      cursor: pointer;
    }

    .about {
      padding: 42px;
      border: 1px solid #63321e;
      background: linear-gradient(110deg, #19110d, #101010);
    }
    .about p {
      max-width: 850px;
      color: #ccc;
      font-size: 18px;
      line-height: 1.7;
    }

    footer {
      padding: 25px 22px;
      border-top: 1px solid #292929;
      color: #aaa;
      text-align: center;
    }

    @media (max-width: 760px) {
      .links { display: none; }
      .categories, .products { grid-template-columns: repeat(2, 1fr); }
      .hero { min-height: 500px; background-position: 60% center; }
    }
    @media (max-width: 430px) {
      .categories, .products { gap: 10px; }
      .category { min-height: 155px; padding: 14px; }
      .product-image { min-height: 135px; }
      .about { padding: 25px; }
      nav { padding-inline: 15px; }
      .logo { font-size: 21px; }
    }
  </style>
</head>
<body>

  <header>
    <nav>
      <a class="logo" href="#">卄 <span>HANKERZZ</span></a>
      <div class="links">
        <a href="#home">Home</a>
        <a href="#categories">Categories</a>
        <a href="#products">Products</a>
        <a href="#about">About Us</a>
      </div>
      <a class="button" href="#products">SHOP NOW</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content">
        <div class="eyebrow">Gaming • Electronics • Tech</div>
        <h1>Gear up.<br>Game <span class="orange">on.</span></h1>
        <p>Upgrade your gaming setup with the latest consoles, accessories and tech—at prices made for every player.</p>
        <a class="button" href="#products">EXPLORE PRODUCTS</a>
      </div>
    </section>

    <section class="section" id="categories">
      <div class="eyebrow">Find your next upgrade</div>
      <h2 class="section-title">Shop by <span>category</span></h2>
      <div class="categories">
        <a class="category" href="#products">
          <span class="symbol">◈</span>
          <h3>Gaming Consoles</h3>
          <p>Play your way</p>
        </a>
        <a class="category" href="#products">
          <span class="symbol">⌨</span>
          <h3>Gaming Accessories</h3>
          <p>Build your setup</p>
        </a>
        <a class="category" href="#products">
          <span class="symbol">♫</span>
          <h3>Audio</h3>
          <p>Hear every detail</p>
        </a>
        <a class="category" href="#products">
          <span class="symbol">▣</span>
          <h3>Electronics</h3>
          <p>Tech for everyday</p>
        </a>
      </div>
    </section>

    <section class="section" id="products">
      <div class="eyebrow">Player favourites</div>
      <h2 class="section-title">Featured <span>products</span></h2>
      <div class="products">
        <article class="product">
          <div class="product-image">🎮</div>
          <div class="product-info">
            <small>GAMING</small>
            <h3>Wireless Gaming Controller</h3>
            <div class="price-row"><span class="price">R 899</span><button class="add">VIEW</button></div>
          </div>
        </article>
        <article class="product">
          <div class="product-image">🎧</div>
          <div class="product-info">
            <small>ACCESSORIES</small>
            <h3>Pro Gaming Headset</h3>
            <div class="price-row"><span class="price">R 1,299</span><button class="add">VIEW</button></div>
          </div>
        </article>
        <article class="product">
          <div class="product-image">⌨</div>
          <div class="product-info">
            <small>PC GAMING</small>
            <h3>RGB Mechanical Keyboard</h3>
            <div class="price-row"><span class="price">R 1,499</span><button class="add">VIEW</button></div>
          </div>
        </article>
        <article class="product">
          <div class="product-image">🖱</div>
          <div class="product-info">
            <small>PC GAMING</small>
            <h3>Precision Gaming Mouse</h3>
            <div class="price-row"><span class="price">R 699</span><button class="add">VIEW</button></div>
          </div>
        </article>
      </div>
    </section>

    <section class="section" id="about">
      <div class="about">
        <div class="eyebrow">Welcome to HANKERZZ</div>
        <h2 class="section-title">More play. <span>More tech.</span></h2>
        <p>HANKERZZ brings gaming and technology together in one place. Discover consoles, accessories, audio and everyday tech from trusted brands. Our goal is to make your next upgrade easier, with great choice, dependable service and competitive prices.</p>
      </div>
    </section>
  </main>

  <footer id="contact">
    © 2026 HANKERZZ · Gaming & Technology · Contact: hello@hankerzz.com
  </footer>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HANKERZZ | Gaming & Tech</title>
  <style>
    :root {
      --orange: #ff5a1f;
      --black: #080808;
      --panel: #141414;
      --text: #f5f5f5;
      --muted: #b8b8b8;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: var(--black);
      color: var(--text);
      font-family: Arial, sans-serif;
    }
    a { color: inherit; text-decoration: none; }

    header {
      position: sticky;
      top: 0;
      z-index: 5;
      background: #090909;
      border-bottom: 1px solid #292929;
    }
    nav {
      max-width: 1150px;
      margin: auto;
      padding: 17px 22px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
    }
    .logo {
      font-size: 25px;
      font-weight: 900;
      letter-spacing: 2px;
    }
    .logo span, .orange { color: var(--orange); }
    .links { display: flex; gap: 25px; color: #ddd; }
    .links a:hover { color: var(--orange); }
    .button {
      display: inline-block;
      padding: 12px 19px;
      border: 1px solid var(--orange);
      background: var(--orange);
      color: white;
      font-weight: bold;
      cursor: pointer;
    }
    .button:hover { background: transparent; color: var(--orange); }

    .hero {
      min-height: 570px;
      display: flex;
      align-items: center;
      background:
        linear-gradient(90deg, #080808 10%, rgba(8,8,8,.8) 55%, rgba(8,8,8,.25)),
        url("https://images.unsplash.com/photo-1593305841991-05c297ba4575?auto=format&fit=crop&w=1800&q=85")
        center/cover;
    }
    .hero-content {
      max-width: 1150px;
      width: 100%;
      margin: auto;
      padding: 70px 22px;
    }
    .eyebrow {
      color: var(--orange);
      text-transform: uppercase;
      font-size: 13px;
      font-weight: bold;
      letter-spacing: 3px;
    }
    h1 {
      max-width: 650px;
      margin: 16px 0;
      font-size: clamp(42px, 7vw, 78px);
      line-height: 1.03;
      text-transform: uppercase;
    }
    .hero p {
      max-width: 510px;
      color: #ddd;
      font-size: 19px;
      line-height: 1.6;
      margin-bottom: 27px;
    }

    .section {
      max-width: 1150px;
      margin: auto;
      padding: 65px 22px;
    }
    .section-title {
      margin: 0 0 26px;
      font-size: clamp(27px, 4vw, 38px);
      text-transform: uppercase;
    }
    .section-title span { color: var(--orange); }

    .categories, .products {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
    }
    .category {
      min-height: 190px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      justify-content: end;
      background: linear-gradient(0deg, #111, #222);
      border: 1px solid #303030;
      transition: .2s;
    }
    .category:hover, .product:hover {
      border-color: var(--orange);
      transform: translateY(-4px);
    }
    .category .symbol {
      color: var(--orange);
      font-size: 35px;
      margin-bottom: auto;
    }
    .category h3 { margin: 12px 0 5px; }
    .category p { margin: 0; color: var(--muted); }

    .product {
      background: var(--panel);
      border: 1px solid #2b2b2b;
      transition: .2s;
    }
    .product-image {
      min-height: 175px;
      display: grid;
      place-items: center;
      background: radial-gradient(circle, #34221b, #151515 70%);
      color: var(--orange);
      font-size: 50px;
    }
    .product-info { padding: 16px; }
    .product-info small { color: var(--orange); }
    .product-info h3 { min-height: 40px; font-size: 16px; }
    .price-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .price { font-size: 20px; font-weight: bold; }
    .add {
      padding: 8px 10px;
      border: 1px solid var(--orange);
      background: transparent;
      color: white;
      cursor: pointer;
    }

    .about {
      padding: 42px;
      border: 1px solid #63321e;
      background: linear-gradient(110deg, #19110d, #101010);
    }
    .about p {
      max-width: 850px;
      color: #ccc;
      font-size: 18px;
      line-height: 1.7;
    }

    footer {
      padding: 25px 22px;
      border-top: 1px solid #292929;
      color: #aaa;
      text-align: center;
    }

    @media (max-width: 760px) {
      .links { display: none; }
      .categories, .products { grid-template-columns: repeat(2, 1fr); }
      .hero { min-height: 500px; background-position: 60% center; }
    }
    @media (max-width: 430px) {
      .categories, .products { gap: 10px; }
      .category { min-height: 155px; padding: 14px; }
      .product-image { min-height: 135px; }
      .about { padding: 25px; }
      nav { padding-inline: 15px; }
      .logo { font-size: 21px; }
    }
  </style>
</head>
<body>

  <header>
    <nav>
      <a class="logo" href="#">卄 <span>HANKERZZ</span></a>
      <div class="links">
        <a href="#home">Home</a>
        <a href="#categories">Categories</a>
        <a href="#products">Products</a>
        <a href="#about">About Us</a>
      </div>
      <a class="button" href="#products">SHOP NOW</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-content">
        <div class="eyebrow">Gaming • Electronics • Tech</div>
        <h1>Gear up.<br>Game <span class="orange">on.</span></h1>
        <p>Upgrade your gaming setup with the latest consoles, accessories and tech—at prices made for every player.</p>
        <a class="button" href="#products">EXPLORE PRODUCTS</a>
      </div>
    </section>

    <section class="section" id="categories">
      <div class="eyebrow">Find your next upgrade</div>
      <h2 class="section-title">Shop by <span>category</span></h2>
      <div class="categories">
        <a class="category" href="#products">
          <span class="symbol">◈</span>
          <h3>Gaming Consoles</h3>
          <p>Play your way</p>
        </a>
        <a class="category" href="#products">
          <span class="symbol">⌨</span>
          <h3>Gaming Accessories</h3>
          <p>Build your setup</p>
        </a>
        <a class="category" href="#products">
          <span class="symbol">♫</span>
          <h3>Audio</h3>
          <p>Hear every detail</p>
        </a>
        <a class="category" href="#products">
          <span class="symbol">▣</span>
          <h3>Electronics</h3>
          <p>Tech for everyday</p>
        </a>
      </div>
    </section>

    <section class="section" id="products">
      <div class="eyebrow">Player favourites</div>
      <h2 class="section-title">Featured <span>products</span></h2>
      <div class="products">
        <article class="product">
          <div class="product-image">🎮</div>
          <div class="product-info">
            <small>GAMING</small>
            <h3>Wireless Gaming Controller</h3>
            <div class="price-row"><span class="price">R 899</span><button class="add">VIEW</button></div>
          </div>
        </article>
        <article class="product">
          <div class="product-image">🎧</div>
          <div class="product-info">
            <small>ACCESSORIES</small>
            <h3>Pro Gaming Headset</h3>
            <div class="price-row"><span class="price">R 1,299</span><button class="add">VIEW</button></div>
          </div>
        </article>
        <article class="product">
          <div class="product-image">⌨</div>
          <div class="product-info">
            <small>PC GAMING</small>
            <h3>RGB Mechanical Keyboard</h3>
            <div class="price-row"><span class="price">R 1,499</span><button class="add">VIEW</button></div>
          </div>
        </article>
        <article class="product">
          <div class="product-image">🖱</div>
          <div class="product-info">
            <small>PC GAMING</small>
            <h3>Precision Gaming Mouse</h3>
            <div class="price-row"><span class="price">R 699</span><button class="add">VIEW</button></div>
          </div>
        </article>
      </div>
    </section>

    <section class="section" id="about">
      <div class="about">
        <div class="eyebrow">Welcome to HANKERZZ</div>
        <h2 class="section-title">More play. <span>More tech.</span></h2>
        <p>HANKERZZ brings gaming and technology together in one place. Discover consoles, accessories, audio and everyday tech from trusted brands. Our goal is to make your next upgrade easier, with great choice, dependable service and competitive prices.</p>
      </div>
    </section>
  </main>

  <footer id="contact">
    © 2026 HANKERZZ · Gaming & Technology · Contact: hello@hankerzz.com
  </footer>

</body>
</html>
