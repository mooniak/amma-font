## FontSpector report

fontspector version: 1.9.1






## Check results




<details><summary>[3] fonts/ttf</summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> Verify that specific names and specific combined names are unique within the family. (opentype/family/unique_names)</summary>
    <div>








- 🔥 **FAIL** Missing or non-array config key 'unique_name_ids' for opentype/family/unique_names. [code: invalid-config]
  
  

</div>
</details>





<details>
    <summary>🔥 <b>FAIL</b> Checking OS/2 usWinAscent & usWinDescent (family/win_ascent_and_descent)</summary>
    <div>








- 🔥 **FAIL** OS/2.usWinAscent value should be equal or greater than 1065, but got 860 instead. The highest point is in glyph 'uni0D92'. [code: ascent]
  
  


- 🔥 **FAIL** OS/2.usWinDescent value should be equal or greater than 503, but got 348 instead. The lowest point is in glyph 'rrUutaml'. [code: descent]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure Fonts have 'ital' STAT axis. (opentype/STAT/ital_axis)</summary>
    <div>








- ⚠️ **WARN** Static font is missing the 'STAT' table. [code: no-stat-table]
  
  

</div>
</details>


</div>
</details>


<details><summary>[14] fonts/ttf/AmmaCANARY-Regular.ttf</summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> OS/2.fsSelection bit 7 (USE_TYPO_METRICS) is set in all fonts. (googlefonts/use_typo_metrics)</summary>
    <div>








- 🔥 **FAIL** OS/2.fsSelection bit 7 (USE_TYPO_METRICS) was NOT set. [code: missing-os2-fsselection-bit7]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check that OS/2 fsSelection WWS bit is set correctly. (opentype/fsselection_wws)</summary>
    <div>








- ⚠️ **WARN** OS/2 fsSelection WWS bit is not set, and the font does not have name IDs 21/22 (WWS Family/Subfamily). If the font's naming is WWS-conformant, the WWS bit should be set. [code: no-wws-without-wws-names]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check if each glyph has the recommended amount of contours. (contour_count)</summary>
    <div>








- ⚠️ **WARN** This check inspects the glyph outlines and detects the total number of contours in each of them. The expected values are
     inferred from the typical amounts of contours observed in a
     large collection of reference font families. The divergences
     listed below may simply indicate a significantly different
     design on some of your glyphs. On the other hand, some of these
     may flag actual bugs in the font such as glyphs mapped to an
     incorrect codepoint. Please consider reviewing the design and
     codepoint assignment of these to make sure they are correct.


    The following glyphs do not have the recommended number of contours:
* uni0D95 (U+0D95): found 2, expected one of: [3, 4]
* uni0DA1 (U+0DA1): found 1, expected one of: [3, 4, 5]
* uni0DA3 (U+0DA3): found 2, expected one of: [3, 4]
* uni0DA4 (U+0DA4): found 2, expected one of: [3, 4, 6]
* uni0DA5 (U+0DA5): found 1, expected one of: [2, 3, 5]
* uni0DA7 (U+0DA7): found 2, expected one of: [1, 3]
* uni0DAA (U+0DAA): found 1, expected one of: [2, 3, 4]
* uni0DB5 (U+0DB5): found 1, expected one of: [2, 3]
* uni0DB7 (U+0DB7): found 2, expected one of: [1, 3, 4]
* uni0DBD (U+0DBD): found 2, expected one of: [1, 4]
* uni0DC0 (U+0DC0): found 4, expected one of: [1, 2, 3]
* uni0DC4 (U+0DC4): found 2, expected one of: [1, 3, 4]
* uni0B92 (U+0B92): found 1, expected one of: [2, 3]
* uni0B93 (U+0B93): found 1, expected one of: [2, 3]
* uni0B94 (U+0B94): found 3, expected one of: [4, 5]
* uni0B99 (U+0B99): found 2, expected one of: [1, 4, 5]
* uni0B9A (U+0B9A): found 1, expected one of: [2, 3, 4]
* uni0B9F (U+0B9F): found 2, expected one of: [1]
* uni0BA8 (U+0BA8): found 2, expected one of: [1, 4, 5]
* uni0BB0 (U+0BB0): found 2, expected one of: [1, 3]
* uni0BB4 (U+0BB4): found 3, expected one of: [2]
* uni0BF6 (U+0BF6): found 3, expected one of: [2, 4]
* uni0BF7 (U+0BF7): found 5, expected one of: [3, 4] [code: contour-count]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Does GPOS table have kerning information? (gpos_kerning_info)</summary>
    <div>








- ⚠️ **WARN** GPOS table lacks kerning information. [code: lacks-kern-info]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure indic fonts have the Indian Rupee Sign glyph. (rupee)</summary>
    <div>








- ⚠️ **WARN** Font appears to be an Indic font but is missing the Indian Rupee Sign glyph. Please add a glyph for Indian Rupee Sign (₹) at codepoint U+20B9. (Overriden: Sinhala fonts: U+20B9 is optional (Sri Lanka writes රු / Rs)) [code: missing-rupee]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Does the font contain a soft hyphen? (soft_hyphen)</summary>
    <div>








