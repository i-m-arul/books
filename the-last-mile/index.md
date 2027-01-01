---
layout: default
standalone: true
title: "08:42: The Last Mile"
---
<style>
.book-index{max-width:760px;margin:0 auto;padding:2rem 1.5rem}
.book-index h1{font-size:2rem;color:var(--accent);margin-bottom:0.3rem}
.book-index .author{color:var(--muted);font-size:0.9rem;margin-bottom:1.5rem;font-style:italic}

/* ── Front and back covers ── */
.covers{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem;margin-bottom:1.8rem}
.covers img,.back-cover{border-radius:3px;box-shadow:0 6px 24px rgba(0,0,0,0.2)}
.covers img{width:100%;display:block;align-self:start}
.back-cover{display:flex;flex-direction:column;gap:0.8rem;padding:1.4rem;
  color:#f4ede0;font-size:0.82rem;line-height:1.55;
  background:linear-gradient(180deg,#0b1424 0%,#17223a 55%,#3b2a2c 82%,#6e3b1f 100%)}
.back-cover .bc-hook{font-family:'Fraunces',serif;font-weight:600;font-size:1.05rem;
  line-height:1.4;border-bottom:2px solid #d8232a;padding-bottom:0.8rem}
.back-cover .bc-foot{margin-top:auto;padding-top:0.8rem;font-size:0.76rem;
  border-top:1px solid rgba(244,237,224,0.3)}
.back-cover .bc-foot strong{font-family:'Fraunces',serif;
  letter-spacing:0.12em;text-transform:uppercase}

.start-btn{display:inline-block;margin-bottom:1.5rem;padding:0.6rem 1.5rem;background:var(--accent);
  color:#fff;border-radius:3px;font-family:'Fraunces',serif;font-size:0.9rem}
.start-btn:hover{opacity:0.88;text-decoration:none}

/* Side by side: the back keeps the front's 2:3 shape and its text scales with it */
@media(min-width:701px){
  .back-cover{aspect-ratio:2/3;align-self:start;container-type:inline-size}
  .back-cover p{font-size:4.1cqw}
  .back-cover .bc-hook{font-size:5.4cqw}
  .back-cover .bc-foot{font-size:3.9cqw}
}
@media(max-width:700px){
  .covers{grid-template-columns:1fr;max-width:320px;margin-left:auto;margin-right:auto}
}
</style>
<div class="book-index">
  <h1>08:42: The Last Mile</h1>
  <p class="author">A corporate aviation thriller by Arul Anand</p>

  <a href="{{ site.baseurl }}/the-last-mile/prologue/" class="start-btn">Read the sample &rarr;</a>

  <div class="covers">
    <img src="{{ site.baseurl }}/assets/covers/the-last-mile.jpg" alt="Front cover of 08:42: The Last Mile">
    <div class="back-cover" aria-label="Back cover of 08:42: The Last Mile">
      <p class="bc-hook">A career destroyed. A rival's offer. A truth that changes everything.</p>
      <p>At 8:42 on a Tuesday morning, Arjun Varma understands that twenty years at Aeronova Airways are coming to an end. The board is stopping ORBIT, the programme he built to connect everything the airline knew about its passengers, and someone has to carry the blame.</p>
      <p>A year later, rival carrier Meridian Air asks for his help. It is a chance to prove what he was never allowed to finish. But the further he looks into the other side, the more familiar its architecture becomes.</p>
      <p class="bc-foot"><strong>Arul Anand</strong> is an airline technology and data executive with sixteen years of experience in the aviation industry, working across technology platforms, data, analytics and enterprise transformation. <em>The Last Mile</em> is a work of fiction inspired by his interest in corporate strategy, institutional power and the human consequences of professional decisions.</p>
    </div>
  </div>
</div>
