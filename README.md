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
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/939725848_18662452783027991_8325113885475607786_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=eZSeByVQbZcQ7kNvwGK-Eq-&amp;_nc_oc=Adr6mZmlenz5zmirDpoZ6t89wy5r0Oz7hMTI-xU5QXIGuDaFIm-0oKZ-IoGrcnbdbYk&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQLyB-t7aG6ToNboiy46KdlDRn3MNR5y82TYcMb8OOBugcdtxHwZMRq3ZSfaIZI4CJu1hFQE9DT5iQ&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVnaDgyQVgdZUbs5Qf7kektushBm55BLGVlfVQe41prQQ&amp;oe=6B206F60" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/928332965_18659847517027991_6354731744409032337_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=07nFFrePkiwQ7kNvwHb5BdR&amp;_nc_oc=Adozu9p8YXpf56C52fmAxkQbjm1Pf9GpyxAg4Ee5F15T_GekcaVFDPZqeAhPEhDs4sw&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQKCXDRDKqWzx7jiJrhwtKTvcGNe_YKZfZ-_aDjM9eyPnrd5D2dwLrOlycApDMuzJzm1f-flud3A2g&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQWnWVsx60hwnMOahNPCKidjebNQDLNM2gx2FfXftoH7pA&amp;oe=6B205325" alt="" class="t-thumb">
      <div class="t-text">蕎麦にラー油を入れて来た。<br>太麺蕎麦、美味でした。</div>
    </div>
    <div class="t-date">2026-11-25 23:08</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgKtar6iR7Y" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf2f2; border-color: #f5dede;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/930725029_18659712334027991_3881358735396705569_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=-vuRqTrU2uwQ7kNvwEy1nLS&amp;_nc_oc=AdrT7Kiwr4aNucIuGMzsm8bUyaZgONxJjap1_K5Myzg_ABkZ8FaalleFz7pMkebAyHI&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQJgN7mBLbgK2wiguCjvAhQIMAVMvhzHmZMcWVAWCP-d83u8M2Ly_aqBK-kYTBHmy9ITWIqnuTE6yw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUvFFUEgLGacuK9NtbEqCFx1TJToz0hjQ-rA5xvvJWY7Q&amp;oe=6B2070B1" alt="" class="t-thumb">
      <div class="t-text">つなぐ練習してます。<br>#reloop <br>#reloopmixtourpro</div>
    </div>
    <div class="t-date">2026-11-25 08:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgJLU0_gVaJ" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/921302594_18659180587027991_9163568910566789203_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=YwGjNPpvDe4Q7kNvwGmZIrb&amp;_nc_oc=AdqlTI84ckDVdqFuTLhCpNznE-iphbjkxmFroy_-vinNQi938DekpeOQl8ARAtLf6UA&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQIyuWGxf5cD45FVHrdGH73hCbP62TSTSoU4BuVr5UsLAnbpV1tEiWz5kBmg4i0eijyBWw2r5-d0qA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXjIAVS7jpuJ8vW47gVYJtn-BT8RyWi-6ZuXsxW0i_N_w&amp;oe=6B205FA1" alt="" class="t-thumb">
      <div class="t-text">池袋から散歩</div>
    </div>
    <div class="t-date">2026-11-23 17:16</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DgE7ktVgW3F" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/921586103_18658804939027991_6808657905146015000_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=A-LQ_-t8AXwQ7kNvwHQjp8T&amp;_nc_oc=AdqLbZEin5WCziBUH25LCGVuURa1EyEcTtBaqB6_6Mt9tvdCWeQ5Tsu_KvRf4jqbhfg&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQJt4MYW4ZD6FCdzYcerbzIkCQncXzknhw3uC5DzPXYUvwB3taRgW5CX6ozpux0A5HrcmqJ67dcZWw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQX871uIQ_K0m88CroeZHOiAhEDD5OcU4SXKFCcEKwr8wg&amp;oe=6B204D85" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/904749021_18656931739027991_433454879039659302_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=Q7qO0_lXVK0Q7kNvwGv1aS3&amp;_nc_oc=AdrWB5q9UsEou1nSoESCGgs8w2fOijeiK55YNTN8Hz9cFJ8pV_KpstHTXyVHpcYAXrg&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQIwPCLUr3wT1Q4LjPJPa7aqGTkW7hHD68YzgoQMz_7XNzTxX6k1hQLeKrJXbEtC-ym2ylRWVZKzMw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUKvyiIAXeBwsB84_3YWbqHyos_dmwhUD5do29AHveInw&amp;oe=6B205EE5" alt="" class="t-thumb">
      <div class="t-text">14日から始まってたガチャ。ダメ元で行ってみたら残り3個。どれが出てもいいやと思…</div>
    </div>
    <div class="t-date">2026-11-16 21:02</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfzT4JfAQLM" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f2f6fd; border-color: #dde8f5;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/898101417_18654497953027991_6536157268058947321_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=bBWK4aUBelkQ7kNvwGJ1BH6&amp;_nc_oc=AdqbXY-jv8EwE0P6CUEW7YA7xoYkrGarYsSpn4dcQN2gV9Ld5Q22oLWbR8aKtNMoXjc&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQJWJXI6_Vu73-jWxhxumvNmct6DrMk-haWtC9u4tQemo8T4bRRbqr3tqA8cvOuqoZ4OxcngsxXWEA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQW2xyiuixH_THN_cgG-OFsar3NccKi8sfF9_740pe5Lug&amp;oe=6B206F1D" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-11-10 00:51</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfhshWviXqk" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893633443_18653981236027991_7236061296758598069_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=104&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=2jtu9IzTitAQ7kNvwFIBgWK&amp;_nc_oc=AdoTej8NHJ5LSTmPjyrCcnbVgyCzi5OV_CVh_ZJvBiXt15UuhbgPXoU0NbCscww7hMM&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQIxfg8ErrXhSIBDu_OpQ4l8iLMCWDZGPzgp0wanqz7YRM-0eTgu4q2t3SgTVMiN8WPqHaXveRN-zA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUcRRzmOwE6nirvBNGGqTDJYLuEeb-szTuaj60XG9t2UA&amp;oe=6B20519E" alt="" class="t-thumb">
      <div class="t-text">杉並麺博で荻窪の手もみラーメン十八番とラーメン久保田のコラボラーメン頂いてきまし…</div>
    </div>
    <div class="t-date">2026-11-08 13:49</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dfd78ErAeU3" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/893731854_18653757709027991_7505637550548605648_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=101&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=zaznUA_sBPcQ7kNvwHm6Frs&amp;_nc_oc=Adq5K1_WXvr5baz2r0WAf5tOEeoHpRFu9z3X-jcumdWIYH2HXd1WBk6u6UrdavXPcA8&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQLhm4Quz4F8Kd358mygyaqX_FIgpUpgJg1xxb3rWD6mMEd8xrWdb4GPzG9lllKWmiDTJHon1F6IJA&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVg9vGd7CkB2u7J08_ZLZvG6pQDBNA-mMPDGhCpM0IP3w&amp;oe=6B205025" alt="" class="t-thumb">
      <div class="t-text">「彼女じゃないですデートじゃないです」のフレーズが面白くて、最近よく動画を観てし…</div>
    </div>
    <div class="t-date">2026-11-07 23:05</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfcWxybCa6a" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf5ef; border-color: #f5e0cf;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/867635185_18651044143027991_4608932839270804387_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=103&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=wplTcI-uqssQ7kNvwEURU6s&amp;_nc_oc=Adq1zpkGJgK-K3J1lk6BsaApv91d1KBmNaxowAa49FIKuc4wInGB-qrnl973zTlaAhg&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQKeQ1qTCrbg3p_Bo1YFkr3i5WGSTc6TzSbaHWpS4SL3XyhiPUBIPovleEo1vJD9evWM1yc1qYB-5g&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXEvUvUlFb1nG0KN7xGiKOigkurCWP_jQrJswtS2RPzDQ&amp;oe=6B205199" alt="" class="t-thumb">
      <div class="t-text">吉祥寺のドムドムバーガー、やっと来られた。<br>開店したばかりなのでまあまあ混んでた…</div>
    </div>
    <div class="t-date">2026-10-31 19:27</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DfJ8My7iRe-" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f3fbf3; border-color: #ddefdd;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/866048677_18649167214027991_4009439321067173636_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=106&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=KnKL1syKvn8Q7kNvwEDxZPI&amp;_nc_oc=AdpgsElT0zn1guBDfjSNKX14xycEWmiU4AmpIEl8lMnGHVrtBY4IcvL2XuB1837CLbE&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQI5H3U7KY_vt8HCyAk5n05UtdfltorcMD1od1BOhF2F0za2OHO39YmSSzb80F5PUIE-JUfdYvEJng&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXttKfxFvIQ8WDYhUrspJnWxmpHklGuk8zsOzjUuOk6RA&amp;oe=6B204EAE" alt="" class="t-thumb">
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
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/859770126_18647590798027991_1999259896194795594_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=100&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=E8HpFUmSf44Q7kNvwE2g3MY&amp;_nc_oc=AdpH51xXDHjs4RMtqEJDZOhj7UPaNNnZYgcUkzusZKbQh1HqNdewEc0pesyOlZxIMdo&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQJIw4BTUoIY4i06p4JdWaEGK_QoScSNUiD0sHy_fwcfmKJnIG7U44rJqrByf6UsXtVKMj9gDGQ1rw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXZpYNxpetDNE7h4RORLN0t-2I-diGTg6uXSIPOYBhkXg&amp;oe=6B20521E" alt="" class="t-thumb">
      <div class="t-text">幻影（ビジョン）とクリスタルを巡る冒険に旅立ちます。<br>#ファイナルファンタジーレ…</div>
    </div>
    <div class="t-date">2026-10-22 20:24</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/Dey3o6VgY_A" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #f0fbfa; border-color: #d7efec;">
    <div class="t-content">
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/851718625_18646155523027991_6014022125073095588_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=pcaeWHoFgvQQ7kNvwHyYDhM&amp;_nc_oc=AdpQTRlp5cGtOmX390wXDBL82AFpM4Cyc_X-_zFBBOH0GJWayIl5JPX1GmTzv3qmGsU&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQLmVxn7eSU1xbSHVtako7p8S1RtBG2IbvQclzKwb9ypZAZagaFFTr_mukjh03RVYIXY23Ki3lIcuw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUOIVQPvcRmVd9-ZXWJe8AiovHcEh7b723L3fCTN42lag&amp;oe=6B2062F5" alt="" class="t-thumb">
      <div class="t-text">ここ最近、トイカメラに写っていたモノたち<br>#トイカメラ<br>#スリコトイカメラ <br>#…</div>
    </div>
    <div class="t-date">2026-10-18 19:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DeohGsYFYtf" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdf1f6; border-color: #f5d9e6;">
    <div class="t-content">
    <img src="https://scontent-iad3-2.cdninstagram.com/v/t51.82787-15/851459123_18645378745027991_6053858774232142271_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=102&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiQ0FST1VTRUxfSVRFTS5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=fIU9v8Q8Z20Q7kNvwEn_Bx0&amp;_nc_oc=Adq7HWlBf3lFK7O9xeVKiLIFakWNupVtwnjTes2aQzs7u4HIeuF2kifwzHLjhdsxSIo&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-2.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQIVk2KDZ_zTRD2vg3BMUnFhfhgXC68mFhsFRAWJkBLMwYhekjUTpCfAw0IUZMeinEgtoiEn8eY8tw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQXjziLmU0ZEuFnIZTUn3Mg0e-6xsVKcDUPMxjB_iCCCDA&amp;oe=6B204E76" alt="" class="t-thumb">
      <div class="t-text">初めての #南町田グランベリーパーク 。<br>楽しいところですね！<br>そして、やはりサ…</div>
    </div>
    <div class="t-date">2026-10-16 22:55</div>
    <a class="t-open" href="https://www.threads.com/@ogata2104/post/DejsFkylRBW" target="_blank" rel="noopener noreferrer">Threadsで表示 &#9654;</a>
  </div>
  <div class="threads-card" style="background-color: #fdfaf0; border-color: #f5ecd0;">
    <div class="t-content">
    <img src="https://scontent-iad6-1.cdninstagram.com/v/t51.82787-15/844890011_18645131539027991_5892416747751645589_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=107&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=qXb8ewt121YQ7kNvwGMe612&amp;_nc_oc=Adr2b9X0mwM6z-tJK7RoKvsXP_LU2qXJHTPnSUHXfmw3x3pUZknt6hB_V6rpxRrAivg&amp;_nc_zt=23&amp;_nc_ht=scontent-iad6-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQIxHcLhNIOFsIpce_ixaQ4tnMcwYZBPrAHiaSQv5VcTDNCgnib1aOtTgNi-rj-Vi3O5IXCyS405qw&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQUM8hDSzDY3Scv9MxSR75DHs3QDidaAaFu6Z1Ck7arjkw&amp;oe=6B205EA6" alt="" class="t-thumb">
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
    <img src="https://scontent-iad3-1.cdninstagram.com/v/t51.82787-15/837632219_18640785406027991_3004173811934432104_n.jpg?stp=dst-jpg_e35_tt6&amp;_nc_cat=105&amp;_nc_map=urlgen_bucketless&amp;ccb=7-5&amp;_nc_sid=18de74&amp;efg=eyJlZmdfdGFnIjoiRkVFRC5iZXN0X2ltYWdlX3VybGdlbi5DMyJ9&amp;_nc_ohc=23W7r03q3mAQ7kNvwEKctlv&amp;_nc_oc=AdrSlVdwwC0rj_YfuE1aC63VCHSez8oWwfNOatfqQ-m3HlmWOWNzJUXbBEAporaZAoo&amp;_nc_zt=23&amp;_nc_ht=scontent-iad3-1.cdninstagram.com&amp;edm=AIMHve8EAAAA&amp;_nc_gid=vCrdqj67EFRJGBUQ9qIY0g&amp;_nc_tpa=Q5bMBQL-GRhFhubPwB5GaQT_UmEtQPLDcGKNF68IoDkZsa4brezHE9zRTadfSQxHVGetp4DqeLRPNYfiag&amp;_nc_ct=FQQ1Ciw8FQoVAgAAAA&amp;oh=00_AQVPpeMleuVz0bIzdqephbC8Op-CH45zGQgE0eVeC-JoDQ&amp;oe=6B2051C1" alt="" class="t-thumb">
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
.spotify-card:nth-child(1) { z-index: 18; }
.spotify-card:nth-child(2) { z-index: 17; }
.spotify-card:nth-child(3) { z-index: 16; }
.spotify-card:nth-child(4) { z-index: 15; }
.spotify-card:nth-child(5) { z-index: 14; }
.spotify-card:nth-child(6) { z-index: 13; }
.spotify-card:nth-child(7) { z-index: 12; }
.spotify-card:nth-child(8) { z-index: 11; }
.spotify-card:nth-child(9) { z-index: 10; }
.spotify-card:nth-child(10) { z-index: 9; }
.spotify-card:nth-child(11) { z-index: 8; }
.spotify-card:nth-child(12) { z-index: 7; }
.spotify-card:nth-child(13) { z-index: 6; }
.spotify-card:nth-child(14) { z-index: 5; }
.spotify-card:nth-child(15) { z-index: 4; }
.spotify-card:nth-child(16) { z-index: 3; }
.spotify-card:nth-child(17) { z-index: 2; }
.spotify-card:nth-child(18) { z-index: 1; }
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
  <div class="spotify-card" title="Never Gonna Give You Up - 2022 Remaster - Rick Astley">
    <img src="https://i.scdn.co/image/ab67616d0000b2733a67639779ccabd632e1a80e" alt="Never Gonna Give You Up - 2022 Remaster">
    <div class="t-name">Never Gonna Give You Up - 2022 Remaster</div>
    <div class="t-artist">Rick Astley</div>
    <a class="t-open" href="https://open.spotify.com/track/0yNttAVwMr39qyODHNIkrY" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Gee - Girls&#x27; Generation">
    <img src="https://i.scdn.co/image/ab67616d0000b2739b57e9b31c831fb2137c38e2" alt="Gee">
    <div class="t-name">Gee</div>
    <div class="t-artist">Girls&#x27; Generation</div>
    <a class="t-open" href="https://open.spotify.com/track/0t7kjpVLgOYITrSfFCoBEA" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Dancing Queen - ABBA">
    <img src="https://i.scdn.co/image/ab67616d0000b27370f7a1b35d5165c85b95a0e0" alt="Dancing Queen">
    <div class="t-name">Dancing Queen</div>
    <div class="t-artist">ABBA</div>
    <a class="t-open" href="https://open.spotify.com/track/0GjEhVFGZW8afUYGChu3Rr" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Dream Weaver - Gary Wright">
    <img src="https://i.scdn.co/image/ab67616d0000b2730c51c850e900c074c093fce6" alt="Dream Weaver">
    <div class="t-name">Dream Weaver</div>
    <div class="t-artist">Gary Wright</div>
    <a class="t-open" href="https://open.spotify.com/track/74DrA5fFoGSy4xgkZarZtP" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Canned Heat - Jamiroquai">
    <img src="https://i.scdn.co/image/ab67616d0000b2734ccb64f022a53d3e8ec84a20" alt="Canned Heat">
    <div class="t-name">Canned Heat</div>
    <div class="t-artist">Jamiroquai</div>
    <a class="t-open" href="https://open.spotify.com/track/47oS7xB31QQUyPCgHpM3VZ" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Tokyo Disneyland Electrical Parade Dreamlights - 2015 Renewal Version - Tokyo Disneyland">
    <img src="https://i.scdn.co/image/ab67616d0000b27389bd1a76f23a4756fac48c3b" alt="Tokyo Disneyland Electrical Parade Dreamlights - 2015 Renewal Version">
    <div class="t-name">Tokyo Disneyland Electrical Parade Dreamlights - 2015 Renewal Version</div>
    <div class="t-artist">Tokyo Disneyland</div>
    <a class="t-open" href="https://open.spotify.com/track/6321fE3kPrRZ79xbAekqOS" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
  <div class="spotify-card" title="Good Time - Owl City">
    <img src="https://i.scdn.co/image/ab67616d0000b27386a7e6f6153a762fc5c266c4" alt="Good Time">
    <div class="t-name">Good Time</div>
    <div class="t-artist">Owl City</div>
    <a class="t-open" href="https://open.spotify.com/track/3Rotklcucm7BRIf5pKEVkd" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
  </div>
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
  <div class="spotify-card" title="スパークル - movie ver. - RADWIMPS">
    <img src="https://i.scdn.co/image/ab67616d0000b273a0abdc8306966fee2e9076b2" alt="スパークル - movie ver.">
    <div class="t-name">スパークル - movie ver.</div>
    <div class="t-artist">RADWIMPS</div>
    <a class="t-open" href="https://open.spotify.com/track/1TFv0KXyFvC7eCP2ury0KV" target="_blank" rel="noopener noreferrer">Spotifyで再生 &#9654;</a>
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
