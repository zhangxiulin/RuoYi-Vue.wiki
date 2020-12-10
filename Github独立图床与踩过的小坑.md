## 使用独立图床 <br/>
**1.在你需要添加图片的项目下，点击项目的wiki标签，复制wiki的git地址，克隆wiki仓库。克隆完成后，出现了RuoYi-Vue.wiki目录** <br/>
`$ git clone https://github.com/zhangxiulin/RuoYi-Vue.wiki.git`  <br/>
克隆完成后，本地出现了RuoYi-Vue.wiki目录 <br/>
**2.进入RuoYi-Vue.wiki目录，拷贝图片进去** <br/>
**3.添加图片到版本库并提交到github上**  <br/>
`$ git add .`  <br/>
`$ git commit -m "测试图片"`  <br/>
`$ git push` <br/>
**4.上传完的图片的路径是** <br/>
`https://raw.githubusercontent.com/wiki/[username]/[repository]/[filename]`  <br/>
例：https://raw.githubusercontent.com/wiki/zhangxiulin/RuoYi-Vue/logo.jpg <br/>
## 小坑解决
问题描述：图片访问不了 <br/>
解决：修改hosts  目录位于 C:\Windows\System32\drivers\etc <br/>
`# 192.30.253.112 github.com `
`192.30.253.119 gist.github.com`
`151.101.184.133 assets-cdn.github.com`
`151.101.184.133 raw.githubusercontent.com`
`151.101.184.133 gist.githubusercontent.com`
`151.101.184.133 cloud.githubusercontent.com`
`151.101.184.133 camo.githubusercontent.com`
`151.101.184.133 avatars0.githubusercontent.com`
`151.101.184.133 avatars1.githubusercontent.com`
`151.101.184.133 avatars2.githubusercontent.com`
`151.101.184.133 avatars3.githubusercontent.com`
`151.101.184.133 avatars4.githubusercontent.com`
`151.101.184.133 avatars5.githubusercontent.com`
`151.101.184.133 avatars6.githubusercontent.com`
`151.101.184.133 avatars7.githubusercontent.com`
`151.101.184.133 avatars8.githubusercontent.com`