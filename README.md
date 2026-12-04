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
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=E82i6TM_YZYQ7kNvwEb_zj2&amp;_nc_oc=AdqGbQqqOzFkSOLURura7ceXAWwSuopxGXrWaNgjMUeFW4ERGA8EL-keYlGR-DJ1Z9Q&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQL1-hr9CJSDp5LRaX8HGwhStLrvLMrW-Bp7G1hnh68FB0ODH6xX5keqOcZjUpNDrPr94SjC13Ob4Q&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWogC-_ckNbmqlwNoQA_7W1u9reE-tHWHs8h2regFIcLQ&amp;oe=6B1831E5" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-sjc6-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Pz06FCY__kUQ7kNvwE-4V5G&amp;_nc_oc=Adr8fr_CGDrEPqVTQwsVh9kyuOi6vO0vVZagw_ORyS_dItHT84A2K04xIFEmocqvnJg&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQIFBNAEICo5pLFWi5z15kY5yicrHUkwsweJfPhVNcIknHzQ4mvwco-PiLEGElQjvQfN5Zle-Tn9ng&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUMYpQHbgxshRzNm_jmBw0dQKTc_yQNDIy0c41B4dGyZQ&amp;oe=6B181731" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc6-1.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=sjA-oBiH41sQ7kNvwGtG18y&amp;_nc_oc=AdokbS_jRVQXkWroHatIDw87DB9wqETt873ZfqB6NIvk2cwGKAJgXQmAvofili6p0tw&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQKMTEk04_XtWzGHUHuUAhXcthl5FK6vklVWHCdAyPzGtTcQMxMQMc7UhJgXsxOZu9JE-ZZ7T9BU1Q&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWQfVm175cf4aSCm50saCuLlpo5UapR9wkF7LDB8muhnQ&amp;oe=6B183E61" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=0ybQre_ZZuoQ7kNvwGW7fIT&amp;_nc_oc=Adoif5VbkrZvnxFyCwErIz13YtmoZPQ68qx4uTD1Y2qDxgFqzuKY7IpKbWyJ86HA_9E&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQKkC2BphUEjqrKTi-xJFkYcUlOisOyxaOyJCC1ffXZdmigoHjCUvM-pbWtGrw9lYvnFqrywKmb8Sg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQU1NyNqOSAYpHW92uA514HVII-WgesYRscqxopDM_PI4w&amp;oe=6B182C45" alt="" class="t-thumb">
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
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=G9qYOZhqJX4Q7kNvwFYVE5r&amp;_nc_oc=AdodBiH9yRdULia-eJpLIx5ruTTCuRV6FrotuflvfB5vt0p9gxZoucS87Plgn4SN_E8&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQLpNMQbiK045IFGHKGJkM8gS1j0hyMeJuRHvwsKUJ8FfKpqsZUh54ucKRlFlkxWiBUyQl8uB-zv8Q&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWn2YbpxqJWrJX7DDOWk8iv4Mgp77IZ5vD9vggWP7UGdg&amp;oe=6B183DA5" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=kRtR1B6nIRgQ7kNvwGQAfmq&amp;_nc_oc=AdqUr9vGHEwN9AtXb6Rp3RO8Jfkjh0O2njetg3gyfWxMbWWcpQ5YvGqoH27lVW6nsZc&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQLMv_ALHf5RQse7314av3hPAUZxt2PtAl2NTv3qduR3K9ehaqUhgUvlAV7pDQGVVIhl0Xe5y8pGrQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVONJdN-su5yqXm-U2N6i9zsgUs89UrAzou1388EZpycA&amp;oe=6B18159D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=fBcqfX1XVGoQ7kNvwEzTEsV&amp;_nc_oc=Adr83Rj1TNXW0A375Ji5FbiEPytJtH36fmxqJ49azY_Ajla3NMOtpd3e_UuGsl-0cxw&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQJrF9Rsb7ThdLFA7jzf8yqyanGSJsgpFxEKLVsFicAgYRtbefhq-PadLAsvjay9GpfMJU4voESKrw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWQRcTvKd5GXGWDyfs1OPBpbk2SUhhtjNH0S5QHoF7c0Q&amp;oe=6B18305E" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=OoyaYLlbArcQ7kNvwGpawxK&amp;_nc_oc=AdrCDM1kNfdfzNz-xQmJFZ5SQ2aEDVAnXZT_SXBNdLipSEWI4cHVZie1VTbnI2v-yUY&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQIx2idYvZ1XmMubznBtm2JmDpKDe6lBt0HGIOrigti89CY9tkjvRETD46AVHxNxd_MYw0Ex94ulSA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWKVX2Dog09mGkBKHf8nvHny0cJmMubm53mNtbgnIpwbA&amp;oe=6B182EE5" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=XnuavivupU4Q7kNvwG47REU&amp;_nc_oc=Adr3C24skLbrZT1xZFhaFPQWqqXXRoci8Ed11khjzT3maZJ-SbfFZ9g83LGFqEXJZuA&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQId6sWW6C9sfA4o71OMNlip0Xv4h4z3ish48L5zSlkhVSkrUgIwTo57UXfSGEiWONGmoBo0x2PlRA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWS3d_YCu4b94M8uJJV3D3ab3MgUZjNxqIqEfbPovt4mw&amp;oe=6B183059" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-sjc6-1.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=rMrEtuqQjyMQ7kNvwHnTYBx&amp;_nc_oc=Adr2I7VvxJDqYuSB5pdiUXascqHZpe2udnyWN-vK25bIUXYr_ymF5yKI8tO_AT00Eu8&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQIZ0r2TzwZ5M3oMeDU9FPo7VuXCZbRrHnllqUPRKAurvR24CN6zrN2LFtNuz7KOxb23SGWrh1CFXw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXrArtcfLuoG2R6z5HjbrMezp572BRevZt-xD5ddCeJ5Q&amp;oe=6B182D6E" alt="" class="t-thumb">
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
    <img src="https://scontent-sjc6-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=SRX_M5wl2F8Q7kNvwF9P4CY&amp;_nc_oc=AdptVylXGtKp13cUjCCwA16iX9qOqyowNhaQHA1BizP7BEFU_dAKWlTkMDWIsuAkjd0&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQLu32sFynWW-V9Oa19PYYYpvdeh2a_d8pfbA1lGKZRzEJKEiECOn2r5nXxdtN2iWrLSnHzZfMnR_Q&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVQOYTPa9RtbTmsjkjXEGHZc4bOxKW55qEZFLoG9nI5Ow&amp;oe=6B1830DE" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-sjc6-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=NQKedz_zbH8Q7kNvwFYt7UB&amp;_nc_oc=AdrgKZLtMgyD6OzIdlhC6Q2nOqZaab4cKNZJXuuKaAURAQs9p28_6A25nz_B3Shwxuo&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQL5q5cXpU1xaziswhboq2YjLkV6Tjsm55eIHL09Nk6INQ9cMHjmFmZcnwUoD9LHJ8As1XTLIpGUeg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWKlRjcemuTyu207p0wfFSp1hxd1hNyFvmgecGqrI2Iew&amp;oe=6B1841B5" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=m4TxCX6qLrsQ7kNvwHDlvhh&amp;_nc_oc=Ado5VmJvY7Xssqeq0KgqoejBS5r0AqjWchoopjHF3LynNZhQmZTSREAr756vr15RVOI&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQJmdNgqKXc7iGYNWhd3kZiwEmCGBFzinyELVmqpuNbSnOXLKJGSP3zz9bJ-oF2we6FmwP0u-dPlSw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWkwWaDVEzo6vWRwpIISUO7O8TQAFSBYQeL5W-LIImbLg&amp;oe=6B182D36" alt="" class="t-thumb">
      <div class="t-text">初めての #南町田グランベリーパーク 。<br>楽しいところですね！<br>そして、やはりサ…</div>
    </div>
    <div class="t-date">2026-10-16 22:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DejsFkylRBW" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdfaf0; border-color: #f5ecd0;">
    <div class="t-content">
    <img src="https://scontent-sjc6-1.cdninstagram.com/v/t51.82787-15/844890011_18645131539027991_5892416747751645589_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=3e3XWnzbUFwQ7kNvwESV1VT&amp;_nc_oc=AdqqLEBhkdLIo4ro9d0j4R0tC8Bo5WV96O-ul8kSd7-N7MAWAruzOaO80dFBFncAwWU&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQI6Y8F8vcUaxYtSxfErhVop21MBzQZVa-BPAM6Wg0MYEss9EWdAwRdsF8ovKxTWZrwvyQx3qMnUlg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXNhqkLR4jJbcsjIJaCwrLBJVTAJl-qKgY7E9nyPQvVwQ&amp;oe=6B183D66" alt="" class="t-thumb">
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
    <img src="https://scontent-sjc6-1.cdninstagram.com/v/t51.82787-15/837632219_18640785406027991_3004173811934432104_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=GyPi-AMPDJ4Q7kNvwHbttyN&amp;_nc_oc=AdpSfL3eyUXeK2SZIHhaBkoIHYFBO1RyMi-rPPYZOpPURoNTdFH3dplLIVFhjc6u1cA&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQJKZ1JkzWJnkTy23z5w0XpWgiCeaSutmHBeEV2lnB5DQ3AZjrI9ThBCsb20GWw4KNRnazoZTGPgyQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVkj42uEzfUjU693WxaR6CDpzUBmfMBxxc5j9HoXLqESg&amp;oe=6B183081" alt="" class="t-thumb">
      <div class="t-text">監督スティーブン・スピルバーグ、音楽ジョン・ウィリアムズで◯◯◯モノって何故今w…</div>
    </div>
    <div class="t-date">2026-10-04 20:54</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeEkvVRgb9R" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-sjc3-1.cdninstagram.com/v/t51.82787-15/835657708_18640424515027991_1173341551165914443_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=35BY_xnWtDoQ7kNvwF4TG43&amp;_nc_oc=AdqBQ83z5gDB2MChfBZeZWj2L5tIVqusLc3Fp4pP8I3FcOmG8tki3nqj-OXlYy2Hvr0&amp;_nc_zt=23&amp;_nc_ht=scontent-sjc3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=dXZSmEDqvMB2bh10mquGrg&amp;_nc_tpa=Q5bMBQILXQtShKF1JFBFLZ9cQNFFkvR1jY__ufz_LOf505vpQrdl-SH8Ho_40wrkNKG3lFuZrtLLMLzzhA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQU4YM59I-fpRs9gUn7DsmF0nigA7vox8IjzH5respusrg&amp;oe=6B1830DF" alt="" class="t-thumb">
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
  <div class="spotify-card" title="One Short Day - Cynthia Erivo">
    <img src="https://i.scdn.co/image/ab67616d0000b27341ded89391c5350f6b8f991c" alt="One Short Day">
    <div class="t-name">One Short Day</div>
    <div class="t-artist">Cynthia Erivo</div>
    <a class="t-open" href="https://open.spotify.com/track/4jNerIJa2IOeL5gVDvMNLW" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Midnight Pretenders - Tomoko Aran">
    <img src="https://i.scdn.co/image/ab67616d0000b2737d2d24d8a6bf7578a140db55" alt="Midnight Pretenders">
    <div class="t-name">Midnight Pretenders</div>
    <div class="t-artist">Tomoko Aran</div>
    <a class="t-open" href="https://open.spotify.com/track/0JUWF44gfMszGNhjCF7Ufs" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Lil Boo Thang - Paul Russell">
    <img src="https://i.scdn.co/image/ab67616d0000b27352c9bb0bd6c3f839d7c57519" alt="Lil Boo Thang">
    <div class="t-name">Lil Boo Thang</div>
    <div class="t-artist">Paul Russell</div>
    <a class="t-open" href="https://open.spotify.com/track/0cVyQfDyRnMJ0V3rjjdlU3" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Peg - Steely Dan">
    <img src="https://i.scdn.co/image/ab67616d0000b273cf39e4261576717ff4737bb6" alt="Peg">
    <div class="t-name">Peg</div>
    <div class="t-artist">Steely Dan</div>
    <a class="t-open" href="https://open.spotify.com/track/5emxp4RqsF6QoAWXW2Afrk" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Out of Time - The Weeknd">
    <img src="https://i.scdn.co/image/ab67616d0000b2734ab2520c2c77a1d66b9ee21d" alt="Out of Time">
    <div class="t-name">Out of Time</div>
    <div class="t-artist">The Weeknd</div>
    <a class="t-open" href="https://open.spotify.com/track/2SLwbpExuoBDZBpjfefCtV" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Sailing - Christopher Cross">
    <img src="https://i.scdn.co/image/ab67616d0000b27330b2be1b59f27ee3527fe643" alt="Sailing">
    <div class="t-name">Sailing</div>
    <div class="t-artist">Christopher Cross</div>
    <a class="t-open" href="https://open.spotify.com/track/6Hu6dzwlvoyg3zBUC8k4BK" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Lady Love Me (One More Time) - George Benson">
    <img src="https://i.scdn.co/image/ab67616d0000b273f29e14e8fd0ccec63bd30ad1" alt="Lady Love Me (One More Time)">
    <div class="t-name">Lady Love Me (One More Time)</div>
    <div class="t-artist">George Benson</div>
    <a class="t-open" href="https://open.spotify.com/track/52QRIheaefNCUA4HdEGpAo" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="I&#x27;m Coming Out - Diana Ross">
    <img src="https://i.scdn.co/image/ab67616d0000b273abc5193decc1a2984a93f31e" alt="I&#x27;m Coming Out">
    <div class="t-name">I&#x27;m Coming Out</div>
    <div class="t-artist">Diana Ross</div>
    <a class="t-open" href="https://open.spotify.com/track/3SnGymj6ijE2iuUfWxLo1q" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="JoJo (2023 Remaster) - Boz Scaggs">
    <img src="https://i.scdn.co/image/ab67616d0000b273e4432bae2b4043fdb7ce092d" alt="JoJo (2023 Remaster)">
    <div class="t-name">JoJo (2023 Remaster)</div>
    <div class="t-artist">Boz Scaggs</div>
    <a class="t-open" href="https://open.spotify.com/track/3Liswfbb32U80A9eryPikM" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Baby Come Back - Player">
    <img src="https://i.scdn.co/image/ab67616d0000b27381eae9a98487ae512df29469" alt="Baby Come Back">
    <div class="t-name">Baby Come Back</div>
    <div class="t-artist">Player</div>
    <a class="t-open" href="https://open.spotify.com/track/41sGGCCoHI2GLV9qadX80A" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="All Right - Christopher Cross">
    <img src="https://i.scdn.co/image/ab67616d0000b273033ac08ce4e87610a3c4458d" alt="All Right">
    <div class="t-name">All Right</div>
    <div class="t-artist">Christopher Cross</div>
    <a class="t-open" href="https://open.spotify.com/track/5tE2kEW1Jom3Qc93UPBT79" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Rosanna - TOTO">
    <img src="https://i.scdn.co/image/ab67616d0000b273ebd6d20c0082524244ef83df" alt="Rosanna">
    <div class="t-name">Rosanna</div>
    <div class="t-artist">TOTO</div>
    <a class="t-open" href="https://open.spotify.com/track/37BTh5g05cxBIRYMbw8g2T" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Stop Loving You - TOTO">
    <img src="https://i.scdn.co/image/ab67616d0000b273fc14cd7b4f461e14e57e281c" alt="Stop Loving You">
    <div class="t-name">Stop Loving You</div>
    <div class="t-artist">TOTO</div>
    <a class="t-open" href="https://open.spotify.com/track/73bzcsDjx9FqzqKWcPLMiH" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Jingle Bell Rock - Bobby Helms">
    <img src="https://i.scdn.co/image/ab67616d0000b273fd56f3c7a294f5cfe51c7b17" alt="Jingle Bell Rock">
    <div class="t-name">Jingle Bell Rock</div>
    <div class="t-artist">Bobby Helms</div>
    <a class="t-open" href="https://open.spotify.com/track/7vQbuQcyTflfCIOu3Uzzya" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Mr. - KARA">
    <img src="https://i.scdn.co/image/ab67616d0000b273d61f161cf91c518364bf615b" alt="Mr.">
    <div class="t-name">Mr.</div>
    <div class="t-artist">KARA</div>
    <a class="t-open" href="https://open.spotify.com/track/0vL6l4IE1kcZgvNRhBnXkW" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="After LIKE - IVE">
    <img src="https://i.scdn.co/image/ab67616d0000b27387f53da5fb4ab1171766b2d5" alt="After LIKE">
    <div class="t-name">After LIKE</div>
    <div class="t-artist">IVE</div>
    <a class="t-open" href="https://open.spotify.com/track/2gYj9lubBorOPIVWsTXugG" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Magnetic - ILLIT">
    <img src="https://i.scdn.co/image/ab67616d0000b273f037c5fb9de6c78726cb8e2c" alt="Magnetic">
    <div class="t-name">Magnetic</div>
    <div class="t-artist">ILLIT</div>
    <a class="t-open" href="https://open.spotify.com/track/1aKvZDoLGkNMxoRYgkckZG" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="とてと - パペットスンスン">
    <img src="https://i.scdn.co/image/ab67616d0000b273bd34f4d030a98a06c642d648" alt="とてと">
    <div class="t-name">とてと</div>
    <div class="t-artist">パペットスンスン</div>
    <a class="t-open" href="https://open.spotify.com/track/7fqcwlJrk5iGYhGDNJ48ac" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Green Greens - Coffee Date">
    <img src="https://i.scdn.co/image/ab67616d0000b273629fdf416d8aaf66f125a268" alt="Green Greens">
    <div class="t-name">Green Greens</div>
    <div class="t-artist">Coffee Date</div>
    <a class="t-open" href="https://open.spotify.com/track/089UG2BkmrVEeBMAYK5D2f" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="NOTHING ELSE 2 - TOWA TEI">
    <img src="https://i.scdn.co/image/ab67616d0000b273d348c6843f4ae660cdceb5bc" alt="NOTHING ELSE 2">
    <div class="t-name">NOTHING ELSE 2</div>
    <div class="t-artist">TOWA TEI</div>
    <a class="t-open" href="https://open.spotify.com/track/1KoEpMzbhh083xCkySmJqN" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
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
