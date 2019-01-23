## 首页略缩图
- 文章.md中配置`index_img`
- 无`index_img`时首页默认为 标题+摘要 格式

## 摘要
使用`<!-- more -->`划分摘要和正文，如：
```
这里是摘要
<!-- more -->
这里是正文
babalabala
```

## 代码高亮
1. 关闭hexo默认代码高亮
博客配置文件：
```yml
highlight:
  enable: false
  line_number: false
  auto_detect: false
  tab_replace:
```
2. 主题配置文件中配置：
```yml
# Code Highlight
# Theme available: github | tomorrow | tomorrow-night | tomorrow-night-eighties
highlight:
  enable: true
  theme: tomorrow-night-eighties
```
## TOC
主题配置文件：
```yml
toc: 
  enable: true
```

## 评论
当前支持disqus。

主题配置文件中：
```yml
comments_type: 'disqus'
disqus: 
  shortname: 
```
