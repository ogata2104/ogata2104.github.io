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
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/958682622_18666748912027991_2596347489042097465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=4xHfsRfVHzsQ7kNvwFAGRym&amp;_nc_oc=AdosKzb3ffVU_Y_Iep9VZgIWHyx4E75btFgtOy2w0WNNJR-VHpn2bvIQRabjI7kj6b4&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQJnNeUPe7jbJOFUlAN1EQhMTEgKRMtxwFDRwNAwBx7CSelshsJ5jX11nDdK-VWvz1If5u1vj2QSBA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVaJyVZWH89iZ866Lb34x7uUAalB8KqRtWvJ3C_Z3HB4w&amp;oe=6B29CD4A" alt="" class="t-thumb">
      <div class="t-text">久々にラーメンインスタ。<br>がっつりスタミナラーメン頂きました。</div>
    </div>
    <div class="t-date">2026-12-16 00:58</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg-Z7ZpgWI2" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=gkKMLNyPVCAQ7kNvwESgGij&amp;_nc_oc=AdoYMhFzB7x16n4gctBZQMqqa3CNoU2V9qEpBLvyDtSVJww2AJCE4y5AUajbw4D8Fv4&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQIor8wMV2MRfk-_UxHbrFcUqPddz5T7cQ3NttMgX-eLZ9Zu_wdkueinUrWHR5rQt1h6dN9EuESllw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQXdXMxjZmdAW84J2Il1R6czVjFp1RYyGbxxx69CZLBxyw&amp;oe=6B29E969" alt="" class="t-thumb">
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
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=zZXuBsvbqvwQ7kNvwGuI02j&amp;_nc_oc=AdrgqBtmEpJ8s4ARUCte4q0yPxIpye5ZBmeXd1ogOrPrStkPiQ6qIlRSIhkXeAD4isU&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQL7Tlmo_PucMTqeWl40lWIcnMs3OsDdjUF6ThVsiAVp_RbYvBmtftcVrRsTb4_sO3FqUaRPuce6pQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWi2cETMtyY446P9L5J3eW6gxYSRfHv2Q0qLIANj87PlQ&amp;oe=6B29E220" alt="" class="t-thumb">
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
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=JZcLAAZqbEYQ7kNvwFu-yeb&amp;_nc_oc=Adqx0_dhD0MdhY5arc3LIZbqANElPoezqwC2wdXvq3LZxgNUpqM7A38vDVCINd6cTH4&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQIRxLRfTbR06CnH6y8BPtJcESDoxFPIMWToTs4vN31y6jDHdgqqM5sLDBvJNMfLeTy6bXHI238x3Q&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVocI141K-dwWZlzrCtCAiwHVcdcuvhdU0QichglXt4gw&amp;oe=6B29C5E5" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=lFmDULaue8oQ7kNvwHQ6YR2&amp;_nc_oc=AdqucDsXNgNvbGx3PSSH3ZQcOsxrIhG2RSuPQgNotB2I60wkWNXdgyNmSP_v1-qqXVg&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQLO3beMP62CZ9LfQgiE4FM6MiI4WtuFGrmQF5uOllOXcas9Mj8N-vQa6ImgC7FluStDjCLlmgDMPg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWUi0OZ_3OB5cYcexi1q_-aYkqcv_W4atUCB6e-eCNsJA&amp;oe=6B29E371" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=SQDmZo6GLE4Q7kNvwF3gBrV&amp;_nc_oc=AdonnopbGNjHibYxsuaqXQbdHxogQ9_fXxU1PszXzd-CIao9orJJGBOH1-ViYZzoeu0&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQL8M37CSjh0kpobRU1QJYU1JbT90TeMEf94nGo9fP30fUH7oz-9OdXfdgiNZgzyELHIzk6-x-qLcg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWNcU-9ZYBk3ymM6GJXE5tVxeQLC8D5YrU4Ew3JXQuGRQ&amp;oe=6B29D261" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IyyizwrNzzAQ7kNvwEglqoM&amp;_nc_oc=AdoZD1hUpRN_1QubNZWJK_kJXAqXgG9rNPgXTgvUFkCpsq_5gXRi3ZnyypbFpO3oZEo&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQKaYbaXPXjMM_p_MquRes-juFJSioNXyYUcyOfM32hSyImjmIL0P_Po9F0O5EQBt5T2hoedaoYUSQ&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQVOgdBc0Ia0qAw26CKHdkr1yAFvcYAEwjAZzZjqE-DZng&amp;oe=6B29F885" alt="" class="t-thumb">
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
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=tsykZv41Tl8Q7kNvwGnZyP0&amp;_nc_oc=Adp4-szZimRW0e_juT3zXaWEo7mfc1KF9DhG4v-YWnXb6I_eM3MJ6TBinz0wBdljGI8&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQLdROujK1xKrKIC1YvwHoGEWEf8DrgOMZc_swc9wBi2pf5HPvrEIQdziDrdnoT_KwTMgrLyQekqVA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQUgfjjTcXDbxoe4PkGIcce81bmisUh6aqerc1w9VlmEvA&amp;oe=6B29D1A5" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=BHt9cOQKHa8Q7kNvwHu2pYZ&amp;_nc_oc=AdpU3HfAOxYjLrcdkdKzYAFhufnxgbivsZrNRlCrUN1DciSwsZTlYsy592YtoYuc2fw&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQJs0-p2xG36zd5yWlT_yupyTteg5h9ax3fJD0cnaAZLV2D_G2mk7rRzZeSNHhKFE_mnrLbnB4GJWQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUorNJBpLrO0hik4G4LUFbUoeXaHOraU1zwlm5rA2o6Kw&amp;oe=6B29E1DD" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pwJbsnvSXQ8Q7kNvwGxa-T9&amp;_nc_oc=AdpbI40rXKnElbIFjZKcedwnViuaaTPl6DLit6l9SNTj9FcEkgKL5eNncVzyjIGQZzU&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQKzub1oVAeEa0PziNf77npsbqu2hIbMe9A5yUh1QjdDwv4ICyuUi6J2M16PNsDVe0Ape4dsQyS6rg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWnoYO5NbI_eKXrqrd3pXz-6McK4q0pYXASkLjZOI92aA&amp;oe=6B29FC9E" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=HqzaR_vg8BYQ7kNvwFLcCin&amp;_nc_oc=AdpnPeQnNw7aqqxEOpgksgX9VCTSPUN-4Q05LDwTx2rUWU-tCowrm-ozagQmy0WoRbc&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQKknAqqeeOcRNlZYXiDnnManWSTtj5PGG6GSOMmC1zqBIjto2XDvg-Upa6Hf7O6dtCboK0m-_MSAw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWHTbwqB7lkVXE8fifFX3MaEC4MGELkm8OoA34Gd7OLnA&amp;oe=6B29FB25" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IsPQ0aNvYa0Q7kNvwEEDpPU&amp;_nc_oc=AdqXeaYLY3Fxo3JVOPGMaJmPXcMWuyFYC8RaRrr4fh30ZvEGvNKCWrgxVJCeQij3Bc8&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQJ9QcyvHo6H6a34vBXc1vyUV732dT59PzjT01jPeWa8VnVgbv5Pp_CcPJLo79Or2gfnd86z-O5sYg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQUGMK07sF7bblSIks7P_xsklXezSSfVuNyWorOUpkMW4w&amp;oe=6B29FC99" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=kx_9OYIGyf4Q7kNvwGyB9Tf&amp;_nc_oc=AdowiV8BYHLtOokzY6aBdvJPplfeOGDzVNfDfAStS4pGxJej0enjqsnLqexoNMCTeig&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQKfot1D6X2Ddrxlk-VYngc-8N_VQ7BHDUYj4nNPPuMIUL5z0hnwhDGdz_QRxFn4bhBNKJ0h25wBIQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQWUX56t48Vk4p1fX6ImE6bDR1_cAoBdXli0L0hSP60u3Q&amp;oe=6B29F9AE" alt="" class="t-thumb">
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
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=_VUFssG6t78Q7kNvwEPEvvR&amp;_nc_oc=AdqplHeCZRhy_nVRU5_oJhNIr8wnkI0Pqd8_0BVAYm1munSAvaaq_ynQyRAshnwnlr8&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQLWwpkyJdKYSfaghTCmE_RYvaLXmL-JHmtOBRGcQl-DiTQbeMKLhARAW5-lRk0xIQDyN-mhKa-_vg&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQWXqgVZmyISp89-R8jggW7foDfM95jP6Df-UiCzY6cAPQ&amp;oe=6B29C4DE" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=VkgYcfknTa0Q7kNvwF_ofVp&amp;_nc_oc=AdqkT8X6_JMMuxXaPrmD3obk2dX4_OBjm_861N8xWGMA-LmqJawu3Km7j80zXf8kmjQ&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQKZ5CmEzp-5qU69ZXGXxxK9_6k0Jl5gzWXAtffoZf55fcZN7C_Vqo3OUOgOAj0l7BgE81XVeyNi6Q&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQU_ayomtkNKFEyfY5sFCEHQCpn45vmBX6rUBqWdnbBLIA&amp;oe=6B29D5B5" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=3V8-CT-HpucQ7kNvwH0Qulk&amp;_nc_oc=AdqsszZlhIvO1XXcOh6MYsdu2mdr3G553-JlWDGqtKFDhKLkxrEL8IzikuTL1cdpHJU&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=0CbnwcxXlS-cpZqF-Mh8_g&amp;_nc_tpa=Q5bMBQLWpMLcf4lmXrwrTU_bRs1EGCYY-gUHo3FI88CTXp2w1sR1ancmVcTIs0ltGFaAO5Pz5SJqbldppw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQVVEYpdVq16gxJeKVth09dNMyQyw-u8PVWuBiz5XIWdlg&amp;oe=6B29F976" alt="" class="t-thumb">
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
  <div class="spotify-card" title="Believe - ARASHI">
    <img src="https://i.scdn.co/image/ab67616d0000b273bafb5db86a45e011e1c144bf" alt="Believe">
    <div class="t-name">Believe</div>
    <div class="t-artist">ARASHI</div>
    <a class="t-open" href="https://open.spotify.com/track/2vXuVpGXqIXF6KB2jeWhXI" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Higher Love - Single Version - Steve Winwood">
    <img src="https://i.scdn.co/image/ab67616d0000b2730225711dc520d382bf0d0b45" alt="Higher Love - Single Version">
    <div class="t-name">Higher Love - Single Version</div>
    <div class="t-artist">Steve Winwood</div>
    <a class="t-open" href="https://open.spotify.com/track/17Ng10tIgnYmAitl0SgT3R" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Self Control (方舟に曳かれて) - TM NETWORK">
    <img src="https://i.scdn.co/image/ab67616d0000b27378dda3216b558e7017b6a822" alt="Self Control (方舟に曳かれて)">
    <div class="t-name">Self Control (方舟に曳かれて)</div>
    <div class="t-artist">TM NETWORK</div>
    <a class="t-open" href="https://open.spotify.com/track/0XCbkMFU8U6dyhTAQvSm0s" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Never Gonna Give You Up - 2022 Remaster - Rick Astley">
    <img src="https://i.scdn.co/image/ab67616d0000b2733a67639779ccabd632e1a80e" alt="Never Gonna Give You Up - 2022 Remaster">
    <div class="t-name">Never Gonna Give You Up - 2022 Remaster</div>
    <div class="t-artist">Rick Astley</div>
    <a class="t-open" href="https://open.spotify.com/track/0yNttAVwMr39qyODHNIkrY" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Cosmic Girl - Remastered 2013 - Jamiroquai">
    <img src="https://i.scdn.co/image/ab67616d0000b2736407aa9a5e5215cf554ad5d1" alt="Cosmic Girl - Remastered 2013">
    <div class="t-name">Cosmic Girl - Remastered 2013</div>
    <div class="t-artist">Jamiroquai</div>
    <a class="t-open" href="https://open.spotify.com/track/6y0Etr2KJr0sdcEp7ajoUK" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Good Time - Owl City">
    <img src="https://i.scdn.co/image/ab67616d0000b27386a7e6f6153a762fc5c266c4" alt="Good Time">
    <div class="t-name">Good Time</div>
    <div class="t-artist">Owl City</div>
    <a class="t-open" href="https://open.spotify.com/track/3Rotklcucm7BRIf5pKEVkd" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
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
