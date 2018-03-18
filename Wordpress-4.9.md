# FQA
------

## 删除首页底部的"自豪地采用WordPress"?2018-03-04
 - 打开网站的后台登陆页面
 - 点击左侧的“外观”
 - 再点击“编辑”
 - 在右侧点击“底部”，即footer.php
 - 找到并删除或注释掉 `<a href="<?php echo esc_url( __( 'https://wordpress.org/', 'twentysixteen' ) ); ?>"><?php printf( __( 'Proudly powered by %s', 'twentysixteen' ), 'WordPress' ); ?></a>`
 - 然后点击“更新文件”

## 在底部添加自己的版权信息?2018-03-04
 - 接上步删除的位置,添加 `© <?php echo date("Y")?> domain.com` 或者 `Copyright [dates] by [author/owner]`
 - 然后点击“更新文件”

## 在底部添加网站运行天数?2018-03-04
- 接上步添加的位置,添加 `</br>已经在世界的角落运行了<?php echo floor((time() - strtotime("2018-01-28 15:25:58"))/86400); ?> 天`
- 然后点击“更新文件”