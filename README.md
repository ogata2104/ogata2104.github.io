# <span style="display:none;">2104's Ordinary World</span>

<style>
.tagline-type {
  font-family: 'Special Elite', 'Courier New', Courier, monospace;
  letter-spacing: 0.02em;
}
.tagline-type-jp {
  font-family: 'DotGothic16', 'Special Elite', 'Courier New', Courier, monospace;
  letter-spacing: 0.02em;
}
</style>
<p class="tagline-type">
I just want to live a peaceful life.<br>
<span class="tagline-type-jp">ただただ平穏に暮らしていきたい</span>
</p>
<p class="tagline-type">
From TOKYO JAPAN<br>
<br>
<span class="tagline-type-jp">メッセージは<a href="#social-links">各種SNS</a>のDMより</span><br>
For messages, please DM me on <a href="#social-links">social media</a>.
</p>

---

<h3 class="tagline-type">🎬 Movie Ranking</h3>

<p>年に一回つけている、個人的な映画ランキング（2012〜）</p>
<p><a href="https://ogata2104.github.io/cinema-ranking/">俺の映画ランキング ▶</a></p>

---

<!-- THREADS_START -->
<h3 class="tagline-type">🧵 Latest Threads Posts</h3>

<style>
.threads-stack-wrapper {
  position: relative;
}
.threads-stack {
  display: flex;
  align-items: center;
  height: 360px;
  margin: 24px 0 12px;
  overflow-x: auto;
  overflow-y: visible;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory;
  padding-inline: calc(50% - 90px);
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE/Edge */
}
.threads-stack::-webkit-scrollbar {
  display: none; /* Chrome/Safari */
}
.threads-card {
  box-sizing: border-box;
  position: relative;
  flex: 0 0 auto;
  scroll-snap-align: center;
  width: 180px;
  height: 300px;
  overflow: hidden;
  border: 1px solid #ececec;
  border-radius: 10px;
  padding: 12px;
  background-color: #ffffff;
  box-shadow: 0 2px 6px rgba(0,0,0,0.08);
  transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s;
}
/* Cover Flow風に横のカードを深めに(=幅の約6割)重ねるよう、先頭以外は左に寄せる */
.threads-card:not(:first-child) {
  margin-left: -112px;
}
.threads-card:nth-child(1) { z-index: 20; }
.threads-card:nth-child(2) { z-index: 19; }
.threads-card:nth-child(3) { z-index: 18; }
.threads-card:nth-child(4) { z-index: 17; }
.threads-card:nth-child(5) { z-index: 16; }
.threads-card:nth-child(6) { z-index: 15; }
.threads-card:nth-child(7) { z-index: 14; }
.threads-card:nth-child(8) { z-index: 13; }
.threads-card:nth-child(9) { z-index: 12; }
.threads-card:nth-child(10) { z-index: 11; }
.threads-card:nth-child(11) { z-index: 10; }
.threads-card:nth-child(12) { z-index: 9; }
.threads-card:nth-child(13) { z-index: 8; }
.threads-card:nth-child(14) { z-index: 7; }
.threads-card:nth-child(15) { z-index: 6; }
.threads-card:nth-child(16) { z-index: 5; }
.threads-card:nth-child(17) { z-index: 4; }
.threads-card:nth-child(18) { z-index: 3; }
.threads-card:nth-child(19) { z-index: 2; }
.threads-card:nth-child(20) { z-index: 1; }
.threads-card:hover {
  transform: scale(1.08);
  box-shadow: 0 12px 28px rgba(0,0,0,0.22);
  z-index: 999;
}
/* Cover Flow風エフェクト(spotify_updaterと同じ考え方)。CSSのscroll-driven animationは
   transition/:hoverより優先度が高いため、対応ブラウザではこれがhoverの代わりとして効く。
   - threads-coverflow: 中央の前後1枚分(±68px)の範囲だけで正面⇔斜めを切り替え、それより外側は
     fill-mode bothで斜め向きのまま固定する(画面幅に依存せず、隣のカードは常に最大角度になる)
   - threads-coverflow-z: 画面全体(cover 0%〜100%)で中央に近いカードほどz-indexを高くし、
     左右どちらの側でも中央寄りのカードが手前に重なるようにする
   view(inline)の進行度は 0%=右端 → 50%=中央 → 100%=左端。
   なおscroll-padding-inline: 50%を付けるとview timelineのスクロールポート幅が0扱いになり
   z-indexの段階付けが中央付近でしか効かなくなるため付けない(中央スナップはpadding-inlineで足りる) */
