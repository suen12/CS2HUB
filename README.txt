CS2HUB 静态网站发布包

1. 把本压缩包上传到 EdgeOne Pages（或任意静态托管服务）。
2. 网站根目录必须能直接访问 index.html。
3. 选手、新闻和站点设置在 data/content.json 中；修改后重新上传即可，无需后端。
4. 站点使用 Hash 路由，例如 /#/players、/#/players/donk、/#/news。
5. 不要访问 /api 或 /admin；静态版没有后端接口和后台。
