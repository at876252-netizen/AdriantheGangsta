# AdriantheGangsta
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
n  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Adrian’s Gift Hub</title>
  <style>
    :root {
      --bg: #0f1724;
      --card: #0b1220;
      --accent: #7c3aed;
      --muted: #94a3b8;
      --glass: rgba(255,255,255,0.04);
    }
    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, 'Helvetica Neue', Arial;
      background: linear-gradient(180deg, #071124 0%, #081428 100%);
      color: #e6eef8;
      margin: 0;
      padding: 32px;
    }
    .container { max-width: 980px; margin: 0 auto; }
    header { display: flex; gap: 16px; align-items: center; margin-bottom: 24px; }
    .avatar {
      width: 84px; height: 84px; border-radius: 12px;
      background: var(--glass);
      display: flex; align-items: center; justify-content: center;
      font-weight: 700; color: var(--accent); font-size: 24px;
    }
    h1 { margin: 0; font-size: 28px; }
    p.lead { color: var(--muted); margin: 6px 0 0; }
    .grid {
      display: grid;
      grid-template-columns: 1fr 340px;
      gap: 20px;
      margin-top: 18px;
    }
    .card {
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      padding: 18px;
      border-radius: 14px;
      box-shadow: 0 6px 18px rgba(2,6,23,0.6);
    }
    .facts li {
      margin: 10px 0;
      padding-left: 26px;
      position: relative;
    }
    .facts li:before {
      content: '';
      position: absolute;
      left: 0; top: 8px;
      width: 14px; height: 14px;
      border-radius: 4px;
      background: var(--accent);
    }
    .images { display: flex; flex-direction: column; gap: 12px; }
    .images img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,0.04);
    }
    .cta { display: flex; gap: 8px; margin-top: 12px; }
    .btn {
      background: var(--accent);
      color: white;
      padding: 10px 12px;
      border-radius: 10px;
      text-decoration: none;
      font-weight: 600;
    }
    footer {
      color: var(--muted);
      text-align: center;
      margin-top: 28px;
      font-size: 13px;
    }
    @media (max-width: 880px) {
      .grid { grid-template-columns: 1fr; }
      .images img { height: 220px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="avatar">AT</div>
      <div>
        <h1>Adrian’s Gift Hub</h1>
        <p class="lead">A small showcase of interests and gift ideas — martial arts, music, and English literature.</p>
      </div>
    </header>

    <div class="grid">
      <main class="card">
        <h2>About Adrian</h2>
        <p class="lead" style="margin-top:8px">A few quick facts you asked to include.</p>
        <ul class="facts" style="margin-top:12px">
          <li>I enjoy martial arts — training, watching, and the discipline that comes with it.</li>
          <li>I am really fond of music and I play the guitar — both electric and acoustic.</li>
          <li>My favorite subject is English — literature, writing, and reading are passions.</li>
        </ul>

        <section style="margin-top:18px">
          <h3>Gift idea notes</h3>
          <p class="lead" style="margin-top:8px">Use the images on the right as inspiration for gift selection. Click the button to download a printable gift list (simple text file).</p>
          <div class="cta">
            <a class="btn" id="downloadBtn" href="#">Download gift list</a>
            <a class="btn" style="background:#2563eb" href="#" id="editBtn">Edit details</a>
          </div>
        </section>
      </main>

      <aside class="card">
        <h3 style="margin-top:0">Images / Visuals</h3>
        <div class="images">
          <figure>
            <img id="img1" src="https://mmafighting.com/wp-content/uploads/2025/10/Alex-Pereira-Vs-Magomed-Ankalaev.jpg" alt="Alex Pereira vs Magomed Ankalaev" />
            <figcaption style="color:var(--muted);font-size:13px;margin-top:6px">Alex Pereira fighting Magomed Ankalaev</figcaption>
          </figure>
          <figure>
            <img id="img2" src="https://orangewoodguitars.com/products/brooklyn-spruce-guitar.jpg" alt="Guitar" />
            <figcaption style="color:var(--muted);font-size:13px;margin-top:6px">A guitar</figcaption>
          </figure>
          <figure>
            <img id="img3" src="https://www.ufc.com/sites/default/files/styles/media_crop/public/2025-09/UFC320-EventArt_0.jpg" alt="By default English literature (placeholder)" />
            <figcaption style="color:var(--muted);font-size:13px;margin-top:6px">English literature / books (placeholder)</figcaption>
          </figure>
        </div>
        <p style="color:var(--muted);font-size:13px;margin-top:12px">Tip: change the <code>src</code> in the <code>img</code> tags if you have better images.</p>
      </aside>
    </div>

    <footer>
      Built with ❤️ — edit the HTML to personalize further.
    </footer>
  </div>

<script>
  const downloadBtn = document.getElementById('downloadBtn');
  const editBtn = document.getElementById('editBtn');

  downloadBtn.addEventListener('click', (e) => {
    e.preventDefault();
    const facts = Array.from(document.querySelectorAll('.facts li'))
                      .map(li => li.textContent.trim())
                      .join('\\n');
    const content = `Gift list for Adrian\\n\\nFacts:\\n${facts}\\n\\nIdeas:\\n- Martial arts gear or class pass\\n- Guitar accessories (strings, strap) or lessons\\n- Special edition English literature books or a bookstore gift card`;
    const blob = new Blob([content], { type: 'text/plain' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'adrian-gift-list.txt';
    document.body.appendChild(a); a.click(); a.remove();
    URL.revokeObjectURL(url);
  });

  editBtn.addEventListener('click', (e) => {
    e.preventDefault();
    const items = document.querySelectorAll('.facts li');
    items.forEach(li => {
      const current = li.textContent.trim();
      const input = document.createElement('input');
      input.value = current;
      input.style.width = '100%';
      input.style.fontSize = '15px';
      li.textContent = '';
      li.appendChild(input);
      input.addEventListener('blur', () => {
        li.textContent = input.value || current;
      });
    });
    setTimeout(() => {
      const first = document.querySelector('.facts li input');
      if (first) first.focus();
    }, 50);
  });
</script>
</body>
</html>