@supports (animation-timeline: view()) {
  .threads-card {
    animation: threads-coverflow linear both, threads-coverflow-z linear both;
    animation-timeline: view(inline), view(inline);
    animation-range: cover calc(50% - 68px) cover calc(50% + 68px), cover 0% cover 100%;
  }
}
@keyframes threads-coverflow {
  0% { transform: perspective(600px) translateX(34px) translateZ(-100px) rotateY(-55deg); box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
  50% { transform: perspective(600px) translateX(0) translateZ(0) rotateY(0) scale(1.08); box-shadow: 0 12px 28px rgba(0,0,0,0.22); }
  100% { transform: perspective(600px) translateX(-34px) translateZ(-100px) rotateY(55deg); box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
}
@keyframes threads-coverflow-z {
  0%, 100% { z-index: 1; }
  50% { z-index: 999; }
}
.threads-card .t-content {
  position: absolute;
  top: 12px;
  left: 12px;
  right: 12px;
  bottom: 48px;
  overflow: hidden;
}
.threads-card .t-thumb {
  display: block;
  width: 100%;
  border-radius: 6px;
  aspect-ratio: 1/1;
  object-fit: cover;
  margin-bottom: 8px;
  pointer-events: none;
}
.threads-card .t-text {
  font-size: 12px;
  color: #2b2b2b;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 4;
  overflow: hidden;
  text-overflow: ellipsis;
}
.threads-card .t-text-long {
  -webkit-line-clamp: 12;
}
.threads-card .t-date {
  position: absolute;
  left: 12px;
  bottom: 26px;
  font-size: 10px;
  color: #767676;
}
.threads-card .t-open {
  position: absolute;
  left: 12px;
  bottom: 10px;
  z-index: 2;
  font-size: 10px;
  font-weight: bold;
  color: #1db954;
  text-decoration: none;
}
.threads-card .t-open:hover {
  text-decoration: underline;
}
</style>
<div class="threads-stack-wrapper">
  <div class="threads-stack">
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
      <div class="t-text t-text-long">また千里さん祭りが始まった？<br>クリスマスですしね。</div>
    </div>
    <div class="t-date">2026-12-23 00:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhQVvyYnwbH" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/966320267_18669090559027991_5739700160355534465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=OVfyN_We1H0Q7kNvwFP2ZFH&amp;_nc_oc=Adpnr6dd4ApJef9r7MJKOVbj6AgffUqPp_GE0l-Zz-58QkfsWhGJ0a4eFLRUsFr9wK4&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQK2FuNtbySK-JV5UIs8cVELSH_rGsau-N6FdugEC4gqD2_GMXY7qQwukAbPVHMoLdR5mZHnJij0KQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUiLySFm-skMZupAYc0LtcuB9ItBXssi_31KCpcmJytwA&amp;oe=6B32406F" alt="" class="t-thumb">
      <div class="t-text">ここ1〜2週間、出来る限りの復習をして、ドクタードゥームに挑みました。<br>#ave…</div>
    </div>
    <div class="t-date">2026-12-19 20:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhIMzo3mPrz" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/958682622_18666748912027991_2596347489042097465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=OyGKrQMzWgYQ7kNvwFWf8t5&amp;_nc_oc=AdrikXHGmLX8pna3N3c1-yvfv2UgloLGExTSvPc1XNOI1nDk4KjWku8x7R7iwY9Qeuw&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQIdVYKHhuBiPPOdwdKO63xTPK7-PAor_b6UBjXWFbKjkoRVGcgtHELnhTNqeL0Y4ZWGbSWEQW6LNQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQXG6hGBR1DuOTxsCfwuih2qBG1Rci101k9GluS5zYIQig&amp;oe=6B325F0A" alt="" class="t-thumb">
      <div class="t-text">久々にラーメンインスタ。<br>がっつりスタミナラーメン頂きました。</div>
    </div>
    <div class="t-date">2026-12-16 00:58</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg-Z7ZpgWI2" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=vSwuAVqu-8MQ7kNvwF5h3Im&amp;_nc_oc=Adp8tpNo-hjFy7uueLy5TZybEDTxktzpxcWRaQuXLEHi_zfoD1ftSOnZ9qhMMY4czoY&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQIqb7ugQQPrO9VIZHAn33PCHZcOnCPLQLMiUKMC6TdqKhT5kaB7yfL6BNzjXP4nzfIvNJvAVRjgAw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUINnVXL3ClkS1AG4vluCQrszIuIgch0GEwaOu47U9Yiw&amp;oe=6B3242E9" alt="" class="t-thumb">
      <div class="t-text">ハイラルからスチームバイソンへ、冒険はつづく<br>#レイトン教授と蒸気の新世界 <br>#…</div>
    </div>
    <div class="t-date">2026-12-12 22:39</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg2boZTmP93" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
      <div class="t-text t-text-long">もっとDJ上手くなりたいなぁ。</div>
    </div>
    <div class="t-date">2026-12-12 15:50</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg1s1QWH9BN" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=N-5yikwcMasQ7kNvwEsaHcN&amp;_nc_oc=AdoKGlN7nNtMhDKSyy3JeQa0aHOqenQ_5cQIw7F53shoArz244Qgo1E77QWCMaIJQ-o&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQKZ5UZsHt5mRGM4oEQLp2ypcUB7DwwWNtHms3CY1DkgwUMUCUUww_95oLqDP_EPS3TRcvRmSONWww&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUvkC6ICj9MnRlrKjvAXgTRbTlsT6PV5XFPC_wJ1ZCAPw&amp;oe=6B323BA0" alt="" class="t-thumb">
      <div class="t-text">#まさゆめ</div>
    </div>
    <div class="t-date">2026-12-05 11:31</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgjNkNCid4f" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
      <div class="t-text t-text-long">『〜ドゥームズデイ』に向けての予習復習が全然間に合わない！</div>
    </div>
    <div class="t-date">2026-11-29 09:13</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgThDHKn7Mw" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=MuOQCAicvccQ7kNvwFcxYGK&amp;_nc_oc=AdqTKGE9y-MbYYtOv3el0c8sJCdouS8Xnb8k8la47GjdcoFDH7sKiLa7OW85GWjRavg&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQLw_5jjtqnlKii1g9z1jVaoGPCk-bWUIFZnHYpTMLQiomUWHpxcP-R3rL1wvK_jlcKDEojg77jbiQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQXAXxkgfQaAqURLEJb30-m45KJAgXfQw7H5rmhAvjMmIA&amp;oe=6B3257A5" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-LI4cF30zIQQ7kNvwFDxFuU&amp;_nc_oc=Adq-dsGV0tF2NEhMeej2O1kpc8L262C11vtcHjPo8jwlyl4DFtTMrg4L36iYROl9sGg&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQKpZj-qCwzFFxGFEtQkt38cjmKcBKx9UL5A5bF25QI5OxVuq1s_BYHjx8rxW-qSd_rq_VNcp7F09A&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWE1IzTHSoj9T-XgHxYoLHC3b97HRJpBOE8NjCZ4eO5Qw&amp;oe=6B323CF1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Gy99J9KUBnkQ7kNvwEawq4o&amp;_nc_oc=Adr_9ZRBymyDRmA-KbvCgTeVRLFrCwt9wB7ZRVzpCrCcaMfpdssN-48WLDQ3dekhNOs&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQIQAs3qow0eFh01kicxN1NQD2OWJURJHKIf3_NxhpQe5PcmMXO-lhmhwPZrKGLhLM9DAzTFcebMeA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVYY_VIllIWOY66GhZbpMwHq4RNWaRg2WqT2zaCF6lpXg&amp;oe=6B326421" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=cCeVy8DKvy8Q7kNvwFKbx9b&amp;_nc_oc=AdoFbf4IzxMCoJWl_xJiSKZzHc4SakiGQbq9eVbRJi_E4Q0o8Nj62xTaawHWyoIwAcw&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQJsPEogyfEldn-474KlpK6LmeIfprc1QIGpHR4W-cizIS6Esj67a7ernQRH3B7qwCR0wnr03WsvJw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQW7PMJ2TIgJjF_6YnVp3sCw2iuBpD8_XpbTP8WSLarQYA&amp;oe=6B325205" alt="" class="t-thumb">
      <div class="t-text">幻影とクリスタルを巡る冒険が終わったので、今度はハイラルでトライフォースを巡る冒…</div>
    </div>
    <div class="t-date">2026-11-22 13:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgB5tx2AcXP" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
      <div class="t-text t-text-long">最近、よくThreadsで見かける「Happy Birthday！」の深尾巴恵選手。気になって調べてみたら『龍が如く』ファンのようで、私の中で高感度上がった。</div>
    </div>
    <div class="t-date">2026-11-17 08:26</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Df0iJIQH573" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=bzTMRiXGpiQQ7kNvwFJdEJy&amp;_nc_oc=AdrubT7XQAxhtReqFjSWJPuiOnhguE-8rsrqTmi6KzZaD-ZJ0wm_WdyIJBpjq4_SxBU&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQJ5pDixI4-X7TbShJ6c3fGBEjdvpHmOMRJs0Rk--JM4OHVBxktYjhlyht6AYoupQ3Z68YI7qvgAGQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWgYe0jWuTCUqwZeZfhmgUy79AoBU6QI-mujw028yO2Yw&amp;oe=6B326365" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=svnvm7BYmEwQ7kNvwHbb1SF&amp;_nc_oc=AdohXVRUbon5jQvR17OatVlR1v53zgJTfVe2uzP89Dp0BQZpkOetc-PZXWI4CgNOHng&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQJeu8GsjVWr3aQQmV9NSxBVYOF9UYkFRLHsbnhGZANu9zm-fAP8PI0HWUoM1TWn5NyxqXM97nUP4w&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVvvx4oKzPlZChuUq-XPH_5W1P0FE6LUNehTkqJ-txO_w&amp;oe=6B323B5D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=YXOokjFpgb0Q7kNvwHtWifr&amp;_nc_oc=AdqRBsu6ZVqYq07nAmxRluovi6m8xLqa6hCyxntboaUly7iDFBiHYbDlO_nq_Ik9E-o&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQJh97R682g-Gc7dn3gny53pQ_r_iDq44JOKN5NhLvao2zIshVWfGqVt5C9bPFbn7Xe9L06Xj1LPrA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQXVHdfTETjuTQ0EhNaLvqNI2Bxcxz3SPGX8HgyTVpLaOg&amp;oe=6B32561E" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=1sHMaTOhhroQ7kNvwGwXldO&amp;_nc_oc=Adp85MEitTuy6JtzXmgKdvpqFzdhcWgFq2TCRVKimPVaUnqQnw4miiz8HSLdjOnnZKo&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQKIy6_9JS7jf-LgD0QhEhi6czF5Fq-LSorrjYPTR9Issdq9fa7hSy_9Ha_AB4sOmIR8DKfSshuLEg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVZ_iSXu38oS_dwlqKJ8nSDvaL9lw_T-J1yEd3dT169sQ&amp;oe=6B3254A5" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Pr1rbLgpADEQ7kNvwFg_LlX&amp;_nc_oc=AdqjT9ieEqxxDMER-7TmtYYtSJ-IuhoNXQMRGYuwZ-alNANOb7y5zK5DShISgZiI0uA&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQKB89F14I-D6dy04LpkpvvKWcP3FvzAPoePxaQJqX20j0O5I91YbNk0JhRt4NtZ2juONilZnNStBQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWyHC5KZ_LW-eObf6vixmO2C0YSJTErrjRaAnEtVdaQ1A&amp;oe=6B325619" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Phz6yzTbmcsQ7kNvwGzwbRt&amp;_nc_oc=AdpuR_LXbSjMKAQOXvvakItXWxtSg0C_fZYiwT4dGk0lrhdIuZ4FHQEX3_irCUwFinA&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQLbvt-Rf1_jHqBgOIL58_5fic5IAT_fFnhzR_nPb4np1HYcVdET6aEO13ixaUMVXgy0eq8AKYD-0g&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWt9bSpfQ6-zaFLpDFMsmkS_huPgPpWZud-_kW7CK2yOA&amp;oe=6B32532E" alt="" class="t-thumb">
      <div class="t-text">#わたしの知らない子どもたち 観てきました！<br>そして、何故この3人のトークイベン…</div>
    </div>
    <div class="t-date">2026-10-27 00:23</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/De9mId1Cb85" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
      <div class="t-text t-text-long">KAN DAN SAにやられる</div>
    </div>
    <div class="t-date">2026-10-23 10:26</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/De0YBqIn_ae" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=E3B960n3rPcQ7kNvwGIrZsB&amp;_nc_oc=AdoxNwHMGmVQHfRvocL0d7QOJ8SFhQhJc4ZhTkPHx-1VVQaTUWPoP6IaZQbEELkDXVs&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=KBIiWspVZ7ljkiOMxzxApQ&amp;_nc_tpa=Q5bMBQI3mqKY6-bCYmzY3OAxVkLECawVWiUQZ_kFj3-cS7qF2kur31FX9VMAfEWzE6eRivMUFMWaJyiteA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWtE1xnvB_ymkEL0vNh5DWRBsXSbPkJD2TVhc2kA5l9Bg&amp;oe=6B32569E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  </div>
</div>

<!-- THREADS_END -->

---

<!-- SPOTIFY_START -->
<h3 class="tagline-type">🎧 Recently Played by Spotify</h3>

<style>
.spotify-stack-wrapper {
  position: relative;
}
.spotify-stack {
  display: flex;
  align-items: center;
  height: 325px;
  margin: 24px 0 12px;
  overflow-x: auto;
  overflow-y: visible;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory;
  padding-inline: calc(50% - 80px);
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE/Edge */
}
.spotify-stack::-webkit-scrollbar {
  display: none; /* Chrome/Safari */
}
.spotify-card {
  box-sizing: border-box;
  position: relative;
  flex: 0 0 auto;
  scroll-snap-align: center;
  width: 160px;
  border: 1px solid #e1e4e8;
  border-radius: 10px;
  padding: 10px;
  background-color: #f6f8fa;
  box-shadow: 0 2px 6px rgba(27,31,35,0.12);
  transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s;
}
/* Cover Flow風に横のカードを深めに(=幅の約6割)重ねるよう、先頭以外は左に寄せる */
.spotify-card:not(:first-child) {
  margin-left: -100px;
}
.spotify-card:nth-child(1) { z-index: 20; }
.spotify-card:nth-child(2) { z-index: 19; }
.spotify-card:nth-child(3) { z-index: 18; }
.spotify-card:nth-child(4) { z-index: 17; }
.spotify-card:nth-child(5) { z-index: 16; }
.spotify-card:nth-child(6) { z-index: 15; }
.spotify-card:nth-child(7) { z-index: 14; }
.spotify-card:nth-child(8) { z-index: 13; }
.spotify-card:nth-child(9) { z-index: 12; }
.spotify-card:nth-child(10) { z-index: 11; }
.spotify-card:nth-child(11) { z-index: 10; }
.spotify-card:nth-child(12) { z-index: 9; }
.spotify-card:nth-child(13) { z-index: 8; }
.spotify-card:nth-child(14) { z-index: 7; }
.spotify-card:nth-child(15) { z-index: 6; }
.spotify-card:nth-child(16) { z-index: 5; }
.spotify-card:nth-child(17) { z-index: 4; }
.spotify-card:nth-child(18) { z-index: 3; }
.spotify-card:nth-child(19) { z-index: 2; }
.spotify-card:nth-child(20) { z-index: 1; }
.spotify-card:hover {
  transform: scale(1.08);
  box-shadow: 0 12px 28px rgba(27,31,35,0.35);
  z-index: 999;
}
/* Cover Flow風エフェクト。CSSのscroll-driven animationはtransition/:hoverより優先度が高いため、
   対応ブラウザではこれがhoverの代わりとして効く。
   - spotify-coverflow: 中央の前後1枚分(±60px)の範囲だけで正面⇔斜めを切り替え、それより外側は
     fill-mode bothで斜め向きのまま固定する(画面幅に依存せず、隣のカードは常に最大角度になる)
   - spotify-coverflow-z: 画面全体(cover 0%〜100%)で中央に近いカードほどz-indexを高くし、
     左右どちらの側でも中央寄りのカードが手前に重なるようにする
   view(inline)の進行度は 0%=右端 → 50%=中央 → 100%=左端 */
@supports (animation-timeline: view()) {
  .spotify-card {
    animation: spotify-coverflow linear both, spotify-coverflow-z linear both;
    animation-timeline: view(inline), view(inline);
    animation-range: cover calc(50% - 60px) cover calc(50% + 60px), cover 0% cover 100%;
  }
}
@keyframes spotify-coverflow {
  0% { transform: perspective(600px) translateX(30px) translateZ(-90px) rotateY(-55deg); box-shadow: 0 2px 6px rgba(27,31,35,0.12); }
  50% { transform: perspective(600px) translateX(0) translateZ(0) rotateY(0) scale(1.08); box-shadow: 0 12px 28px rgba(27,31,35,0.35); }
  100% { transform: perspective(600px) translateX(-30px) translateZ(-90px) rotateY(55deg); box-shadow: 0 2px 6px rgba(27,31,35,0.12); }
}
@keyframes spotify-coverflow-z {
  0%, 100% { z-index: 1; }
  50% { z-index: 999; }
}
.spotify-card img {
  position: relative;
  width: 100%;
  border-radius: 6px;
  aspect-ratio: 1/1;
  object-fit: cover;
  margin-bottom: 6px;
  pointer-events: none;
}
.spotify-card .t-name {
  position: relative;
  font-size: 12px;
  font-weight: bold;
  color: #24292e;
  line-height: 1.3;
  margin-bottom: 2px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.spotify-card .t-artist {
  position: relative;
  font-size: 10px;
  color: #586069;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-bottom: 6px;
}
.spotify-card .t-open {
  position: relative;
  z-index: 2;
  display: inline-block;
  font-size: 10px;
  font-weight: bold;
  color: #1db954;
  text-decoration: none;
}
.spotify-card .t-open:hover {
  text-decoration: underline;
}
</style>
<div class="spotify-stack-wrapper">
  <div class="spotify-stack">
  <div class="spotify-card" title="shock - eyed">
    <img src="https://i.scdn.co/image/ab67616d0000b273a802fc4ea45df4d139fff178" alt="shock">
    <div class="t-name">shock</div>
    <div class="t-artist">eyed</div>
    <a class="t-open" href="https://open.spotify.com/track/3MMBj4Ya1mMl0rzjE0sGRI" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Change My World - Going Mad Mix 2023 Remaster - サクマヒトミ">
    <img src="https://i.scdn.co/image/ab67616d0000b273b2edbec1e189c5647a0bf9cb" alt="Change My World - Going Mad Mix 2023 Remaster">
    <div class="t-name">Change My World - Going Mad Mix 2023 Remaster</div>
    <div class="t-artist">サクマヒトミ</div>
    <a class="t-open" href="https://open.spotify.com/track/36dkNielINlX71hzNTmdPy" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Cocoa Mousse - Ken Ishii">
    <img src="https://i.scdn.co/image/ab67616d0000b273a253af3ac35a68ad2cf3542f" alt="Cocoa Mousse">
    <div class="t-name">Cocoa Mousse</div>
    <div class="t-artist">Ken Ishii</div>
    <a class="t-open" href="https://open.spotify.com/track/2oMCvMG9aKe5xs6obfj6Ev" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Tokyo Swindlers Main Theme - Takkyu Ishino">
    <img src="https://i.scdn.co/image/ab67616d0000b273016e6dc65337b409f4553908" alt="Tokyo Swindlers Main Theme">
    <div class="t-name">Tokyo Swindlers Main Theme</div>
    <div class="t-artist">Takkyu Ishino</div>
    <a class="t-open" href="https://open.spotify.com/track/09qwKDU6TwQoQC84UiQGaf" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="ポケット　カウボーイ - Denki Groove">
    <img src="https://i.scdn.co/image/ab67616d0000b27314035aa27eb585393bf7199e" alt="ポケット　カウボーイ">
    <div class="t-name">ポケット　カウボーイ</div>
    <div class="t-artist">Denki Groove</div>
    <a class="t-open" href="https://open.spotify.com/track/5WVsh0WuDUxighaCw0ax9Q" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="美術館で会った人だろ -ART MANIA - 2020 Remaster - P-MODEL">
    <img src="https://i.scdn.co/image/ab67616d0000b2738f08525d0ab6d7df40c0a201" alt="美術館で会った人だろ -ART MANIA - 2020 Remaster">
    <div class="t-name">美術館で会った人だろ -ART MANIA - 2020 Remaster</div>
    <div class="t-artist">P-MODEL</div>
    <a class="t-open" href="https://open.spotify.com/track/3lay7mJA8q99mOxH089lFf" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Pang Pang Pang - Kyary Pamyu Pamyu">
    <img src="https://i.scdn.co/image/ab67616d0000b273aa1deb696339be05ffa6ffa8" alt="Pang Pang Pang">
    <div class="t-name">Pang Pang Pang</div>
    <div class="t-artist">Kyary Pamyu Pamyu</div>
    <a class="t-open" href="https://open.spotify.com/track/1njJw3twrPomWneiFRQ3FP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="SABAKU - Yogev">
    <img src="https://i.scdn.co/image/ab67616d0000b2737f7d961ea1f5285892a9c272" alt="SABAKU">
    <div class="t-name">SABAKU</div>
    <div class="t-artist">Yogev</div>
    <a class="t-open" href="https://open.spotify.com/track/17iomSmEtyriu7x2xWpkJP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="techwav_1 - Yu Seki">
    <img src="https://i.scdn.co/image/ab67616d0000b273ba712432466314e611fd1f1d" alt="techwav_1">
    <div class="t-name">techwav_1</div>
    <div class="t-artist">Yu Seki</div>
    <a class="t-open" href="https://open.spotify.com/track/4Hz35kw6JW0X1CgRekqZya" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Sogno - Tamburi Neri">
    <img src="https://i.scdn.co/image/ab67616d0000b2738bef7560acbd7b2e7f5cf088" alt="Sogno">
    <div class="t-name">Sogno</div>
    <div class="t-artist">Tamburi Neri</div>
    <a class="t-open" href="https://open.spotify.com/track/1fAvLyNOmV4kUKgRf0Vhui" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="HOMEBASE - Denki Groove">
    <img src="https://i.scdn.co/image/ab67616d0000b273047245e720d2171a5a8649f8" alt="HOMEBASE">
    <div class="t-name">HOMEBASE</div>
    <div class="t-artist">Denki Groove</div>
    <a class="t-open" href="https://open.spotify.com/track/2kq6M5rfhpN3eWHroVtpv8" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Hey Boy Hey Girl - The Chemical Brothers">
    <img src="https://i.scdn.co/image/ab67616d0000b27329dc59785f4c767fcbfc9e38" alt="Hey Boy Hey Girl">
    <div class="t-name">Hey Boy Hey Girl</div>
    <div class="t-artist">The Chemical Brothers</div>
    <a class="t-open" href="https://open.spotify.com/track/7kXmJwrZGIhDaLT9sNo3ut" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="moon - sakanaction">
    <img src="https://i.scdn.co/image/ab67616d0000b273a2271150cd470df12df838fb" alt="moon">
    <div class="t-name">moon</div>
    <div class="t-artist">sakanaction</div>
    <a class="t-open" href="https://open.spotify.com/track/1oYWZaD6JUcHqU4iPbG1qg" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="HIGH RAVE - Shinichi Osawa">
    <img src="https://i.scdn.co/image/ab67616d0000b273aff3e1762ce71f9c7abcac7b" alt="HIGH RAVE">
    <div class="t-name">HIGH RAVE</div>
    <div class="t-artist">Shinichi Osawa</div>
    <a class="t-open" href="https://open.spotify.com/track/7dffIDvVmKzRTaixapQ8oz" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="tenk(e)i - パソコン音楽クラブ">
    <img src="https://i.scdn.co/image/ab67616d0000b27372f6be18c371567108e7510b" alt="tenk(e)i">
    <div class="t-name">tenk(e)i</div>
    <div class="t-artist">パソコン音楽クラブ</div>
    <a class="t-open" href="https://open.spotify.com/track/4ZxjpVTJfPfPr40IqbCOPj" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="浴室 ～la salle de bain～ - Takkyu Ishino Remix - Sheena Ringo">
    <img src="https://i.scdn.co/image/ab67616d0000b273add923e0f387d2479380306c" alt="浴室 ～la salle de bain～ - Takkyu Ishino Remix">
    <div class="t-name">浴室 ～la salle de bain～ - Takkyu Ishino Remix</div>
    <div class="t-artist">Sheena Ringo</div>
    <a class="t-open" href="https://open.spotify.com/track/1luDX923VB2t1nIhasi9ln" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Work It - Avantgardey">
    <img src="https://i.scdn.co/image/ab67616d0000b2731d5fa64dc2808ae6a05d7b07" alt="Work It">
    <div class="t-name">Work It</div>
    <div class="t-artist">Avantgardey</div>
    <a class="t-open" href="https://open.spotify.com/track/15YQqPnztkySRR6c3eBnRl" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Block Rockin&#x27; Beats - The Chemical Brothers">
    <img src="https://i.scdn.co/image/ab67616d0000b273df9f87a1ff07a1bb500ad75f" alt="Block Rockin&#x27; Beats">
    <div class="t-name">Block Rockin&#x27; Beats</div>
    <div class="t-artist">The Chemical Brothers</div>
    <a class="t-open" href="https://open.spotify.com/track/1FNvrp5K02oThumS6gllzp" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="サヴォタージュ - Senri Oe">
    <img src="https://i.scdn.co/image/ab67616d0000b273e6b6320a21a2a6b883708b95" alt="サヴォタージュ">
    <div class="t-name">サヴォタージュ</div>
    <div class="t-artist">Senri Oe</div>
    <a class="t-open" href="https://open.spotify.com/track/0XGybcHdOgD2xJB2gynBJc" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Boyhood (A Note, Not Now) - Senri Oe">
    <img src="https://i.scdn.co/image/ab67616d0000b273ccef34203ff73e1d81e52252" alt="Boyhood (A Note, Not Now)">
    <div class="t-name">Boyhood (A Note, Not Now)</div>
    <div class="t-artist">Senri Oe</div>
    <a class="t-open" href="https://open.spotify.com/track/60MfgYDp8cdoVfDiapYHcP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  </div>
</div>

<!-- SPOTIFY_END -->

---

<h3 id="social-links" class="tagline-type">🌐 Social Links</h3>

<div style="display: flex; gap: 15px; align-items: center;">

  <a href="https://www.threads.net/@ogata2104" target="_blank">
    <img src="https://cdn.simpleicons.org/threads/%23000000" alt="Threads" height="30" width="30">
  </a>

  <a href="https://www.instagram.com/ogata2104" target="_blank">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/instagram.svg" alt="Instagram" height="30" width="30">
  </a>

  <a href="https://www.facebook.com/ogata2104" target="_blank">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/facebook.svg" alt="Facebook" height="30" width="30">
  </a>

  <a href="https://www.linkedin.com/in/ogata2104/" target="_blank">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn" height="30" width="30">
  </a>

  <a href="https://open.spotify.com/user/21tuk3i5t4cipp67csfpuxqga" target="_blank">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/spotify.svg" alt="Spotify" height="30" width="30">
  </a>

</div>
