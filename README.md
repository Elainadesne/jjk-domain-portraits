# jjk-domain-portraits

《咒术回战·领域之境》酒馆角色卡的人物立绘库。卡里的自定义开局前端通过 jsDelivr 拉取，也可以给其他卡复用。

> 状态：v0.2.0。
> - v0.1.0：第一批 P0 共 18 人（五条悟、伏黑惠、虎杖悠仁、钉崎野蔷薇、禅院真希、乙骨忧太、七海建人、家入硝子、狗卷棘、熊猫、东堂葵、冥冥、两面宿傩、羂索、真人、胀相、伏黑甚尔、夏油杰〈教祖〉）。
> - v0.1.1：补 P1 22 人、P2 5 人、时代变体 9 张，共 45 人＋9 变体。
> - v0.1.2：补陀艮（领域面板过场用），共 46 人＋9 变体。
> - v0.2.0：补扩充角色 30 人（星绮罗罗、与幸吉〈机械丸〉、西宫桃、禅院直毘人、猪野琢真、坏相、血涂、重面春太、栗坂二良、吉野顺平、黑沐死、雷吉·斯塔、黄栌折、查尔斯·贝尔纳、杜鲁夫、禅院扇、禅院甚壹、禅院兰太、灰原雄、天元、伏黑津美纪、丽美、忧忧、新田明、新田新、甘井凛、黑井美里、孔时雨、枷场美美子与菜菜子、菅田真奈美），共 76 人＋9 变体 = 85 项。

## 怎么引用

一律钉 tag，不用 `@main`：

```
https://cdn.jsdelivr.net/gh/Elainadesne/jjk-domain-portraits@v0.2.0/portraits/npc_gojo.webp
```

- 带 tag 的链接会被 jsDelivr 永久缓存。分支链接只缓存 12 小时，而且内容会变。
- 换图、加人就发新 tag（v0.1.1、v0.2.0…），不要移动旧 tag。
- 国内访问不稳时，可以把 `cdn.jsdelivr.net` 换成 `fastly.jsdelivr.net` 或 `gcore.jsdelivr.net`。

## 目录

| 路径 | 内容 | 规格 |
| :--- | :--- | :--- |
| `portraits/<人物 id>.webp` | 彩色胸像，透明底 | 768×1024（3:4），头顶留 7%，人物贴底 |
| `portraits/face/<人物 id>.webp` | 方头像（以脸为中心裁） | 256×256，透明底 |
| `manifest.json` | 清单：每项 `id`、`path`、`w`、`h`、`fx`、`fy`、`face` | — |
| `overrides.json` | 人工校准的脸位置（入库脚本读它） | 都是 0~1 |

- **人物 id** 与卡里 `data/` 的 NPC id 一致，比如 `npc_gojo`、`npc_geto_cult`。
- **时代变体**（同一个人在别的时代长相不同）用 `<id>--e3` 这样的 id，文件是 `portraits/npc_nanami--e3.webp`。前端先找当前时代的变体，没有再用本体。

## 用法提示

- **fx / fy**：两眼中点的横坐标、眼线的纵坐标，按图宽、图高归一。前端拿它把不同构图的人对齐到同一个位置，再放进画框。
- **未结缘 / 结缘**：同一张彩图叠两层。下层用 SVG `feColorMatrix` 映射成时代双色调，上层是原色，淡入即「点亮成全彩」。
- 图里没有任何文字，名牌都由前端排。

## 怎么更新

收图、抠图、裁切、转 webp、写清单都由卡仓库的 `scripts/process_jjk_portraits.py` 完成：

```
~/.cache/jjk-portrait-venv/bin/python -I scripts/process_jjk_portraits.py \
    --in ~/jjk_assets_inbox/batch2/portraits --out ~/jjk-domain-portraits [--pick npc_meimei=b]
# 只改了 overrides.json：加 --refit，几秒重算脸位置和方头像
```

发版后在卡仓库运行 `node scripts/sync_jjk_assets.mjs --portraits --tag v0.1.2`，把清单写进前端。

## 原图存档

收图原图（含 `_b`、`_c` 候选稿）转成**无损 webp** 放在孤立分支 `originals`（分支根目录的 `portraits/`，`sources.json` 记源文件 sha256）。这个分支不打 tag，不进 jsDelivr 的 tag 包，只用来留底和以后重新处理。

## 来源与许可

- 图片由仓库所有者使用 AI 图像模型生成（NovelAI `nai-diffusion-5-full`，2026-12），统一采用「#20 厚描边厚涂（修版）」规格。抠图使用 rembg `isnet-anime`。
- 许可：（待仓库所有者填写）
- 粉丝创作，非营利。本仓库与《咒术回战》原作及其权利人（芥見下々、集英社、呪術廻戦製作委員会）没有关联。
