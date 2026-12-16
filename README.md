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
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/958682622_18666748912027991_2596347489042097465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=4xHfsRfVHzsQ7kNvwE_XIOl&amp;_nc_oc=AdoqDd2FjuGfhnloHRw87nxclVNGoxWKggMfctx5hFe_DiCLrIDsdrUOjyN_1GCUB9g&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQLewPNJNsNGTrPe5sdXDlRpIk0CeAhO9BtQYZek1yC4eoYhArcwk3ExEc8VopPcGBMXMBSJNaM5uw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQW37rRLpJI6WvfQXReZ5AJrzCvlpX2XcjKAdzG3g9C6-A&amp;oe=6B28EC4A" alt="" class="t-thumb">
      <div class="t-text">久々にラーメンインスタ。<br>がっつりスタミナラーメン頂きました。</div>
    </div>
    <div class="t-date">2026-12-16 00:58</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg-Z7ZpgWI2" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=gkKMLNyPVCAQ7kNvwFtq1qg&amp;_nc_oc=AdrYntM-7-qoAxowQTzhlUk3KLnVVWZpB6qFBq2j4pr9LheMs5A27RT4jDLcE1KvAns&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQIQBDdbb7ZoiznG3mXEGi2f3bMA3_Uh4uQjZ326peb8sIVJ6Db6HIBZ9yWuFT1UQudynGYmbAa-aA&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUxXyONN5m_-LMvXpt1-9z-QnQbMoKI-fz3_u0nay7VKg&amp;oe=6B28D029" alt="" class="t-thumb">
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
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=zZXuBsvbqvwQ7kNvwET5nue&amp;_nc_oc=Adp54oM5Ac2RZ3I4GvsNmtnpjBIp9KzjTe91tKBBXqmPBvmYLTMpw-kRdcDcxsmwde0&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQJEAEeP_TyYkHiIJFp5OnjEsQpFqTcFjWxBG7sHERuJI_OI8Sm-ISaIQP6XFVn0OvNP2gnlgm8TLA&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQW63JgDR8VgjZZxJaTqyG_A5lv0LO8mFFd3yjcJuGvzsQ&amp;oe=6B290120" alt="" class="t-thumb">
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
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=JZcLAAZqbEYQ7kNvwEXTHvV&amp;_nc_oc=Adr0MnUNHiO-_QlxR29B5z-vFH9hxPnj6NrOFv2mvazLmrApJcIm4F0Yny8vjkXJhaE&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQJozMVqGm0471AxPbaf0IIYG4073MJmek0fU2MBf-bYr0w77PgdJugKMC5Gf8SM0dJaSik2mcUifA&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQV6NA7irPYs5bBBJXSprm3RSVTvISeVNA6kGnHiNUUa-w&amp;oe=6B28E4E5" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=lFmDULaue8oQ7kNvwEnIdoA&amp;_nc_oc=Adr9KLE6zcjVvIwN-aN9QVTyGeudVk_lldg8NzL3BkCai3SVkDLXFCUgMCAZC-snsj8&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQIB0wPh8x06N2KSzI3RgKUWzMI0Pth73oVTN67RdVPgOPs7Bs42qaj-F9oX5-kOAboIrDOsYLJp-w&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQUyqBweAyjnviohRctqh-mq_sAX1xqIWeRZCy9xIf9Qag&amp;oe=6B290271" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=SQDmZo6GLE4Q7kNvwHBLQ5h&amp;_nc_oc=AdpxKDF0IhmWcr77Zwouiv6x33wn5MGdPj9bSxeLRvA_7uJDZqiL0oeNhMASn6ARIns&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQK3NFrTQffUc0KdoXBNkIi78NmgB_yYJ7_Rj2D1Yh-xVk9yC-RrzE4u0sV6_F98ReO-3VSk0ztyOQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWoB-BBJP_PqvowDi5xCGoa4w0SD7Zp1oD5yqc4IRAZqA&amp;oe=6B28F161" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IyyizwrNzzAQ7kNvwGgc_O2&amp;_nc_oc=Adr9ZFNhZ2KAZJ5BbRv8dwbZdJYFs0d92qcFZUu_Cncp16Pflk_bjg6GDl4FxpLai9s&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQLdTdEhV5o8CfYrSyK9XSWuviPb7pqyHB5FlM-K5T7kk8J5c32U_KcnuprzNyHkzQ-bB9MkyQElxw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQXHUuRYvfN3Y8R3ncEXLi0b9cfwHDdewd8W2EDmVx_Jcg&amp;oe=6B28DF45" alt="" class="t-thumb">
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
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=tsykZv41Tl8Q7kNvwHG7kGo&amp;_nc_oc=Adoo0D8LcunB8r_0SjpudPbtV4sO_xMFpFxhqjchiOqgNoNPKz3O7nexEdrjNIdekxQ&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQIwotnokOzcEtzfpFcZeh3oECy1bmC_xZOSVaOwLMY0oO9ELG2nVorG0Yv9Ximo_OchbRVmR73IjA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQUczD2vc7WdKXK1TYVv5FmuYNhAEcAFzLpBl-43sFIXyQ&amp;oe=6B28F0A5" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=BHt9cOQKHa8Q7kNvwGGaWrg&amp;_nc_oc=Adr_4Tl_Q0Fq67yVY-pSKv6COApSN8AUtOah8AxAGWWKU6gJI-48OxmsGpeN-m39B-A&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQLB01UH0-7cBauKimy3PwvR2Bh3_LaG5Hfr3mZPXRtMn0ux4bVq9CnzTImW7ZKsqbibzhP1RJeWDA&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUcpNFoirI0M_89aRZq4_rjb9EbOSz6jzKTG0gN4mqvqA&amp;oe=6B2900DD" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pwJbsnvSXQ8Q7kNvwHqYJuv&amp;_nc_oc=AdpYqAmpq-HrB5XeZaAcnr-p9UPEq5m0JO54TKPSjWa7BZSIgM7pi5-Pf0I7p7Kw0zs&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQJsFfRLKoKTuTHbzyOYo5nTSQzSQSPwDsV03e8PfWF0IW-t9rhAihEKJzClOlliL-lL9oemvRVtDQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQUWF6VIKcki__TaOqivjbJFLhwN6EFwlAbTGRmGconwWQ&amp;oe=6B28E35E" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=HqzaR_vg8BYQ7kNvwE7YY2k&amp;_nc_oc=Adqtx8m8_MFhIICVVW6O3PcyeCcuxXQwfF8QVW11GWDZhro-k_h9B3FRu4ZuDagBZTk&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQL5p30wDI36aFHdBXPGOC4oYeOK7kIQuD5XluxtOrazAfTCseafQuLi-g3tM8htYyPDN9YnSLdfYQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVb8SLsoX9z4BJoqcdDuzNyRPOLxMFYVl4iYy4POJ11MQ&amp;oe=6B28E1E5" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IsPQ0aNvYa0Q7kNvwEtDuFs&amp;_nc_oc=Adouijc9QemN7cZQ4Aw5QCIoKkRYEU4NcsS3i7iGOp2dfyuNMjEydxuGmhsoKrPLPAc&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQId_KVjsZbyZdA5YMaRJNhmeEDN_fKDLwD8svq-SCGAjBqKMBKT4a_aEQ-Oogsu9myXtcmXjow9dQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQXSITVJp89FCmGm_72gthrY9pEAS1C90IHqhWsRtgh1pg&amp;oe=6B28E359" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=3Gbf7g--nmgQ7kNvwHVeeaR&amp;_nc_oc=AdpWu8IsTV6YujdokE-HS0YFy-dKexGqI1g0MZ6tD0Af4elvsU7jMERShAQ-zuIutvg&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQLD-ggmmJd51CsSIXuB8aC3oxE4arBD9-Xs_ftzRa815PtzbtR33I0wWioU4owgzMTLr1AEcC1Zqw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVam9t07zSwvW48ayHNBoNq7dHhA3W2PIRA-hg5wy5ltg&amp;oe=6B28E06E" alt="" class="t-thumb">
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
    <img src="https://scontent-sea5-2.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=_VUFssG6t78Q7kNvwGYNcSJ&amp;_nc_oc=AdrGB-3daqzJVZ41R_UZn3DlvrOzUY3qK0Xh9YJ-I4oAmHw9frU2CQk6-s3GbwYropQ&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQKoTa1MzS_WXi0p53bqffBAKIH1t5l1awWBbZCT5LMi52yXUIcqKJdV6kVrNtOIZMDrEbNhswlQIg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQUXcVSLGOPJeEUOhEhp4_fkWzVk-88v6sVB0Uc52Innzg&amp;oe=6B28E3DE" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=VkgYcfknTa0Q7kNvwGwkUjz&amp;_nc_oc=Adom10aoTB87RrJz4lr5ZYiPnXo-dY6PA4voJU5xpgRQOohX27uMJOVv3CZ3MZjGKmg&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQKkfIQ48wTXria3vsVKBcFT-VtPVvb03gVyDZ3F8nzi_WXFgvOsZLSxdE3UhneyI0jvg3YD5SOI1A&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWlkeWJlJNGsmDSzDVVcDRQJv9cOSLvits7ubSfex6Lhg&amp;oe=6B28F4B5" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sea5-1.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=PpcxFLrZlLUQ7kNvwH6DZAq&amp;_nc_oc=AdpxG5QFk9qcvR5c5xgnGfD37dHyvQyQZDemzo4Cbsv-WMoc5l6-V2WIXEx4RhqQgM4&amp;_nc_zt=23&amp;_nc_ht=scontent-sea5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=bXFQ1X4ZY-UVC5_Ek-KaKw&amp;_nc_tpa=Q5bMBQJbBqsMZS2cQcKDwOTZS0U4Ju7QbHzvogXhEpcxcAYMC0R4ilpgXMdRTVJuh1OWez3hV1y9l7QtEA&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWA916fJBl7Ga_f8ABtRA9ApiYA2SoFaaZ9xvbktVlYbg&amp;oe=6B28E036" alt="" class="t-thumb">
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
  <div class="spotify-card" title="Clappin&#x27; - NONA REEVES">
    <img src="https://i.scdn.co/image/ab67616d0000b27376e820e6c588a6e20abd38b9" alt="Clappin&#x27;">
    <div class="t-name">Clappin&#x27;</div>
    <div class="t-artist">NONA REEVES</div>
    <a class="t-open" href="https://open.spotify.com/track/7DWK4PdKotTW7Oy8KzlzuM" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="N.e.g.a.t.i.v.e.B.o.y - NONA REEVES">
    <img src="https://i.scdn.co/image/ab67616d0000b27376e820e6c588a6e20abd38b9" alt="N.e.g.a.t.i.v.e.B.o.y">
    <div class="t-name">N.e.g.a.t.i.v.e.B.o.y</div>
    <div class="t-artist">NONA REEVES</div>
    <a class="t-open" href="https://open.spotify.com/track/2FxwjMnj54SeE6mAYF1noa" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Hey､ Everybody! - NONA REEVES">
    <img src="https://i.scdn.co/image/ab67616d0000b27376e820e6c588a6e20abd38b9" alt="Hey､ Everybody!">
    <div class="t-name">Hey､ Everybody!</div>
    <div class="t-artist">NONA REEVES</div>
    <a class="t-open" href="https://open.spotify.com/track/5V6UVJPQAyKKeOhKdTSxLy" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Valerie - Steve Winwood">
    <img src="https://i.scdn.co/image/ab67616d0000b273475f52997f4a82ff0740bcc9" alt="Valerie">
    <div class="t-name">Valerie</div>
    <div class="t-artist">Steve Winwood</div>
    <a class="t-open" href="https://open.spotify.com/track/3aAuIvgJGdp4wWd60riWfB" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Don&#x27;t Stand So Close To Me - The Police">
    <img src="https://i.scdn.co/image/ab67616d0000b273fb1bc65edf4717e75fbc70ab" alt="Don&#x27;t Stand So Close To Me">
    <div class="t-name">Don&#x27;t Stand So Close To Me</div>
    <div class="t-artist">The Police</div>
    <a class="t-open" href="https://open.spotify.com/track/5veJDT0MLsLbhYsx42GXUD" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Mad World - Tears For Fears">
    <img src="https://i.scdn.co/image/ab67616d0000b27345546ed4af1a0d4c58a8ff50" alt="Mad World">
    <div class="t-name">Mad World</div>
    <div class="t-artist">Tears For Fears</div>
    <a class="t-open" href="https://open.spotify.com/track/0Qv7xi6uPSqH2k82tOkGSt" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="It&#x27;s a Sin - 2018 Remaster - Pet Shop Boys">
    <img src="https://i.scdn.co/image/ab67616d0000b27331f17f2b636f0f1c8d83dc42" alt="It&#x27;s a Sin - 2018 Remaster">
    <div class="t-name">It&#x27;s a Sin - 2018 Remaster</div>
    <div class="t-artist">Pet Shop Boys</div>
    <a class="t-open" href="https://open.spotify.com/track/5fy4vfEtv6lzqLx2Mt7stF" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Modern Love - 2018 Remaster - David Bowie">
    <img src="https://i.scdn.co/image/ab67616d0000b273db0917ddd4139153bc1d1a1a" alt="Modern Love - 2018 Remaster">
    <div class="t-name">Modern Love - 2018 Remaster</div>
    <div class="t-artist">David Bowie</div>
    <a class="t-open" href="https://open.spotify.com/track/3gxEZXUjrNbl3TlSrTGbR5" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Lovesong - Remastered - The Cure">
    <img src="https://i.scdn.co/image/ab67616d0000b273c6e47e1240c011b60691559c" alt="Lovesong - Remastered">
    <div class="t-name">Lovesong - Remastered</div>
    <div class="t-artist">The Cure</div>
    <a class="t-open" href="https://open.spotify.com/track/2mIrfke7vosXAEWfz6ucyo" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Let&#x27;s Dance - 2018 Remaster - David Bowie">
    <img src="https://i.scdn.co/image/ab67616d0000b273db0917ddd4139153bc1d1a1a" alt="Let&#x27;s Dance - 2018 Remaster">
    <div class="t-name">Let&#x27;s Dance - 2018 Remaster</div>
    <div class="t-artist">David Bowie</div>
    <a class="t-open" href="https://open.spotify.com/track/3ix6K4wZY29bCujrSznwFZ" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Just Like Heaven - The Cure">
    <img src="https://i.scdn.co/image/ab67616d0000b2733805e2773ac94ed04642edc7" alt="Just Like Heaven">
    <div class="t-name">Just Like Heaven</div>
    <div class="t-artist">The Cure</div>
    <a class="t-open" href="https://open.spotify.com/track/0lNudhCTfcGBQVvSO22g4r" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Englishman In New York - Sting">
    <img src="https://i.scdn.co/image/ab67616d0000b273d0c7c131a979c9e5436f89ce" alt="Englishman In New York">
    <div class="t-name">Englishman In New York</div>
    <div class="t-artist">Sting</div>
    <a class="t-open" href="https://open.spotify.com/track/4KFM3A5QF2IMcc6nHsu3Wp" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="How Soon Is Now? - 2011 Remaster - The Smiths">
    <img src="https://i.scdn.co/image/ab67616d0000b27304480d4422fe67d383386660" alt="How Soon Is Now? - 2011 Remaster">
    <div class="t-name">How Soon Is Now? - 2011 Remaster</div>
    <div class="t-artist">The Smiths</div>
    <a class="t-open" href="https://open.spotify.com/track/1YrnDTqvcnUKxAIeXyaEmU" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Just Can&#x27;t Get Enough - Depeche Mode">
    <img src="https://i.scdn.co/image/ab67616d0000b27388ffe8c41647856e6fa5e1ab" alt="Just Can&#x27;t Get Enough">
    <div class="t-name">Just Can&#x27;t Get Enough</div>
    <div class="t-artist">Depeche Mode</div>
    <a class="t-open" href="https://open.spotify.com/track/0qi4b1l0eT3jpzeNHeFXDT" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Rock the Casbah - Remastered - The Clash">
    <img src="https://i.scdn.co/image/ab67616d0000b273280b72ca76b4734debfc190e" alt="Rock the Casbah - Remastered">
    <div class="t-name">Rock the Casbah - Remastered</div>
    <div class="t-artist">The Clash</div>
    <a class="t-open" href="https://open.spotify.com/track/56KqaFSGTb7ifpt16t5Y1N" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Radio Ga Ga - Queen">
    <img src="https://i.scdn.co/image/ab67616d0000b2730b6e29757c37fb90e4587f65" alt="Radio Ga Ga">
    <div class="t-name">Radio Ga Ga</div>
    <div class="t-artist">Queen</div>
    <a class="t-open" href="https://open.spotify.com/track/6N717o83wbmahFGUqkjQj7" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Come On Eileen - Dexys Midnight Runners">
    <img src="https://i.scdn.co/image/ab67616d0000b2738bd8adbdc4727d9080240905" alt="Come On Eileen">
    <div class="t-name">Come On Eileen</div>
    <div class="t-artist">Dexys Midnight Runners</div>
    <a class="t-open" href="https://open.spotify.com/track/3MrWxJaD2AT0W9DjWF64Vm" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="I&#x27;m Still Standing - Elton John">
    <img src="https://i.scdn.co/image/ab67616d0000b273eb11e2abccdca41f39ad3b89" alt="I&#x27;m Still Standing">
    <div class="t-name">I&#x27;m Still Standing</div>
    <div class="t-artist">Elton John</div>
    <a class="t-open" href="https://open.spotify.com/track/1jDJFeK9x3OZboIAHsY9k2" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="The Winner Takes It All - ABBA">
    <img src="https://i.scdn.co/image/ab67616d0000b2734d08fc99eff4ed52dfce91fa" alt="The Winner Takes It All">
    <div class="t-name">The Winner Takes It All</div>
    <div class="t-artist">ABBA</div>
    <a class="t-open" href="https://open.spotify.com/track/3oEkrIfXfSh9zGnE7eBzSV" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Every Breath You Take - The Police">
    <img src="https://i.scdn.co/image/ab67616d0000b273c8e97cafeb2acb85b21a777e" alt="Every Breath You Take">
    <div class="t-name">Every Breath You Take</div>
    <div class="t-artist">The Police</div>
    <a class="t-open" href="https://open.spotify.com/track/1JSTJqkT5qHq8MDJnJbRE1" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  </div>
</div>

<!-- SPOTIFY_END -->

---

<h3 class="tagline-type">🎬 Movie Ranking</h3>

<style>
.movie-ranking-link {
  display: inline-block;
  padding: 0.6rem 1.3rem;
  background: #fff;
  border: 1px solid #dce3e0;
  border-radius: 4px;
  box-shadow: 0 1px 3px rgb(0 0 0 / 0.08);
  color: #24292e;
  font-weight: bold;
  text-decoration: none;
  transition: box-shadow 0.15s, transform 0.15s;
}
.movie-ranking-link:hover {
  box-shadow: 0 4px 12px rgb(0 0 0 / 0.12);
  transform: translateY(-1px);
  color: #159957;
  text-decoration: none;
}
</style>

<p>年に一回つけている、個人的な映画ランキング（2012〜）</p>
<p><a class="movie-ranking-link" href="https://ogata2104.github.io/cinema-ranking/">俺の映画ランキング ▶</a></p>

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
