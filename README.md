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
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/958682622_18666748912027991_2596347489042097465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-oSedynegKEQ7kNvwF3RMew&amp;_nc_oc=AdrI_qTyoka_hs__2oEFMnW14aH8N9QXoRl6mcv262-6sd_KyoWa-lWIyRHsd3qj5fs&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQJUJJobx0KPG70d_0UHCc5U2YXDEknxsHeLjQxwdbm1DNDuxyzs5DY1AB7z8ZsOdn7VG6BxB1jVCQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVaORzZUTxVI3NPpImTb-unO5J8tN7ZEmZIn1e5cWaG0g&amp;oe=6B2BFFCA" alt="" class="t-thumb">
      <div class="t-text">久々にラーメンインスタ。<br>がっつりスタミナラーメン頂きました。</div>
    </div>
    <div class="t-date">2026-12-16 00:58</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg-Z7ZpgWI2" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=gkKMLNyPVCAQ7kNvwGyRQwg&amp;_nc_oc=AdqwuR0Q_DlsVWk03J5-wpe4CQUrmWM6OCSiONJj7L5GenVO0D6KM90o6zxFRWTfdZU&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQLqbRJFsmPMDbtDbj4VmR4KnWt_2pSs4RrC_82TfeMRxEzzYxBcsH46IYJdo_ndmd3jmN4Kz_MuWQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUPomjOjGdX98tm-vytGK0wpcUdljeNOXXFKX382oVfSQ&amp;oe=6B2BE3A9" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=zZXuBsvbqvwQ7kNvwF_-x-J&amp;_nc_oc=Adryv8iqMxD9eiEpUyPAajkXa_IEHh1ymumfkaWMaipcGEflwgp22apJLBkz9f_0gjk&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQISdEtba2tVZZx-CAQy-3Atp3CqDYbp_P_8O0n-6Pr1Ij_D-gZ8RpM5UmhmUBNtm1sZEII5npvEkg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQX7N9-sERShGuX4KdzOfHxoishH3K8rsoXIzvw350Ou5A&amp;oe=6B2BDC60" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=snmE4XH5tw0Q7kNvwE1yaoh&amp;_nc_oc=Adqs-gBjwmezfk6mKU6sgz4H4W7WMz2PrvWDmBHsFm8Lyk32K8G5HtcBGRhiHKtSs5o&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQJ4Q1d8HPSsqnk6B_-HZcovqclkFMcivK28j15figHP7_k5Jsj44xo3OsETBVKxKSnxlwH1PJyMYg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQXrZJaxcUDS1tT7vr-xebmEwmH-NXxXKEvumoXKsTLtpA&amp;oe=6B2BF865" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=9bhfrEBOouQQ7kNvwE__nQD&amp;_nc_oc=AdpOIm99QyGuy7wNW89KQXhArOziqfDtsHwsoaWU1_2hKcOyTx7nhKI9MbLAylGKI58&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQLZL06agHdufBPtgImcIZdx8qgfKpZot7d8ewLVlRl8HADBWv27DLnvMqSPTR8aKzZldcajQwijoA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWHFqwa3_vWCD2445i9g57RRZztdDnMhZWJMVk1wJFGaw&amp;oe=6B2BDDB1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=89xYECrJwWIQ7kNvwHoOEyj&amp;_nc_oc=AdqNbNcm-skhBGcHzuXCnzTfUiIAjQ_f6PxI7c9svAr_Ey27qVVJkDIJ9hWVNA5OfIQ&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQKtxpf3Kjic1kbgzKBSzhiZfWskGaRf9zoVh_c5Kf4WeFc9bnDmH9EAmAfn6_Q6dCD6ATcdN2CijA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWWlM0AfdI6kvwPOSuhe1AHhaBYYix17K0lbwnAj1IMwg&amp;oe=6B2C04E1" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=1Bt_4D7iTbMQ7kNvwFc1ryq&amp;_nc_oc=AdpFjwukWE3GnekorI1Pf723qQoBU3s2bDIbF5hn26iZog2kvbdWBVgL1mYxMKxCVVA&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQJ9KxOAsM23lqUCTpXEaKfn3zQW0LZnOqDEttW6Ll4fX2Cp3m_RYmm9S1MYpZgEgax_7Ti4oCwL6A&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQXcLgXSb7fbi-PE8ZUDpQPeQ4z6yfiyNtmidRxCbhLJKQ&amp;oe=6B2BF2C5" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=_qRzWCZKe44Q7kNvwGIcbVL&amp;_nc_oc=AdpvkMbcYRoBzWEcGYprEO4VTucPGkjvAYXcxba1ql9lXWR-NekfGwHco8LFELn8gXo&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQKz_tNzVAsC7DZUe1BmSk4MwaK4KlcIVi_X5S0MmytbSoKg8Zi0ovMXIDwqYQ3bL66dcZen1DFYQg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQXIBmlZFezrfCudj3JNgdZapa4OKztbZwNWA9RUvgXjxQ&amp;oe=6B2C0425" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=BHt9cOQKHa8Q7kNvwHmfNW4&amp;_nc_oc=AdpmOOz4DqclF9TqU9HH3nXWiI8LgPAhwDnKnkm-p2hkIhvhSNItTvwStP4e-XAqkfI&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQKnttpm5jCHFoG0vlAM50HQTKAkmKi4e4JyWt-lntht1tLkjcW-UiTqVKN76hhvGloRXF8hc5R28A&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWTsIfyGrjWbwxJ_QTGUvCPVu2UgjnjtEZFyz1smN4cPA&amp;oe=6B2BDC1D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pwJbsnvSXQ8Q7kNvwFTPW8E&amp;_nc_oc=AdoDpShyNCRUTefLjU5pih-8AO3jd9azjaSU8M7PxpU78IHwfwIXAz38EeSXKXNKPQY&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQJx5dcCkMSDbOtjEH-qp-KgNorus1Cl7dzAtfJUvaXbn946YVTvMQZ2iGaQdYsrM42ZWAUiO13SpQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQV-W3EinY2yXjHi7WKIZhUxTNl6c0DdSvIYirhJwMwXZQ&amp;oe=6B2BF6DE" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=d-s_p4dcVAoQ7kNvwFbBmZ6&amp;_nc_oc=AdpXRW_ThYrYLi79n2H9s9NpKSNqqUTfzKDI0rxH5mGkt_2WinitcbbNAw82V57L3a8&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQIN4vv0FNoEz9FrGwP9hbaXr8E5ilUM9ICbX9iK4Q3yhdGAhdxi5dDCkOUob4Vu_vK9JoJ-xkI_8w&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQXLH5UinqvrpR2Quc58kdWDZCA8ktHQgCRD3zJGBoUPsg&amp;oe=6B2BF565" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=yO7QoVvJzlwQ7kNvwFSiWbb&amp;_nc_oc=Adp0a9UV6vwIJ1u0t7U8sLwLf6XurTByqkaPaRYfeuxJNu1-GRbmnaP2ahqfdBUUqvc&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQIZL3c7eV-Jcpu-BLFv3y7mJsYZjiX-eW9HFYTYSrPXbmBs5zZVbw-_NQCJOQ9dN_g25u615BXvBQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUtxDH_F_CbGPKIlbdY3L6q4XVKWDbRH6XA8vKOLLEd-w&amp;oe=6B2BF6D9" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=kx_9OYIGyf4Q7kNvwFcbCfc&amp;_nc_oc=Ado7qEm6lphfWlxPk6OlefvXqH3i97nfJymtAgLljfIBOE7oaKj-OCX7bUMLiyOllGE&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQKJPnd_YXCn--XcSuYJ_FuY8ZyQ1Zm0gn7kvnFTMYOtDSBTrNbO6f2mv9XyQ4g4JsykcD6qMJKUSw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUAU3zNpLHTIZlYGqzcYYIZUCzOUB7eKh6xTZ_eT4ioCQ&amp;oe=6B2BF3EE" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=yJEbhWFpOkUQ7kNvwFAnvy4&amp;_nc_oc=AdoDoiyR1jqWYSttyAYjxhCnUayHS8uzUo4gz8rznYpMgIhK-UrNusrcJ9Q3yJbLB1Y&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQKFjRe6UbaSeo49FF7oLO72crMx-tE22ilURXIFZsfOVYbfPkYbbqpCiGO4_mPAfXh4BM5Aq2nILQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVYaqlhPeNXoXfaMV7iAmq_gYLaVffEHJE-gNeVNgGwiw&amp;oe=6B2BF75E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=PlhPk-DfG0sQ7kNvwEQel9b&amp;_nc_oc=AdpRLAHB-MdJSz25S9B9jPMBMxWHe-gRNX_0l7ib0UYw0K1t9PBYSfCYyT82YceoCoM&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQJu7-ISyyL0HpYRuOAhOsivWbLVb0vQw41-77ysFaiGjn8iWcoa1KuqAPIYj6K1zmmD-s_ly_zYMQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWoMXCypDInyRsq3G6xIEitHosfYWObSCvzbzLVuw8bTA&amp;oe=6B2C0835" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=3V8-CT-HpucQ7kNvwFZy_oU&amp;_nc_oc=AdpEymyuKgrQBcyG_gdqFSJokCfU1oQmOYKKLkxcLu-T69YygKKCR8UHOL2D6Flfxx4&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=4BymHeMYfDqzTKTFJHvg0g&amp;_nc_tpa=Q5bMBQL-qtCos90tNmD3hVrBO4GORouW6bEK440aeY_abNpnlyxlMi4sAsf8qy64hWqfme4PrjmY6GKh-w&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWY0SvXFp43_VrMH-3wJNEa1MNV0WeRPN0_CTKTGE3Jlg&amp;oe=6B2BF3B6" alt="" class="t-thumb">
      <div class="t-text">初めての #南町田グランベリーパーク 。<br>楽しいところですね！<br>そして、やはりサ…</div>
    </div>
    <div class="t-date">2026-10-16 22:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DejsFkylRBW" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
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
.spotify-card:nth-child(1) { z-index: 18; }
.spotify-card:nth-child(2) { z-index: 17; }
.spotify-card:nth-child(3) { z-index: 16; }
.spotify-card:nth-child(4) { z-index: 15; }
.spotify-card:nth-child(5) { z-index: 14; }
.spotify-card:nth-child(6) { z-index: 13; }
.spotify-card:nth-child(7) { z-index: 12; }
.spotify-card:nth-child(8) { z-index: 11; }
.spotify-card:nth-child(9) { z-index: 10; }
.spotify-card:nth-child(10) { z-index: 9; }
.spotify-card:nth-child(11) { z-index: 8; }
.spotify-card:nth-child(12) { z-index: 7; }
.spotify-card:nth-child(13) { z-index: 6; }
.spotify-card:nth-child(14) { z-index: 5; }
.spotify-card:nth-child(15) { z-index: 4; }
.spotify-card:nth-child(16) { z-index: 3; }
.spotify-card:nth-child(17) { z-index: 2; }
.spotify-card:nth-child(18) { z-index: 1; }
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
  <div class="spotify-card" title="Star Guitar - The Chemical Brothers">
    <img src="https://i.scdn.co/image/ab67616d0000b273a84e1d8c3a99de8e2e1e6c1a" alt="Star Guitar">
    <div class="t-name">Star Guitar</div>
    <div class="t-artist">The Chemical Brothers</div>
    <a class="t-open" href="https://open.spotify.com/track/19mC6xktT1JyyycK6cQaXA" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="TOUCH - TOWA TEI">
    <img src="https://i.scdn.co/image/ab67616d0000b273d348c6843f4ae660cdceb5bc" alt="TOUCH">
    <div class="t-name">TOUCH</div>
    <div class="t-artist">TOWA TEI</div>
    <a class="t-open" href="https://open.spotify.com/track/7nz1Skh9UvcfcG1vvoAwyY" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Ride Like The Wind - Yacht House Mix - Christopher Cross">
    <img src="https://i.scdn.co/image/ab67616d0000b273691d50b75992ecc0371ae480" alt="Ride Like The Wind - Yacht House Mix">
    <div class="t-name">Ride Like The Wind - Yacht House Mix</div>
    <div class="t-artist">Christopher Cross</div>
    <a class="t-open" href="https://open.spotify.com/track/51DODhWus3Fepp3vjV8JXF" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Patagonia - Patawawa">
    <img src="https://i.scdn.co/image/ab67616d0000b2734c638098530fb9582f13bda1" alt="Patagonia">
    <div class="t-name">Patagonia</div>
    <div class="t-artist">Patawawa</div>
    <a class="t-open" href="https://open.spotify.com/track/1e46ZC7vtQcyGEOFbyv1df" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="SHUT UP AND EXPLODE - BOOM BOOM SATELLITES">
    <img src="https://i.scdn.co/image/ab67616d0000b2736efc076b0f1f602a8c82e56e" alt="SHUT UP AND EXPLODE">
    <div class="t-name">SHUT UP AND EXPLODE</div>
    <div class="t-artist">BOOM BOOM SATELLITES</div>
    <a class="t-open" href="https://open.spotify.com/track/3fD5HVFpDIAQ0tsPTFPDPl" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Worth It. - RAYE">
    <img src="https://i.scdn.co/image/ab67616d0000b27394e5237ce925531dbb38e75f" alt="Worth It.">
    <div class="t-name">Worth It.</div>
    <div class="t-artist">RAYE</div>
    <a class="t-open" href="https://open.spotify.com/track/7JgNAnCjJvL8hBR1kmCOFF" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Just The Way You Are - Milky">
    <img src="https://i.scdn.co/image/ab67616d0000b2735054a99f9ce5b356db8d5852" alt="Just The Way You Are">
    <div class="t-name">Just The Way You Are</div>
    <div class="t-artist">Milky</div>
    <a class="t-open" href="https://open.spotify.com/track/7K3Lc3TfSR14aTOjIH7TUj" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="STRANGER THAN HEAVEN - Snoop Dogg">
    <img src="https://i.scdn.co/image/ab67616d0000b2731c6a79bcd5b3b4550726462d" alt="STRANGER THAN HEAVEN">
    <div class="t-name">STRANGER THAN HEAVEN</div>
    <div class="t-artist">Snoop Dogg</div>
    <a class="t-open" href="https://open.spotify.com/track/0qNIgz7eXvu5kKBDxjBqFw" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="The Way It Is - Bruce Hornsby and the Range">
    <img src="https://i.scdn.co/image/ab67616d0000b2736cfad72543b5cf95b5864146" alt="The Way It Is">
    <div class="t-name">The Way It Is</div>
    <div class="t-artist">Bruce Hornsby and the Range</div>
    <a class="t-open" href="https://open.spotify.com/track/6V50MyHPGhEmwYu0Wdyf0t" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Easy Lover - Philip Bailey">
    <img src="https://i.scdn.co/image/ab67616d0000b273d05d00a34eee4d09ec104298" alt="Easy Lover">
    <div class="t-name">Easy Lover</div>
    <div class="t-artist">Philip Bailey</div>
    <a class="t-open" href="https://open.spotify.com/track/7INi4pMPG4IE0Smx5y4KVf" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Love Is Alive - The Judds">
    <img src="https://i.scdn.co/image/ab67616d0000b273501fb9db222be904c7c1188c" alt="Love Is Alive">
    <div class="t-name">Love Is Alive</div>
    <div class="t-artist">The Judds</div>
    <a class="t-open" href="https://open.spotify.com/track/2cD3pqgT9Yn4GUcGflMYdk" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Choosin&#x27; Texas - Ella Langley">
    <img src="https://i.scdn.co/image/ab67616d0000b2738606848da949bbaddf447d87" alt="Choosin&#x27; Texas">
    <div class="t-name">Choosin&#x27; Texas</div>
    <div class="t-artist">Ella Langley</div>
    <a class="t-open" href="https://open.spotify.com/track/7scFxt9VhL4FJwuPSfRlfN" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Let Your Love Flow - The Bellamy Brothers">
    <img src="https://i.scdn.co/image/ab67616d0000b273dc0b5f94d9ee21d0eb209d81" alt="Let Your Love Flow">
    <div class="t-name">Let Your Love Flow</div>
    <div class="t-artist">The Bellamy Brothers</div>
    <a class="t-open" href="https://open.spotify.com/track/064SVQsmWl5EF0zahmzkQk" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Islands In the Stream - Dolly Parton">
    <img src="https://i.scdn.co/image/ab67616d0000b273f4b9ecd2ef53484ca3206f82" alt="Islands In the Stream">
    <div class="t-name">Islands In the Stream</div>
    <div class="t-artist">Dolly Parton</div>
    <a class="t-open" href="https://open.spotify.com/track/6dnco8haegnJYtylV26cBq" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="ベステン ダンク - Hiroshi Takano">
    <img src="https://i.scdn.co/image/ab67616d0000b2733e250ba589c59c9ffe1b8c7b" alt="ベステン ダンク">
    <div class="t-name">ベステン ダンク</div>
    <div class="t-artist">Hiroshi Takano</div>
    <a class="t-open" href="https://open.spotify.com/track/5SmcegqB9az2Jqv6Kt8tui" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Shake Hip! - Kome Kome Club">
    <img src="https://i.scdn.co/image/ab67616d0000b27373963e04d1828ac296810cee" alt="Shake Hip!">
    <div class="t-name">Shake Hip!</div>
    <div class="t-artist">Kome Kome Club</div>
    <a class="t-open" href="https://open.spotify.com/track/5BwMJMrRRKNpve3huEHTic" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="B・BLUE - BOØWY">
    <img src="https://i.scdn.co/image/ab67616d0000b273039bea39433265a9ba2fe4da" alt="B・BLUE">
    <div class="t-name">B・BLUE</div>
    <div class="t-artist">BOØWY</div>
    <a class="t-open" href="https://open.spotify.com/track/2jTBjozRvi81DWyJ3B2adJ" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="今夜はブギー・バック - nice vocal / 2024 Remaster - Ozawa Kenji">
    <img src="https://i.scdn.co/image/ab67616d0000b273fbe9e127e627af9a396a96f7" alt="今夜はブギー・バック - nice vocal / 2024 Remaster">
    <div class="t-name">今夜はブギー・バック - nice vocal / 2024 Remaster</div>
    <div class="t-artist">Ozawa Kenji</div>
    <a class="t-open" href="https://open.spotify.com/track/0dGITRCJNdU9t7IrAipbtC" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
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
