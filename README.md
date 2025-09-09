index.html 

<!doctype html>
<html lang="mr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>BABA ENTERPRISES - हल्दी आणि मिर्चीचे होलसेल व्यापारी</title>
  <meta name="description" content="BABA ENTERPRISES - Turmeric & Chili Wholesaler" />
  <style>
    :root{--accent:#d35400;--dark:#222;--muted:#666}
    *{box-sizing:border-box}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Noto Sans Marathi',sans-serif;margin:0;color:var(--dark);line-height:1.5}
    header{background:linear-gradient(90deg,#fff 0%, #fff 60%, rgba(211,84,0,0.06) 100%);padding:18px 20px;border-bottom:1px solid #eee;display:flex;align-items:center;justify-content:space-between}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:56px;height:56px;border-radius:8px;background:var(--accent);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:18px}
    nav a{margin-left:16px;text-decoration:none;color:var(--dark);font-weight:600}
    .hero{padding:48px 20px;display:grid;grid-template-columns:1fr;gap:20px;align-items:center}
    .hero-inner{max-width:980px;margin:0 auto;display:flex;flex-direction:column;gap:18px}
    h1{font-size:28px;margin:0}
    p.lead{margin:0;color:var(--muted)}
    .cta{display:flex;gap:12px;margin-top:8px}
    .btn{background:var(--accent);color:#fff;padding:12px 18px;border-radius:8px;text-decoration:none;font-weight:700}
    .secondary{background:#fff;border:2px solid var(--accent);color:var(--accent);padding:10px 16px;border-radius:8px;text-decoration:none;font-weight:700}
    .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px;padding:20px;max-width:1100px;margin:0 auto}
    .card{padding:16px;border-radius:10px;border:1px solid #eee;background:#fff}
    .card h3{margin:0 0 8px 0}
    section{padding:24px 12px}
    footer{padding:18px 12px;background:#fafafa;border-top:1px solid #eee;text-align:center}
    .contact{max-width:800px;margin:0 auto;display:grid;grid-template-columns:1fr;gap:12px}
    label{font-weight:600;margin-bottom:6px;display:block}
    input,textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #ddd}
    @media(min-width:800px){
      .hero{padding:64px 20px}
      .hero-inner{flex-direction:row;align-items:center;justify-content:space-between}
      h1{font-size:36px}
      .hero-copy{max-width:60%}
      .hero-card{max-width:36%;}
      .contact{grid-template-columns:1fr 1fr}
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">BE</div>
      <div>
        <div style="font-weight:800">BABA ENTERPRISES</div>
        <div style="font-size:13px;color:var(--muted)">हल्दी आणि मिर्चीचे होलसेल व्यापारी</div>
      </div>
    </div>
    <nav>
      <a href="#about">आमच्याबद्दल</a>
      <a href="#products">उत्पादनं</a>
      <a href="#contact">संपर्क</a>
    </nav>
  </header>

  <section class="hero">
    <div class="hero-inner">
      <div class="hero-copy">
        <h1>ताजे हळदी व तिखट मिरची - थेट होलसेल किंमतींमध्ये</h1>
        <p class="lead">BABA ENTERPRISES येथे आम्ही दर्जेदार हळदी आणि मिरचीचा मोठ्या प्रमाणावर पुरवठा करतो. कृषीकडून थेट गोळा करून वेळेवर आणि विश्वासार्ह पद्धतीने वितरण.</p>
        <div class="cta">
          <a class="btn" href="#contact">आता संपर्क करा</a>
          <a class="secondary" href="#products">आमची उत्पादने पाहा</a>
        </div>
      </div>
      <div class="hero-card card" id="hero-images">
        <h3>संपर्क</h3>
        <p style="margin:6px 0;font-weight:700">फोन: 8104569495</p>
        <p style="margin:6px 0;color:var(--muted)">GST: 27ABBFB6305M1ZF</p>
        <p style="margin:8px 0 0 0;color:var(--muted);font-size:14px">विक्री आणि थोक ऑर्डरसाठी आम्हाला कॉल करा किंवा मेसेज करा.</p>
      </div>
    </div>
  </section>

  <section id="about">
    <div style="max-width:1000px;margin:0 auto">
      <h2>आमच्याबद्दल</h2>
      <p>BABA ENTERPRISES हे एक पारंपरिक आणि विश्वासार्ह हॉलसेल बिझनेस आहे जे हळदी व मिरचीच्या पुरवठ्यात तज्ज्ञ आहे. आम्ही दर्जा, स्वच्छता आणि वेळेवर वितरण यांवर प्राधान्य देतो.</p>
    </div>
  </section>

  <section id="products">
    <div class="cards">
      <div class="card">
        <h3>हळदी (Turmeric)</h3>
        <p>ताजे, सुगंधी हळदीचे विविध प्रकार - लोट, काप आणि पावडर स्वरुपात उपलब्ध.</p>
      </div>
      <div class="card">
        <h3>मिरची (Chili)</h3>
        <p>स्थापित प्रजातींच्या तिखट व मध्यम तिखट मिरच्या - पावडर आणि पूर्ण स्वरूपात.</p>
      </div>
      <div class="card">
        <h3>कस्टम पॅकिंग</h3>
        <p>ग्राहकाच्या गरजेनुसार पॅकिंग व ब्रँडिंग सेवा उपलब्ध.</p>
      </div>
      <div class="card">
        <h3>लॉजिस्टिक्स</h3>
        <p>देशीय आणि राज्य पातळीवर वेअरहाऊस व वितरण व्यवस्था.</p>
      </div>
    </div>
  </section>

  <section id="contact">
    <div style="max-width:1000px;margin:0 auto">
      <h2>संपर्क साधा</h2>
      <div class="contact">
        <div>
          <p style="margin:6px 0;font-weight:700">फोन: 8104569495</p>
          <p style="margin:6px 0;color:var(--muted)">GST: 27ABBFB6305M1ZF</p>
          <p style="margin:12px 0 0 0">पत्ता: (आपला पत्ता येथे द्या)</p>
          <p style="margin:6px 0;font-weight:700">ईमेल: <a href="mailto:babaenterprises@gmail.com">babaenterprises@gmail.com</a></p>
        </div>
        <form onsubmit="handleSubmit(event)">
          <label for="name">नाव</label>
          <input id="name" name="name" placeholder="आपले नाव" required />
          <label for="phone">फोन नंबर</label>
          <input id="phone" name="phone" placeholder="आपला फोन" required />
          <label for="message">संदेश / ऑर्डर तपशील</label>
          <textarea id="message" name="message" rows="4" placeholder="तुमचा संदेश लिहा"></textarea>
          <div style="margin-top:10px;display:flex;gap:8px">
            <button class="btn" type="submit">पाठवा</button>
            <a class="secondary" href="tel:8104569495">आता कॉल करा</a>
          </div>
        </form>
      </div>
    </div>
  </section>

  <footer>
    <div style="max-width:1000px;margin:0 auto">© <strong>BABA ENTERPRISES</strong> — हल्दी आणि मिर्चीचे होलसेल व्यापारी • GST: 27ABBFB6305M1ZF</div>
  </footer>

  <script>
    function handleSubmit(e){
      e.preventDefault();
      const name=document.getElementById('name').value.trim();
      const phone=document.getElementById('phone').value.trim();
      const message=document.getElementById('message').value.trim();
      if(!name||!phone){alert('कृपया नाव व फोन नंबर भरा');return}
      const subject=encodeURIComponent('वेबसाईट संपर्क — '+name);
      const body=encodeURIComponent('नाव: '+name+'\\nफोन: '+phone+'\\n\\nसंदेश:\\n'+message);
      window.location.href='mailto:babaenterprises@gmail.com?subject='+subject+'&body='+body;
    }

    // Function to insert hero images if user uploads them later
    function addHeroImages(urls){
      const container = document.getElementById('hero-images');
      if(!container) return;
      const gallery = document.createElement('div');
      gallery.style.display = 'grid';
      gallery.style.gridTemplateColumns = '1fr';
      gallery.style.gap = '8px';
      urls.forEach(u=>{
        const img = document.createElement('img');
        img.src = u;
        img.alt = 'Product image';
        img.style.width = '100%';
        img.style.borderRadius = '8px';
        gallery.appendChild(img);
      });
      container.insertBefore(gallery, container.firstChild);
    }
  </script>
</body>
</html>

