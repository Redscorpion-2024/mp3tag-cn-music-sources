# Mp3tag 中文音乐数据源（QQ音乐 / 豆瓣音乐）

**简体中文** | [English](README.en.md)

给 [Mp3tag](https://www.mp3tag.de/) 用的网页标签源（Web Tag Source），支持 **QQ音乐** 和 **豆瓣音乐** 的标签导入，并附带对应的 **Cover Art 封面源**。

全部脚本仅使用公开网页接口的匿名 GET 请求，不需要账号、Cookie、API Key 或代理。

## 包含的脚本

| 文件 | Mp3tag 菜单里的位置 | 用途 | 搜索框预填 |
|---|---|---|---|
| `QQMusic.src` | 标签源 → QQ音乐 | 按单曲搜索，导入专辑级标签 + 800×800 封面 | 歌手 + 歌名（空则歌手 + 专辑） |
| `Cover Art#QQ音乐.src` | 标签源 → Covers → QQ音乐 | 只下载 QQ音乐 800×800 封面，不改动其他标签 | 歌手 + 歌名（空则歌手 + 专辑） |
| `Douban.com.src` | 标签源 → Douban.com | 按专辑搜索，导入专辑标签 + 大图封面 | 歌手 + 专辑（空则歌手 + 歌名） |
| `Cover Art#Douban.com.src` | 标签源 → Covers → Douban.com | 只下载豆瓣专辑大图封面，不改动其他标签 | 歌手 + 专辑（空则歌手 + 歌名） |

> `Cover Art#` 前缀是 Mp3tag 识别封面源的约定，**文件名不要改**。

## 功能特点

- **自动预填搜索词**：根据歌曲文件里已有的 `ARTIST` / `TITLE` / `ALBUM` 标签自动拼出搜索词（如 `小法哥 卦卦无缘`、`SHINee Hello`），点开数据源直接回车即可，不用手敲歌手名。搜索框内容仍可手动改写。
- **搜索结果带封面缩略图**：列表显示 `预览 | 歌名/专辑 | 歌手 | 专辑`，选中的就是目标版本。
- **QQ音乐按单曲搜索**：使用完整搜索接口 `search_cp`，比联想接口 `smartbox` 命中率高得多（例如 `SHINee Hello`）；选中单曲后再取其所属专辑的详情。
- **豆瓣不依赖已下线的 API**：直接解析搜索页内嵌的 `window.__DATA__` JSON 和专辑页 HTML。
- **标签 + 封面一起拿**：正常标签源解析里输出标准 `coverurl`，导入标签时会一并下载封面。
- **中文歌名/歌手名正常**：脚本均为 UTF-8 编码（带 BOM），不乱码。

## 导入的字段

**QQ音乐**（专辑级）

`ALBUM`、`ARTIST`、`ALBUMARTIST`、`YEAR`、`RELEASETIME`、`GENRE`、`PUBLISHER`、`TRACK`、`TITLE`、`WWW`、封面 `coverurl`（800×800）

> 说明：QQ 音乐的匿名专辑接口只提供专辑级信息，作词/作曲等单曲级字段无法获取（脚本不会伪造）。

**豆瓣音乐**

`ALBUM`、`ARTIST`、`ALBUMARTIST`、`YEAR`、`RELEASETIME`、`GENRE`、`PUBLISHER`、`MEDIATYPE`、`BARCODE`、`ISRC`、`TRACK`、`TITLE`、`WWW`、封面 `coverurl`（`/view/subject/l/public/` 大图）

## 安装

1. 找到 Mp3tag 的 **数据文件夹** 下的 `sources` 目录：
   - 安装版：`%APPDATA%\Mp3tag\data\sources`
   - 便携版：`<Mp3tag 程序目录>\data\sources`
   - 可在 Mp3tag 的「工具 → 选项 → 文件夹」里查看当前生效的数据文件夹（打开 `data\sources` 即可）。
2. 把本仓库的 4 个 `.src` 文件下载并复制到 `sources` 里（保留文件名，包括 `Cover Art#` 前缀和中文名）。
3. 重启 Mp3tag。
4. 选中歌曲后使用：
   - 标签：菜单「标签源」→「QQ音乐」或「Douban.com」
   - 封面：菜单「标签源」→「Covers」→「QQ音乐」或「Douban.com」

> 不想逐个下载？到 [Releases](../../releases/latest) 下载 zip 压缩包，解压后把 `data\sources` 里的文件复制过去即可。

## 常见问题

- **点开数据源，搜索列表是空的**
  - 先确认文件放在 `data\sources`，而不是程序根目录或 `sources` 根目录；放好后需重启 Mp3tag。
  - 接口可能临时限流或站点改版，稍后重试；如果长期失效，请提 Issue。
- **搜索框显示 `Invalid IF2 syntax`**
  - 旧版本脚本的预填表达式多传了参数（Mp3tag 的 `$if2` 只接受 2 个参数），现已修复，请使用本仓库最新文件。
- **豆瓣搜不到某张专辑**
  - 豆瓣音乐本身未收录该专辑（不少新专辑没有条目），或者搜索触发限流（返回空列表），稍等再试。
- **QQ音乐搜到了单曲，但标签不太全**
  - 这是 QQ 音乐专辑接口的数据范围决定的（没有作词/作曲等单曲级字段）。
- **需要 Mp3tag 版本**
  - 已在 Mp3tag v3.37.2（Windows）验证。

## 反馈问题与建议

- 遇到问题请用 [问题反馈模板](../../issues/new?template=bug_report.yml) 提交，附上 Mp3tag 版本、使用的数据源、搜索词和截图，定位会快很多。
- 想要新数据源或新字段，欢迎用 [功能建议模板](../../issues/new?template=feature_request.yml) 提出。

## 实现说明（给想改脚本的人）

- 搜索端点：
  - QQ音乐索引：`https://c.y.qq.com/soso/fcgi-bin/search_cp?p=1&n=20&format=json&w=<关键词>`
  - QQ音乐专辑：`https://c.y.qq.com/v8/fcg-bin/fcg_v8_album_info_cp.fcg?albumid=<albumid>&format=json`
  - 封面：`https://y.gtimg.cn/music/photo_new/T002R800x800M000<albummid>_1.jpg`
  - 豆瓣索引：`https://search.douban.com/music/subject_search?cat=1003&search_text=<关键词>`（页面内嵌 `window.__DATA__`）
  - 豆瓣专辑：`https://music.douban.com/subject/<id>/`（解析 `#mainpic`）
- Mp3tag Web Source 脚本注意事项（踩过的坑）：
  - `[ParserScriptIndex]` 里只能用 `say` / `sayrest` 按 `[IndexFormat]` 的列顺序拼一整行；`outputto` 只用于 `[ParserScriptAlbum]`（写标签字段和 `coverurl`），在索引段使用会导致列表为空。
  - `$if2(x,y)` 只接受两个参数，多级回退要嵌套写。
  - JSON 模式用 `json "ON" "current"`，数组循环用 `json_foreach ... json_foreach_end`。
  - 文件需要 UTF-8 BOM，否则中文可能乱码；Windows 下建议使用 CRLF 换行（本仓库经网页编辑器提交，换行为 LF）。

## 免责声明

- 本项目为个人编写的非官方脚本，与腾讯（QQ音乐）、豆瓣均无关联。
- 所有数据均来自对应站点公开页面/接口，脚本仅做解析与整理，**仅供个人学习与音乐标签整理使用**。
- 接口与页面结构随时可能变化导致脚本失效；请遵守目标网站的服务条款，不要高频请求。
- 专辑封面、元数据版权归原权利人所有。

## License

[MIT](LICENSE)

---

**English**: Unofficial Mp3tag Web Sources for QQ Music and Douban Music — tag lookup with auto-filled search terms (artist + title / artist + album) and matching Cover Art sources. Full English documentation: [README.en.md](README.en.md).
