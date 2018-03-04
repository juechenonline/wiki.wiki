# 删除首页底部的"自豪地采用WordPress"?
 - 打开网站的后台登陆页面
 - 点击左侧的“外观”
 - 再点击“编辑”
 - 在右侧点击“底部”，即footer.php
 - 找到并删除`<a href="<?php echo esc_url( __( 'https://wordpress.org/', 'twentysixteen' ) ); ?>"><?php printf( __( 'Proudly powered by %s', 'twentysixteen' ), 'WordPress' ); ?></a>`
 - 然后点击“更新文件”