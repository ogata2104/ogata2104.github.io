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
  <div class="threads-card" style="background-color: #f8f2fd; border-color: #ead9f5;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/966321397_18671821357027991_2350704837906086633_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=V5kC9bo9Kk0Q7kNvwGFe9JQ&amp;_nc_oc=AdpQ9vTfp6kxb-5cvMRk4iL3ni69v7KyMq7tIafCbtrkvkVn-bKgsGqv2JXezUpJrlg&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQKZeR9UiEwG9N3ztGpZrFnl8iOeJsxQCR6IT2fKR8TSt3Xb0xxcL29IsVSE5OjP4axV4-A0NfTn6g&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWtcy-s48MSxWd9bHQtYU9n7qCc5dkERH8kFGwf3y_etw&amp;oe=6B35D61C" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ<br>#ス…</div>
    </div>
    <div class="t-date">2026-12-26 20:10</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhaNq5dGLTJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f8f2fd; border-color: #ead9f5;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/958136767_18670941262027991_1396037876852355462_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=rT1QDLnWr9kQ7kNvwFJi9RV&amp;_nc_oc=AdqPSz0gG_in309Fw4YH89F1vbwP1Sb46iAWZNOP1kVtKEei7usGY6SFDYf_TgybWPI&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQIvNRup2-8xtIPBfw_v2SXMJyN-6wfWcXE1Y2wkYTxDYeOcJXgFSJO3TDD1tz0h39dmIzU8JRVYJQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWJql8SxMLslv0YeLXZaruHphATQSZfpJlhrguUoQF17g&amp;oe=6B35AA40" alt="" class="t-thumb">
      <div class="t-text">めりくり</div>
    </div>
    <div class="t-date">2026-12-24 23:37</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhVbwbHgQvS" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
      <div class="t-text t-text-long">また千里さん祭りが始まった？<br>クリスマスですしね。</div>
    </div>
    <div class="t-date">2026-12-23 00:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhQVvyYnwbH" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/966320267_18669090559027991_5739700160355534465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=KUpVwXhmTx4Q7kNvwENDmoy&amp;_nc_oc=AdqFizUtW1uPW8imW871X6TGHURzm7HUcDx4qdwrzmE1cEaytIW6jCYSDrZTt_hX9CA&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQKq3iT2-0Cbi-mKzjF8WEPV_VxDaWvPV61llTiP7owcgq7o1NmPtgr37vt_qI3OhvQ4pVDm5Ecr1Q&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUDAGw_1U2zH4QGoSzzKuSH0ciF277mBUtpZ7zQYwtYcw&amp;oe=6B35C46F" alt="" class="t-thumb">
      <div class="t-text">ここ1〜2週間、出来る限りの復習をして、ドクタードゥームに挑みました。<br>#ave…</div>
    </div>
    <div class="t-date">2026-12-19 20:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhIMzo3mPrz" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/958682622_18666748912027991_2596347489042097465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pCnwyl3hv2sQ7kNvwG-VLRp&amp;_nc_oc=Ado14FMDOCRx1xIOGl4m0HQgeZvqAuLQ9ZPgSmcrDlMxDvK25_KKVRAkKqXXJ35GmCw&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQJqqi0yW1J7S3pI1wbikHskZyq-1Cvd9ONoXauR4q1VMUr34emN2JOQnURBQLe8UCfr9bz8RqAXBw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWyIs5dW4GoKDGMtEYImOpsYQNlvPUBR-S_FKkKxyY5MA&amp;oe=6B35AACA" alt="" class="t-thumb">
      <div class="t-text">久々にラーメンインスタ。<br>がっつりスタミナラーメン頂きました。</div>
    </div>
    <div class="t-date">2026-12-16 00:58</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg-Z7ZpgWI2" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=05Khy6VaAUoQ7kNvwFWOZ3O&amp;_nc_oc=AdquaYsYknZgbXLii1zkh3qrw7hufBGDYIi64GsTPgwwptbFXK3Kmp7v7Nu3RmdH0GQ&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQLwn3HfFo1RLR-DV07kOfwHGyOSuE0VaUcLYFc-_rWDQsTlGJAMpA3MPsGa6SuV9655ylssmA18lQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQXFCgPuYpMjNIDM0aLPoN_UHzuAzeSj1OrvZl_q4S7ABA&amp;oe=6B35C6E9" alt="" class="t-thumb">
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
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=87Red4cS_fMQ7kNvwFe9srm&amp;_nc_oc=Ado4qSqqrHfhbpwhHUXLAJARSdna4ydpw44BoK7tjamosU1AX9ybFpBkfH4FLLAjL7Q&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQJDLVF3bjPgJSDt9XQYogSR4QGsT4AUcYI0nRp8YwtX4yxz8woUPV2KjBrTfR5ynIPed70UAGdBPg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWCg6FZFSSW4beB5jNpqWvilmkDgksYV4IN5o0un9M0Rg&amp;oe=6B35BFA0" alt="" class="t-thumb">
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
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=JtGhADbcOgwQ7kNvwFWiSDC&amp;_nc_oc=AdrGG0T1oLw-ERvgJm49kITePGk_CdKyqlencqWpec5_ucqklfIcrOd4XE3ZSIhLUAw&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQLnoAm2FecH_fSohxqhOfPHdpuQq_hzrbKrDUf5DHUiMEv7MEM-44RQx0011Tt1zdO5lDZ7zYhIhg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVk7qgILbcGpdhf1lbd3fpM4pS7jgXgU404pF3hcb0jIA&amp;oe=6B35A365" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=hoj97P57j5QQ7kNvwEogAjd&amp;_nc_oc=Ado8qnSFFa1aasdwnSXAVMLNCaSG8M6IHXT6dNT037Ru-BqsB8YCBtHdxfDuHIAsGnQ&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQIVAuIsg367OZmoT-LafG96JEcY4whxpzQ8rrmmgh6TTz3-xa8Mf90YdjfVnXwfdVQBksO72eEX8g&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQUsdZc1IwNZ6vkkgvXh3AIqKSZW-WXj8Wj-kibnl9L6Uw&amp;oe=6B35C0F1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=QZEdvaSEWB0Q7kNvwFfyQaG&amp;_nc_oc=AdpGH_uVwxPHtRvugzgfdZGoz7pKyjBeMoRBQWL-ifadqC9kpO1gItcYpLqc8EnQjsI&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQLFAgKFonMmdhv8G8oafNN5GUyIMq08qpUP9zwZYSpxg7JVOLuIl-yseziKSr1x6GaSU0bNeChxqw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWeyeNiexXkj3JYjVKk3TsgOaiPOlSUkGMx9djnW3xErQ&amp;oe=6B35AFE1" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=cCeVy8DKvy8Q7kNvwFO6aLH&amp;_nc_oc=Adq4w5gCpYri9DUkqnhE8TX2aVgwVQKfgD0dSL8jM-vP6JN21I2WIY7xguN1X0WWboQ&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQJf_UXBVUjW5knV25F3vL7HVz0FyDo1M_hFKaYYalLx6YzhwU__QdWNiSb_qfSYiZo66v4BsBHrOA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQUB-4rest5b0ZlNEjPzpYFIgWpe0ZAUPtEJnmor6S7aeA&amp;oe=6B35D605" alt="" class="t-thumb">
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
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=tpFyGL5ne6wQ7kNvwG2TxPS&amp;_nc_oc=Adobqh5dkp4BHE-SYuKjAoVY4M06HMD4TELKYujwCo7D7BLGc-gD0GdshTGa2YL9Y10&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQLeEY-6_3Aw5ZvJAquFZjYYCjlCOBfA5kZnRQ8nkoLdGBlHV0_hYxOnEPiTy7Yf4OhXnjt5ZRkGRQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVF_0USvcc8VbT7dGcW7cOdx8AJqyrmqHrMy0HL4x8QAA&amp;oe=6B35AF25" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=taf-yQJagmQQ7kNvwEsFLbD&amp;_nc_oc=AdrhxOHDrDRVCHmsWg9CRsGUOO1QvOeNjGmOuTbFkcFpI2kXkPaWum8K0S9u0sLjItA&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQKYNso01Z509ni9hyT0O9WUXflNE3l10ir7wdTI6_za3yeICSCpAmLyM6KmO-43dNKuscgQBQhMwg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVuyELngLMeNlBdC9QjLK_pLev2Q_xKlRi0FwmKTik0Kg&amp;oe=6B35BF5D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=8D7627NYMxcQ7kNvwGwbWNv&amp;_nc_oc=Adox8RxoujCSwXtJA38kywZcrNo23_9Hbt0W7luTzGFpuo4BbXWBH2vlEam8hANmxQY&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQIPex06FwIAfAxKGTF0Lg8iN1V5Cbuu9giCZ8TS0bi1n7ipcK2iNLdFLACqfFkSVTtBxBultuRybg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVQBkpvcWl_gam5YwO5mDeu1xmcFLRIF5_p8yXgHERR3A&amp;oe=6B35A1DE" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=LKFrHvGdf-oQ7kNvwE5bEmV&amp;_nc_oc=AdoBO_5vteUIc63Zz3jZDuhmJiA5JQEwEaAaSSnS3uTuJvmZ88VUcMP948tTngohFbM&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQKxfOBNud4GTqXRVr3G7_LZL4uNG0nkHvUaBENN6NctBkWvG6DMdqyNgW-boU58YdUfOxKh7z9yhg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVPzSvWyGvbKb7GtlnWz4YbdmFGVFMfAFtfcOuzNRiA2A&amp;oe=6B35A065" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Pr1rbLgpADEQ7kNvwFKoLQ9&amp;_nc_oc=Adp77UNAs_Q0vtulOrtrPzkbJh_PEwJ-ddHyf-DggNuWQvLuCGeQ0hX7icw9UAqrx2M&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQJ4TmyvS3G0zov1_A0gXa99ron1sl1uqkDXCrTxNiMdyvENTvEZrGE7Tvk5uuGdB3xAox4gCsp1pw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVkljwrqAD5geM5itD9TipH-obDnSwlKTEaAvRUB6AUHQ&amp;oe=6B35A1D9" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=55er81wgXnMQ7kNvwHrnqyt&amp;_nc_oc=Adoqkk_bOBmGmq-jJ9AeORyKq2SvDTvwAt0X8Y-vz_kKiAqyZATzlC_aPWrw3y2-Kag&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=zs_Mj9eFJC9GypNGCWTZyA&amp;_nc_tpa=Q5bMBQIl5P6hxzod-pC8qgtPL7lprA9FyH3TbCA8xzgVLR7W1ktQhe2BHj690wLbvn1Goi3xNs3tTqPeXA&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWqFMDFaU-tfqgtL5rekxv_gbahyd4COx1N4FwU9a7fXw&amp;oe=6B35D72E" alt="" class="t-thumb">
      <div class="t-text">#わたしの知らない子どもたち 観てきました！<br>そして、何故この3人のトークイベン…</div>
    </div>
    <div class="t-date">2026-10-27 00:23</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/De9mId1Cb85" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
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
  <div class="spotify-card" title="Stop Loving You - TOTO">
    <img src="https://i.scdn.co/image/ab67616d0000b273fc14cd7b4f461e14e57e281c" alt="Stop Loving You">
    <div class="t-name">Stop Loving You</div>
    <div class="t-artist">TOTO</div>
    <a class="t-open" href="https://open.spotify.com/track/73bzcsDjx9FqzqKWcPLMiH" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Ride Like the Wind - Christopher Cross">
    <img src="https://i.scdn.co/image/ab67616d0000b27330b2be1b59f27ee3527fe643" alt="Ride Like the Wind">
    <div class="t-name">Ride Like the Wind</div>
    <div class="t-artist">Christopher Cross</div>
    <a class="t-open" href="https://open.spotify.com/track/7gUMShP1l20tC0xf17Zplk" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Here Comes The Hammer - MC Hammer">
    <img src="https://i.scdn.co/image/ab67616d0000b273f5e5babccf665ef8c912b190" alt="Here Comes The Hammer">
    <div class="t-name">Here Comes The Hammer</div>
    <div class="t-artist">MC Hammer</div>
    <a class="t-open" href="https://open.spotify.com/track/4yjM4lHNqVOaLwuD2TAThH" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="PUMP! feat.chelmico - パソコン音楽クラブ">
    <img src="https://i.scdn.co/image/ab67616d0000b273a195cc917921a333600991e0" alt="PUMP! feat.chelmico">
    <div class="t-name">PUMP! feat.chelmico</div>
    <div class="t-artist">パソコン音楽クラブ</div>
    <a class="t-open" href="https://open.spotify.com/track/0eckW6Ko6LzYNQmGzfRBOB" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Tubthumping - Chumbawamba">
    <img src="https://i.scdn.co/image/ab67616d0000b2736cfc470251e23a7bb6a38d66" alt="Tubthumping">
    <div class="t-name">Tubthumping</div>
    <div class="t-artist">Chumbawamba</div>
    <a class="t-open" href="https://open.spotify.com/track/22HYEJveCvykVDHDiEEmjZ" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="B・BLUE - BOØWY">
    <img src="https://i.scdn.co/image/ab67616d0000b273039bea39433265a9ba2fe4da" alt="B・BLUE">
    <div class="t-name">B・BLUE</div>
    <div class="t-artist">BOØWY</div>
    <a class="t-open" href="https://open.spotify.com/track/2jTBjozRvi81DWyJ3B2adJ" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Believe - ARASHI">
    <img src="https://i.scdn.co/image/ab67616d0000b273bafb5db86a45e011e1c144bf" alt="Believe">
    <div class="t-name">Believe</div>
    <div class="t-artist">ARASHI</div>
    <a class="t-open" href="https://open.spotify.com/track/2vXuVpGXqIXF6KB2jeWhXI" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Rain - Senri Oe">
    <img src="https://i.scdn.co/image/ab67616d0000b273e6b6320a21a2a6b883708b95" alt="Rain">
    <div class="t-name">Rain</div>
    <div class="t-artist">Senri Oe</div>
    <a class="t-open" href="https://open.spotify.com/track/5RIuuHwig896xkswsMXggP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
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
