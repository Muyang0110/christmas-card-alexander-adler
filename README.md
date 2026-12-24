# 献给 Alexander Adler 的圣诞贺卡

德中双语的动态圣诞贺卡。打开网站即播放信封开场和贺卡动画，卡面写有 “Lieber Alexander Adler, / Frohe Weihnachten! / 圣诞快乐！”。

基于 [kenian525/christmas-card-animated](https://github.com/kenian525/christmas-card-animated) 制作；素材和字体的授权信息保留在下文与 `assets/` 中。

## 在线地址

https://muyang0110.github.io/christmas-card-alexander-adler/

这个地址可直接发给 Alexander。需要编辑时，打开网址并加上 `?mode=edit`，或在预览中点左上角返回按钮。贺卡默认静音，动画结束后点击右上角的「Musik einschalten」即可播放音乐。

## 本地预览

Windows 下双击 `start-preview.cmd`，会自动打开：

```text
http://127.0.0.1:4181/
```

也可以在此目录运行：

```bash
node serve.js
```

直接双击 `index.html` 时，编辑、预览、音乐和分享均可工作，但部分浏览器会因本地文件安全限制阻止 PNG 导出。建议使用上面的本地服务器或正式部署地址。

## 个性化内容

默认祝福写给 **Alexander Adler**，开场信封和视频开场也使用德中双语。在“文字”页签可以直接改写祝福；点击“重新制作贺卡”会恢复默认内容。编辑内容保存在当前浏览器的 localStorage，不影响其他访客看到的默认贺卡。

若要给下一位收件人制作独立网址，可复制此仓库、修改 `app.js` 中 `createDefaultState()` 的 `text.content`，再发布到新的 GitHub Pages 仓库。临时调整则可以在页面编辑后使用“分享贺卡”生成携带配置的链接。

## 当前功能

- 点击预览后，复古红信封先从暗色圣诞场景中浮现，贺卡从封套中抽出。
- 用户选择的装饰先去重，再在无文字的红底圣诞纹样中按首次添加顺序逐个单独展示；随后贺卡淡入，所有装饰实例一起放到圣诞树上，最后显示祝福文字和灯光。
- 三种背景氛围：暖纸晨光、松林暮色、莓果夜色。
- 11 个圣诞装饰，每一种都可以重复添加多个实例，并可独立拖动、缩放、旋转和删除。
- 文字和装饰都可放在贺卡任意位置，包括卡片底部与边缘。
- 选中文字或装饰后，旋转、缩放和删除操作点会直接出现在对象旁边。
- 单段卡面祝福文字实时编辑，文字可像装饰一样拖动、缩放和旋转。
- 卡面中文使用“莲生灵光体”2.2.14，英文继续使用手写字体。
- 卡面文字无额外文字底框。
- 文字支持居中/左对齐，以及深红、松绿、暖金三种颜色。
- 文字图层固定在全部装饰之上。
- 编辑内容自动保存在当前浏览器。
- 点击预览后直接显示完整贺卡，由全屏黑场渐亮到卡片和树上灯光。
- 预览时会自动启用树上小灯闪烁和雪花。背景音乐是 Pixabay 曲目 `Uplifting Christmas`，点击音乐按钮后加载并播放。
- 预览默认隐藏操作按钮，长按贺卡后显示保存图片、保存视频和分享贺卡。
- 保存为 900 × 1200 PNG。
- 支持录制完整动画并导出为 720 × 1280、包含背景音乐的 MP4 或 WebM 视频。
- 将完整贺卡配置编码到 URL，可在新设备还原相同贺卡。
- 支持 `prefers-reduced-motion`。

## 性能优化

- 莲生灵光体已固定为卡面实际使用的 650 字重，并按 Unicode 区间拆为 130 个 WOFF2 小包。浏览器只下载当前文字涉及的字符包，不再一次加载完整的 4.7MB 字体。
- 装饰图使用 WebP，体积由约 2MB 降至约 200KB；装饰列表另使用约 70KB 的缩略图并采用延迟加载。
- 背景图预加载，装饰缩略图异步解码；音乐在点击浏览贺卡时才加载。
- 触屏设备关闭成本较高的背景模糊、装饰投影和开门阶段的滤镜动画，同时减少雪花数量。
- 拖动装饰时使用 `requestAnimationFrame` 合并位置更新，降低连续指针事件的渲染压力。

## 分享说明

原有网址提供德语标题和专用封面 `assets/whatsapp-cover.jpg`，供 WhatsApp 等支持 Open Graph 的应用生成链接预览。

点击“分享贺卡”会优先调用系统分享面板，否则复制带配置参数的链接。要发给别人，需要先把整个 `christmas-card` 文件夹部署到任意静态网站平台，例如：

- Vercel
- Netlify
- Cloudflare Pages
- GitHub Pages
- 自己的静态 Web 服务器

部署时不需要构建命令，直接发布当前目录即可。

## 素材与音乐

- `assets/backgrounds/christmas-pattern.webp`：动画展示和最终预览使用的无文字圣诞纹样背景。
- `assets/backgrounds/tree-card.webp`：编辑区和图片导出使用的贺卡背景，约 68KB。
- `assets/elements/`：11 个 WebP 透明装饰，合计约 200KB；带 `-thumb` 后缀的是列表缩略图。
- `assets/elements/cutouts/`：与装饰透明轮廓一致的奶油白纸边版本，仅用于单件动画展示。
- `assets/fonts/LianshengLingguangti-2.2.14-Variable.woff2`：莲生灵光体 2.2.14 可变字体，采用 Arphic Public License，可用于个人和商业项目。字体介绍来源：[猫啃网](https://www.maoken.com/freefonts/31627.html)。
- `assets/fonts/liansheng-subset.css` 与 `assets/fonts/liansheng-subsets/`：裁切到 650 字重并按 Unicode 区间拆分的网页字体。
- `assets/fonts/Liansheng-licenses/`：莲生灵光体随附的完整授权与上游声明。
- `assets/audio/uplifting-christmas.mp3`：Loka_music 创作的 *Uplifting Christmas*，采用 Pixabay Content License；来源与授权说明见 `assets/audio/README.md`。

## 文件结构

```text
christmas-card-alexander-adler/
├─ index.html
├─ styles.css
├─ app.js
├─ serve.js
├─ start-preview.cmd
└─ assets/
   ├─ backgrounds/
   │  └─ tree-card.webp
   ├─ fonts/
   │  ├─ LianshengLingguangti-2.2.14-Variable.woff2
   │  ├─ liansheng-subset.css
   │  ├─ liansheng-subsets/
   │  ├─ MODIFICATIONS-Liansheng.txt
   │  └─ Liansheng-licenses/
   └─ elements/
      └─ 11 个 WebP 装饰及列表缩略图
```
