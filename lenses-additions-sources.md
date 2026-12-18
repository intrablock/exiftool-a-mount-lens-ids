[中文](lenses-additions-sources.md) | [English](lenses-additions-sources.en.md)

# 新增与修正 LensType ID 及来源说明

本文档说明 [lenses-additions.txt](./lenses-additions.txt) 中 **32 条新增** LensType ID（另含 **1 条修正**）的来源渠道与佐证情况。

修正或新增的 ID 来源有以下几个渠道：

| 渠道 | 说明 |
|---|---|
| **A. Actually tested** | 实拍样张 EXIF 实测（exiftool 解析 Sony:LensType + 拍摄器材对照） |
| **B. Samples from others** | 来自他人样张 / 外部资料的后期补充（原始来源记录不完整，待补证） |
| **C. Fotofoorum 帖子** | [fotofoorum.ee/viewtopic.php?t=4408](http://fotofoorum.ee/viewtopic.php?t=4408)，看起来是 alphalensinfo 的一个早期版本（alphalensinfo 原始 lens 数据表 lenses.txt 发布于 `http://www.equational.org/importphotos/lenses.txt`，**该网址已挂**，只有缓存） |
| **D. Dyxum 数据库** | [dyxum.com/lenses/lensesmkrid.asp](https://www.dyxum.com/lenses/lensesmkrid.asp)，部分不准确，需要甄别 |


注：本表采用fotofoorum.ee 帖子`id = name` 行格式与 `x.y` 子键方案；子键序号采用连续登记，故与来源不完全一致，按镜头名对应；贴牌镜头不再添加

---

## A. Actually tested（实拍实测，8 条）

```text
129.3 = Tamron AF 80-210mm F4.5-5.6
23040 = Tokina SD AF 70-210mm F4-5.6
25511.6 = Sigma Master 35-70mm F3.5-4.5
25521.10 = Tokina AT-X 240 AF 24-40mm F2.8
25531.5 = Sigma 28-200mm 3.8-5.6 UC Aspherical
25551.4 = Sigma AF 75-200mm F3.8
25611.11 = Sigma 135-400mm F4.5-5.6 APO Aspherical
25661.2 = Sigma AF 18-35mm F3.5-4.5 Aspherical
```

## B. Samples from others（他人样张，6 条）

```text
25.8 = Sigma 28mm F1.8 EX DG Aspherical Macro
25551.6 = Sigma AF-β 60-200mm F4-5.6
25571.1 = Sigma 28mm F1.8 Aspherical High-Speed
25661.5 = Sigma 21-35mm F3.5-4.2

19830 = Sigma MC-11?
61357 = Metabones Adapter?
```

说明：

- Adapter好像是offset + 其它卡口id，[Minolta.pm](./Minolta.pm) 版暂不添加
- 欢迎有对应器材的影友提供样张确认

## C. Fotofoorum 帖子（alphalensinfo 早期版本谱系，10 条）

[fotofoorum.ee 帖子 "Sonyle sobivad torud"](http://fotofoorum.ee/viewtopic.php?t=4408)（2010-11）中的镜头 ID 全表，从格式与消歧思路看是 [alphalensinfo](http://www.equational.org/importphotos/alphalensinfo.html) lens 数据表的一个早期版本——alphalensinfo 的 v0.9 文件头自述底表来自 ExifTool。


```text
24.8 = Sigma AF 24-135mm F2.8-4.5          （帖中 24.9 同名）
25.6 = Sigma 24-70mm F2.8 EX DG Macro      （帖中 25.1 同名）
25.7 = Sigma 105mm F2.8 EX DG Macro        （帖中同号同名）
128.28 = Sigma AF 120-400mm F4.5-5.6 DG APO HSM （帖中 128.7 同名）
25611.12 = Sigma AF 500mm F7.2 APO         （帖中 25611.9 同名）
45771 = Vivitar AF 60-300mm F4.0-5.6       （帖中同号同名）

1072 = Minolta/Sony AF 2x APO (D)          （帖中两条合并）
1080 = Minolta AF 2x APO II                （帖中同）
1136 = Minolta/Sony AF 1.4x APO (D)        （帖中两条合并）
1144 = Minolta AF 1.4x APO II              （帖中同）
```

说明：
- 帖子的子键序号与本表（连续登记式）不完全一致，按镜头名对应，括号内为帖中对应形式
- Tele converters不确定，[Minolta.pm](./Minolta.pm) 版暂不添加


## D. Dyxum 数据库直接对应（8 条）

```text
24.5 = Sigma 18-125mm F3.5-5.6 DC   （exiftool官方原为 Sigma DC 18-125mm F4-5,6 D）
129.4 = Tamron SP AF 28-105mm F2.8 LD Aspherical IF
25521.11 = Tokina 20-35mm F2.8 AT-X 235 AF PRO
25551.5 = Sigma 70-210mm F2.8 APO
25661.3 = Sigma 18mm F3.5 Zen
25661.4 = Sigma 24mm F2.8 Super-Wide II
45831 = Tamron AF Telemacro 90-300 4.5-5.6
45841 = Tamron SP 90mm AF F2.5
```

说明：

- dyxum 的价值在第三方镜头 ID 覆盖最全，但个别登记名与实物不符，采纳时优先与 fotofoorum 帖 / 实拍样张交叉验证

---