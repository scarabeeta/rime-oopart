# 刻舟拼音

> 楚人有涉江者，其劍自舟中墜於水，遽契其舟，曰：「是吾劍之所從墜。」舟止，從其所契者入水求之。舟已行矣，而劍不行，求劍若此，不亦惑乎？
>
> ——《呂氏春秋・察今》

刻舟拼音是一套爲朙月拼音使用者設計的 [Rime](https://rime.im) 輸入方案，特點是輸出**傳承字形**。舟行而劍不行，自然一無所獲。明知其惑，故名「刻舟」。英文名 **oopart** 指「出現在不該出現的年代的東西」，此物本色正是不合時宜也。

一部分工作由 Claude 完成，感謝它。

## 刻舟與偏執

您可以選擇兩種模式，默認是**刻舟**，在方案選單裏可以換作**偏執**。

**刻舟**　依 I.字坊《[傳承字形推薦形體表](https://github.com/ichitenfont/inheritedglyphs)》出字。另有幾個作者的個人習慣用字：衹（只）、纔（副詞「才」）、甚麼、眾、媆。「才」作名詞時仍用「才」。不致讓讀者疑爲錯字，適合日常書寫。

**偏執**　取最早見於典籍與出土文字的寫法，例如時作旹，冰作仌，鐵作銕，的確作旳塙，並且作竝且。這些寫法已不合時宜，所以收在這個模式。實用與否概不考慮。

| | |
|---|---|
| 通行 | 真正的教育，值得清清靜靜地研究。他只是告訴我，時候還早，並且要先喝茶。我的目的是參加；年年春天，打字作電報。 |
| 刻舟 | 眞正的敎育，値得淸淸靜靜地硏究。他衹是吿訴我，時候還早，並且要先喝茶。我的目的是參加；年年春天，打字作電報。 |
| 偏執 | 眞正的敎毓，値㝵淸淸竫竫地硏究。他衹是吿訴我，旹候還早，竝且要先欱荼。我的目旳是參加；秊秊萅天，朾字乍申報。 |

拼寫規則、字典和詞頻取自朙月拼音。自 0.4 起，刻舟拼音成爲獨立方案，字典、筆畫反查、標點與按鍵都隨方案自帶，不再引用朙月拼音或輸入法自帶的共享預設。

## 安裝

現版本已經不需要另裝朙月拼音或五筆畫了。簡化字開關需要用到 OpenCC 的 `t2s.json`，各平臺的 Rime 應該會自帶它。

用 Rime 的配方管理器[東風破](https://github.com/rime/plum)安裝：

```sh
# 安裝並加入方案選單
rime-install scarabeeta/rime-oopart:customize

# 僅安裝文件，自行設定方案選單
rime-install scarabeeta/rime-oopart
```

至於各平臺的 `rime-install`：

| 平臺 | 做法 |
|---|---|
| macOS 鼠鬚管 | `"/Library/Input Methods/Squirrel.app/Contents/MacOS/rime-install" scarabeeta/rime-oopart:customize`<br>（這會在當前目錄建立一個叫作 `plum` 的文件夾，裝完可以刪除。） |
| Windows 小狼毫 | 「輸入法設定」→「獲取更多輸入方案」，輸入 `scarabeeta/rime-oopart`；之後在「輸入法設定」裏勾選刻舟拼音。 |
| Linux | `curl -fsSL https://raw.githubusercontent.com/rime/plum/master/rime-install \| bash -s -- scarabeeta/rime-oopart:customize`<br>fcitx5 用戶請在 `bash` 前面加 `rime_frontend=fcitx5-rime`。|

完成後重新部署即可。`:customize` 會在 `default.custom.yaml` 裏把刻舟拼音添加到方案列表末尾。

### 手動安裝

把 `oopart.schema.yaml`、`oopart.dict.yaml`、`oopart_stroke.schema.yaml`、`oopart_stroke.dict.yaml`、`oopart_essay.txt` 與 `opencc/oopart_*` 複製到 Rime 用戶目錄（保留 `opencc/` 子目錄），再在 `default.custom.yaml` 加上：

```yaml
patch:
  schema_list/@next:
    schema: oopart
```

用戶目錄：鼠鬚管 `~/Library/Rime`，小狼毫 `%APPDATA%\Rime`，fcitx5 `~/.local/share/fcitx5/rime`，ibus `~/.config/ibus/rime`。

### 從 0.3 升級

0.4 起，字典改名爲 `oopart`，用戶詞庫也隨之從 `luna_pinyin.userdb` 換成 `oopart.userdb`，原先積累的詞頻不再自動反映。若要保留，升級並重新部署後請退出輸入法，在 Rime 用戶目錄下用 librime 的 `rime_dict_manager` 匯出再匯入：

```sh
rime_dict_manager -e luna_pinyin luna_pinyin.txt
rime_dict_manager -i oopart luna_pinyin.txt
```

## 用法

按 `` Ctrl+` `` 或 `F4` 喚出方案選單，選擇「刻舟拼音」。同一選單裏有「刻舟 → 偏執」一項，點按可以切換。

開關：`Shift` 切換漢／A，`Ctrl+Shift+3` 全角／半角，`Ctrl+Shift+4` 傳承字形（䋣）／簡化字（簡）。筆畫反查以 `` ` `` 起頭（h 橫、s 豎、p 撇、n 點、z 折）。

## 規則

在偏執模式中：
- 取同詞最早形，古今字一概取古。
- 當時尙無專字的假借不取。所以從來衹有借字的詞，如的、這、們、嗎，仍用今字；早年借字、後出本字的，取本字，如雕刻作彫刻、邪惡作衺惡。
- 一字數詞者按詞而定。的確作旳塙，「我的」照舊；稱讚作爯贊，稱重照舊；喝水作欱水，吆喝照舊。
- 專名不改。
- 不輾轉相求，凝的本字是冰，冰的初文是仌，但凝衹到冰爲止。
- 因多數字型不能顯示，不取統一碼擴展 B 區以後的字。

每條轉換依據記在 [`docs/paranoid.tsv`](docs/paranoid.tsv)。

## 字表

兩層轉換都是 OpenCC 的純文本詞典，一行一條並以 Tab 分隔。可以在這裏直接增刪：

- 刻舟：[`opencc/oopart_inherit_chars.txt`](opencc/oopart_inherit_chars.txt)、[`opencc/oopart_inherit_phrases.txt`](opencc/oopart_inherit_phrases.txt)
- 偏執：[`opencc/oopart_paranoid_chars.txt`](opencc/oopart_paranoid_chars.txt)、[`opencc/oopart_paranoid_phrases.txt`](opencc/oopart_paranoid_phrases.txt)

刻舟一層取推薦形體表的表一（同碼異形）與表二註記，但未取擴展 B 區及以後的字。`tools/gen_tables.py` 是作者從自己的底稿重新生成字表所用。

## 來源與許可

本倉庫以 [GPL-3.0-or-later](LICENSE) 發佈。下列來源的署名照其許可證保留；I.字坊的表格經篩選改動，CC-CEDICT 的專名名單依 CC BY-SA 4.0 與 GPLv3 的兼容條款併入。

| 來源 | 用途 | 許可 |
|---|---|---|
| I.字坊《[傳承字形推薦形體表](https://github.com/ichitenfont/inheritedglyphs)》1.04 | 刻舟一層的字形對照 | CC BY 4.0 |
| [CC-CEDICT](https://cc-cedict.org) | 偏執一層的專名名單 | CC BY-SA 4.0 |
| [說文解字數據](https://github.com/shuowenjiezi/shuowen) | 說文字頭、重文、段注，用以搜羅候選字 | Apache 2.0 |
| [Unihan](https://www.unicode.org/charts/unihan.html) | 異體字關係 | Unicode License |
| [漢語多功能字庫](https://humanum.arts.cuhk.edu.hk/Lexis/lexi-mf/)（香港中文大學） | 甲骨文、金文字形與字源的查證 | 引用 |

以下文件取自 Rime 官方數據，依 [LGPL-3.0](LICENSE.LGPL-3.0) 收入本倉庫，原署名保留在各文件開頭；以鼠鬚管 1.1.2 隨附的版本爲準，之後不再跟隨上游：

| 文件 | 來源 | 許可 |
|---|---|---|
| `oopart.dict.yaml` | [rime-luna-pinyin](https://github.com/rime/rime-luna-pinyin) 的 `luna_pinyin.dict.yaml`（改名，並改用 `oopart_essay` 詞彙表） | LGPL-3.0 |
| `oopart_stroke.dict.yaml` | [rime-stroke](https://github.com/rime/rime-stroke) 的 `stroke.dict.yaml`（改名，並改用 `oopart_essay` 詞彙表） | LGPL-3.0 |
| `oopart_essay.txt` | [rime-essay](https://github.com/rime/rime-essay) 的 `essay.txt` | LGPL-3.0 |
| `oopart.schema.yaml` 的拼寫、標點、按鍵部分 | 朙月拼音方案 0.30、[rime-prelude](https://github.com/rime/rime-prelude)（default、key_bindings、punctuation、symbols）與朙月拼音的 pinyin 拼寫規則，經 librime 展開 | LGPL-3.0 |

## 附言

字形的考訂出於業餘，調査恐有疏漏，望方家不吝指正。

---

*A Rime input schema that types like Luna Pinyin but outputs inherited (traditional printing) glyph forms, with an optional "paranoid" mode that goes back to the earliest attested form of each word.*
