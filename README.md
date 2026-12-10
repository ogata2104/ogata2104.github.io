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
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=IhhBCPU3kOIQ7kNvwEBKZo9&amp;_nc_oc=Adr4aD_j2_7-lClDsIe7kyREjrprj2aztmmNmvo63Bes9xkHNBp2LKAdPFVcQBTXVk4&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQI6kpAqr4fmqRSZRVaKD4Rz2oF9UBSR9fXUhjPXh_O2gRdRGQWThGETI4Rb7e6_dSWCLfmX6TnxFQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXXMvNfSZMeKcQYubGGCgP6LzQbaj02n4dZ1Nx5TsVS9w&amp;oe=6B1F8E60" alt="" class="t-thumb">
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
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=CC6FbAMBDxEQ7kNvwGF_aS-&amp;_nc_oc=AdrK-dXdbyBOpjpEjya7mGFlQ6XcZqbvpMciIrXF_GPJoJrQzumOLmn-tpfnqfG4eaw&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQJ7k5igijKrgwI4YODbdSMsVJqCwVcUOWfUeBE91f-DgXupt1m7u9iO0Cwos4QoFOr2RXfOCjS7XQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXkBrhGgLIyWWqXq4Wwx2K3MiAhtwpyeP-Q1NjnQsZ3GQ&amp;oe=6B1FAA65" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-vuRqTrU2uwQ7kNvwFkgK4v&amp;_nc_oc=Adq_8fTD6DsMXLCw_YZSA0P28AmqKgE4SOymxE3aTf__0FqrO2a7RQorxl_Fe_DNfHA&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQLVMGu0KlN_s3yyvAUvy74jUiEYWoqGBq2JPzGjI3BPjeypqGk-AzP7ihAKY9GgryIYD-LjNwJfew&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWTBrvo1Ji6n3Kwn0uqqgXyBYvKJyxwIHe0Ss7N0eK3Xg&amp;oe=6B1F8FB1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=YwGjNPpvDe4Q7kNvwEMXSE3&amp;_nc_oc=AdpwcGMvVTOh3O5K9-n65XK4AFamwau_foflEgG74kFfmmrIUZgvheHU9Br3aKyeKrc&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQJNzu_8yooXSgVsP1Yh61FoDVA7SbfGsnLw1xFQLOW0hOnv7Yjj-NKXkiT0CZrnJ_FT0fKoXI-5Dg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWUwulUF90X-YoH3bDCOzGPJjFblvaOS_2LXRyKktEq6g&amp;oe=6B1FB6E1" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=A-LQ_-t8AXwQ7kNvwEKMs7_&amp;_nc_oc=AdoiNBN8FBvSiQRv_lGLCnbN9nJ46qcRP9eDXx2-8pzwWwxrhAlTn-J2JOeYKj-k2gE&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQImRyi4Fil0pzaIDYN8akvw9XONGMOug_-UGWQzNyhHg_fWBv3StdaRfWqVcxXzRgohWr_3veM-Pg&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQX4M01Ncg5SO9Uuk9_hXBe7oDHQEhaVlHUf7GVsGNg7Ww&amp;oe=6B1FA4C5" alt="" class="t-thumb">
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
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Q7qO0_lXVK0Q7kNvwGnX5bV&amp;_nc_oc=Adqpwmb5jr1Ey4S9GpunBS9IP003hrm9lTG-8zGE-twmDki5ek5o9Xu1ZbkPfNtlwNQ&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQJlw8iak-s58QBy4ExfyzjxHoEGuUUt-94lnNfGpaZn-JhaOXToLueWJohZ2DaCY48vUJ4I1tWfYQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWQ5dmMTeHtUW_4pgMGLay_nEJW-FCNxkNAn-Uf5FXowg&amp;oe=6B1FB625" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=kelur5u0s-kQ7kNvwF0YmcW&amp;_nc_oc=AdqMCNXMiETqKsYmUU9MFHjL371CH65z3K97tNWegrlMRHaoMM5gVmVsCd69e-4BgbQ&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQLNHqwVsLWZU8lGUL0U4joD_nkOyB6UO39Cb4DRu2rFQBQAww1A7ATkj4utyq2ieXbOclbbxCPwWw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVzlxJXEOlLrBdkuQCdeN2VwXil7DpTMGhkvhwKtala6Q&amp;oe=6B1F8E1D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=2jtu9IzTitAQ7kNvwF3DLeW&amp;_nc_oc=AdrFhtoBsu192lZ7ew9DYqkwU7a5d_kMApZtsKqG6UewvNbEUQQGOwhbZndSxjphN74&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQLPlifzMT6_I864gZNO7kpVuFvAmL5ly1h9f3TehferyFmET53kRmI79GbSKb5l6ECY-KG4UbZTZA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVAlWkdkUXuK8CZfKicsBM0HbNVOa6AShV-21SmVQhZ2g&amp;oe=6B1FA8DE" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=zaznUA_sBPcQ7kNvwGPVNe4&amp;_nc_oc=Adoo9rx1Q5wn6cdT6i0YtpBGZJ8lSI1O1SO_9ylUX1rzx3UfzRYrQKyigb5uSva3Duc&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQLY_WZHfyry3dG9tQxQiyG1V2sQk-L4WcPumlHd43JojLcQhXILXqYXXv_xfsYz6wqBYPK6-A0hLQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVRFZYdJIqIQPoUpiFuUqw6Qx3OuF9VH4fctuqQKWWs7Q&amp;oe=6B1FA765" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=wplTcI-uqssQ7kNvwGYmJ3b&amp;_nc_oc=AdoUxwsWbAeOm9hc8497CRbvM6xraJ7QVxPK273OXpSO9kqbQvjP11tVpbft4f4nRf0&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQICW1GPmk32cMBg3pFXaDkmR19JiIRJdnTqizhhEOBdb33k6mUwp6jrBNygL97pRHic2zWKiBxy5A&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQX83qXkEQ0ThUUplW9F-Ri1VYcr5tCOHzGG8487E6_b7A&amp;oe=6B1FA8D9" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=KnKL1syKvn8Q7kNvwGCyzJJ&amp;_nc_oc=Adpwn1Cd43jYSPyxu2nNQX65Fv8DS4zTVaV_ouiex9EqtqVjczEJKVliViQ8AOAMXvE&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQIjHb_Mtv38Y2SoAQqEhGe1ZRbyvwS0FH2U6Lki0yrKf3qXmbWYnzdgo0ehXSyD2rdJjZ98wl0YNQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWFdGnSMLQrO0LkUe0m-0gGSdhXvUqEXsUK1LRvux5EKA&amp;oe=6B1FA5EE" alt="" class="t-thumb">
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
    <img src="https://scontent-lga3-2.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=E8HpFUmSf44Q7kNvwGkkoZM&amp;_nc_oc=Adp43Y0ww48udSWS55kVBbgwCdPKT1sazo5yOUznNiqXKHimyr9Io5ES9OiGVy5nyTE&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQK4oHq-HiMv7Zl3dZuuKvCfrZjrWM5ZsKrb3za_0FxaWXLQXBmil0hOP8poHOjGFYveIgtx7j8yrQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWD89wN1rWbZuDX0Nz50fIsy654Go36WXYhnbHQHIx-6A&amp;oe=6B1FA95E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pcaeWHoFgvQQ7kNvwEZrQgf&amp;_nc_oc=AdqxK2ARgzRkgmKetekxl_fD2DNbgpSdtoXA0Fiug9pWzdjnhs7DmEYB_AizkEoUKgs&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQIo8WEUTatUv0A7X42SEw5tsJUVrBZN_YVRJnGTBV5alFWrJIpfZm53veA2fH5PxkJOlOVpInkb6w&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVQWR8QdIiT5U_mwqJoFKwSKCkC4-ZF1cRowSLhZ2UTVw&amp;oe=6B1FBA35" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=fIU9v8Q8Z20Q7kNvwF71UEG&amp;_nc_oc=Adpd9GxI9DEcryVcQBsZ0mVp5NbDgfDBu-bFt1nnGPN6S9fdoi7D_ITEB2xYiau3axE&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQLISr73oFowIY7n0bd5I8PUEKXz2OhnMCPjSsvRYHmZzcV2SKw5gmRARZbhdp5YFzicyLbVh176uQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVq5pdUHNeSgflTk64I-jUN1iS8sqrdVixo0RQylduspw&amp;oe=6B1FA5B6" alt="" class="t-thumb">
      <div class="t-text">初めての #南町田グランベリーパーク 。<br>楽しいところですね！<br>そして、やはりサ…</div>
    </div>
    <div class="t-date">2026-10-16 22:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DejsFkylRBW" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdfaf0; border-color: #f5ecd0;">
    <div class="t-content">
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/844890011_18645131539027991_5892416747751645589_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=qXb8ewt121YQ7kNvwG5_P9I&amp;_nc_oc=AdrZ8UYq7CEDWvyXDMgeF0M2mx9J4e7S3Hp0g7vF4QFCEfu4IxV33Piz6xPmFmpTsqM&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQI9FeWm8MAeR9C8PGtgFqunvb6lTHK1qow-dWmNZcqScjxDNFNNRhG4utLJuT4WTQkO00Nc3CedHw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXUnYbMYV3V38lLGYfjfmlOjiKreVQaoMciQjTayGStfA&amp;oe=6B1FB5E6" alt="" class="t-thumb">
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
    <img src="https://scontent-lga3-3.cdninstagram.com/v/t51.82787-15/837632219_18640785406027991_3004173811934432104_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=23W7r03q3mAQ7kNvwEFie7q&amp;_nc_oc=AdrFPtols8etj8EHArMBclflIuzPB6xAkXcOKAFzwl7M5JLGAWdhE6f0XCvjWvAaH60&amp;_nc_zt=23&amp;_nc_ht=scontent-lga3-3.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=56kG7_jyy31e_zgVvTF4Mg&amp;_nc_tpa=Q5bMBQJJdxpTxi-8VgYfoQ2qZ95UxxywpClODADazY_QAhH2hUuimUQbu0_eXI0o_TlkIh6tfI9uxdJ5mQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWdCLUrccn1l6zWBkc2BGRXuOcAT4mECpROhSmWx_US4w&amp;oe=6B1FA901" alt="" class="t-thumb">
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
.spotify-card:nth-child(1) { z-index: 19; }
.spotify-card:nth-child(2) { z-index: 18; }
.spotify-card:nth-child(3) { z-index: 17; }
.spotify-card:nth-child(4) { z-index: 16; }
.spotify-card:nth-child(5) { z-index: 15; }
.spotify-card:nth-child(6) { z-index: 14; }
.spotify-card:nth-child(7) { z-index: 13; }
.spotify-card:nth-child(8) { z-index: 12; }
.spotify-card:nth-child(9) { z-index: 11; }
.spotify-card:nth-child(10) { z-index: 10; }
.spotify-card:nth-child(11) { z-index: 9; }
.spotify-card:nth-child(12) { z-index: 8; }
.spotify-card:nth-child(13) { z-index: 7; }
.spotify-card:nth-child(14) { z-index: 6; }
.spotify-card:nth-child(15) { z-index: 5; }
.spotify-card:nth-child(16) { z-index: 4; }
.spotify-card:nth-child(17) { z-index: 3; }
.spotify-card:nth-child(18) { z-index: 2; }
.spotify-card:nth-child(19) { z-index: 1; }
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
  <div class="spotify-card" title="Celebration - Kool &amp; The Gang">
    <img src="https://i.scdn.co/image/ab67616d0000b273887b7c596249f628db6c6473" alt="Celebration">
    <div class="t-name">Celebration</div>
    <div class="t-artist">Kool &amp; The Gang</div>
    <a class="t-open" href="https://open.spotify.com/track/3K7Q9PHUWPTaknlbFPThn2" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="On The Floor - Jennifer Lopez">
    <img src="https://i.scdn.co/image/ab67616d0000b273d7b2aa3834b82b1cbe899a48" alt="On The Floor">
    <div class="t-name">On The Floor</div>
    <div class="t-artist">Jennifer Lopez</div>
    <a class="t-open" href="https://open.spotify.com/track/3C0nOe05EIt1390bVABLyN" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Hole in My Heart (All The Way To China) - Cyndi Lauper">
    <img src="https://i.scdn.co/image/ab67616d0000b273d26847c68a0002d364b1ca3d" alt="Hole in My Heart (All The Way To China)">
    <div class="t-name">Hole in My Heart (All The Way To China)</div>
    <div class="t-artist">Cyndi Lauper</div>
    <a class="t-open" href="https://open.spotify.com/track/5qRhDFx1Om4yu6UQv0WKLh" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Girlfriend - Avril Lavigne">
    <img src="https://i.scdn.co/image/ab67616d0000b273476cdf5837ae39eee951cc15" alt="Girlfriend">
    <div class="t-name">Girlfriend</div>
    <div class="t-artist">Avril Lavigne</div>
    <a class="t-open" href="https://open.spotify.com/track/45hOioMDJktr86iKDHC8gr" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Give Me Up - Michaël Fortunati">
    <img src="https://i.scdn.co/image/ab67616d0000b2734187583923aa120b6299efa6" alt="Give Me Up">
    <div class="t-name">Give Me Up</div>
    <div class="t-artist">Michaël Fortunati</div>
    <a class="t-open" href="https://open.spotify.com/track/3oDg58zzUvhX9YysQm31tN" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Never Gonna Give You Up - 2022 Remaster - Rick Astley">
    <img src="https://i.scdn.co/image/ab67616d0000b2733a67639779ccabd632e1a80e" alt="Never Gonna Give You Up - 2022 Remaster">
    <div class="t-name">Never Gonna Give You Up - 2022 Remaster</div>
    <div class="t-artist">Rick Astley</div>
    <a class="t-open" href="https://open.spotify.com/track/0yNttAVwMr39qyODHNIkrY" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="スパークル - movie ver. - RADWIMPS">
    <img src="https://i.scdn.co/image/ab67616d0000b273a0abdc8306966fee2e9076b2" alt="スパークル - movie ver.">
    <div class="t-name">スパークル - movie ver.</div>
    <div class="t-artist">RADWIMPS</div>
    <a class="t-open" href="https://open.spotify.com/track/1TFv0KXyFvC7eCP2ury0KV" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Good Time - Owl City">
    <img src="https://i.scdn.co/image/ab67616d0000b27386a7e6f6153a762fc5c266c4" alt="Good Time">
    <div class="t-name">Good Time</div>
    <div class="t-artist">Owl City</div>
    <a class="t-open" href="https://open.spotify.com/track/3Rotklcucm7BRIf5pKEVkd" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="蛍の光(AULD LANG SYNE) - Instrumental Cover Ver. - NIYARI計画">
    <img src="https://i.scdn.co/image/ab67616d0000b273b153f03178f365d4be8838bf" alt="蛍の光(AULD LANG SYNE) - Instrumental Cover Ver.">
    <div class="t-name">蛍の光(AULD LANG SYNE) - Instrumental Cover Ver.</div>
    <div class="t-artist">NIYARI計画</div>
    <a class="t-open" href="https://open.spotify.com/track/755a4tZiOWsiNmwQitSwPT" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="NOTHING ELSE 2 - TOWA TEI">
    <img src="https://i.scdn.co/image/ab67616d0000b273d348c6843f4ae660cdceb5bc" alt="NOTHING ELSE 2">
    <div class="t-name">NOTHING ELSE 2</div>
    <div class="t-artist">TOWA TEI</div>
    <a class="t-open" href="https://open.spotify.com/track/1KoEpMzbhh083xCkySmJqN" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Stay With Me - Sam Smith">
    <img src="https://i.scdn.co/image/ab67616d0000b273899983dd29114e8b29fb051b" alt="Stay With Me">
    <div class="t-name">Stay With Me</div>
    <div class="t-artist">Sam Smith</div>
    <a class="t-open" href="https://open.spotify.com/track/7876ppTxozBmoZ2EZZqV1i" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Her Favorite Song - Mayer Hawthorne">
    <img src="https://i.scdn.co/image/ab67616d0000b2733f8bb8f846f3eff23924768d" alt="Her Favorite Song">
    <div class="t-name">Her Favorite Song</div>
    <div class="t-artist">Mayer Hawthorne</div>
    <a class="t-open" href="https://open.spotify.com/track/5p50Y4YcBSjQYd481iVrzv" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Relationships - HAIM">
    <img src="https://i.scdn.co/image/ab67616d0000b273895e6b85c10904a27bfa97d3" alt="Relationships">
    <div class="t-name">Relationships</div>
    <div class="t-artist">HAIM</div>
    <a class="t-open" href="https://open.spotify.com/track/3QBNfI9ZyLVSgWoF9xw413" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Dream Weaver - Gary Wright">
    <img src="https://i.scdn.co/image/ab67616d0000b2730c51c850e900c074c093fce6" alt="Dream Weaver">
    <div class="t-name">Dream Weaver</div>
    <div class="t-artist">Gary Wright</div>
    <a class="t-open" href="https://open.spotify.com/track/74DrA5fFoGSy4xgkZarZtP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Mr. - KARA">
    <img src="https://i.scdn.co/image/ab67616d0000b273d61f161cf91c518364bf615b" alt="Mr.">
    <div class="t-name">Mr.</div>
    <div class="t-artist">KARA</div>
    <a class="t-open" href="https://open.spotify.com/track/0vL6l4IE1kcZgvNRhBnXkW" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="U Say (feat. Tyler, The Creator &amp; Jay Prince) - GoldLink">
    <img src="https://i.scdn.co/image/ab67616d0000b273dd903a27cec0342b8bf6f602" alt="U Say (feat. Tyler, The Creator &amp; Jay Prince)">
    <div class="t-name">U Say (feat. Tyler, The Creator &amp; Jay Prince)</div>
    <div class="t-artist">GoldLink</div>
    <a class="t-open" href="https://open.spotify.com/track/2p37Mfy2PWajgOS3i2aaep" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Man I Need - Olivia Dean">
    <img src="https://i.scdn.co/image/ab67616d0000b2739a336bfb6d40bbd90a507417" alt="Man I Need">
    <div class="t-name">Man I Need</div>
    <div class="t-artist">Olivia Dean</div>
    <a class="t-open" href="https://open.spotify.com/track/0mYXRQpTGjaLJt1l9MY4ps" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Golden - HUNTR/X">
    <img src="https://i.scdn.co/image/ab67616d0000b2734dcb6c5df15cf74596ab25a4" alt="Golden">
    <div class="t-name">Golden</div>
    <div class="t-artist">HUNTR/X</div>
    <a class="t-open" href="https://open.spotify.com/track/1CPZ5BxNNd0n0nF4Orb9JS" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Can&#x27;t Do Without (My Baby) - Cosmo&#x27;s Midnight">
    <img src="https://i.scdn.co/image/ab67616d0000b273e3439c31982a8c4801044924" alt="Can&#x27;t Do Without (My Baby)">
    <div class="t-name">Can&#x27;t Do Without (My Baby)</div>
    <div class="t-artist">Cosmo&#x27;s Midnight</div>
    <a class="t-open" href="https://open.spotify.com/track/4hG6H7xPvEleJD9QUEqaAS" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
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
