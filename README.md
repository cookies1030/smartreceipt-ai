# SmartReceipt AI — Phone-first PWA prototype

这是为“只有 Android 手机”的开发方式准备的渐进式 Web App 原型。它可以通过 Android Chrome 安装到主屏幕，外观接近普通 App。

## 当前功能
- 手机相机拍摄收据 / 从相册选择
- Tesseract.js 三语 OCR：简体中文（chi_sim）、英文（eng）、马来文（msa）；首次使用需联网下载三个语言模型
- 初步解析商家、日期、商品行与金额
- 识别结果可编辑；可手动添加商品
- 个人/家庭与 Mamie Kitchen 生意账目分开
- 本机保存、最近记录、月度汇总
- CSV 商品明细导出、JSON 备份
- 基础 PWA manifest 与 service worker

## 重要限制
- OCR 负责识别三种语言的文字，不等于可靠的 AI 商品结构化理解；不同格式的收据需要专门优化。
- 当前仅启用英文 OCR。马来西亚中文/马来文收据需要增加语言模型与测试。
- 图片和记录存于浏览器 localStorage，容量有限；不要把它当作唯一账本。清除浏览器数据会丢失记录。
- 这是原型，不是正式财务/税务软件；保存前请核对每项和总额。
- 安装 PWA 必须通过 HTTPS 网站提供；直接打开 ZIP/HTML 文件不能完整安装为 PWA。

## 只用手机发布/安装的路线
1. 在手机浏览器下载并解压 ZIP（或把项目上传到 GitHub）。
2. 用 GitHub 手机网页建立一个公开 repository，把 `index.html`、`manifest.json`、`sw.js`、`icons/` 上传到根目录。
3. 在 GitHub 仓库 Settings → Pages → Deploy from a branch → `main` / root → Save。
4. 等待 GitHub Pages 提供 HTTPS 地址。
5. 用 Android Chrome 打开该地址 → 右上角菜单 → “安装应用”或“添加到主屏幕”。
6. 下次更新代码后，重新上传文件并刷新 App。

## 建议下一阶段
- 以 IndexedDB 储存记录和原始收据图片，替换 localStorage。
- 增加中英马来文 OCR 及更可靠的商品/金额配对。
- 加入商品分类、供应商、重复商品单价比较、税务导出字段。
- 增加备份恢复、密码/生物识别保护和云端同步。
- 如要正式上架 Google Play，再将 PWA 包装为 Android TWA 或改成原生 Android 项目。
