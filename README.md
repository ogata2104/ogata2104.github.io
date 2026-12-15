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
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=x1qlLFRxaLYQ7kNvwEj-RPT&amp;_nc_oc=AdpXZLymSPO_1Ms4OYfnb9t9rAbcLM8BvZ5ptt2r8QOROIGWns7btBM9EzGT5lJz1dQ&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQK_Q5z4vGIErls6EoFbeyRI9E0QkDzV5QTB-QsKkCqMt5NC2vPXaWM2YFpi9X7wTcToKif9LEISEg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQW4fkNaVLCu3pfSJbGk4sQyzRBTkTmmB6KrF9MNuXimow&amp;oe=6B26D5E9" alt="" class="t-thumb">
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
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=iWK6-TFvHxsQ7kNvwGyqHIK&amp;_nc_oc=AdpqYoEpDPAHKDoxjGjyL6y8E-UL80OmC0U7z73HX5ClR5nHpHyEUQUmpqAekV0l4nw&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQLP1XbYL7KZnGLJZLPySs9L-lZWtRmi90csphzFQJgoUt1DLW_hstDRjvsRbN9jz5R3nVt_6Ap2Sw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXa9JxC1608zubAhVGPTwTsip7Nh6NvdnsSiiNcBOu3SA&amp;oe=6B26CEA0" alt="" class="t-thumb">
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
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=XfYJmhIXg1cQ7kNvwEXIkgJ&amp;_nc_oc=AdpCHVuURC_un-g09S4NP71CZsMKSy8kougu3RI9Cf95F-R-H_1ZX-a8_TKIOEKc1bQ&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQJ1DR05nZ8-MEpfSv1wcc993_P9xJ4efMN7kCSRGZJZpxKjtWiL5s_WVjFOyrb73Cyp-9d-2nDuyA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVsJ0esBtJCoH_nLZm2rAG4E1hP4yb4XTnEl9WcQ9wIsA&amp;oe=6B26B265" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=8sd0v7V5pgoQ7kNvwHaTomt&amp;_nc_oc=AdrFSpxzrycbDQFwH2sUjOiMxwacfPkmkuU0KryWnIGIBchHAkDmE9IWJGZXTmjd4M0&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQLdWxQXfLe5TPTscFe_SCdo6cotVUP5qVqbH5_O-c7VeBtS3gvGxkwcb9IYaFyxFXsP-DEz5UcwgQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUeKUtM9IS42Jsq3iGxA3gwbcJB2rCOOxr_e8pt8_bYtw&amp;oe=6B26CFF1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=nIyxgqC9eSsQ7kNvwFqsDXX&amp;_nc_oc=AdpiiUwtP5uqxxO-GLNPSOWw1ZfmamV5GITvCxCD9w-c4EuT4NEbjckKEVKdHU3Ilq0&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQK5jX1KpcPeqYnmBbhgWWzt3Yfto0GSLZBeGf7-JS7hsHaomnHtG710piQNGUDH-_cYkuY2gIWSaQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXb4c7_HuWtQ9Bi-P3IVg7Ql1VtAUTWEf_Fzw8JMZZfZA&amp;oe=6B26BEE1" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IyyizwrNzzAQ7kNvwFl6lrz&amp;_nc_oc=Ado27njw57J4du9Ja6mJHHY7-IRuCHQ0s4IX3SvnUEK4WjUt-n6V9eUvZf8H75tsgiE&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQL0TypotdWBgUfL27p2JXjmEFX33pF49JHmkPMy25FD4xkVaQwrNHe3wHVn4z9FUdwrjHve4_L7NA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWcZ5geRlfJbokFJd-pOwAt5e-Es5z57QduHSSZ78xPIw&amp;oe=6B26ACC5" alt="" class="t-thumb">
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
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Mg4V--xp-8QQ7kNvwElxifl&amp;_nc_oc=Adr5WIDKyWTv-jfsTc3FZFEm3qyC1DPQH8YRzJirOIfHHwCuHL48CyO_cj-c2NmRWxg&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQKVokwJjvdnxDeYmJtQuLm9Z0QlFXC92DXAKBISzji7YDPnWwQs7el4n5dMCfgpYPRbNeHv_ihy9g&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQU8dcbrbGOStV4AxAYGozTxM4B0jCbwWxSVM9JM36aWSQ&amp;oe=6B26BE25" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=muahH5qtMx8Q7kNvwEQ3ylw&amp;_nc_oc=AdqHkHZuVMsMGl22l0KOjY2Q02MaaaLn63TNqSabNjPFwxxCGtQoqp33QeshCgDCDoc&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQIgLsGL3C0Uju9hVKJZFn8jtC6pJFk_MLC1u-h9H9fPTxGcYtifmpzbim2Ecm4nmTeN8a-8xK6XhQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVvIy1DlDKn7NLPNXJTjZWfNuXMuF-hRfpanaElX_eEDQ&amp;oe=6B26CE5D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=XOQFHSpURTwQ7kNvwH26gRo&amp;_nc_oc=AdpOq8bY5NG-w1tZCn_Tw4OIDFONXSCSU_L7blYFEIOyvPXiYiH6Y8D7p7rvvJNeglU&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQKRtPxFyepctJHD_d0oPJ2Tp8cf-DK2gzGTkj8-2YzxTp5dPy1FpTMKRaawe6aJjWVs43mPAojCUA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWuid_2bKgepqwemqLmaCvTzGsVoPCSyBZ0wpJPUjzoXA&amp;oe=6B26B0DE" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=eYTOZnTVju8Q7kNvwGr2GWU&amp;_nc_oc=AdqkaS9X_cURMXvR3vPrQ6XTC3I_Y204PubEnHt_iEZBfxpQGKHxtT0z8efoSlHkIH0&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQK3s_tKDt8WzuJ3Ga71KyTExf4Wrfx7t9J-UVp_R86UuMArbShe_YYWOVpnlkFbFu8BC2ZfjhAL_w&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVIsDZgiJrBRUWE6IJ8Bo8RKjTnE6AGs0RP5UkaTG4_9g&amp;oe=6B26AF65" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IsPQ0aNvYa0Q7kNvwEuIWrW&amp;_nc_oc=AdqqDiAm45qcKMx2imLZ5DuyIMzWHiaFfE2ssYWmAFU5rc-fGo0P30OshX7AC44TSCs&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQL7HQuYs7_OQJ-RddidHnQ8FTUwRl82UpGu4BpyyxbxCoBB0DzFNLoKwm7D-MsOLhi5x4DHo_7UXw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXY7ZTXmlks1QZQLmMDEgBc6KBdAY3hCcnIMc6JGKKFHg&amp;oe=6B26B0D9" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=3Gbf7g--nmgQ7kNvwGVtPjX&amp;_nc_oc=Adrjf0loLV7aMIcT4a3vPjWk4iUvD--jZl6VH169aacbxQ3QsgZAVDYq7qoHOkEiroE&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQIP1GvI2ACUfJEXIt470dBFQfisauO10s7ziRrdcJaRB-kvc8Lo55odZa4I283t8big_jpmKgebZQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQU8KT4hw8zolnMpVPTFrciRCJ_2yr3AvsZE7bIHSnWJgA&amp;oe=6B26ADEE" alt="" class="t-thumb">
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
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=i9L5NpDf274Q7kNvwG1Phsa&amp;_nc_oc=AdrCNo5ICvK-1Qt-muddgVw5_F4ky1AZQLiRvI9y6SaUqpzzhkeFqJD-R_qPApVLgBE&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQL1LKPVK-UbLV-32vLZvrTzgIwPtSU6XVtEqX5-BUVgbiUyBx-6qfKIxsOIw_tq_gZ1oKnRDwMRTA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQV2qyTF7Mk9B9jNORzWR9sdzqScuklp3plJYTTC_lw-MA&amp;oe=6B26B15E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=ns_d4LNSIbgQ7kNvwGyv6fA&amp;_nc_oc=AdoesJ6Y31IqiJkKihdXhvUt--_1zgfpKipfZfiiFEjwAx6qeI1UGVaHawqCJkIs0mI&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQIX8fwDhYKb_q7IzPrPx5hrOsfGI8918Gs2S-dHLTJofna9zNPuFhVJCSzb4Ck1Ld5gIQvbfUAYrw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQV_o2ytIsXpko_2CNzB77VhVEZ6h8s2xmiVhc3F77SQtA&amp;oe=6B26C235" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=PpcxFLrZlLUQ7kNvwG5YHQC&amp;_nc_oc=AdqBYIdwEsqHeKmG-5ouLByVWOHbfeAUdbUinvqZrWjMXF9hZ6zkDCAqvxAnYrF8SAY&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQLPcmHsfW8CUvW8r7nmMjkkaPDJY495sOsDyy9ZnvonU-D9yWV980ReJX4JdQsHjoiMnjlkCBgLbg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWoiGo8TfbqY1Tb9kNH08wBQNS8FrBM2SYQMoXbfgaXnA&amp;oe=6B26ADB6" alt="" class="t-thumb">
      <div class="t-text">初めての #南町田グランベリーパーク 。<br>楽しいところですね！<br>そして、やはりサ…</div>
    </div>
    <div class="t-date">2026-10-16 22:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DejsFkylRBW" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdfaf0; border-color: #f5ecd0;">
    <div class="t-content">
    <img src="https://scontent-dfw5-1.cdninstagram.com/v/t51.82787-15/844890011_18645131539027991_5892416747751645589_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=RltvHT2MtjcQ7kNvwEXoeWO&amp;_nc_oc=AdrA8NLNxN3C-X0-OT2nYMdtPOzQjz7wvrYnOnD_DXDI06EuswTucur9Pf8GGOhTqNM&amp;_nc_zt=23&amp;_nc_ht=scontent-dfw5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=5ohpRYR9hA_1JHBaaR0Ijw&amp;_nc_tpa=Q5bMBQITLAuUBQpIftiw5HM-wPjk1Q492hYWVtqUDn-xqSs8nMigTlqO_q_nv85l4N3xPNpKwSfFLnydVA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQX7XO_NejqqQKMP7xLjlZChi88YZRJHXOvXGVihqthz5A&amp;oe=6B26BDE6" alt="" class="t-thumb">
      <div class="t-text">噂に違わぬすごい映画でした。とにかく高密度で観終わった後、（いい意味で）どっと疲…</div>
    </div>
    <div class="t-date">2026-10-16 08:20</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeiH_O1gXbf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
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
  <div class="spotify-card" title="365 - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="365">
    <div class="t-name">365</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/5h68SoVFGleijCtjEja3xG" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="I think about it all the time - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="I think about it all the time">
    <div class="t-name">I think about it all the time</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/3OaFGqHUyxGVkOcSILw8Kx" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Mean girls - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Mean girls">
    <div class="t-name">Mean girls</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/1qKCO2Tocwg8CbepJ9uDtd" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="B2b - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="B2b">
    <div class="t-name">B2b</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/4wTvw1dBiPXNiHTh0zzpcI" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Apple - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Apple">
    <div class="t-name">Apple</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/19RybK6XDbAVpcdxSbZL1o" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Girl, so confusing - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Girl, so confusing">
    <div class="t-name">Girl, so confusing</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/41krZZovstMJKeJZJtbL78" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="So I - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="So I">
    <div class="t-name">So I</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/0AkiAfilrTUXV49dleC5SB" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Rewind - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Rewind">
    <div class="t-name">Rewind</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/50GxvQA2KEWNt31EdwIlzY" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Everything is romantic - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Everything is romantic">
    <div class="t-name">Everything is romantic</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/5sMEEjviCkH6Rp5X2ZvIIc" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Von dutch - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Von dutch">
    <div class="t-name">Von dutch</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/3Y1EvIgEVw51XtgNEgpz5c" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Talk talk - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Talk talk">
    <div class="t-name">Talk talk</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/62fqMvguJbsSs9HKhhRfuS" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="I might say something stupid - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="I might say something stupid">
    <div class="t-name">I might say something stupid</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/0PFZCt7UNmpas24HejQGu8" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Sympathy is a knife - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Sympathy is a knife">
    <div class="t-name">Sympathy is a knife</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/5c9tBmJKbTdn1vhzXHeAwW" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Club classics - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="Club classics">
    <div class="t-name">Club classics</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/0CySZwyRJ0vyUqtSjM9i2k" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="360 - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="360">
    <div class="t-name">360</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/4w2GLmK2wnioVnb5CPQeex" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="走れ!!!!超特急 (EUPHORIA Live ver.) - chotokkyu">
    <img src="https://i.scdn.co/image/ab67616d0000b273e8a7264fd908d006d958ecf5" alt="走れ!!!!超特急 (EUPHORIA Live ver.)">
    <div class="t-name">走れ!!!!超特急 (EUPHORIA Live ver.)</div>
    <div class="t-artist">chotokkyu</div>
    <a class="t-open" href="https://open.spotify.com/track/22Uyfd2Z04qHvgxSPu5CNk" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="gr8est journey (EUPHORIA Live ver.) - chotokkyu">
    <img src="https://i.scdn.co/image/ab67616d0000b273e8a7264fd908d006d958ecf5" alt="gr8est journey (EUPHORIA Live ver.)">
    <div class="t-name">gr8est journey (EUPHORIA Live ver.)</div>
    <div class="t-artist">chotokkyu</div>
    <a class="t-open" href="https://open.spotify.com/track/6TlNi7qHdua4DebHVmJY9M" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="8号車との歌 (EUPHORIA Live ver.) - chotokkyu">
    <img src="https://i.scdn.co/image/ab67616d0000b273e8a7264fd908d006d958ecf5" alt="8号車との歌 (EUPHORIA Live ver.)">
    <div class="t-name">8号車との歌 (EUPHORIA Live ver.)</div>
    <div class="t-artist">chotokkyu</div>
    <a class="t-open" href="https://open.spotify.com/track/6FZALqHoOxd0sFQ8uEqsWm" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="fanfare (超フェス 2020 Live ver.) - chotokkyu">
    <img src="https://i.scdn.co/image/ab67616d0000b273afc2af2db6b5f4f709584ca0" alt="fanfare (超フェス 2020 Live ver.)">
    <div class="t-name">fanfare (超フェス 2020 Live ver.)</div>
    <div class="t-artist">chotokkyu</div>
    <a class="t-open" href="https://open.spotify.com/track/0cpQ40JHxhK5o4pazYzv2S" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="fanfare (Live ver.) - chotokkyu">
    <img src="https://i.scdn.co/image/ab67616d0000b273de25638391eeccbda6d1008f" alt="fanfare (Live ver.)">
    <div class="t-name">fanfare (Live ver.)</div>
    <div class="t-artist">chotokkyu</div>
    <a class="t-open" href="https://open.spotify.com/track/1EpsXEt79XDVB4aJTr3Mg7" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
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
