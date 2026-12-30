<p><img src="showcase/portfolio.svg" width="100%" alt="Alex · Product motion and creator tools" /></p>

I build product demos in Swift and write Python tools to screen creators, check subtitles and test social layouts.

[产品动效](https://github.com/Alexaaaocc/product-demo-video) · [竖屏短片](https://github.com/Alexaaaocc/multilingual-vertical-video) · [达人筛选](https://github.com/Alexaaaocc/ai-growth-creative-skills/tree/main/skills/creator-screening-and-audit) · [社媒排版](https://github.com/Alexaaaocc/ai-growth-creative-skills/tree/main/skills/social-carousel-layout)

## Product motion in Swift

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Alexaaaocc/product-demo-video/blob/main/examples/04_smart_inspector_tune.swift"><img src="https://raw.githubusercontent.com/Alexaaaocc/product-demo-video/13f89d552fd3b503bc6370ba4de9033e4b01c56b/demos/04_smart_inspector_tune.gif" width="100%" alt="A loupe moves across a coastal sunset and updates the sampled color and HEX value." /></a>
      <br/><b>Sample a sunset</b><br/>
      A 7 × 7 pixel sample drives the live swatch and hex value.<br/><br/>
      <a href="https://github.com/Alexaaaocc/product-demo-video/blob/main/examples/04_smart_inspector_tune.swift">Pixel sampler ↗</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Alexaaaocc/product-demo-video/blob/main/examples/07_canvas_brush_edit.swift"><img src="https://raw.githubusercontent.com/Alexaaaocc/product-demo-video/13f89d552fd3b503bc6370ba4de9033e4b01c56b/demos/07_canvas_brush_edit.gif" width="100%" alt="A brush marks a plant on a desk. A wipe reveals an amber lamp in the same spot." /></a>
      <br/><b>Plant to lamp</b><br/>
      The monitor stays fixed as the plant gives way to a lamp.<br/><br/>
      <a href="https://github.com/Alexaaaocc/product-demo-video/blob/main/examples/07_canvas_brush_edit.swift">Brush mask ↗</a>
    </td>
  </tr>
</table>

All eight demos share a [Swift renderer](https://github.com/Alexaaaocc/product-demo-video/blob/main/core/DemoEngine.swift). It draws the interface, moves the camera and exports 1080p video at 60 fps. I decode the MP4 to check the finished frames.

[**Browse all 8 demos**](https://github.com/Alexaaaocc/product-demo-video) · [Render your first clip on macOS](https://github.com/Alexaaaocc/product-demo-video#render-your-first-clip)

## Four languages, 24 seconds

I gave each language its own subject and layout. Every six-second loop follows the same rhythm, moving from the subject to a detail and back.

<table>
  <tr>
    <td width="25%" align="center"><a href="https://github.com/Alexaaaocc/multilingual-vertical-video/blob/main/demos/vertical_en.gif"><img src="https://raw.githubusercontent.com/Alexaaaocc/multilingual-vertical-video/f25dee73a1c2593c0b164c577ffcdb03308a8fc4/demos/vertical_en.gif" width="100%" alt="English audio study with an animated orange waveform" /></a><br/><b>EN</b></td>
    <td width="25%" align="center"><a href="https://github.com/Alexaaaocc/multilingual-vertical-video/blob/main/demos/vertical_zhtw.gif"><img src="https://raw.githubusercontent.com/Alexaaaocc/multilingual-vertical-video/f25dee73a1c2593c0b164c577ffcdb03308a8fc4/demos/vertical_zhtw.gif" width="100%" alt="滑桿展示桌面改造前後的變化" /></a><br/><b>繁中</b></td>
    <td width="25%" align="center"><a href="https://github.com/Alexaaaocc/multilingual-vertical-video/blob/main/demos/vertical_ja.gif"><img src="https://raw.githubusercontent.com/Alexaaaocc/multilingual-vertical-video/f25dee73a1c2593c0b164c577ffcdb03308a8fc4/demos/vertical_ja.gif" width="100%" alt="レンズの断面を拡大して見る" /></a><br/><b>日本語</b></td>
    <td width="25%" align="center"><a href="https://github.com/Alexaaaocc/multilingual-vertical-video/blob/main/demos/vertical_ko.gif"><img src="https://raw.githubusercontent.com/Alexaaaocc/multilingual-vertical-video/f25dee73a1c2593c0b164c577ffcdb03308a8fc4/demos/vertical_ko.gif" width="100%" alt="향수병을 따라 움직이는 부드러운 빛" /></a><br/><b>한국어</b></td>
  </tr>
</table>

[**Build the 24-second reel**](https://github.com/Alexaaaocc/multilingual-vertical-video#render-on-macos) · [Inspect the beats](https://github.com/Alexaaaocc/multilingual-vertical-video/blob/main/examples/beats.csv) · [Check subtitle timing and reading speed](https://github.com/Alexaaaocc/multilingual-vertical-video/blob/main/scripts/lint_subtitles.py)

## Creative review in Python

**Would one viral clip convince you to hire a creator?** In this fictional shortlist, one post reached **420,000 views**. The creator’s median was **7,450 views**. I’d explore licensing that clip and hold off on commissioning a new video.

[Compare 8 creators](https://github.com/Alexaaaocc/ai-growth-creative-skills/blob/main/skills/creator-screening-and-audit/examples/creator_shortlist.csv) · [See the decision rules](https://github.com/Alexaaaocc/ai-growth-creative-skills/blob/main/skills/creator-screening-and-audit/SKILL.md) · [Review an 18-second rough cut](https://github.com/Alexaaaocc/ai-growth-creative-skills/blob/main/skills/creator-screening-and-audit/examples/script_cut_review_case.md)

**Will the copy fit on a phone?** I check five slides in English, German and Japanese at both 4:5 and 9:16. The script flags missing translations, low contrast and text that may overflow. I check the final line breaks in the artwork.

[Inspect the layout data](https://github.com/Alexaaaocc/ai-growth-creative-skills/blob/main/skills/social-carousel-layout/examples/product_launch_carousel.json) · [Run both Python tools](https://github.com/Alexaaaocc/ai-growth-creative-skills)

<sub>These studies use simulated interfaces, original demo artwork and fictional campaign data.</sub>
