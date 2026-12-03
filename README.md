<html lang="en-AU">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PayBridge | Student shopping, delivery and cash support</title>
<meta name="description" content="PayBridge is a student-run personal shopping, delivery and short-term cash support service based at school.">
<style>
:root{--bg:#eef2f5;--surface:#fff;--text:#0f2a43;--muted:#52657a;--line:#d5dee6;--brand:#165f73;--on-brand:#fff;--accent:#f2b134}
@media (prefers-color-scheme:dark){:root{--bg:#0b1a2a;--surface:#112338;--text:#e6eef6;--muted:#9db0c4;--line:#25405c;--brand:#5cc0d2;--on-brand:#0b1a2a}}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;background:var(--bg);color:var(--text);line-height:1.65}
a{color:var(--brand)}
a:focus-visible,button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible,summary:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.wrap{max-width:960px;margin:0 auto;padding:0 20px}
h1,h2,h3{font-family:Georgia,"Times New Roman",serif;line-height:1.2}
header.site{background:var(--surface);border-bottom:1px solid var(--line)}
header.site .wrap{display:flex;align-items:center;justify-content:space-between;gap:16px;padding-top:14px;padding-bottom:14px}
.logo{font-family:Georgia,"Times New Roman",serif;font-weight:700;font-size:1.4rem;text-decoration:none;color:var(--text)}
.logo b{color:var(--brand)}
nav a{margin-left:18px;text-decoration:none;color:var(--muted);font-size:.95rem}
nav a:hover{color:var(--brand)}
.hero{padding:64px 0 0}
.hero h1{font-size:clamp(2.2rem,6.5vw,3.8rem);margin:0 0 16px;max-width:15ch}
.hero p{max-width:56ch;color:var(--muted);font-size:1.1rem;margin:0 0 26px}
.btn{display:inline-block;background:var(--brand);color:var(--on-brand);padding:12px 24px;border-radius:6px;font-weight:700;font-size:1rem;text-decoration:none;border:2px solid var(--brand);cursor:pointer;font-family:inherit}
.btn:hover{filter:brightness(1.1)}
.btn.ghost{background:transparent;color:var(--brand);margin-left:8px}
.bridge{margin-top:40px;color:var(--brand)}
.bridge svg{display:block;width:100%;height:auto}
.bridge .ends{display:flex;justify-content:space-between;color:var(--muted);font-size:.9rem;padding:6px 0 0;border-top:3px solid var(--accent)}
section{padding:56px 0 8px}
section h2{font-size:1.8rem;margin:0 0 8px}
.lead{color:var(--muted);margin:0 0 24px;max-width:60ch}
.rows{border-top:1px solid var(--line)}
.row{display:grid;grid-template-columns:200px 1fr;gap:8px 28px;padding:18px 0;border-bottom:1px solid var(--line)}
.row h3{margin:0;font-size:1.15rem}
.row p{margin:0;color:var(--muted)}
.tag{display:inline-block;background:var(--accent);color:#0f2a43;font-family:system-ui,sans-serif;font-size:.8rem;font-weight:700;padding:1px 10px;border-radius:999px;margin-left:6px;vertical-align:middle}
.notice{border-left:4px solid var(--accent);background:var(--surface);padding:14px 18px;margin:18px 0 0}
.why{columns:2;column-gap:40px;padding-left:20px}
.why li{break-inside:avoid;margin-bottom:10px}
.steps{list-style:none;padding:0;margin:0;counter-reset:s}
.steps li{counter-increment:s;position:relative;padding:12px 0 12px 52px;border-bottom:1px solid var(--line)}
.steps li::before{content:counter(s);position:absolute;left:0;top:10px;width:34px;height:34px;border-radius:50%;background:var(--brand);color:var(--on-brand);display:flex;align-items:center;justify-content:center;font-weight:700}
.table-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;background:var(--surface)}
th,td{padding:12px 16px;text-align:left;border-bottom:1px solid var(--line)}
td{color:var(--brand);font-weight:600}
th{background:var(--brand);color:var(--on-brand)}
.rewards{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.rewards div{background:var(--surface);border-top:5px solid var(--accent);padding:20px}
.rewards h3{margin:0 0 6px}
.rewards p{margin:0;color:var(--muted)}
form{background:var(--surface);border:1px solid var(--line);padding:24px;display:grid;gap:16px}
label{font-weight:600;font-size:.95rem;display:grid;gap:4px}
input,select,textarea{font:inherit;padding:10px 12px;border-radius:6px;border:1px solid var(--line);background:var(--bg);color:var(--text);width:100%}
.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.check{display:flex;gap:10px;align-items:flex-start;font-weight:400}
.check input{width:auto;margin-top:6px}
#estimate{margin:0;color:var(--brand);font-weight:700;min-height:1.6em}
.small{color:var(--muted);font-size:.9rem;margin:0}
details{border-bottom:1px solid var(--line);padding:14px 0}
summary{cursor:pointer;font-weight:700}
details p{margin:8px 0 0;color:var(--muted)}
.contact p{margin:4px 0}
footer{margin-top:56px;border-top:1px solid var(--line);padding:26px 0;text-align:center;color:var(--muted);font-size:.9rem}
@media (max-width:700px){nav{display:none}.row{grid-template-columns:1fr}.why{columns:1}.btn.ghost{margin:10px 0 0}}
</style>
</head>
<body>

<header class="site">
  <div class="wrap">
    <a class="logo" href="#top">Pay<b>Bridge</b></a>
    <nav>
      <a href="#services">Services</a>
      <a href="#pricing">Pricing</a>
      <a href="#order">Order</a>
      <a href="#faq">FAQ</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main id="top">
  <div class="wrap">

    <div class="hero">
      <h1>Get what you want, delivered at school.</h1>
      <p>PayBridge is a student-run shopping and delivery service. Send us a link, we send you a quote, and we buy it, ship it and hand it over at school or at your door.</p>
      <a class="btn" href="#order">Request a quote</a>
      <a class="btn ghost" href="#pricing">See pricing</a>
      <div class="bridge">
        <svg viewBox="0 0 1000 130" fill="none" stroke="currentColor" stroke-width="3" aria-hidden="true">
          <path d="M0 110 Q125 110 250 30 Q500 150 750 30 Q875 110 1000 110"/>
          <path d="M250 30V120M750 30V120" stroke-width="6"/>
          <path d="M300 51.6V120M350 68.4V120M400 80.4V120M450 87.6V120M500 90V120M550 87.6V120M600 80.4V120M650 68.4V120M700 51.6V120" stroke-width="2"/>
        </svg>
        <div class="ends"><span>The online store</span><span>You, at school or at home</span></div>
      </div>
    </div>

    <section id="services">
      <h2>What we do</h2>
      <p class="lead">Five services, one simple fee structure.</p>
      <div class="rows">
        <div class="row"><h3>Personal shopping</h3><p>Found something online you can’t buy yourself? Send us the link and we’ll quote you. We purchase it, handle the shipping and pass it to you at school or deliver it to your door.</p></div>
        <div class="row"><h3>Gift sourcing</h3><p>Tell us who the gift is for, your budget and what they like. We source options, buy the gift, and can add wrapping and a card.</p></div>
        <div class="row"><h3>Bulk buying for school events</h3><p>Organising a formal, club event or fundraiser? We source items in bulk for a better price. Quotes are tailored to the size of the order.</p></div>
        <div class="row"><h3>Pickup and drop-off</h3><p>Forgot something? Need something collected from a shop or a friend’s place? We pick it up and deliver it to school or your door. Delivery fees depend on distance.</p></div>
        <div class="row"><h3>Short-term cash support <span class="tag">Coming soon</span></h3><p>Short on cash for lunch or something you need right now? We’re planning small short-term loans with a clear, upfront interest charge and a set repayment date. <a href="mailto:mcleodduncan3@gmail.com?subject=PayBridge%20lending%20interest">Register your interest</a> and we’ll tell you when it opens.</p></div>
      </div>
      <p class="notice">Lending launches once all required licensing and documentation is finalised. Terms, rates and repayment details will be listed here first, and nothing is lent until you’ve seen and agreed to the full terms in writing.</p>
    </section>

    <section>
      <h2>Why PayBridge</h2>
      <ul class="why">
        <li><strong>Convenient.</strong> We handle the buying, shipping and handover.</li>
        <li><strong>Fair, upfront pricing.</strong> One simple fee, and you see the full quote before you pay.</li>
        <li><strong>Student-run.</strong> We’re at school with you, so handovers are quick and easy.</li>
        <li><strong>Everyday items.</strong> Gifts, accessories and the things you actually want.</li>
        <li><strong>Rewards for regulars.</strong> The more you order, the less you pay.</li>
      </ul>
    </section>

    <section id="how">
      <h2>How it works</h2>
      <ol class="steps">
        <li>Fill in the <a href="#order">order form</a>, or call or email us.</li>
        <li>We send you a quote with the item price, our fee and delivery costs.</li>
        <li>You approve the quote and pay.</li>
        <li>We buy it and track the shipping.</li>
        <li>We hand it over at school or deliver it to your door.</li>
      </ol>
    </section>

    <section id="pricing">
      <h2>Pricing</h2>
      <p class="lead">Our fee is 10% of the item price, with a $5 minimum. Shipping and delivery costs are extra and shown in your quote.</p>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Item price</th><th>Our fee</th><th>Total (before shipping)</th></tr></thead>
          <tbody>
            <tr><td>$10</td><td>$5 (minimum fee)</td><td>$15</td></tr>
            <tr><td>$20</td><td>$5 (minimum fee)</td><td>$25</td></tr>
            <tr><td>$50</td><td>$5</td><td>$55</td></tr>
            <tr><td>$100</td><td>$10</td><td>$110</td></tr>
            <tr><td>$250</td><td>$25</td><td>$275</td></tr>
            <tr><td>$100, on your 5th order</td><td>$5 (50% off)</td><td>$105</td></tr>
            <tr><td>$400 bulk order</td><td>$32 (8% bulk rate)</td><td>$432</td></tr>
          </tbody>
        </table>
      </div>
    </section>

    <section id="rewards">
      <h2>Rewards</h2>
      <p class="lead">Regular customers and group orders pay less.</p>
      <div class="rewards">
        <div><h3>Loyalty deal</h3><p>Every 5th order gets 50% off our service fee (the $5 minimum still applies). We track your order count for you.</p></div>
        <div><h3>Bulk-order discount</h3><p>Group and event orders of $300 or more get a reduced fee of 8% instead of 10%. Ideal for formals, clubs and fundraisers.</p></div>
      </div>
    </section>

    <section id="order">
      <h2>Order form</h2>
      <p class="lead">Fill this in and your email app will open with the order ready to send. Prefer to talk? Call 0477 079 077.</p>
      <form id="order-form">
        <div class="two">
          <label>Your name <input id="o-name" type="text" required autocomplete="name"></label>
          <label>Phone or email <input id="o-contact" type="text" required></label>
        </div>
        <label>Link to the item <input id="o-link" type="url" placeholder="https://" required></label>
        <div class="two">
          <label>Item price (AUD) <input id="price" type="number" min="1" step="0.01" required></label>
          <label>Handover
            <select id="o-handover">
              <option>At school</option>
              <option>Delivered to my door</option>
            </select>
          </label>
        </div>
        <p id="estimate" aria-live="polite"></p>
        <label>Delivery address (only for door delivery) <input id="o-address" type="text" autocomplete="street-address"></label>
        <label>Notes (size, colour, gift wrapping, deadline) <textarea id="o-notes" rows="3"></textarea></label>
        <label class="check"><input id="o-confirm" type="checkbox" required> I confirm this item is not age-restricted or illegal (for example vapes, tobacco, alcohol or weapons).</label>
        <button class="btn" type="submit">Send my order request</button>
        <p class="small">The estimate uses the standard 10% fee with a $5 minimum. Bulk and event orders are quoted separately.</p>
      </form>
    </section>

    <section id="promise">
      <h2>Our promise</h2>
      <ul>
        <li><strong>Clear pricing.</strong> You always see the full quote before you pay.</li>
        <li><strong>Privacy.</strong> We keep your orders and details private and never share them.</li>
        <li><strong>Everyday items only.</strong> We don’t buy or supply age-restricted or illegal items, including vapes, tobacco, alcohol, weapons or anything else restricted by law.</li>
        <li><strong>Honest service.</strong> If something goes wrong with an order, we’ll make it right.</li>
      </ul>
    </section>

    <section id="faq">
      <h2>FAQ</h2>
      <details><summary>How long does delivery take?</summary><p>It depends on the seller and shipping method. We give you an estimate in your quote.</p></details>
      <details><summary>Can I return something?</summary><p>Returns follow the original seller’s policy. We’ll help you sort it out.</p></details>
      <details><summary>Do I have to pay upfront?</summary><p>Yes. For shopping orders, payment is made once you approve the quote.</p></details>
      <details><summary>Who runs PayBridge?</summary><p>PayBridge is run by Duncan in Perth, Western Australia.</p></details>
    </section>

    <section id="contact" class="contact">
      <h2>Contact</h2>
      <p>Phone: <a href="tel:0477079077">0477 079 077</a></p>
      <p>Email: <a href="mailto:mcleodduncan3@gmail.com">mcleodduncan3@gmail.com</a></p>
    </section>

  </div>
</main>

<footer>
  <div class="wrap">© 2026 PayBridge. All rights reserved.</div>
</footer>

<script>
(function () {
  var price = document.getElementById("price");
  var out = document.getElementById("estimate");
  function money(n) { return "$" + n.toFixed(2); }
  price.addEventListener("input", function () {
    var p = parseFloat(price.value);
    if (!(p > 0)) { out.textContent = ""; return; }
    var fee = Math.max(5, p * 0.10);
    out.textContent = "Estimated fee: " + money(fee) + ". Estimated total before shipping: " + money(p + fee) + ".";
  });
  document.getElementById("order-form").addEventListener("submit", function (e) {
    e.preventDefault();
    function v(id) { return document.getElementById(id).value.trim(); }
    var body = [
      "Name: " + v("o-name"),
      "Contact: " + v("o-contact"),
      "Item link: " + v("o-link"),
      "Item price: $" + v("price"),
      "Handover: " + v("o-handover"),
      "Delivery address: " + v("o-address"),
      "Notes: " + v("o-notes"),
      "Confirmed item is not age-restricted or illegal: yes"
    ].join("\n");
    window.location.href = "mailto:mcleodduncan3@gmail.com?subject=" +
      encodeURIComponent("PayBridge order request") + "&body=" + encodeURIComponent(body);
  });
})();
</script>
</body>
</html>
