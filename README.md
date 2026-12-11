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
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=eZSeByVQbZcQ7kNvwF7Hktn&amp;_nc_oc=AdopW17HMcC9A5pC_WFXYfamPT7LeS3_MB2kYZxRTpJ1JSrbf0BfsXVdi1xXus85p7U&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQKQt3tyLi01dKySYTfkomBkoiSHvooQNxNvsx-Yuy1UTyw6jse269Kr6XtRgBt2qHP-ypWti0RiUA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVN4vtwJzVwYLoHThAr5je8B_B01QYlOGi4JcaaN06RWw&amp;oe=6B223160" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=07nFFrePkiwQ7kNvwF4fxMN&amp;_nc_oc=AdooMX04EK0F6USNRhCWu4_A4DKnDJ8EB1qhjxTuM2JvGcr4Gh3-TBl-Pc0f3bJ62BE&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQKv_m7NWhK3dca--Cfj_kk7TPjXIrJofhGmW2vLRKe5baMKVHkRLYg9zBpeWYz28bWb-7oxSeIOsQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQW5s5JdjElDkgRdMVgRp_wxIKsX7jRtPLMZWQ6SxTDEhA&amp;oe=6B224D65" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-vuRqTrU2uwQ7kNvwFoTlc3&amp;_nc_oc=AdqSj17Sqo_ik3ros-x0FPKdKrzF6d3r8h8-q7tBijSp7cvVIJVxkWd5uJnahNXz0xY&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJfXx-QWHi8E5PJOZlq74V-dEcjPkZzxICCniqZQx_u500SEaWxVLbx0so6tuaUnsHOZsK4sWN6NA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXWIwvsNWcOWhVIoczR07gYrvn_0GCr0nsNJAAvQomU4g&amp;oe=6B2232B1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=YwGjNPpvDe4Q7kNvwHSsiYq&amp;_nc_oc=AdoDfP1rQp1G4YvtpJ-0ULnmav41nzcOuNiwa0CIqUJApj_i74eiv--HLINKcY4t2CA&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQKExgXilMoo09oVO1ptwUaQkO-dfHHly-ko0OO01sLAbuS19te01hH8cusUKrnFVwAmvBoLtMGVzg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWRthy_pC9Xdy5NehTRgGhXC2QnmW30JSQ0-SwozZxVPg&amp;oe=6B2259E1" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=A-LQ_-t8AXwQ7kNvwFpWAPv&amp;_nc_oc=AdrDATr_i6BuMZYJALpxIbbfN3PCYI1oFWHPORJNcN1OFf3Q4YUROqxdncUMMbJkSoQ&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJ0NdA8mIsyqb9-RI6OzwvrvJLuDVcDS5E0AiraRW_H8q0AH0Luzx9NTMyWLSwNqkstp0qDilCK5Q&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWqYdhal3AnKeFy2WaGQObBO1Q9VSDl0eQaBoP6nGV3Ew&amp;oe=6B2247C5" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Q7qO0_lXVK0Q7kNvwEF9MQr&amp;_nc_oc=AdoSuxo3GXGgpIanNdp_F23UY1rxVEpvz0B75ge9hrPsYdR16xcGYNNPf8Z6-Du6_6c&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJj3M8LlHAB0HB71VHNuxJbybyhN6xL2dJL6T5ZIsCCUwZvKJqY9tmK6mbmMqsko_geUx2MAOtxRQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVo5xgfsSkr3XWaKYhSHHaNmHYwVXl-34vOXNInZNOYcQ&amp;oe=6B225925" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=bBWK4aUBelkQ7kNvwFa8yzf&amp;_nc_oc=AdpPl72JtHjTfL2oM-zgmSG6_0a69sJfJXv9t6TFWPTae_yfjyxwnZ12omXmlKRqGXE&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJheu9rxXFdaj_ki5_XIDJjlsoH5OYKa27kbcQZZeQliOjdd_Gg7YI2T2cPV6winkfbm-SosIPWkg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWwtUZF5frQxEhq6QnP3n6DEOnEvwzRSQyR8Sooac8gVg&amp;oe=6B22311D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=cXijwV5X2zEQ7kNvwFFTfvK&amp;_nc_oc=AdrfONU590wuWHKPnj0RIWzLDOpDUZAy9TAfk4SUpR3RTXMReFydx4gYJuhInrw0ohE&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQIyrmZKc2aGv0Lqs6Xi9BFuXi9MQOzvVDsQxyx6FvASeN6Q38bj1LGAHtxHHtmkTZXDXOgayipj4A&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXjmA04wQbHwu-LmVYeENmEvlM_Kj5R4lQWWz6RdX1vLw&amp;oe=6B224BDE" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=zaznUA_sBPcQ7kNvwFEgXig&amp;_nc_oc=AdqocbHnBcmYSNwPYSke077s1Vy8odsL8WgpWiq48xlaYU-ep1FSHRI_TWFfUmgJOxc&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJxT_kQ3_hfhHtJJaDRnBknPVvMGLxbzNBrjKp0cRFEtnB2cMoMprTCsW4oaVwhjsFGWJSpm3FkBg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVrpQaI4fmPPe4CnnAKcvU53OBMwixw_ELEHm8G81P76Q&amp;oe=6B224A65" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=LiHsAtU-O2oQ7kNvwGGyZIk&amp;_nc_oc=AdoVM2teBtyeTM_Yzno3JXlAGCIofFT4weg6V-PmR54G1Xyq0ShkFgZ0xSADwaJsV_w&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJRYxjMFbc9Jh18I79djGspPeVPorDoS16fDz0d5EPLcGZZSB46XZt70aOFdUvxbB4SUrqCF2R-zg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUArpMGAsTqYpXPFWqAO3daJKShDYHA6LInn7dAKvWvOg&amp;oe=6B224BD9" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=25Sbb3N9x1wQ7kNvwG4j0eq&amp;_nc_oc=AdrWZxtfZVYxf4YPPvEHP-Lw2zJ_CDE_SI4itnd8mk5L2aRlCxVpwGbudFxe6hAi40c&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQKEa2rsK11iTUZznIVYL72IXze6VNUq0v0SUQyhqfk5CVfQFOl7Xmgfrz9nTxv-sDHPQ9WM6hVRUg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWtShtmm5F6R7_5obWhg55ixqSLrpHIsh_DdHR3-rFBDQ&amp;oe=6B2248EE" alt="" class="t-thumb">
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
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=E8HpFUmSf44Q7kNvwErQGDq&amp;_nc_oc=Adp-wDd3x4rk5m9xdMBp1V8omka18H5sBjHohjv8sT3Q0CWpOEHvHCa1wN_mlURLzW0&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQL9gJcHzyAVQDpAo8JNU6-qVe6sadLPFjy7JMcX8voWzYslNycpiYVWwSl2vfQQwcgXJub-MmUYsQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUtXVx5jBB4iL10vkxmbgbq0oGwr7OkXw50PWPOW4xauA&amp;oe=6B224C5E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pcaeWHoFgvQQ7kNvwEiQTdO&amp;_nc_oc=AdqkxBy_bGFN6ouysEiAkEVzT7YqzYJ0z6znVpI5De4z0WivFyLv2l_RfLEVke46ZSY&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQLNl5eseCUVXLskAoLZA4amdk0HLiq60qPEjt8oCAtVQvi-o5A89wweTMRWQ2Xyu4K16SfNWMJPtw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXUwGAypwFoVmasw-DDrEMiwU68NdcnkBhJ70cLkJLtpA&amp;oe=6B225D35" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=fC5q0ax1nEYQ7kNvwF6sWOY&amp;_nc_oc=AdpgoYbl0WYiBOnw3Km0j5LccGKbt_SsJDsrJ-MpPIYctmktExGreoen5xI-u7wUkig&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQKlcs5tiG50mqEA_7x7LGdDl-b9shrGJdmBXLGD1kBq3TCJZnI3f5gabznvHxZJnU6Jx1qPiDNSZA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXUn4Z6dCi49s3GXxP5Ek-gcyMIbu94wRx1HMylsUBZRw&amp;oe=6B2248B6" alt="" class="t-thumb">
      <div class="t-text">初めての #南町田グランベリーパーク 。<br>楽しいところですね！<br>そして、やはりサ…</div>
    </div>
    <div class="t-date">2026-10-16 22:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DejsFkylRBW" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdfaf0; border-color: #f5ecd0;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/844890011_18645131539027991_5892416747751645589_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=qXb8ewt121YQ7kNvwFturuR&amp;_nc_oc=Adr76UJoxgveg0k7ORVXHtjk1eIPL5Y6QrX07lMYO0xzEnYf1H4B1dmqhzZJg16acOk&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJ79-Tx-q3VbtTO2_nEXJX3Xk88sNDfGknbAoIWNOhsnoMjrc6aZd6Br806Zo7RynPxXjN2T8eU3g&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVS4Zjh2Iy6z5Hin3T6kv6B3mGjVr2XBRkGdwxhs_bZ8A&amp;oe=6B2258E6" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/837632219_18640785406027991_3004173811934432104_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=HdiKzTKHyoAQ7kNvwENyXic&amp;_nc_oc=AdpM21Fmr1b2GDC4GdKUJKOwc7Z1HKxSeqaK0uDYYsDHuNwoSC0T7elHrbS-J9K5-Us&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=VQDRtiFPZp35BUgIWhyxxA&amp;_nc_tpa=Q5bMBQJ3Q98RFS7I5OkUxeJPiU3qij_9OTiw9FJpT0OKVmxGcIpt9cTpTrckfxF8qiQh8xipzVkNw3gd2g&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXRm4OwdI9kvz1rVPC507HfeiD4tYoqdz2Zqi2Myu3ltw&amp;oe=6B224C01" alt="" class="t-thumb">
      <div class="t-text">監督スティーブン・スピルバーグ、音楽ジョン・ウィリアムズで◯◯◯モノって何故今w…</div>
    </div>
    <div class="t-date">2026-10-04 20:54</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeEkvVRgb9R" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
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
  <div class="spotify-card" title="180 - CreativeDrugStore">
    <img src="https://i.scdn.co/image/ab67616d0000b273d1e955cfbd38052181734b0b" alt="180">
    <div class="t-name">180</div>
    <div class="t-artist">CreativeDrugStore</div>
    <a class="t-open" href="https://open.spotify.com/track/1OllvQfAcBggVbAw5OU7yZ" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="ダンスに間に合う - OYAT">
    <img src="https://i.scdn.co/image/ab67616d0000b273e649e23838e57a9cd990768a" alt="ダンスに間に合う">
    <div class="t-name">ダンスに間に合う</div>
    <div class="t-artist">OYAT</div>
    <a class="t-open" href="https://open.spotify.com/track/2nCjPDbXo5yB4dq63ENPuF" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Wake Me Up - Avicii">
    <img src="https://i.scdn.co/image/ab67616d0000b273162c5d6dbf1dc3965d1a391a" alt="Wake Me Up">
    <div class="t-name">Wake Me Up</div>
    <div class="t-artist">Avicii</div>
    <a class="t-open" href="https://open.spotify.com/track/3B0irDyS69y5eAz15xV2Ee" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Wait for Me - Daryl Hall &amp; John Oates">
    <img src="https://i.scdn.co/image/ab67616d0000b273f1272bef5a8111251198085d" alt="Wait for Me">
    <div class="t-name">Wait for Me</div>
    <div class="t-artist">Daryl Hall &amp; John Oates</div>
    <a class="t-open" href="https://open.spotify.com/track/3wiM6jj066wDeNaCnxKsRk" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="flowers - Nujabes">
    <img src="https://i.scdn.co/image/ab67616d0000b27328e6909795cc2c798fc9e1da" alt="flowers">
    <div class="t-name">flowers</div>
    <div class="t-artist">Nujabes</div>
    <a class="t-open" href="https://open.spotify.com/track/00P7qBMdsxcgS4EnnAhf43" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="MR.TAXI - Girls&#x27; Generation">
    <img src="https://i.scdn.co/image/ab67616d0000b273e2c8d35f03582be107d926d9" alt="MR.TAXI">
    <div class="t-name">MR.TAXI</div>
    <div class="t-artist">Girls&#x27; Generation</div>
    <a class="t-open" href="https://open.spotify.com/track/1c3oXbLjgbetYZdFBmWFNT" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="360 - Charli xcx">
    <img src="https://i.scdn.co/image/ab67616d0000b273f88b43d15fd14e9525338b59" alt="360">
    <div class="t-name">360</div>
    <div class="t-artist">Charli xcx</div>
    <a class="t-open" href="https://open.spotify.com/track/4w2GLmK2wnioVnb5CPQeex" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Can&#x27;t Do Without (My Baby) - Cosmo&#x27;s Midnight">
    <img src="https://i.scdn.co/image/ab67616d0000b273e3439c31982a8c4801044924" alt="Can&#x27;t Do Without (My Baby)">
    <div class="t-name">Can&#x27;t Do Without (My Baby)</div>
    <div class="t-artist">Cosmo&#x27;s Midnight</div>
    <a class="t-open" href="https://open.spotify.com/track/4hG6H7xPvEleJD9QUEqaAS" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="HOT - SEVENTEEN">
    <img src="https://i.scdn.co/image/ab67616d0000b273decd839dd4fef3faf64c5fd5" alt="HOT">
    <div class="t-name">HOT</div>
    <div class="t-artist">SEVENTEEN</div>
    <a class="t-open" href="https://open.spotify.com/track/6I2tqFhk8tq69iursYxuxd" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Golden - HUNTR/X">
    <img src="https://i.scdn.co/image/ab67616d0000b273333392a83a4514ae635ed982" alt="Golden">
    <div class="t-name">Golden</div>
    <div class="t-artist">HUNTR/X</div>
    <a class="t-open" href="https://open.spotify.com/track/5Cp75TUMrHF6c8xbhdligS" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="BAD - ATEEZ">
    <img src="https://i.scdn.co/image/ab67616d0000b2737590080ed9af4e12cc604c45" alt="BAD">
    <div class="t-name">BAD</div>
    <div class="t-artist">ATEEZ</div>
    <a class="t-open" href="https://open.spotify.com/track/7xIX566RcjiBHRBrFzFEh3" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="ココロオドル -original version- - nobodyknows+">
    <img src="https://i.scdn.co/image/ab67616d0000b2732814571b49ebfdf9935f6e55" alt="ココロオドル -original version-">
    <div class="t-name">ココロオドル -original version-</div>
    <div class="t-artist">nobodyknows+</div>
    <a class="t-open" href="https://open.spotify.com/track/5tcnPaFhcpSLx7ihFwI9DM" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Presence I - STUTS">
    <img src="https://i.scdn.co/image/ab67616d0000b2739d3c17cc3bdb8115f782f621" alt="Presence I">
    <div class="t-name">Presence I</div>
    <div class="t-artist">STUTS</div>
    <a class="t-open" href="https://open.spotify.com/track/67ac4Gv6M977YUNSPY71LI" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Grand Escape - From &quot;Weathering With You&quot; - Shayne Orok">
    <img src="https://i.scdn.co/image/ab67616d0000b273e7fdfe03b4082f64272d9337" alt="Grand Escape - From &quot;Weathering With You&quot;">
    <div class="t-name">Grand Escape - From &quot;Weathering With You&quot;</div>
    <div class="t-artist">Shayne Orok</div>
    <a class="t-open" href="https://open.spotify.com/track/17f6fDJCHRQta3LbXFlsSl" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="新宝島 - sakanaction">
    <img src="https://i.scdn.co/image/ab67616d0000b2733bffc3038f2ace41272d9952" alt="新宝島">
    <div class="t-name">新宝島</div>
    <div class="t-artist">sakanaction</div>
    <a class="t-open" href="https://open.spotify.com/track/4a48lWUd64bZgHUDx0GZlj" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="とてと - PUPPET SUNSUN">
    <img src="https://i.scdn.co/image/ab67616d0000b273bd34f4d030a98a06c642d648" alt="とてと">
    <div class="t-name">とてと</div>
    <div class="t-artist">PUPPET SUNSUN</div>
    <a class="t-open" href="https://open.spotify.com/track/7fqcwlJrk5iGYhGDNJ48ac" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="traveling - Hikaru Utada">
    <img src="https://i.scdn.co/image/ab67616d0000b27358aff8f2aee2be5726d0bf71" alt="traveling">
    <div class="t-name">traveling</div>
    <div class="t-artist">Hikaru Utada</div>
    <a class="t-open" href="https://open.spotify.com/track/6OxxzC0HsX7zK3ZO3q79H6" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Celebration - Kool &amp; The Gang">
    <img src="https://i.scdn.co/image/ab67616d0000b273887b7c596249f628db6c6473" alt="Celebration">
    <div class="t-name">Celebration</div>
    <div class="t-artist">Kool &amp; The Gang</div>
    <a class="t-open" href="https://open.spotify.com/track/3K7Q9PHUWPTaknlbFPThn2" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Magnetic - ILLIT">
    <img src="https://i.scdn.co/image/ab67616d0000b273f037c5fb9de6c78726cb8e2c" alt="Magnetic">
    <div class="t-name">Magnetic</div>
    <div class="t-artist">ILLIT</div>
    <a class="t-open" href="https://open.spotify.com/track/1aKvZDoLGkNMxoRYgkckZG" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="NOT CUTE ANYMORE - Holiday Party ver. - ILLIT">
    <img src="https://i.scdn.co/image/ab67616d0000b2730ae37dded1fac2ac93610259" alt="NOT CUTE ANYMORE - Holiday Party ver.">
    <div class="t-name">NOT CUTE ANYMORE - Holiday Party ver.</div>
    <div class="t-artist">ILLIT</div>
    <a class="t-open" href="https://open.spotify.com/track/34E2VK7s9Gs7k5ryMxOftR" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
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
