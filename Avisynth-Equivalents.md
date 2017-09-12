A page to list Vapoursynth equivalents of AviSynth functions, as a supplement to [the VapourSynth docs for internal functions](http://www.vapoursynth.com/doc/avisynthcomp.html).

# Masktools

Note that by default, VapourSynth will *always* process all planes, the opposite of Masktools. The `planes` argument controls this. That means that where the mt_ function doesn't mention chroma, or where chroma is set to copy (u=2,v=2), you should use `planes=0`, and where it uses u=3,v=3 or chroma="process", you can safely use the default.

For specific value of chroma, like "64" (u=-64,v=-64), use Expr([clips],['your expression','64']).

Almost any 1- or 2-clip Expr can be converted to a Lut or Lut2 for speed, but the user is responsible for creating the lut. In almost all cases Expr is faster, only where the expression is so expensive that it balances the memory access penalty should it be considered.

Native VapourSynth functions do not scale numbers from 8-bit to 16-bit or float for you, so remember to manually scale values depending on the format.

Avisynth | VapourSynth | Notes
---------|-------------|--------
mt_lut(clip, expr) | std.Expr(clip, expr)
mt_lutxy(clip1, clip2, expr) | std.Expr([clip1, clip2], expr)
mt_makediff(clip1, clip2) | std.MakeDiff(clip1, clip2)
mt_adddiff(clip1, clip2) | std.MergeDiff(clip1, clip2)
mt_merge(clip1, clip2, clipMask) | std.MakeDiff(clip1, clip2, clipMask)
mt_logic(clip1, clip2, "op") | std.Expr([clip1, clip2], ['x y op']) | Expr does not support the rarely-used op 'andn'
mt_binarize(clip,upper=true) | maxval=2**clip.format.bits_per_sample-1<br/>std.Binarize(clip,v0=maxval,v1=0)