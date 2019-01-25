
- 除文章页外，其余页面的head_img均在`_config.yml`对应页面分类(index,post,archive,about)的`head_img`属性设置。<br>解析顺序：`***.head_img` > `theme.index.head_img`

- 文章在其md文件中添加属性`head_img`即可。若要统一设置所有文章页的head_img，要修改的属性为`_config.yml`中的`post: head_img`。<br>解析顺序：`md中的head_img` > `theme.post.head_img` > `theme.index.head_img`