- ⚠️ **WARN** This font has a 'Soft Hyphen' character. [code: softhyphen]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check font contains no unreachable glyphs (unreachable_glyphs)</summary>
    <div>








- ⚠️ **WARN** The following glyphs could not be reached by codepoint or substitution rules:

* nnddasinh.touch
* tThIsinh
* dVIsinh
* dDhIsinh
* dVIisinh
* dDhIisinh
* tVUsinh
* nDhUsinh
* dVUsinh
* tVUusinh
* nDhUusinh
* dVUusinh
* iisigntaml.ss01
* iisigntaml.alt3
* iisigntaml.alt2
* isigntaml.ss01
* isigntaml.alt2
* isigntaml.alt8
* isigntaml.alt1
* aisigntaml.alt
* nnAataml.traditional
* nnnAataml.traditional
* rrAataml.traditional
* isigntaml.alt3
* isigntaml.alt4
* isigntaml.alt5
* isigntaml.alt6
* isigntaml.alt7
* iisigntaml.alt1
* mooniak [code: unreachable-glyphs]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure font has overlaps bit set correctly. (overlaps_bit)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have overlaps but the overlaps bit is not set:
* gsinh
* uni0DDA (U+0DDA)
* nnsinh
* uni0BCA (U+0BCA)
* shsinh
* cUsinh
* rsinh
* ddUsinh
* uni0DDD (U+0DDD)
* uni0BCC (U+0BCC)
* daa._csinh [code: no-overlaps-bit]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure fonts have ScriptLangTags declared on the 'meta' table. (googlefonts/meta/script_lang_tags)</summary>
    <div>








- ⚠️ **WARN** This font file does not have a 'meta' table. [code: lacks-meta-table]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Do any segments have colinear vectors? (outline_colinear_vectors)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have colinear vectors:

