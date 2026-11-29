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
From TOKYO JAPAN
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
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
      <div class="t-text t-text-long">『〜ドゥームズデイ』に向けての予習復習が全然間に合わない！</div>
    </div>
    <div class="t-date">2026-11-29 09:13</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgThDHKn7Mw" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=vcwiPkp2L08Q7kNvwEu4Wu2&amp;_nc_oc=AdrkxGub2uAmhrVIx2LcNfAL0XX7wVvjg72VAkjvlcsoSimwiNk3wMP-prGU3zNgRCI&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQIazlF7vIBT5pv0RmsuTddaqGpDyuV8pyRfw9l9sCDQ5mWBEmUmR5BA1aslkjr59gunq2YSUZeIKg&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQXgRtVA1JzuxedQOhMvOABbguKjZkNiVv11pxzWEcpZCw&amp;oe=6B11D2A5" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Hh5jEKgUktMQ7kNvwH3Ssih&amp;_nc_oc=AdpT1jp4AxTAvUPEulRsLWiAD_irf5xGV9aFKNZMBaErAVeD8w4cWsWmcbamKrSOtBE&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQLwpk7nldlZyDW33rz_gePXCLgrAl2E6rKZsKf4jQayLxxEGa-47Ri2vUtEw7oiL2dmxVGkwVja1g&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQWo0MWUDromt3wY4j8A9BgNht6fWIYBnbw-1PichlDkBQ&amp;oe=6B11F031" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=vAv6yoU3BVsQ7kNvwELgLO1&amp;_nc_oc=Ado-IJ4PnWy9BkhEphlw733zXVyfQ9guPBnmTa-5Uyn7HsZkU5_e6zeSLT-Gv0xtRbk&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQLwyKhlwkce1TYlrW3N6DPnI85Z-ElcmaiAFBKCV4VvAY9oAOG_jiQiGCHaSqAvqX07cmELw09gQA&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQV8yrYqkM6BVgoee90LhTMnrIsd8J_Xp5dtc_TDD_jTsw&amp;oe=6B11DF21" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=ctyofseINYYQ7kNvwFPmQfY&amp;_nc_oc=AdrQK_b7oLYHIWkIJPEPRmmv0pz1WOpD0SeNA_g4-kri0IJ15zHncif5U93p6Amwv68&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQKQRFOovfICkW1qdt8jUD9M66t86jqAYLRz0PCe_UpASNyna1ZON0IgyzKX0hGU-dziuYDexZtkDw&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQVwKI9otb2K5CJ--43LW2uwihuRUkFn7V_tlM2LA7nSng&amp;oe=6B11CD05" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=nMpNUV_KJR8Q7kNvwHcoHet&amp;_nc_oc=AdoWiO2eFszQ6ogydDQZ7_MhNTfK0Jy73qH2SxhRJi88Nc--WHTIKozwB6J6j0W18mU&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQIpaCMcCkSMwCj_8rRaeKmxSJG9c8CZvbqYdncZ6DjnuOVLv2yzRgwuDu78H_ZMGI9gpOXD3HDx3Q&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQUJ1tTY1EI0pekkELK8Ia8t82V8qVmjYBOinrHDxDbzHg&amp;oe=6B11DE65" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=_IMeaw_BXp8Q7kNvwE922pK&amp;_nc_oc=Adprq0_2VqdeweZOqfxUpYUP3LyiiQD4CaYkZ-bn7NoHceM2tmUYOuOMVrYFmeQfexk&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQJ9uaf9h321ekC9l9xo-JRIPrNe7K1TOdvEAihhb8GmbodxpXejg8gtpB2VwnyiDpqhEUybqid_QQ&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQUGYbZdypeVkQd8V2ZyxpYA8wfS4uhFvaO6bT-vU1YO4w&amp;oe=6B11EE9D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=l-d5oU0vMqwQ7kNvwH4VcOo&amp;_nc_oc=Adp6TbpctnxDzjcC7Tbs0RYZvDkTX2EzRdP1QLH4zCVsVDL5NsyzBywXoVXm_kZzr-I&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQI7RftvYTPOqWWZnyRKirxjyghUUVfKbgK8NV3bSsil8z2ibtIshX7v_axtHtYsA8cXnKDqmSbDmw&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQUhHjL0zFPkTahMthr3eU5Cz9p5bYVZzUyHxNJwrYTjmg&amp;oe=6B11D11E" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=yqkDjIr5IDwQ7kNvwF9N8zU&amp;_nc_oc=AdqeSxt-GmtClKn11VCCOLzOdqM5WiYmxsMCvMWzEKDor8HVTf6UPR8SWCp86FMbLjU&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQJolkNuEolmASxoCT28qe68TjUMdcDefIZ1-YD5ElJMc2xuLQbR1JR2Ueq6AGvk7rT0FzceHD2XQg&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQUqLLFCXfact8c_fG4t_AeF-OXwT7l8gqJkEr9Y5QnXGw&amp;oe=6B11CFA5" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=P1Hux9cnHNwQ7kNvwEtll6t&amp;_nc_oc=AdqOvEioD3kQ4hMQMZiTq2WYiJeEGAIAPJTTUUDZSbYmeFissmF31rMhKE4ALtfOBto&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQKmREQVLohOX6RVonPFdUE-Si7m6sGCWkQjArStZtM3KBPaEsWvb6Wpv-RDBtDNtxy6X6_UeSPAbA&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQV9z1Qpuc7CCkQUCIocBPYyPrPYb29Y6ajHbL5VZ18-VQ&amp;oe=6B11D119" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=XIbr6CcGCyIQ7kNvwFI7R2g&amp;_nc_oc=AdpnMgyzOqnP-L-3i9x6xneSrw1aIEIdXrFpUR8YunmaTqWvYH7l7P6L5jY49xIYLoc&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQIP4LaPX11QU4JadwaMwQLz3LtbQaoofNzglql7jpHfbGCEWjw5fQ_Nn8gazeyUertXuLq7U5Dmpw&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQXyjHKB495Jb7HuF3v4o5uBdaUKyh_r3JsN921UBZpnRA&amp;oe=6B11CE2E" alt="" class="t-thumb">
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
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=LYY3T0QmxawQ7kNvwGJAxqk&amp;_nc_oc=AdrIFkTapCneMDDhlOI9b1UlFGcyVdg2pwGjnyBHmduyn9Ox3mKTXLGvhVHKfmO9wZc&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQJtDWhnZIANYd2Ewg0C46fFyz9cv1W_aIC9aA9CYSXJ1ybYi4Kxiynj4NURjVbme39NnZ0PQZPsXA&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQWV34RlcoU5aL-5Xim0de124pl0L-0dmyAMsZL5PZetFA&amp;oe=6B11D19E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=a6HG3iccTyIQ7kNvwHu_YxW&amp;_nc_oc=AdrSVol3p9qiXL426BmypAizvkxXnBCoEnaeDS645SjtFIbmBkEWhUWPza-4nf1j8yE&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQKNHgsOLwrMDyo1NxVsk8FcCdePVEMr9VH4TZ3oatUb4FWFd98fKDSPOBErHE68XD50Ox5L6TRlSw&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQWxIFnYIWVR8idLdosqtKH7gVpzcPzsi7iZCjdwQkjPUw&amp;oe=6B11E275" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=VjcUF1OXEjkQ7kNvwFdHN3H&amp;_nc_oc=AdqlBT9ZSKoizezIGnUw1fkk4s144T8CtvAXBYvlwAW1oAWpvQkz9u1qnQyPgtI7nvA&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQIuH0marahWMC1IUuJqW4j6LD1uKSfqjNCW5HzP-hBAIksimLjdnvVWga3HB2wAR972xpFUDM3Czw&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQUZj4cW8sS0NCTHnlj_Aq5BI3fsdyperEA0kllHae7D3w&amp;oe=6B11CDF6" alt="" class="t-thumb">
      <div class="t-text">初めての #南町田グランベリーパーク 。<br>楽しいところですね！<br>そして、やはりサ…</div>
    </div>
    <div class="t-date">2026-10-16 22:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DejsFkylRBW" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdfaf0; border-color: #f5ecd0;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/844890011_18645131539027991_5892416747751645589_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-lgpdjGyb4oQ7kNvwGefBKU&amp;_nc_oc=AdoozeuKxwMFHeWT_jsnr_JfNfsGXeXvnKzrrMcRa9M_Zn-1ZSSapbiackVnyrm337U&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQI4SNSx3Ikua2U9HQc8pigy20XhZZS5AmI4INQhvKYXfcSij7YY3-y5UfgZSbjHKDwN41dmJsxT2g&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQVCck9Uay49JQTaeo2dSHRPwWmF02r_5xGKJVjLzNjKdg&amp;oe=6B11DE26" alt="" class="t-thumb">
      <div class="t-text">噂に違わぬすごい映画でした。とにかく高密度で観終わった後、（いい意味で）どっと疲…</div>
    </div>
    <div class="t-date">2026-10-16 08:20</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeiH_O1gXbf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
      <div class="t-text t-text-long">昔、『バルダーダッシュ』っていうPCゲームがあって、似たようなゲームがやりたくなったので、Claude Codeで自作しようかなと思ったら、Switch版の『バルダーダッシュ』ってのがあった。作る手間が省けた。</div>
    </div>
    <div class="t-date">2026-10-10 23:25</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeUSvL4GsPS" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/837632219_18640785406027991_3004173811934432104_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=rd6P4FzUPjUQ7kNvwErC96-&amp;_nc_oc=AdqTbmNtHmtI9pRREjIkzxjdX8YesmIu3FH2LPKGkmOJIhdSAO0aoCRtr-n5ZGOQuB8&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQKZLb9oABkCU2Bw13-GpEuMme30RR0z8vNdyZs2MkIRGKIe7i081TlWba2yD4Ld75ILxmRfLMkxQA&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQXUyJOWPRZXb1cUXJZBrR_GfLPwR5AlgMKN6bwzqODZ0Q&amp;oe=6B11D141" alt="" class="t-thumb">
      <div class="t-text">監督スティーブン・スピルバーグ、音楽ジョン・ウィリアムズで◯◯◯モノって何故今w…</div>
    </div>
    <div class="t-date">2026-10-04 20:54</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeEkvVRgb9R" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/835657708_18640424515027991_1173341551165914443_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=NvEeKLHRHB4Q7kNvwHd50Xq&amp;_nc_oc=AdoQTaQiId6w-HoJz5ZV4IR7wIilauKboDxb2FOCJBKZWerAWwyP5EntQOEo8uZ3DCg&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=SPI9F7BiBLN4fghEGK5EmA&amp;_nc_tpa=Q5bMBQJwaLwGAYD1PYRuzk1PvqUz0sEtRTd5AGFZk0-8uMyuRgCXE3vp0QLubsPTyxXAXZr3cld7yU_L6A&amp;_nc_ct=RQosPBUKFQIAAAA&amp;oh=00_AQVdm2kd25lDhl8i9-tfaSpQMEWWTt5oZ4kfY5uClzaOtA&amp;oe=6B11D19F" alt="" class="t-thumb">
      <div class="t-text">#ナイルレストランのムルギーランチ 頂いてきました。<br>チキンとポテトの甘みで程よ…</div>
    </div>
    <div class="t-date">2026-10-03 22:12</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeCI6xfAYVT" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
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
.spotify-card:nth-child(1) { z-index: 17; }
.spotify-card:nth-child(2) { z-index: 16; }
.spotify-card:nth-child(3) { z-index: 15; }
.spotify-card:nth-child(4) { z-index: 14; }
.spotify-card:nth-child(5) { z-index: 13; }
.spotify-card:nth-child(6) { z-index: 12; }
.spotify-card:nth-child(7) { z-index: 11; }
.spotify-card:nth-child(8) { z-index: 10; }
.spotify-card:nth-child(9) { z-index: 9; }
.spotify-card:nth-child(10) { z-index: 8; }
.spotify-card:nth-child(11) { z-index: 7; }
.spotify-card:nth-child(12) { z-index: 6; }
.spotify-card:nth-child(13) { z-index: 5; }
.spotify-card:nth-child(14) { z-index: 4; }
.spotify-card:nth-child(15) { z-index: 3; }
.spotify-card:nth-child(16) { z-index: 2; }
.spotify-card:nth-child(17) { z-index: 1; }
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
  <div class="spotify-card" title="Young, Wild &amp; Free (feat. Bruno Mars) - Snoop Dogg">
    <img src="https://i.scdn.co/image/ab67616d0000b273f8fa110661ccdfb74cbcb447" alt="Young, Wild &amp; Free (feat. Bruno Mars)">
    <div class="t-name">Young, Wild &amp; Free (feat. Bruno Mars)</div>
    <div class="t-artist">Snoop Dogg</div>
    <a class="t-open" href="https://open.spotify.com/track/6YbhspuOar1D9WSSnfe7ds" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="ダンスに間に合う - OYAT">
    <img src="https://i.scdn.co/image/ab67616d0000b273e649e23838e57a9cd990768a" alt="ダンスに間に合う">
    <div class="t-name">ダンスに間に合う</div>
    <div class="t-artist">OYAT</div>
    <a class="t-open" href="https://open.spotify.com/track/2nCjPDbXo5yB4dq63ENPuF" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="B-A-Y-M-A-X - Tokyo Disneyland">
    <img src="https://i.scdn.co/image/ab67616d0000b273045ffc089890c9c7993ace19" alt="B-A-Y-M-A-X">
    <div class="t-name">B-A-Y-M-A-X</div>
    <div class="t-artist">Tokyo Disneyland</div>
    <a class="t-open" href="https://open.spotify.com/track/2UQDkNbv8wSQvvzyhAUSyC" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Dynamite - BTS">
    <img src="https://i.scdn.co/image/ab67616d0000b273668914e625d75e5fe3f1da51" alt="Dynamite">
    <div class="t-name">Dynamite</div>
    <div class="t-artist">BTS</div>
    <a class="t-open" href="https://open.spotify.com/track/72IwoG8tqvIWV10IHjpNNA" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Everybody (Backstreet&#x27;s Back) - Radio Edit - Backstreet Boys">
    <img src="https://i.scdn.co/image/ab67616d0000b273530cec85d4543693bd726167" alt="Everybody (Backstreet&#x27;s Back) - Radio Edit">
    <div class="t-name">Everybody (Backstreet&#x27;s Back) - Radio Edit</div>
    <div class="t-artist">Backstreet Boys</div>
    <a class="t-open" href="https://open.spotify.com/track/1di1BEgJYzPvXUuinsYJGP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Because Of You - Ne-Yo">
    <img src="https://i.scdn.co/image/ab67616d0000b273ec4f8c81eb9ddee00e01798d" alt="Because Of You">
    <div class="t-name">Because Of You</div>
    <div class="t-artist">Ne-Yo</div>
    <a class="t-open" href="https://open.spotify.com/track/6CFPFnS9EcLs2I0nWqtWci" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="come again - m-flo">
    <img src="https://i.scdn.co/image/ab67616d0000b27340b9da3f4fc33ebdcae34c84" alt="come again">
    <div class="t-name">come again</div>
    <div class="t-artist">m-flo</div>
    <a class="t-open" href="https://open.spotify.com/track/477CB93mH986mrIheQD0RR" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Break Free - Ariana Grande">
    <img src="https://i.scdn.co/image/ab67616d0000b27346d1ba2fae86b9c5702533e7" alt="Break Free">
    <div class="t-name">Break Free</div>
    <div class="t-artist">Ariana Grande</div>
    <a class="t-open" href="https://open.spotify.com/track/67NbegQzVSnoa9wYgknJ51" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="APT. - ROSÉ">
    <img src="https://i.scdn.co/image/ab67616d0000b27346085aa1855bd888abc51a5a" alt="APT.">
    <div class="t-name">APT.</div>
    <div class="t-artist">ROSÉ</div>
    <a class="t-open" href="https://open.spotify.com/track/5vNRhkKd0yEAg8suGBpjeY" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Christmas Love - Justin Bieber">
    <img src="https://i.scdn.co/image/ab67616d0000b27373e63ed1715cf90a7b1d530e" alt="Christmas Love">
    <div class="t-name">Christmas Love</div>
    <div class="t-artist">Justin Bieber</div>
    <a class="t-open" href="https://open.spotify.com/track/5dhFRwbssGi0GOgx5A1kLx" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="おジャ魔女カーニバル!! - MAHO堂">
    <img src="https://i.scdn.co/image/ab67616d0000b273bcc732761535e35901be9bcc" alt="おジャ魔女カーニバル!!">
    <div class="t-name">おジャ魔女カーニバル!!</div>
    <div class="t-artist">MAHO堂</div>
    <a class="t-open" href="https://open.spotify.com/track/63CbmTcrmJlFYSehryyG48" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Dream Weaver - Gary Wright">
    <img src="https://i.scdn.co/image/ab67616d0000b2730c51c850e900c074c093fce6" alt="Dream Weaver">
    <div class="t-name">Dream Weaver</div>
    <div class="t-artist">Gary Wright</div>
    <a class="t-open" href="https://open.spotify.com/track/74DrA5fFoGSy4xgkZarZtP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="蛍の光(AULD LANG SYNE) - Instrumental Cover Ver. - NIYARI計画">
    <img src="https://i.scdn.co/image/ab67616d0000b273b153f03178f365d4be8838bf" alt="蛍の光(AULD LANG SYNE) - Instrumental Cover Ver.">
    <div class="t-name">蛍の光(AULD LANG SYNE) - Instrumental Cover Ver.</div>
    <div class="t-artist">NIYARI計画</div>
    <a class="t-open" href="https://open.spotify.com/track/755a4tZiOWsiNmwQitSwPT" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Defying Gravity - Cynthia Erivo">
    <img src="https://i.scdn.co/image/ab67616d0000b27341ded89391c5350f6b8f991c" alt="Defying Gravity">
    <div class="t-name">Defying Gravity</div>
    <div class="t-artist">Cynthia Erivo</div>
    <a class="t-open" href="https://open.spotify.com/track/5QMrH5nszZZR3nefIj6Mar" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Cosmic Girl - Remastered 2013 - Jamiroquai">
    <img src="https://i.scdn.co/image/ab67616d0000b2736407aa9a5e5215cf554ad5d1" alt="Cosmic Girl - Remastered 2013">
    <div class="t-name">Cosmic Girl - Remastered 2013</div>
    <div class="t-artist">Jamiroquai</div>
    <a class="t-open" href="https://open.spotify.com/track/6y0Etr2KJr0sdcEp7ajoUK" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="September - Earth, Wind &amp; Fire">
    <img src="https://i.scdn.co/image/ab67616d0000b2730faf2fc17446651865ce2282" alt="September">
    <div class="t-name">September</div>
    <div class="t-artist">Earth, Wind &amp; Fire</div>
    <a class="t-open" href="https://open.spotify.com/track/3kXoKlD84c6OmIcOLfrfEs" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Jingle Bells - Frank Sinatra">
    <img src="https://i.scdn.co/image/ab67616d0000b273292a3767391b5767f95e708f" alt="Jingle Bells">
    <div class="t-name">Jingle Bells</div>
    <div class="t-artist">Frank Sinatra</div>
    <a class="t-open" href="https://open.spotify.com/track/4KV9bM7a1KDc7b7OakFZic" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  </div>
</div>

<!-- SPOTIFY_END -->

---

<h3 class="tagline-type">🌐 Social Links</h3>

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
