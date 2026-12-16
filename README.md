# BlueBrochure
这是一个JavaScript库，为你提供快速使用且美观的Web页面控件。其中包括标题、图片、色卡、注释等等内容可供快速使用，能够为以大量文字为主的说明、介绍页面提供统一的控件设计。项目由AI编写。

查看这个库的示例页面：https://yuanmingyang2007.github.io/BlueBrochure/demo.html


## 控件速查

### `<notice color="#颜色代码"/>`

全页主题色声明。影响标题、悬浮栏、菜单当前项、弹窗、色卡箭头、图片组标题、图片详情按钮与提示，以及 `tip` 的小圆点、形变圆点和注释文字。

```html
<notice color="#E5484D"/>
```

- 放在 `<body>` 里，建议靠前，可省略 `#`。
- 多个声明时以最后一个合法颜色为准；删掉后刷新页面恢复默认蓝色。

### `<titlebar>`

标题联动容器：

```html
<titlebar>
  <pagetitle title="标题一"></pagetitle>
  <pagetext>正文……</pagetext>
  <pagetitle title="标题二"></pagetitle>
  <pagetext>正文……</pagetext>
</titlebar>
```

- 里面的 `pagetitle` 会随滚动缩小飞入悬浮栏；菜单按钮列出里面的全部标题。
- 悬浮栏在这个 `titlebar` 开始处出现，到 `</titlebar>` 结束处淡出。
- 可以放多个 `titlebar`，互不影响。
- 可选：`<titlebar home="none">` 隐藏左上角首页按钮；`<titlebar home="/home.html">` 自定义首页地址（默认显示并指向 `/`）。

### `<pagetitle title="标题内容"></pagetitle>`

巨型标题。窄屏每行最多 3 字，宽屏每行最多 6 字，左右略微越出页面。

```html
<pagetitle title="这里写标题"></pagetitle>
```

想让标题拥有滚动动画，就放进 `titlebar`；不想联动就放在外面。

### `<pagetext>`

正文容器，自动套用规范里的字体、字号、行高、首行缩进和段后距。

```html
<pagetext>
  第一段，空行分段。

  第二段，可以带 <tip tip="注释">词</tip>。
</pagetext>
```

也可以继续用 `<p>` 分段，里面可以直接放 `popcard`、`colorcard`、`photogallery`、`photopage`。

### `<popcard text="弹窗标题">...</popcard>`

白色标题按钮 + 全屏弹窗。

```html
<popcard text="查看色卡">
  <p>弹窗正文。</p>
  <colorcard color="#5897FB #023047 #8ECAE6"></colorcard>
</popcard>
```

弹窗可以用多种方式关闭：点顶部大标题、按 `Esc`、向下/向上拖动。

### `<colorcard color="#颜色1 #颜色2 #颜色3"></colorcard>`

可左右切换的色卡列：

```html
<colorcard color="#5897FB #8ECAE6 #023047 #FFB703 #FB8500"></colorcard>
```

- 颜色用空格分隔。
- 点击卡片显示颜色值标签，点击颜色值复制。

### `<photopage src="图片路径" title="图片标题">图片描述</photopage>`

单张圆角图片卡片，4:3 小图居中裁切，鼠标悬浮显示标题，点击进入详情页。

```html
<photopage src="images/a.jpg" title="图片标题">这里是图片描述，空行分段。</photopage>
```

- 直接放在正文里就是单张图片详情（有关闭标题，无图片组提示和前后切换按钮）。
- 描述里也可以使用 `<p>` 和 `<tip>`。
- 图片路径写相对于当前 HTML 文件的路径。

### `<photogallery title="图片组名称">...</photogallery>`

把若干 `photopage` 包起来，变成可左右切换的图片组：

```html
<photogallery title="图片组名称">
  <photopage src="images/a.jpg" title="第一张">描述一。</photopage>
  <photopage src="images/b.jpg" title="第二张">描述二。</photopage>
</photogallery>
```

- 窄屏一屏 1 张，宽屏按宽度自动显示 2–4 张。
- 详情页描述前会提示“你正在浏览图片组【图片组名称】中的图片。”，并提供上一张/下一张按钮。

### `<tip tip="注释内容">被注释的文字</tip>`

随文注释：

```html
把鼠标放在<tip tip="这里是注释正文。">这个注释点</tip>上试一试。
```

- 合上时：被包住的文字正常显示，末尾右上角有一个强调色小圆点。
- 展开时：小圆点沿曲线放大形变为白色圆角卡片；被包住的文字加粗、变主题色并位移到卡片上沿；卡片内注释逐字模糊渐显。
- 移开鼠标自动收回，点击小圆点可固定，点外部或按 `Esc` 关闭。
- 被注释的文字建议简短（一个词或一个短语），显示效果最好。


> 字体不随库打包，沿用原规范的本地字体栈（思源黑体等）；未安装时会自动回退到系统无衬线字体。建议使用近两年的 Chrome / Edge / Firefox / Safari。
