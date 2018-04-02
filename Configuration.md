Here is an example `config.toml`

Here is my blog's [repo](https://github.com/g1eny0ung/blog), you can also view my `config.toml`.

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
  aboutHeader = "About"

  paginate = 4
  
  favicon = "/favicon.ico"
```

## Details

`baseURL = "https://g1eny0ung.github.io"`

Your site URL, ensure this is correct!

`languageCode = "zh-cmn-Hans"`

LanguageCode will replaced in `<html lang="zh-cmn-Hans">`

`defaultContentLanguage = "zh"`

DefaultContentLanguage will be used in **i18n**

View translations in i18n folder, now theme has:

* en
* zh

`title = "g1eny0ung的博客"`

The site title

`theme = "dream"`

Set the theme to dream

`copyright = '<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议</a>进行许可。'`

Display as

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议</a>进行许可。

`googleAnalytics = "******"`

[https://gohugo.io/templates/internal/#configure-google-analytics](https://gohugo.io/templates/internal/#configure-google-analytics)

`disqusShortname = "******"`

[https://gohugo.io/templates/internal/#configure-disqus](https://gohugo.io/templates/internal/#configure-disqus)

`enableRobotsTXT = true`

Optional, here is this config's [doc](https://gohugo.io/templates/robots)

`hasCJKLanguage = true`

Because my blog was written in Chinese, I need to set this to correct my post's `{{ .ReadingTime }}` [doc](https://gohugo.io/variables/page/)

### Params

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
  aboutHeader = "About"

  paginate = 4
  
  favicon = "/favicon.ico"
```

`author, description` used in `layouts/partials/head.html`

`author, motto` used in `layouts/partials/header.html`

The `avatar` path is relative your **static folder**, make sure add '/' at the front of your avatar string. This makes the image path relative to root

The below social links showed on about page `layouts/partials/back.html`

You can open an issue or pull request to add links, now only these works:

* email
* github
* linkedin
* codepen
* stackoverflow

`siteStartYear = 2016`

Set your site's start year, then the header will show as **siteStartYear - currentYear (eg: 2016 - 2018)**

`aboutHeader = "About"`

Custom your `about info` header, in `back.html`

`paginate = 4`

Custom numbers of post will be displayed per page

`favicon = "/favicon.ico"`

Custom the [favicon](https://en.wikipedia.org/wiki/Favicon), place it in your `static` folder, same as `avatar`
