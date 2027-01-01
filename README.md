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
      <div class="t-text t-text-long">毎年年末にチラシの裏のごとくTumblrの隅っこに書いていた個人的映画ランキングですが、今年からGitHub Pagesで公開することにしました。<br>https://ogata2104.github.io/cinema-ranking/202…</div>
    </div>
    <div class="t-date">2026-12-31 12:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhmT6pMH1dK" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/972865348_18673101838027991_9099056447531797696_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=TVONRh7Aqg8Q7kNvwH8GKKw&amp;_nc_oc=AdpKEvdRujuCQoOS2m2l6su3BYADL482j-jP_jys8hfjF_huvdV4fAqn9TdU8KfMgMA&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQJ0EPxs0WMNgVDobhAXkiexhhMsQ-Y7mOI5m43-MPhrhuHXFeKNXitGczfn7815KuHeVgPswdV8Aw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQbNT4ucUmgEXzjkYrrQvmbvKQs1smQAjjjlzlntUW95fg&amp;oe=6B3DD4B9" alt="" class="t-thumb">
      <div class="t-text">一度、来たいと思っていた温泉、やっと来られた！</div>
    </div>
    <div class="t-date">2026-12-29 19:52</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dhh6BNDGBPT" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f8f2fd; border-color: #ead9f5;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/966321397_18671821357027991_2350704837906086633_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=l7kLsr9TEkUQ7kNvwH3jDx3&amp;_nc_oc=AdqaCpjHeRNNSaOoAnN2fgPuk2PCAGQ_M32EwW9AQLlGuiTAWMS2IjNPHSwHRPCDiAc&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQLeMIjHDBai_djoennBgaeFIFINU2i8wRr6K87EC399IbYX2sDUAT6M-7OEyKsfnssg7ujM5e8szg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQaMeReyITJmZuLYRYtsoP6vF8wsJQn_PrheXq9oM1OapA&amp;oe=6B3DBF1C" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ<br>#ス…</div>
    </div>
    <div class="t-date">2026-12-26 20:10</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhaNq5dGLTJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f8f2fd; border-color: #ead9f5;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/958136767_18670941262027991_1396037876852355462_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=YLCbuscrqYQQ7kNvwEQA7dV&amp;_nc_oc=Adqvtw_wpXdM-qvhQZ_A6Zp3DwfhX1E4LLgHd99Kr1A3HyqIcWSZTfn3ToSz_OqePWI&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQJAvwnZPHfynU0D7k9ehOd4YHHDhykQINU5qH6P21ekjUwcOsNVq11qPbkSKDgSjqawDMwnYdbBFw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQbTQbu5ZdRl4kHQmbg6O6xQZWGU2B0f-yd1FrVVa28lxw&amp;oe=6B3DCB80" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/966320267_18669090559027991_5739700160355534465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=ovGb078pVZQQ7kNvwEWPWS2&amp;_nc_oc=Adp9-jAEjqoH-s5GFejMZfcZwg3FWPdMmqDgJbqxme6_IFvaMhTbScA_JpFkD0g8MFI&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQJWJZclpi2Z1yqtmCQjE1sBJEXAXMes66BMqbzRLgJLiBicNJocvF5HB08s98XXQlcx5eXKKY33Lw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQYcgf4H1lnEewzFCfrXTj4Y0-rMt2T907tw-J_kK9aCrw&amp;oe=6B3DAD6F" alt="" class="t-thumb">
      <div class="t-text">ここ1〜2週間、出来る限りの復習をして、ドクタードゥームに挑みました。<br>#ave…</div>
    </div>
    <div class="t-date">2026-12-19 20:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DhIMzo3mPrz" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/958682622_18666748912027991_2596347489042097465_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=AoCRYtJt5eIQ7kNvwE82Dxh&amp;_nc_oc=Adq1f8pT20EipLKHHCRc27bwpmIgIUY3mOWslAZx5DxBam3xK6xY0XFW3VLcIeS908E&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQIe7mB_PFA-lMi8YYZVYZBoK7Vl227Sf4xnmcdkt2M4TT7u-Qm1xQa0iwE8PkfuqGTOYRxY769rHA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQbMEwneicwaTarI9MMkg07KcNdg2-cGOUK_dyHU6rid8w&amp;oe=6B3DCC0A" alt="" class="t-thumb">
      <div class="t-text">久々にラーメンインスタ。<br>がっつりスタミナラーメン頂きました。</div>
    </div>
    <div class="t-date">2026-12-16 00:58</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dg-Z7ZpgWI2" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/950555960_18665262307027991_3812821116869021879_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=eMEIG98gbCkQ7kNvwG2wwBe&amp;_nc_oc=Adq3RqDv5S-f7bYCQ1Wb24LKTjqbvNYOAgzDkYgKqg6GWxB_tSJYjiUqDJ88auCNzas&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQINBZ8VPysBPiYWbHsMRdmVKQKasFlLT-PdiDxPStYt9u8nrQS1TNCm3cTOsd9v4c8LlxzSSxKCRw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQZAuEhSkbEzy4_P_C-SvFsqNe8OuzWVsPBrZFJhrPukkQ&amp;oe=6B3DAFE9" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=FuvDw9mWxlcQ7kNvwFjJv_U&amp;_nc_oc=AdoZuDFev0SpIroSi8RnhlnsJkeMxV2Q12jxDkafj_CIhpVcRyWXJz5xTAOctfhdI3Y&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQKe2Zdsv3ebSNlAVd0LT_VhD3RnDUZXN07GeDMNs9o6t2GynQVbFUWOeqVI4WfGxp27gKdYrTgzDQ&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQbM8SM5cwa7NRnaKc3BmQYFVeXWET6lYhmIybcxqhmzog&amp;oe=6B3DE0E0" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=ckTlb3hrD-EQ7kNvwEF9IsF&amp;_nc_oc=AdoitQX7cJ97GCKQLtrhti9nLVzT3sGCEeoq4SnQKcYd_0t_F1eeN7Ej6LU56LJk0X4&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQL9LfSpRIgglAAgJemDqtR-MGEHfw5fyWb5f5jJyCT9CElYF8gpNVjPHKTk7GFRNG1laF-lsaWwwg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQbIelcxVbtWSV98VfeAXN5D6sLP_il-b4beG7fZwYWz0w&amp;oe=6B3DC4A5" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=TFseDak0M-gQ7kNvwH6P5wc&amp;_nc_oc=AdrM_YiMQcRg9Acr-WYUpwu9J3YNgyANGvuPO2EZuIkcXyBXD_y6qKdF9Ens_8RxDR0&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQKk-GUF9bLJmp4oFuEcgU0T7P2lYXHJcnteNzfGkg4BIbr_vHvanafXmaJ8iDA-rfo4Q4UXBMSfjA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQbxsU_hoGZ2VigZpjbtMMVeRX3nE4ObhcCbViTUfuGnOw&amp;oe=6B3DE231" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=RXNvlgATeg0Q7kNvwFic6_9&amp;_nc_oc=AdpLKC0qHO7SA1Dr8Kj4_6sylbvMSI4eABy9vdwdLqiPFsd6jyHMdsiGM1rsA9coGxY&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQK0CArLeILYvh0r8lZKc6YX1GXmz5pXmjngJNOR3vL5OewXvz8NbtySAEJgLPjzaXlouCkbMkgzBw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQY4DG6zU7lMqGGR6NULnPZmFom5ma_A7UVMLCz_d5jF0Q&amp;oe=6B3DD121" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Hq9CL4Tj4OsQ7kNvwGYFMpo&amp;_nc_oc=AdrWD7FdadNmu8ZnQIVDLfFxxkk6FiKDRlN7ZC_xl4f8sSI6EU5c4xlmlxcxYFLxv8A&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQJm-nwj7nHczOMm2jIpLuPDGWghBbWRhj3aBc_xPN91mDNdlwKxKi_faSlhE6ZXW3GuNXFg4G62mw&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQYcMfQ8Gf69cPilK48enaxPWVp5-nVCo-6kxRwqdejkug&amp;oe=6B3DBF05" alt="" class="t-thumb">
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
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=kmZf9oDUwMgQ7kNvwGp-WWb&amp;_nc_oc=AdpC2XI-nNWkwp5BfMQ83gu1bwJ7w8ZdTnS0-CnCGtQGxwRNJN_pJLV0IFWRh3QLeAU&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQKAYFeanp6E7SvhClBXCp0YLPL5PerRi-wVxKBcMGOkjqQKix5_zbH6PUFRday62rMEWJOmTtluSA&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQZkZhoaMuKxDnw_A-EcovFPVL-_1RB8yPDFCe8l5Y4xyg&amp;oe=6B3DD065" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Gn88CeNMspgQ7kNvwFCB1i2&amp;_nc_oc=AdqZQmMuIiqDBhM4Br6_SEym9WDVJ0lVWLaeKkprzf9eAmTp9T-OS2S5LbYnqszt6vQ&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQJDWMgdanoGRmoczVHuGq0hmL-bXXGCdFBKcJxer19Ghglsqcvu87-jXaaO6KGStjeH-307KcUGmg&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQbs8ShL5rxaw1LYixmwemwUIFaelPqzdENN6uLAWdCZiQ&amp;oe=6B3DE09D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-ord5-2.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-zbi5rPBK_8Q7kNvwGbV8Yi&amp;_nc_oc=AdrWE9wTNaEYiFaFe4_dk36FNBaRP1H0c9dznlsJ9R7ZTuGi5tgeaOjkCicB_cbHMEc&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQJv4Xvf28fKJPOYRt2roIzxsmrIMaSnn7xd2J7KwZJHxJgYeP9lMZ7Q2aiJ3zlR0mKqxv4d817-Ww&amp;_nc_ct=FQQlAhUKLDwVChUCAAAA&amp;oh=00_AQaiCRxes53PRn6fKVbLJm5q5_z3_KnoX_IepKJtynungg&amp;oe=6B3DC31E" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-ord5-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-QLR0IcYqXgQ7kNvwG4nGlh&amp;_nc_oc=AdpSqMY1hYJemi9aQgMRf_B6qbKds-64ZFYlPu4m4LkFqSbFUZw2vXSo2KJFCQCXq6w&amp;_nc_zt=23&amp;_nc_ht=scontent-ord5-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=gD3Ku1oQkE5s9MEdUKAJKw&amp;_nc_tpa=Q5bMBQKVdr1Uv7sP8Hvo46EbTqXU9F9IbXXEvHVuvbc9SKpQ-efaT5U51JGYaVh3XHjLJ5H6w7WN_8WkLw&amp;_nc_ct=FQQlFBUKLDwVChUCAAAA&amp;oh=00_AQZzPrC7l5shaTh70E1_708mhBqovlcttnksZX9SPcFb_Q&amp;oe=6B3DC1A5" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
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
.spotify-card:nth-child(1) { z-index: 1; }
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
  <div class="spotify-card" title="恋のDing Dong - 2024Ver. - EBiDAN (恵比寿学園男子部)">
    <img src="https://i.scdn.co/image/ab67616d0000b273a09212dd72a1ca9a5a65efd0" alt="恋のDing Dong - 2024Ver.">
    <div class="t-name">恋のDing Dong - 2024Ver.</div>
    <div class="t-artist">EBiDAN (恵比寿学園男子部)</div>
    <a class="t-open" href="https://open.spotify.com/track/4hNogollPuXnPO4nnTMInX" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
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
