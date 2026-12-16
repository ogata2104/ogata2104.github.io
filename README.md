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
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/958682622_18666748912027991_2596347489042097465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=4xHfsRfVHzsQ7kNvwHQiDEn&amp;_nc_oc=Ado2nltAIBwXeIp-7ONVeLJ44qvYBgNxdGg7xjQ0OEwVdG8_zAY4wviwZ1ZyA0NyhE4&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQKO-JJby4fxXwhBLBDDXpHJHPS2cYx7M2Pa_kZ9ysGuvvP3DTjE2p33x4nCH2nKjmGT_5dt_lAfpA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQU2wsv_wVdyLPkgjdYVOjoeZdLLFR_KFhcrKdVE1AU_lg&amp;oe=6B287BCA" alt="" class="t-thumb">
      <div class="t-text">久々にラーメンインスタ。<br>がっつりスタミナラーメン頂きました。</div>
    </div>
    <div class="t-date">2026-12-16 00:58</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg-Z7ZpgWI2" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=x1qlLFRxaLYQ7kNvwFTTcqp&amp;_nc_oc=AdojRQ3WZu1cUyzgLOLDeN9P7fQEJuSCZ8O_gjHuT6yViSXWtqt2FwRJO1J1FYk-Jzs&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQKKNVJeEghFtxsNDy4CvZqjowIyFGYJSxAaYrqxZSQ2N78DMMspOJg0XqZr7QLgN_2EjQZaLQx9ng&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUGPr0Vg4QaLUpQb00uvYjPr9Vq_fkBjXIbuOIva-bFAw&amp;oe=6B2897E9" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=zZXuBsvbqvwQ7kNvwHz8l4F&amp;_nc_oc=AdohlKPHFdLbGwUll_sDeHeRkszAQLtUsD1AAMApDAGcpd1gK02n5trC8PH2WbAbGDM&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQJnj4BPUYPCk96yuRbWnae9C7YasJHnwNCjlTt70cIsVFXAqfQ-p4HgwR4YQc76BWKR9AYRGni5Kg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWjqDDIvuf6IsBuTqfGiUZs5m5ivwiw2VAprOCppG-2gg&amp;oe=6B2890A0" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=JZcLAAZqbEYQ7kNvwFEp4na&amp;_nc_oc=AdqCPegGoOzrY-_JL7F2jD3xWl_qQi0Avz6xEegvES7_DK8rjt3jYPIpNKcZ_FeoWhc&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQK0dPOzzLlPdrv7GF9ljwoYqorR7l67PK4tzohfrxKB-GlRKmdZ_MXLrhZoEem6Y3KkUrMHsC70rA&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVO31z9vG5iQ2mqcFvT3XLoCxfyr0mlE9Nrcxt63lj7Fg&amp;oe=6B287465" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=lFmDULaue8oQ7kNvwG2IZV4&amp;_nc_oc=AdoqlYrrJ64pFP28fVLKmcSGzzId9iMuvIkmdywVZ_Y0z4B_4CLNngazkMDbxJnsNiw&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQKaAOmckb7PREpXHhq9miRxt6Aw_o24ySqvFOAkl8xBEe_OLp-Bk9QCQekO-k6N-0yrWwPl7DNYWw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQV8R3E-r8CO_kg0Ku16aN1Bxf979OIf6YlvrN06Gwlr6w&amp;oe=6B2891F1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=SQDmZo6GLE4Q7kNvwHwnwTx&amp;_nc_oc=AdqBelwIBeh6rJ6X8NT2JVtIPQ50HAb_d4s2mvatWEF8QhDpZqDpqGvf0MkxQd7QqN0&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQIaq3iFh9gs3RpTHqvWSZdQk6mqroBJQ7_RfxK2Jl9Fi6nLe22snr5j5r2HEsZRMhrsL9gOB5KozQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQU8sFcqJU9dQeo75ccI3tNzAz91qf0JIkEhjLXw5HctZA&amp;oe=6B2880E1" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IyyizwrNzzAQ7kNvwGnzeKM&amp;_nc_oc=AdrPGS1kHzPAEnrZj1oivsvzvUPzKk37Whwf1TmM6TNPHLsaDsD9w6IL2sW5fdkpUGo&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQLq1SD4kNOrTyTCshTwNesmi_4tNJ2wVCk-B453XktJA01C1jdi2fOI1tCTYx7bhRneYLqBArkywg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWe69WJcu-WcOpW_OISpI6DX9NQ6y7hygUVSpCd3EkQ_Q&amp;oe=6B286EC5" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=tsykZv41Tl8Q7kNvwEq6pR1&amp;_nc_oc=AdrbMohf3ojkkNHPYOWiMxgzGL110wK4izyjEmOUcczffNiHTs90mj6UAhHvlIA5ma8&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQIftwY_hZ_stjD6vNOAhAVnaXVnjCTTTRjzTNIVO2X2c2_-KzLwf5rVQzk7xYx4PVkTR36XpBVPIA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVWZM1X4UmguiLJA0FLfosv3h5hZvWwug0xf65eKvNxwQ&amp;oe=6B288025" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=BHt9cOQKHa8Q7kNvwFf6QgK&amp;_nc_oc=AdqWBdU8cb8tJXvIYQ1606yOzgM5Gw1br4RkrfsWNSy5mBXlRLN0oBmcdIuGH9BLS14&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQJ6ZRDPySvU2sKYnmYJS_NbOQ3KJJM9vsG14fsUFGryxODKV8vHlFvUjW8Au7I8wbCGixikD42OZw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWT1SM7OBRbbf0g6cQljjb1M3LUp1t7JsXHuBc0iBIyJA&amp;oe=6B28905D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pwJbsnvSXQ8Q7kNvwGORTol&amp;_nc_oc=AdoLMC95EnLpfGrQ1AkT_goDIOFFZuy7xrJ_TnPRbeWGKQPKyG3BRS5Cnrlq4x_CTbI&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQJbNtAvDfU1WdxxKbVVEYEvCCdWaVN3v_ZoXG6bGgK1Ulp_YF-GErj9pQ9H61x6PU4I8D0KIfZNfg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWfrM76LvAVRd70MHLjr-VOxBUqlsI-Saj-nnQunThN6Q&amp;oe=6B2872DE" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=HqzaR_vg8BYQ7kNvwGuNhtd&amp;_nc_oc=AdoOgbJ_13O-7BPp1vEpoDBKcxXPTVL4284phEz_Lp2jDnmoFYsu0olHkX5dYZ3pySQ&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQLuwdmBAqVXGmqyXZeshBZBCUYIU-AIFxeFrDAjV7BNUIWhM7JZ9AOSbbhH0pXHV76bJPyKwtrldg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQV2p3llNrcIYtOCCl7sUXdviW0bu9kETvweN8zk7ssn1A&amp;oe=6B287165" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IsPQ0aNvYa0Q7kNvwFKHJMA&amp;_nc_oc=AdrRhXDy30_g-KqnGzqNrurYmMd0BGLG-knCRmJ-xr4TtKCfZaBlM2ZdshSKNjRd_ls&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQJJzqnZz_L7YGE4SNWjrmyPQmd84T2AY_ePlai_4xME8lFhuf57lmqfUvd6NSNpO1gYtA6hZehIAw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWNJEwQNtTUoFA5uCph4nt1VBbUPzheMVJQ3kOfOv4Uag&amp;oe=6B2872D9" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=3Gbf7g--nmgQ7kNvwEKNPiT&amp;_nc_oc=Adp4I3yXlwU9JeCOzU_NlLmCaiD5ayaoh8uc1GgLssg0y8ABOP7Qy0TT1g6b4L9Vw40&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQK7ORrSGSNQY3lrYYztUIbaCms9strtw_Oy27jIRxg9mObIV9eIG3vs3k0rxy5B41asn846cs0v9Q&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWNQy5ZyuHLI06dxu9nbJJa2yzLRcmXo9R_0dJtTI8-Mw&amp;oe=6B286FEE" alt="" class="t-thumb">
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
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=_VUFssG6t78Q7kNvwGYnyxj&amp;_nc_oc=AdrfbNHtr_-rCMBCPuLZIT2dytkBHbb83pV2q1EK6_bmZovBDdRH4-vEazuJB_bxnWA&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQJn1rqp8hoq71HknlX5BQwpJSa9ANMasLCi9SYub2EY4HB_54YBs0wQ02tf2vvNHE0hatPuavlwGw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVXvToKKwFVqn-EGnz0CxaqL6lBna8x-nSLDKR6vokn8Q&amp;oe=6B28735E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=VkgYcfknTa0Q7kNvwF0Cmm0&amp;_nc_oc=AdrxVW0iYRvmj5EaMNaFvmRO6A5B5PKifoDzIHydCoxTX-woC1XHCY3dY1rpyEFGzck&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQIXwR69wjZnvUGagURqKgAs-ZQ0hONfKe12DE_jnvecfzfrfELGejguf6l8gy3QxoZbO76bR65P0g&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVXAXiCTVKnV0cEPOW45LCwdjrHhjlP03CJEpYrTIvTLw&amp;oe=6B288435" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=PpcxFLrZlLUQ7kNvwFf1ODJ&amp;_nc_oc=Adq5neqV2E1hJU43VRQprVc7DD9f_xmmNM8NFjqn1aO2OpwQ_Yh4IDX4THk0viENqbY&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=aC3Xzg3Xc1-lHPmD1KxRFg&amp;_nc_tpa=Q5bMBQJD_etWj1mS7URT465iGQciK6bbENPyXFRvcytHbCNAXyxdyIMZIRAeCJy0f9YU12Id89Nmx11onQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWb5QKH0BEG5iDJBYpNb1Xirnh2068zgDlt2P6Csu4Jlw&amp;oe=6B286FB6" alt="" class="t-thumb">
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
