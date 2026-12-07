---
layout: page
permalink: /photos/
title: photos
description: 연구실 활동 사진 (Lab photos)
nav: true
nav_order: 6
---

<style>
  .year { margin-top: 1.4rem; }
  .event { margin: 0 -1rem; padding: 1.4rem 1rem 1.6rem; border-radius: 8px; }
  .event:nth-of-type(odd) { background: rgba(127, 127, 127, 0.07); }
  .event h4 { margin: 0 0 0.9rem; font-size: 1.05rem; }
  /* 행사마다 사진 한 장 (여러 장을 미리 한 장으로 묶어서 올림) — 모든 화면에서 같은 모양 */
  .event .photo { display: block; width: 100%; max-width: 456px; height: auto; border-radius: 6px; }
</style>

{% comment %}
  ── 행사 템플릿 (최신 행사를 위에) ──────────────────────────────────
  사진 여러 장을 한 장으로 묶은 뒤 여백을 자르고 높이 600px 정도로 줄여서
  assets/img/photos/<연도>/ 에 올리고, 아래 블록을 해당 연도 아래 맨 위에 복사하세요.
  월 표기: Jan. Feb. Mar. Apr. May Jun. Jul. Aug. Sep. Oct. Nov. Dec.

  <div class="event">
    <h4>행사 이름 (Mon.)</h4>
    <img class="photo" src="{{ '/assets/img/photos/2026/FILE.webp' | relative_url }}" alt="행사 이름 사진" loading="lazy">
  </div>
  ────────────────────────────────────────────────────────────────────
{% endcomment %}

## 2026
{: .year}

<div class="event">
  <h4>ISCB-Asia (Nov.)</h4>
  <img class="photo" src="{{ '/assets/img/photos/2026/iscb-asia.webp' | relative_url }}" alt="ISCB-Asia 사진" loading="lazy">
</div>

<div class="event">
  <h4>International Symposium on Ginseng (Oct.)</h4>
  <img class="photo" src="{{ '/assets/img/photos/2026/ginseng.webp' | relative_url }}" alt="International Symposium on Ginseng 사진" loading="lazy">
</div>

<div class="event">
  <h4>ISE (Sep.)</h4>
  <img class="photo" src="{{ '/assets/img/photos/2026/ise.webp' | relative_url }}" alt="ISE 사진" loading="lazy">
</div>

{% include hero_network.liquid %}