* uni0DA4 (U+0DA4): from (1326.0, 112.0) to (1289.0, 112.0) is colinear with segment from (1289.0, 112.0) to (1206.0, 113.0)
* uni0DA5 (U+0DA5): from (1229.0, 303.0) to (1192.0, 303.0) is colinear with segment from (1192.0, 303.0) to (1109.0, 304.0)
* uni0DAD (U+0DAD): from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* uni0DAD (U+0DAD): from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* uni0DAE (U+0DAE): from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* uni0DAE (U+0DAE): from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* uni0DAF (U+0DAF): from (507.0, 303.0) to (470.0, 303.0) is colinear with segment from (470.0, 303.0) to (387.0, 304.0)
* uni0DB0 (U+0DB0): from (507.0, 303.0) to (470.0, 303.0) is colinear with segment from (470.0, 303.0) to (387.0, 304.0)
* uni0DB1 (U+0DB1): from (599.0, 315.0) to (599.0, 312.0) is colinear with segment from (599.0, 312.0) to (599.0, 239.0)
* uni0DB3 (U+0DB3): from (671.0, 303.0) to (634.0, 303.0) is colinear with segment from (634.0, 303.0) to (551.0, 304.0)
* uni0DB8 (U+0DB8): from (155.0, 209.0) to (384.0, 206.0) is colinear with segment from (384.0, 206.0) to (397.0, 206.0)
* ksinh: from (640.0, 462.0) to (640.0, 458.0) is colinear with segment from (640.0, 458.0) to (640.0, 433.0)
* khsinh: from (568.0, 266.0) to (568.0, 264.0) is colinear with segment from (568.0, 264.0) to (568.0, 261.0)
* ngsinh: from (557.0, 254.0) to (557.0, 252.0) is colinear with segment from (557.0, 252.0) to (557.0, 250.0)
* nysinh: from (1326.0, 112.0) to (1289.0, 112.0) is colinear with segment from (1289.0, 112.0) to (1206.0, 113.0)
* jnysinh: from (1229.0, 303.0) to (1192.0, 303.0) is colinear with segment from (1192.0, 303.0) to (1109.0, 304.0)
* ttsinh: from (544.0, 265.0) to (544.0, 264.0) is colinear with segment from (544.0, 264.0) to (544.0, 261.0)
* ddsinh: from (549.0, 260.0) to (549.0, 265.0) is colinear with segment from (549.0, 265.0) to (549.0, 266.0)
* nnddsinh: from (634.0, 260.0) to (634.0, 265.0) is colinear with segment from (634.0, 265.0) to (634.0, 266.0)
* tsinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* tsinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* dsinh: from (507.0, 303.0) to (470.0, 303.0) is colinear with segment from (470.0, 303.0) to (387.0, 304.0)
* msinh: from (155.0, 209.0) to (384.0, 206.0) is colinear with segment from (384.0, 206.0) to (397.0, 206.0)
* khIsinh: from (569.0, 270.0) to (569.0, 269.0) is colinear with segment from (569.0, 269.0) to (569.0, 268.0)
* nyIsinh: from (1326.0, 112.0) to (1289.0, 112.0) is colinear with segment from (1289.0, 112.0) to (1206.0, 113.0)
* jnyIsinh: from (1229.0, 303.0) to (1192.0, 303.0) is colinear with segment from (1192.0, 303.0) to (1109.0, 304.0)
* ttIsinh: from (544.0, 270.0) to (544.0, 269.0) is colinear with segment from (544.0, 269.0) to (544.0, 268.0)
* tIsinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* tIsinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* thIsinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* thIsinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* dIsinh: from (507.0, 303.0) to (470.0, 303.0) is colinear with segment from (470.0, 303.0) to (387.0, 304.0)
* bIsinh: from (562.0, 271.0) to (562.0, 269.0) is colinear with segment from (562.0, 269.0) to (562.0, 268.0)
* mIsinh: from (570.0, 271.0) to (570.0, 270.0) is colinear with segment from (570.0, 270.0) to (570.0, 268.0)
* shIsinh: from (411.0, 421.0) to (411.0, 421.0) is colinear with segment from (411.0, 421.0) to (419.0, 421.0)
* hIsinh: from (388.0, 402.0) to (388.0, 402.0) is colinear with segment from (388.0, 402.0) to (388.0, 402.0)
* khIisinh: from (569.0, 270.0) to (569.0, 269.0) is colinear with segment from (569.0, 269.0) to (569.0, 268.0)
* jIisinh: from (355.0, 475.0) to (355.0, 489.0) is colinear with segment from (355.0, 489.0) to (355.0, 493.0)
* nyIisinh: from (1326.0, 112.0) to (1289.0, 112.0) is colinear with segment from (1289.0, 112.0) to (1206.0, 113.0)
* jnyIisinh: from (1229.0, 303.0) to (1192.0, 303.0) is colinear with segment from (1192.0, 303.0) to (1109.0, 304.0)
* ttIisinh: from (544.0, 270.0) to (544.0, 269.0) is colinear with segment from (544.0, 269.0) to (544.0, 268.0)
* tIisinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* tIisinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* dIisinh: from (507.0, 303.0) to (470.0, 303.0) is colinear with segment from (470.0, 303.0) to (387.0, 304.0)
* bIisinh: from (562.0, 271.0) to (562.0, 269.0) is colinear with segment from (562.0, 269.0) to (562.0, 268.0)
* mIisinh: from (570.0, 271.0) to (570.0, 270.0) is colinear with segment from (570.0, 270.0) to (570.0, 267.0)
* hIisinh: from (388.0, 402.0) to (388.0, 402.0) is colinear with segment from (388.0, 402.0) to (388.0, 402.0)
* tUsinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* tUsinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* thUsinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* thUsinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* pUsinh: from (874.0, 152.0) to (874.0, 149.0) is colinear with segment from (874.0, 149.0) to (874.0, -229.0)
* bhUsinh: from (6.0, 296.0) to (207.0, 296.0) is colinear with segment from (207.0, 296.0) to (207.0, 296.0)
* mUsinh: from (155.0, 209.0) to (384.0, 206.0) is colinear with segment from (384.0, 206.0) to (397.0, 206.0)
* tUusinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* tUusinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* thUusinh: from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* thUusinh: from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* mUusinh: from (155.0, 209.0) to (384.0, 206.0) is colinear with segment from (384.0, 206.0) to (397.0, 206.0)
* dvocalicr._csinh: from (507.0, 303.0) to (470.0, 303.0) is colinear with segment from (470.0, 303.0) to (451.0, 303.0)
* dvocalicrr._csinh: from (507.0, 303.0) to (470.0, 303.0) is colinear with segment from (470.0, 303.0) to (451.0, 303.0)
* uni0B9E (U+0B9E): from (484.0, 560.0) to (484.0, 560.0) is colinear with segment from (484.0, 560.0) to (814.0, 560.0)
* uni0B9E (U+0B9E): from (702.0, 214.0) to (702.0, 213.0) is colinear with segment from (702.0, 213.0) to (702.0, 1.0)
* uni0BA4 (U+0BA4): from (555.0, 143.0) to (555.0, 182.0) is colinear with segment from (555.0, 182.0) to (556.0, 276.0)
* uni0BA4 (U+0BA4): from (555.0, 182.0) to (556.0, 276.0) is colinear with segment from (556.0, 276.0) to (556.0, 328.0)
* uni0BA8 (U+0BA8): from (599.0, 315.0) to (599.0, 312.0) is colinear with segment from (599.0, 312.0) to (599.0, 239.0)
* uni0BA9 (U+0BA9): from (345.0, 572.0) to (364.0, 572.0) is colinear with segment from (364.0, 572.0) to (364.0, 572.0)
* uni0BAE (U+0BAE): from (155.0, 209.0) to (384.0, 206.0) is colinear with segment from (384.0, 206.0) to (397.0, 206.0)
* uni0BF4 (U+0BF4): from (180.0, 209.0) to (409.0, 206.0) is colinear with segment from (409.0, 206.0) to (422.0, 206.0)
* mUtaml: from (385.0, 209.0) to (614.0, 206.0) is colinear with segment from (614.0, 206.0) to (627.0, 206.0)
* mUutaml: from (405.0, 209.0) to (634.0, 206.0) is colinear with segment from (634.0, 206.0) to (647.0, 206.0)
* rrUtaml: from (416.0, 434.0) to (416.0, 432.0) is colinear with segment from (416.0, 432.0) to (414.0, -12.0)
* rrUutaml: from (920.0, 595.0) to (1023.0, 595.0) is colinear with segment from (1023.0, 595.0) to (1023.0, 595.0)
* rrUutaml: from (1023.0, 595.0) to (1023.0, 595.0) is colinear with segment from (1023.0, 595.0) to (1378.0, 595.0)
* rrUutaml: from (485.0, 405.0) to (485.0, 404.0) is colinear with segment from (485.0, 404.0) to (483.0, -84.0)
* zhUtaml: from (375.0, 209.0) to (604.0, 206.0) is colinear with segment from (604.0, 206.0) to (617.0, 206.0)
* zhUutaml: from (415.0, 209.0) to (644.0, 206.0) is colinear with segment from (644.0, 206.0) to (657.0, 206.0) [code: found-colinear-vectors]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check the direction of the outermost contour in each glyph (outline_direction)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have a counter-clockwise outer contour:

