在博客配置文件`_config.yml`中分别配置。
可参考http://theme-next.iissnan.com/faqs.html#setting-page-size 的方案

#### 全局 Global
```
per_page: 10
pagination_dir: page
```

#### 首页 Index Page
如果没安装`hexo-generator-archive`,使用`npm install --save hexo-generator-index`安装。
```
index_generator:
  path: ''
  per_page: 10
  order_by: -date
```

#### 归档页 Archive Page
如果没安装`hexo-generator-archive`,使用`npm install hexo-generator-archive --save`安装。
```
archive_generator:
  per_page: 0  
  yearly: true
  monthly: true
  daily: false
  order_by: -date
```