<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Your Name — Companion Services (18+)</title>
  <meta name="description" content="Professional companion services. 18+ only. Contact for bookings." />
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial;line-height:1.5;color:#111;margin:0;padding:0;background:#f7f7f8}
    .container{max-width:900px;margin:48px auto;padding:24px;background:#fff;border-radius:10px;box-shadow:0 6px 20px rgba(0,0,0,0.06)}
    header{display:flex;align-items:center;gap:16px}
    .avatar{width:110px;height:110px;border-radius:10px;background:#ddd;flex-shrink:0}
    h1{margin:0;font-size:1.8rem}
    p.lead{margin:8px 0;color:#444}
    .grid{display:grid;grid-template-columns:1fr 300px;gap:20px;margin-top:20px}
    .card{padding:14px;border-radius:8px;background:#fafafa;border:1px solid #eee}
    .btn{display:inline-block;padding:10px 14px;border-radius:8px;text-decoration:none;background:#111;color:#fff}
    footer{font-size:0.9rem;color:#666;margin-top:18px;text-align:center}
    @media(max-width:880px){.grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <main class="container" role="main">
    <header>
      <div class="avatar" aria-hidden="true"></div>
      <div>
        <h1>Your Name — Companion (18+)</h1>
        <p class="lead">Discreet, professional companionship. Based in [City]. Available for travel & private bookings. 18+ only.</p>
        <p style="margin:6px 0"><a class="btn" href="#contact">Book / Contact</a></p>
      </div>
    </header>

    <section class="grid" aria-labelledby="services-heading">
      <div>
        <div class="card">
          <h2 id="services-heading">Services</h2>
          <ul>
            <li>Companion for events & travel</li>
            <li>Private bookings — hourly & overnight</li>
            <li>Custom experiences by request</li>
          </ul>
          <p>Rates provided on inquiry. All meetings are by appointment only. Respectful conduct expected from both parties.</p>
        </div>

        <div class="card" style="margin-top:14px">
          <h2>About</h2>
          <p>Short professional bio: who you are, languages, personality highlights (discreet, punctual, well-travelled). Keep it tasteful and non-explicit.</p>
        </div>

        <div class="card" style="margin-top:14px">
          <h2>Safety & Terms</h2>
          <p>All clients must be 18+. No illegal activities. ID verification may be required before booking. No refunds for cancellations less than 24 hours unless agreed.</p>
        </div>
      </div>

      <aside>
        <div class="card">
          <h3>Contact</h3>
          <p id="contact">Email: <a href="mailto:your.email@example.com">your.email@example.com</a></p>
          <p>Or message via [Signal/Telegram/other] — add your details here.</p>
          <p style="margin-top:12px"><a class="btn" href="mailto:your.email@example.com?subject=Booking%20Enquiry">Request Booking</a></p>
        </div>

        <div class="card" style="margin-top:14px">
          <h3>Gallery</h3>
          <p>Use tasteful, non-identifying photos. Replace with your images or placeholders.</p>
        </div>
      </aside>
    </section>

    <footer>
      <p>&copy; <span id="year"></span> Your Name — 18+ only. Please check local laws before booking.</p>
    </footer>
  </main>

  <script>document.getElementById('year').textContent=new Date().getFullYear()</script>
</body>
</html>