* uni0BB4 (U+0BB4) has a path with no bounds (probably a single point) [code: ccw-outer-contour]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Do outlines contain any jaggy segments? (outline_jaggy_segments)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have jaggy segments:

* ksinh: Line(Line { p0: (564.0, 622.0), p1: (564.0, 533.0) })/Quad(QuadBez { p0: (564.0, 533.0), p1: (568.0, 554.0), p2: (572.5, 573.5) }) = 10.784297867562561 degrees
* nngsinh: Quad(QuadBez { p0: (687.0, 529.0), p1: (687.0, 520.0), p2: (685.0, 512.0) })/Quad(QuadBez { p0: (685.0, 512.0), p1: (715.0, 568.0), p2: (765.0, 601.5) }) = 14.14234664203267 degrees
* csinh: Quad(QuadBez { p0: (121.0, 260.0), p1: (135.0, 267.0), p2: (154.0, 271.0) })/Line(Line { p0: (154.0, 271.0), p1: (145.0, 271.0) }) = 11.888658039627998 degrees
* llsinh: Quad(QuadBez { p0: (524.0, 584.0), p1: (519.0, 588.0), p2: (513.0, 593.0) })/Quad(QuadBez { p0: (513.0, 593.0), p1: (518.0, 588.0), p2: (523.0, 583.0) }) = 5.1944289077348 degrees
* kIsinh: Line(Line { p0: (641.0, 475.0), p1: (641.0, 478.0) })/Quad(QuadBez { p0: (641.0, 478.0), p1: (640.0, 467.0), p2: (640.0, 463.0) }) = 5.1944289077348 degrees
* kIsinh: Quad(QuadBez { p0: (641.0, 478.0), p1: (640.0, 467.0), p2: (640.0, 463.0) })/Quad(QuadBez { p0: (640.0, 463.0), p1: (641.0, 469.0), p2: (641.0, 475.0) }) = 9.462322208025613 degrees
* ghIsinh: Quad(QuadBez { p0: (484.0, 331.0), p1: (488.0, 398.0), p2: (507.0, 455.0) })/Quad(QuadBez { p0: (507.0, 455.0), p1: (490.0, 426.0), p2: (455.5, 411.5) }) = 11.944177188446329 degrees
* cIsinh: Quad(QuadBez { p0: (121.0, 260.0), p1: (135.0, 267.0), p2: (154.0, 271.0) })/Line(Line { p0: (154.0, 271.0), p1: (145.0, 271.0) }) = 11.888658039627998 degrees
* chIsinh: Quad(QuadBez { p0: (365.0, 449.0), p1: (366.0, 447.0), p2: (368.0, 442.0) })/Quad(QuadBez { p0: (368.0, 442.0), p1: (367.0, 445.0), p2: (365.0, 449.0) }) = 3.36646066342994 degrees
* chIsinh: Quad(QuadBez { p0: (368.0, 442.0), p1: (367.0, 445.0), p2: (365.0, 449.0) })/Quad(QuadBez { p0: (365.0, 449.0), p1: (366.0, 447.0), p2: (368.0, 442.0) }) = 0.0000012074182697257333 degrees
* rIsinh: Quad(QuadBez { p0: (369.0, 491.5), p1: (355.0, 483.0), p2: (344.0, 478.0) })/Quad(QuadBez { p0: (344.0, 478.0), p1: (352.0, 483.0), p2: (360.5, 496.0) }) = 7.5614284276669235 degrees
* cIisinh: Quad(QuadBez { p0: (121.0, 260.0), p1: (135.0, 267.0), p2: (154.0, 271.0) })/Line(Line { p0: (154.0, 271.0), p1: (145.0, 271.0) }) = 11.888658039627998 degrees
* chIisinh: Quad(QuadBez { p0: (365.0, 449.0), p1: (366.0, 447.0), p2: (368.0, 442.0) })/Quad(QuadBez { p0: (368.0, 442.0), p1: (367.0, 445.0), p2: (365.0, 449.0) }) = 3.36646066342994 degrees
* chIisinh: Quad(QuadBez { p0: (368.0, 442.0), p1: (367.0, 445.0), p2: (365.0, 449.0) })/Quad(QuadBez { p0: (365.0, 449.0), p1: (366.0, 447.0), p2: (368.0, 442.0) }) = 0.0000012074182697257333 degrees
* jnyIisinh: Quad(QuadBez { p0: (484.0, 447.0), p1: (519.0, 428.0), p2: (562.0, 428.0) })/Line(Line { p0: (562.0, 428.0), p1: (490.0, 422.0) }) = 4.763641690726143 degrees
* tthIisinh: Quad(QuadBez { p0: (593.5, 529.5), p1: (574.0, 594.0), p2: (542.0, 624.0) })/Quad(QuadBez { p0: (542.0, 624.0), p1: (566.0, 598.0), p2: (566.0, 562.0) }) = 4.138220308633158 degrees
* rIisinh: Quad(QuadBez { p0: (186.0, 417.5), p1: (197.0, 419.0), p2: (207.0, 422.0) })/Quad(QuadBez { p0: (207.0, 422.0), p1: (205.0, 421.0), p2: (203.0, 420.0) }) = 9.86580694308444 degrees
* rIisinh: Quad(QuadBez { p0: (207.0, 422.0), p1: (205.0, 421.0), p2: (203.0, 420.0) })/Quad(QuadBez { p0: (203.0, 420.0), p1: (220.0, 426.0), p2: (239.5, 433.0) }) = 7.125016348901859 degrees
* lIisinh: Quad(QuadBez { p0: (290.0, 416.0), p1: (305.0, 417.0), p2: (312.0, 418.0) })/Line(Line { p0: (312.0, 418.0), p1: (229.0, 395.0) }) = 7.358399088753723 degrees
* llIisinh: Line(Line { p0: (272.0, 415.0), p1: (292.0, 418.0) })/Line(Line { p0: (292.0, 418.0), p1: (234.0, 395.0) }) = 13.100121226569806 degrees
* jnyUsinh: Quad(QuadBez { p0: (287.0, 423.0), p1: (305.0, 423.0), p2: (316.0, 422.0) })/Line(Line { p0: (316.0, 422.0), p1: (315.0, 422.0) }) = 5.1944289077348 degrees
* ndUsinh: Quad(QuadBez { p0: (300.5, 425.5), p1: (322.0, 425.0), p2: (346.0, 420.0) })/Line(Line { p0: (346.0, 420.0), p1: (345.0, 420.0) }) = 11.768288932020628 degrees
* ndUsinh: Line(Line { p0: (346.0, 420.0), p1: (345.0, 420.0) })/Quad(QuadBez { p0: (345.0, 420.0), p1: (390.0, 411.0), p2: (415.5, 378.5) }) = 11.309932474020195 degrees
* vUsinh: Quad(QuadBez { p0: (301.0, -123.0), p1: (263.0, -123.0), p2: (231.0, -102.0) })/Quad(QuadBez { p0: (231.0, -102.0), p1: (233.0, -104.0), p2: (234.0, -107.0) }) = 11.725112015165095 degrees
* jnyUusinh: Quad(QuadBez { p0: (287.0, 423.0), p1: (305.0, 423.0), p2: (316.0, 422.0) })/Line(Line { p0: (316.0, 422.0), p1: (315.0, 422.0) }) = 5.1944289077348 degrees
* thUusinh: Quad(QuadBez { p0: (351.0, -151.5), p1: (326.0, -162.0), p2: (301.0, -176.0) })/Quad(QuadBez { p0: (301.0, -176.0), p1: (356.0, -155.0), p2: (415.0, -142.0) }) = 8.351060837708099 degrees
* ndUusinh: Quad(QuadBez { p0: (300.5, 425.5), p1: (322.0, 425.0), p2: (346.0, 420.0) })/Line(Line { p0: (346.0, 420.0), p1: (345.0, 420.0) }) = 11.768288932020628 degrees
* ndUusinh: Line(Line { p0: (346.0, 420.0), p1: (345.0, 420.0) })/Quad(QuadBez { p0: (345.0, 420.0), p1: (390.0, 411.0), p2: (415.5, 378.5) }) = 11.309932474020195 degrees
* daa._csinh: Quad(QuadBez { p0: (375.5, 49.0), p1: (364.0, 38.0), p2: (353.0, 32.0) })/Quad(QuadBez { p0: (353.0, 32.0), p1: (355.0, 33.0), p2: (354.5, 33.0) }) = 2.0454084888871935 degrees
* jnyaa._csinh: Quad(QuadBez { p0: (287.0, 423.0), p1: (305.0, 423.0), p2: (316.0, 422.0) })/Line(Line { p0: (316.0, 422.0), p1: (315.0, 422.0) }) = 5.1944289077348 degrees
* jnyaa._csinh: Quad(QuadBez { p0: (756.5, 49.0), p1: (744.0, 38.0), p2: (733.0, 32.0) })/Quad(QuadBez { p0: (733.0, 32.0), p1: (736.0, 33.0), p2: (738.0, 33.0) }) = 10.175510843043227 degrees
* nyaa._csinh: Quad(QuadBez { p0: (933.5, 49.0), p1: (921.0, 38.0), p2: (910.0, 32.0) })/Quad(QuadBez { p0: (910.0, 32.0), p1: (913.0, 33.0), p2: (916.0, 33.0) }) = 10.175510843043227 degrees
* lUtaml: Quad(QuadBez { p0: (86.5, 99.5), p1: (105.0, 64.0), p2: (133.0, 44.0) })/Quad(QuadBez { p0: (133.0, 44.0), p1: (108.0, 69.0), p2: (108.0, 123.0) }) = 9.462322208025613 degrees
* lUutaml: Quad(QuadBez { p0: (87.5, 100.0), p1: (108.0, 64.0), p2: (137.0, 44.0) })/Quad(QuadBez { p0: (137.0, 44.0), p1: (112.0, 69.0), p2: (112.0, 123.0) }) = 10.407711312490015 degrees
* nyUtaml: Line(Line { p0: (660.0, 123.0), p1: (659.0, 128.0) })/Line(Line { p0: (659.0, 128.0), p1: (659.0, 87.0) }) = 11.309932474020195 degrees
* nyUutaml: Line(Line { p0: (660.0, 123.0), p1: (659.0, 128.0) })/Line(Line { p0: (659.0, 128.0), p1: (659.0, 87.0) }) = 11.309932474020195 degrees [code: found-jaggy-segments]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Do outlines contain any semi-vertical or semi-horizontal lines? (outline_semi_vertical)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have semi-vertical/semi-horizontal lines:

