# sugarior.github.io

郑建捷的个人主页，纯静态 HTML/CSS，无框架、无构建、无外部请求。

## 目录

```
site/
├── index.html      # 全部内容
├── style.css       # 全部样式
└── assets/
    └── resume.pdf  # 脱敏简历（已去掉手机号，只留邮箱）
```

## 本地预览

直接双击 `index.html` 用浏览器打开即可，不需要起服务器。

## 发布到 GitHub Pages

站点仓库必须叫 `<用户名>.github.io`，这样地址才是 `https://sugarior.github.io`。

```powershell
cd D:\AIagent\internship\site
git init
git add .
git commit -m "init: personal site"
git branch -M main

# 建仓库并推送（gh 已登录 sugarior）
gh repo create sugarior.github.io --public --source=. --remote=origin --push
```

推送后通常在 1 分钟内自动发布。若没有：

1. 打开 https://github.com/sugarior/sugarior.github.io/settings/pages
2. Source 选 **Deploy from a branch**
3. Branch 选 **main**，目录选 **/ (root)**，Save
4. 等 Actions 跑完，访问 https://sugarior.github.io

## 日常更新

```powershell
cd D:\AIagent\internship\site
git add .
git commit -m "update: 说明改了什么"
git push
```

## 换简历

`assets/resume.pdf` 是脱敏版（手机号已删）。重新生成的办法：

```powershell
# 1. 改这份 HTML 的内容
#    D:\AIagent\internship\郑建捷-腾讯移动客户端开发实习.html
# 2. 去掉手机号后打印成 PDF，覆盖 assets/resume.pdf
```

注意：不要直接把带手机号的版本放到公网，简历会被爬虫扫走。

## 设计约定

- 主色 `#0052D9`，与简历一致
- 单栏内容，最小改动原则：改文字只动 `index.html`
- 不引入 CDN 字体和第三方脚本，保证国内访问速度和隐私

## 待办

- [ ] 可选：补 `CNAME` 文件绑定自有域名
- [ ] 可选：加深色模式（`prefers-color-scheme`）
- [ ] 可选：加百度/谷歌站点验证 meta
