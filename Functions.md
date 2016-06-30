## # 01. Adicionar Google Analytics 
Copiar e colar o código seguinte, inserindo o seu código do
Google Analytics onde diz para o fazer. 
Esse código faz é criar uma função que vai ficar no wp_footer, pelo
que ele automaticamente irá adicionar o seu Analytics no rodapé de
todas as suas páginas.

`<?php`
`add_action('wp_footer', 'add_googleanalytics');`
`function add_googleanalytics() { ?>`
`// Cole aqui seu código do Google Analytics`
`<?php } ?>`

## # 02. Adicionar um Favicon 

`// Adicionando favicon`
`function blog_favicon() {`
`echo '<link rel="Shortcut Icon" type="image/x-icon" href="'.get_bloginfo('wpurl').'/favicon.ico" />';`
`}`
`add_action('wp_head', 'blog_favicon');`

## # 03. Remover versão do WordPress 

`function wpbeginner_remove_version() {`
`return ";`
`}`
`add_filter('the_generator', 'wpbeginner_remove_version');`

## # 04. Mudar o logo no seu painel de controle 

`//Administrativo - cabeçalho de saida`
`add_action('admin_head', 'my_custom_logo');`
`function my_custom_logo() {`
`echo '`
`<style type="text/css">`
`#header-logo { background-image: url('.get_bloginfo('template_directory').'/images/custom-logo.gif) !important; }`
`</style>`
`';`
`}`

## # 05. Alterar o rodapé do painel de controle 

`function remove_footer_admin () {`
`echo 'Desinvolvido por <a href="http://www.evosix.com.br" target="_blank">EVOSIX Prime</a>';`
`}`
`add_filter('admin_footer_text', 'remove_footer_admin');`

## # 06. Adicionar widgets ao seu painel de controle 

`add_action('wp_dashboard_setup', 'my_custom_dashboard_widgets');`
`function my_custom_dashboard_widgets() {`
`global $wp_meta_boxes;`
`wp_add_dashboard_widget('custom_help_widget', 'Theme Support', 'custom_dashboard_help');`
`}`

`function custom_dashboard_help() {`
`echo '<p>Olá e bem-vindo ao nosso painel de controlo! Precisa de ajuda? Contacte-nos <a` `href="mailto:yourusername@gmail.com">aqui</a>. Para tutoriais interessantes em WordPress visite: <a `href="http://www.wordpress-love.com" target="_blank">Wordpress Love</a></p>';`
`}`

## # 07. Alterar o gravatar

`add_filter( 'avatar_defaults', 'newgravatar' );`
`function newgravatar ($avatar_defaults) {`
`$myavatar = get_bloginfo('template_directory') . '/images/gravatar.gif';`
`$avatar_defaults[$myavatar] = "Wordpress-Love";`
`return $avatar_defaults;`
`}`

## # 08. Copyright rodapé 

`function comicpress_copyright() {`
`global $wpdb;`
`$copyright_dates = $wpdb->get_results("`
`SELECT`
`YEAR(min(post_date_gmt)) AS firstdate,`
`YEAR(max(post_date_gmt)) AS lastdate`
`FROM`
`$wpdb->posts`
`WHERE`
`post_status = 'publish'`
`");`
`$output = ";`
`if($copyright_dates) {`
`$copyright = "&copy; " . $copyright_dates[0]->firstdate;`
`if($copyright_dates[0]->firstdate != $copyright_dates[0]->lastdate) {`
`$copyright .= '-' . $copyright_dates[0]->lastdate;`
`}`
`$output = $copyright;`
`}`
`return $output;`
`}`

Depois de colocar essa função, copie e cole o
seguinte código para o arquivo footer.php

`<?php echo comicpress_copyright(); ?>`


