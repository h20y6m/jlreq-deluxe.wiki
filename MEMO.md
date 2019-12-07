# メモ

### jlreq の VF
```
[b][z]jlreq
 0=rml *

[b][z]jlreq-v
 0=rmlv *

[b][z]jlreqg
 0=gbm *

[b][z]jlreqg-v
 0=gbmv *

u[b][z]jlreq
  0=uprml-h *
  2=u[b][z]jlreq-q
    0=uprml-hq *

u[b][z]jlreq-v
  0=uprml-v *

u[b][z]jlreqg
  0=upgbm-h *
  2=u[b][z]jlreqg-q
    0=upgbm-hq *

u[b][z]jlreqg-v
  0=upgbm-v *
```
`*` は実際のフォントに割り当てられる。

### otf の VF

pTeX 横組
```
[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h *
```

pTeX 縦組
```
[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v
```
* `，`、`．`→`、`、`。`
  - 全角カンマ、ピリオドを句読点に変換
* `‘`、`’`→CID+12173(quotesharptop)、CID+12174(quotesharpbot)
  - シングルクォーテーションをシングルミニュート？に変換
* `“`、`”`→CID+7956(quotedblsharptop)、CID+7957(quotedblsharpbot)
  - ダブルクォーテーションをダブルミニュートに変換

upTeX 横組
```
up[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)0-h
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)0-h
```
* `‘`、`’`、`“`、`”`→CID+670、CID+671、CID+672、CID+673
  * シングルクォーテーション、ダブルクォーテーションを全角幅に割当
    * UniJIS-UTF16-H はプロポーショナル幅に割当

upTeX 縦組
```
up[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v
```
* `‘`、`’`→CID+12173(quotesharptop)、CID+12174(quotesharpbot)
  - シングルクォーテーションをシングルミニュート？に変換
* `“`、`”`→CID+7956(quotedblsharptop)、CID+7957(quotedblsharpbot)
  - ダブルクォーテーションをダブルミニュートに変換
* `，`、`．`→`、`、`。`
  - 全角カンマ、ピリオドを句読点に変換

### otf の VF（`expert` オプション）
```
[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)2-h
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)3-h

[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)3-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v

up[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)-h *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)2-h
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)3-h
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)0-h

up[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)3-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)4-v
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  4=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v
```

### otf の VF（`jis2004` オプション）
```
[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)1-h
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)2-h
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)3-h
  4=cidj(ml|mr|mb|gr|gb|ge|mgr)4-h
  5=cidj(ml|mr|mb|gr|gb|ge|mgr)5-h

[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)3-v
  4=cidj(ml|mr|mb|gr|gb|ge|mgr)4-v
  5=cidj(ml|mr|mb|gr|gb|ge|mgr)5-v

up[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)0-h

up[brsg]nml(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v
```

### otf の VF（`expert`+`jis2004` オプション）
```
[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)2-h
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)3-h
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)1-h
  4=cidj(ml|mr|mb|gr|gb|ge|mgr)2-h
  5=cidj(ml|mr|mb|gr|gb|ge|mgr)3-h
  6=cidj(ml|mr|mb|gr|gb|ge|mgr)4-h
  7=cidj(ml|mr|mb|gr|gb|ge|mgr)5-h

[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v
  0=h(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)3-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v
  4=cidj(ml|mr|mb|gr|gb|ge|mgr)3-v
  5=cidj(ml|mr|mb|gr|gb|ge|mgr)4-v
  6=cidj(ml|mr|mb|gr|gb|ge|mgr)5-v

up[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-h *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)2-h
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)3-h
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)0-h

up[brsg]exp(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v
  0=uph(minl|minr|minb|gothr|gothb|gotheb|mgothr)n-v *
  1=cidj(ml|mr|mb|gr|gb|ge|mgr)3-v
  2=cidj(ml|mr|mb|gr|gb|ge|mgr)4-v
  3=cidj(ml|mr|mb|gr|gb|ge|mgr)1-v
  4=cidj(ml|mr|mb|gr|gb|ge|mgr)2-v
```
