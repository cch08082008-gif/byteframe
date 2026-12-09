BYTEFRAME — 个人网站 (Bouse)
====================================

这个文件夹里是网站需要的全部文件。整个文件夹一起用 / 上传就行，不用再去别处找。

文件清单
--------
  index.html          主页（网站本体，单文件，已内置所有 CSS/JS）
  byteframe-mark.png   logo 图标（几何 B）
  byteframe-word.png   logo 字标（BYTEFRAME）
  byteframe-og.png     社交分享预览图（1200×630，贴网址到 WhatsApp/Telegram/FB/X 时显示的卡片图）

本地预览
--------
  直接双击 index.html 即可。
  （入场动画只在非 "减少动态效果" 系统设置下播放。）

部署上线（Vercel / Cloudflare Pages / Netlify 等）
--------
  1. 把整个 byteframe-site 文件夹拖进去，或用 git 推上去。
  2. 这 4 个文件必须在同一层目录（index.html 用的是相对路径引用图片）。

⚠️ 上线后必须改一处（否则分享预览图不显示）
--------
  打开 index.html，在 <head> 里把两处的占位域名
      https://byteframe.my
  替换成你真实的网站域名（例如 https://你的域名.com）。
  涉及两行：og:url 和 og:image。
  （WhatsApp 等抓取的是绝对网址，相对路径无效，所以必须填真实域名。）

还可以继续完善
--------
  · Work（作品）区现在用的是制图风格占位图版。把真实项目截图
    切成 2400×1500（16:10）替换进去即可。
  · 联系表单会直接打开 WhatsApp（号码 012-946 3323 / 60129463323），
    内容自动带入，不经任何服务器，不存储数据。

联系
--------
  Bouse · cch08082008@gmail.com · 012-946 3323
