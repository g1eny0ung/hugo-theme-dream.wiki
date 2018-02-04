一个配置的例子 `config.toml`

```
baseURL = "https://g1eny0ung.github.io"
languageCode = "zh-cmn-Hans"
defaultContentLanguage = "zh"
title = "g1eny0ung的博客"
theme = "dream"

copyright = '<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议</a>进行许可。'

googleAnalytics = "******"

disqusShortname = "******"

enableRobotsTXT = true

hasCJKLanguage = true

[params]
  author = "g1eny0ung"
  description = "g1eny0ung的生活记录～"
  avatar = "/me/yy.jpg"
  motto = "In My Head."
  
  email = "g1enyy0ung@gmail.com"
  github = "g1eny0ung"
  linkedin = "钺杨g1eny0ung"
  codepen = "g1eny0ung"
  stackoverflow = "5676489/g1eny0ung"

  siteStartYear = 2016
  aboutHeader = "关于"
```

## 细节解释

`baseURL = "https://g1eny0ung.github.io"`

站点的URL, 确保你设置正确!

`languageCode = "zh-cmn-Hans"`

LanguageCode将会被替换为`<html lang="zh-cmn-Hans">`

`defaultContentLanguage = "zh"`

DefaultContentLanguage会被**i18n**使用

所有翻译都在i18n文件夹下, 现在主题具有如下的本地化文件:

* en
* zh

`title = "g1eny0ung的博客"`

站点的名称

`theme = "dream"`

设置主题为dream

`copyright = '<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议</a>进行许可。'`

会被展现为

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议</a>进行许可。

`googleAnalytics = "******"`

[https://gohugo.io/templates/internal/#configure-google-analytics](https://gohugo.io/templates/internal/#configure-google-analytics)

`disqusShortname = "******"`

[https://gohugo.io/templates/internal/#configure-disqus](https://gohugo.io/templates/internal/#configure-disqus)

`enableRobotsTXT = true`

可选的, 这是这个配置的[文档](https://gohugo.io/templates/robots)

`hasCJKLanguage = true`

由于我的博客是用中文书写的, 我需要设置这个`{{ .ReadingTime }}`[文档](https://gohugo.io/variables/page/)来确保估算的阅读时间是正确的

### 一些参数

```
[params]
  author = "g1eny0ung"
  description = "g1eny0ung的生活记录～" 
  avatar = "/me/yy.jpg"
  motto = "In My Head."
  
  email = "g1enyy0ung@gmail.com"
  github = "g1eny0ung"
  linkedin = "钺杨g1eny0ung"
  codepen = "g1eny0ung"
  stackoverflow = "5676489/g1eny0ung"

  siteStartYear = 2016
  aboutHeader = "关于"
```

`author, description` 在 `layouts/partials/head.html` 使用

`author, motto` 在 `layouts/partials/header.html` 使用

`avatar` 路径相对于你的 **static folder**，确保添加一个‘/’在字符串前部，这使得图片相对于根路径

下面的社交链接将会被展现在关于页面 `layouts/partials/back.html`

你可以 open an issue or pull request 来添加其他链接, 现在只有这些可以正常工作:

* email
* github
* linkedin
* codepen
* stackoverflow

`siteStartYear = 2016`

设置你的站点的建设时间, 然后header将会被展示为 **siteStartYear - currentYear (eg: 2016 - 2018)**

`aboutHeader = "关于"`

自定义你的`关于信息`的标题