* uni0D91 (U+0D91): Line(Line { p0: (1149.0, 816.0), p1: (1151.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* uni0D91 (U+0D91): Line(Line { p0: (562.0, 2.0), p1: (563.0, 322.0) }) (angle: 89.82 degrees, expected: 90.00 degrees)
* uni0D92 (U+0D92): Line(Line { p0: (1149.0, 816.0), p1: (1151.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* uni0D92 (U+0D92): Line(Line { p0: (562.0, 2.0), p1: (563.0, 322.0) }) (angle: 89.82 degrees, expected: 90.00 degrees)
* uni0D93 (U+0D93): Line(Line { p0: (1795.0, 816.0), p1: (1797.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* uni0D93 (U+0D93): Line(Line { p0: (1208.0, 2.0), p1: (1209.0, 322.0) }) (angle: 89.82 degrees, expected: 90.00 degrees)
* uni0DA0 (U+0DA0): Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* uni0DA1 (U+0DA1): Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* uni0DAD (U+0DAD): Line(Line { p0: (610.0, 642.0), p1: (428.0, 641.0) }) (angle: -179.69 degrees, expected: -180.00 degrees)
* uni0DAD (U+0DAD): Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* uni0DAE (U+0DAE): Line(Line { p0: (610.0, 642.0), p1: (428.0, 641.0) }) (angle: -179.69 degrees, expected: -180.00 degrees)
* uni0DAE (U+0DAE): Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* uni0DB1 (U+0DB1): Line(Line { p0: (668.0, -151.0), p1: (360.0, -152.0) }) (angle: -179.81 degrees, expected: -180.00 degrees)
* chsinh: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* nsinh: Line(Line { p0: (668.0, -151.0), p1: (360.0, -152.0) }) (angle: -179.81 degrees, expected: -180.00 degrees)
* chIsinh: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* tIsinh: Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* thIsinh: Line(Line { p0: (610.0, 642.0), p1: (490.0, 641.0) }) (angle: -179.52 degrees, expected: -180.00 degrees)
* thIsinh: Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* nIsinh: Line(Line { p0: (668.0, -151.0), p1: (360.0, -152.0) }) (angle: -179.81 degrees, expected: -180.00 degrees)
* chIisinh: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* tIisinh: Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* nIisinh: Line(Line { p0: (668.0, -151.0), p1: (360.0, -152.0) }) (angle: -179.81 degrees, expected: -180.00 degrees)
* cUsinh: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* chUsinh: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* tUsinh: Line(Line { p0: (610.0, 642.0), p1: (428.0, 641.0) }) (angle: -179.69 degrees, expected: -180.00 degrees)
* tUsinh: Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* thUsinh: Line(Line { p0: (610.0, 642.0), p1: (428.0, 641.0) }) (angle: -179.69 degrees, expected: -180.00 degrees)
* thUsinh: Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* cUusinh: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* chUusinh: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* tUusinh: Line(Line { p0: (610.0, 642.0), p1: (428.0, 641.0) }) (angle: -179.69 degrees, expected: -180.00 degrees)
* tUusinh: Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* thUusinh: Line(Line { p0: (610.0, 642.0), p1: (428.0, 641.0) }) (angle: -179.69 degrees, expected: -180.00 degrees)
* thUusinh: Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* uni0B8E (U+0B8E): Line(Line { p0: (1149.0, 816.0), p1: (1151.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* uni0B8E (U+0B8E): Line(Line { p0: (562.0, 2.0), p1: (563.0, 322.0) }) (angle: 89.82 degrees, expected: 90.00 degrees)
* uni0B8F (U+0B8F): Line(Line { p0: (1149.0, 816.0), p1: (1151.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* uni0B8F (U+0B8F): Line(Line { p0: (562.0, 13.0), p1: (563.0, 322.0) }) (angle: 89.81 degrees, expected: 90.00 degrees)
* uni0B9A (U+0B9A): Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* uni0BA4 (U+0BA4): Line(Line { p0: (610.0, 642.0), p1: (428.0, 641.0) }) (angle: -179.69 degrees, expected: -180.00 degrees)
* uni0BA4 (U+0BA4): Line(Line { p0: (556.0, 328.0), p1: (421.0, 327.0) }) (angle: -179.58 degrees, expected: -180.00 degrees)
* uni0BA8 (U+0BA8): Line(Line { p0: (668.0, -151.0), p1: (360.0, -152.0) }) (angle: -179.81 degrees, expected: -180.00 degrees)
* uni0BB1 (U+0BB1): Line(Line { p0: (375.0, -156.0), p1: (215.0, -157.0) }) (angle: -179.64 degrees, expected: -180.00 degrees)
* uni0BB1 (U+0BB1): Line(Line { p0: (378.0, 412.0), p1: (376.0, -1.0) }) (angle: -90.28 degrees, expected: -90.00 degrees)
* uni0BF5 (U+0BF5): Line(Line { p0: (1082.0, 0.0), p1: (1083.0, 478.0) }) (angle: 89.88 degrees, expected: 90.00 degrees)
* uni0BF6 (U+0BF6): Line(Line { p0: (173.0, -76.0), p1: (451.0, -75.0) }) (angle: 0.21 degrees, expected: 0.00 degrees)
* uni0BF7 (U+0BF7): Line(Line { p0: (1158.0, 816.0), p1: (1160.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* uni0BF7 (U+0BF7): Line(Line { p0: (571.0, 2.0), p1: (572.0, 233.0) }) (angle: 89.75 degrees, expected: 90.00 degrees)
* uni0BBE (U+0BBE): Line(Line { p0: (323.0, 1.0), p1: (324.0, 478.0) }) (angle: 89.88 degrees, expected: 90.00 degrees)
* uni0BBF (U+0BBF): Line(Line { p0: (217.0, 479.0), p1: (219.0, 0.0) }) (angle: -89.76 degrees, expected: -90.00 degrees)
* uni0BBF (U+0BBF): Line(Line { p0: (130.0, 0.0), p1: (129.0, 479.0) }) (angle: 90.12 degrees, expected: 90.00 degrees)
* isigntaml.alt2: Line(Line { p0: (131.0, 484.0), p1: (133.0, 1.0) }) (angle: -89.76 degrees, expected: -90.00 degrees)
* isigntaml.alt2: Line(Line { p0: (44.0, 1.0), p1: (43.0, 488.0) }) (angle: 90.12 degrees, expected: 90.00 degrees)
* isigntaml.alt1: Line(Line { p0: (113.0, 467.0), p1: (115.0, 1.0) }) (angle: -89.75 degrees, expected: -90.00 degrees)
* isigntaml.alt1: Line(Line { p0: (26.0, 1.0), p1: (25.0, 471.0) }) (angle: 90.12 degrees, expected: 90.00 degrees)
* uni0BCA (U+0BCA): Line(Line { p0: (941.0, 1.0), p1: (942.0, 478.0) }) (angle: 89.88 degrees, expected: 90.00 degrees)
* uni0BCB (U+0BCB): Line(Line { p0: (827.0, 1.0), p1: (828.0, 478.0) }) (angle: 89.88 degrees, expected: 90.00 degrees)
* cUtaml: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* cUutaml: Line(Line { p0: (210.0, 398.0), p1: (481.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* kUutaml: Line(Line { p0: (40.0, 398.0), p1: (311.0, 396.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* nyUtaml: Line(Line { p0: (562.0, 2.0), p1: (563.0, 208.0) }) (angle: 89.72 degrees, expected: 90.00 degrees)
* nyUtaml: Line(Line { p0: (1149.0, 816.0), p1: (1151.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* nyUutaml: Line(Line { p0: (562.0, 2.0), p1: (563.0, 208.0) }) (angle: 89.72 degrees, expected: 90.00 degrees)
* nyUutaml: Line(Line { p0: (1149.0, 816.0), p1: (1151.0, 536.0) }) (angle: -89.59 degrees, expected: -90.00 degrees)
* rUtaml: Line(Line { p0: (587.0, 0.0), p1: (588.0, 478.0) }) (angle: 89.88 degrees, expected: 90.00 degrees)
* rrUtaml: Line(Line { p0: (174.0, -95.0), p1: (597.0, -94.0) }) (angle: 0.14 degrees, expected: 0.00 degrees)
* rrUtaml: Line(Line { p0: (416.0, 432.0), p1: (414.0, -12.0) }) (angle: -90.26 degrees, expected: -90.00 degrees)
* rrUtaml: Line(Line { p0: (559.0, -183.0), p1: (185.0, -182.0) }) (angle: 179.85 degrees, expected: 180.00 degrees)
* rrUutaml: Line(Line { p0: (794.0, -175.0), p1: (920.0, -174.0) }) (angle: 0.45 degrees, expected: 0.00 degrees)
* rrUutaml: Line(Line { p0: (485.0, 404.0), p1: (483.0, -84.0) }) (angle: -90.23 degrees, expected: -90.00 degrees)
* rrUutaml: Line(Line { p0: (643.0, -272.0), p1: (232.0, -271.0) }) (angle: 179.86 degrees, expected: 180.00 degrees)
* tUtaml: Line(Line { p0: (370.0, 274.0), p1: (231.0, 275.0) }) (angle: 179.59 degrees, expected: 180.00 degrees)
* tUtaml: Line(Line { p0: (541.0, -176.0), p1: (204.0, -175.0) }) (angle: 179.83 degrees, expected: 180.00 degrees)
* tUutaml: Line(Line { p0: (913.0, -255.0), p1: (691.0, -254.0) }) (angle: 179.74 degrees, expected: 180.00 degrees)
* tUutaml: Line(Line { p0: (392.0, 241.0), p1: (239.0, 242.0) }) (angle: 179.63 degrees, expected: 180.00 degrees)
* ttItaml: Line(Line { p0: (678.0, 375.0), p1: (679.0, 55.0) }) (angle: -89.82 degrees, expected: -90.00 degrees)
* isigntaml.alt3: Line(Line { p0: (141.0, 500.0), p1: (142.0, 1.0) }) (angle: -89.89 degrees, expected: -90.00 degrees)
* isigntaml.alt3: Line(Line { p0: (54.0, 1.0), p1: (53.0, 504.0) }) (angle: 90.11 degrees, expected: 90.00 degrees)
* isigntaml.alt4: Line(Line { p0: (160.0, 500.0), p1: (162.0, 1.0) }) (angle: -89.77 degrees, expected: -90.00 degrees)
* isigntaml.alt4: Line(Line { p0: (73.0, 1.0), p1: (72.0, 504.0) }) (angle: 90.11 degrees, expected: 90.00 degrees)
* isigntaml.alt5: Line(Line { p0: (106.0, 497.0), p1: (108.0, 1.0) }) (angle: -89.77 degrees, expected: -90.00 degrees)
* isigntaml.alt5: Line(Line { p0: (19.0, 1.0), p1: (18.0, 501.0) }) (angle: 90.11 degrees, expected: 90.00 degrees)
* five (U+0035): Line(Line { p0: (73.0, 540.0), p1: (390.0, 541.0) }) (angle: 0.18 degrees, expected: 0.00 degrees)
* five (U+0035): Line(Line { p0: (390.0, 452.0), p1: (178.0, 451.0) }) (angle: -179.73 degrees, expected: -180.00 degrees)
* numbersign (U+0023): Line(Line { p0: (347.0, 190.0), p1: (216.0, 189.0) }) (angle: -179.56 degrees, expected: -180.00 degrees) [code: found-semi-vertical]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check there are no overlapping path segments (overlapping_path_segments)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have overlapping path segments:

* gIsinh: Quad(QuadBez { p0: (403.0, 422.0), p1: (403.0, 422.0), p2: (403.0, 422.0) }) has the same coordinates as a previous segment.
* nngIsinh: Quad(QuadBez { p0: (518.0, 422.0), p1: (518.0, 422.0), p2: (518.0, 422.0) }) has the same coordinates as a previous segment.
* chIsinh: Quad(QuadBez { p0: (368.0, 442.0), p1: (367.0, 445.0), p2: (365.0, 449.0) }) has the same coordinates as a previous segment.
* hIsinh: Line(Line { p0: (388.0, 402.0), p1: (388.0, 402.0) }) has the same coordinates as a previous segment.
* nngIisinh: Line(Line { p0: (517.0, 422.0), p1: (517.0, 422.0) }) has the same coordinates as a previous segment.
* chIisinh: Quad(QuadBez { p0: (368.0, 442.0), p1: (367.0, 445.0), p2: (365.0, 449.0) }) has the same coordinates as a previous segment.
* jIisinh: Quad(QuadBez { p0: (349.0, 527.0), p1: (343.0, 547.0), p2: (330.0, 563.0) }) has the same coordinates as a previous segment.
* hIisinh: Line(Line { p0: (388.0, 402.0), p1: (388.0, 402.0) }) has the same coordinates as a previous segment.
* uni0BB4 (U+0BB4): Quad(QuadBez { p0: (396.0, -170.0), p1: (397.0, -170.0), p2: (397.0, -170.0) }) has the same coordinates as a previous segment. [code: overlapping-path-segments]
  
  

</div>
</details>


</div>
</details>






### Summary

| 🔥 FAIL | ⚠️ WARN | ℹ️ INFO | ✅ PASS | ⏩ SKIP | 
| ---|---|---|---|---|
| 4 | 14 | 13 | 77 | 50 | 
| 3% | 9% | 8% | 49% | 32% | 



