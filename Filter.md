## `wp2html_connect_server`

This filter sets the IP address that the plugin will access.  
このフィルターはプラグインがアクセスするIPアドレスを設定します。

### Example.

```
function func_wp2html_connect_server( $ipaddress ) {
    return '127.0.0.1';
}
add_filter( 'wp2html_connect_server', 'func_wp2html_connect_server', 10, 1);
```

&nbsp;

## `wp2html_save_the_options`

This filter will be called when the plugin saves the options.  
このフィルターはプラグインがオプションを保存する時に呼び出されます。

### Options

* `path`
    * Generate the static HTML in this path.  
      このパスに静的なHTMLを生成します。
* `ignore_pages`
    * Specify the pages that you do not want to generate.  
      生成したくないページを指定します。
* `additional_pages`
    * Specify the additional pages you want to generate.  
      生成したい追加ページを指定します。
* See [the source code](https://github.com/digital-acorn-jp/wp2html/blob/main/wp2html/views/view_index.php) for other options.  
その他のオプションは [ソースコード](https://github.com/digital-acorn-jp/wp2html/blob/main/wp2html/views/view_index.php) をご覧ください。

### Example.

```
// $options is a associative array.
function func_wp2html_save_the_options( $options ) {
    // Do something to process.
    return $options;
}
add_filter( 'wp2html_save_the_options', 'func_wp2html_save_the_options', 10, 1);
```

&nbsp;

## `wp2html_set_user_agent`

This filter specifies `user-agent` that the plugin will use to access the site.  
このフィルターはプラグインがアクセスするために利用する `user-agent` を指定します。

### Example.

```
function func_wp2html_set_user_agent( $ua ) {
    return 'WP2HTML ROBOT';
}
add_filter( 'wp2html_set_user_agent', 'func_wp2html_set_user_agent', 10, 1);
```

&nbsp;

## `wp2html_get_static_html_from_url`

This filter is used to modify the retrieved HTML.  
このフィルターは取得したHTMLを操作するために利用します。

### Example.

```
function func_wp2html_get_static_html_from_url( $html, $url ) {
    // Do something to process.
    return $html;
}
add_filter( 'wp2html_get_static_html_from_url', 'func_wp2html_get_static_html_from_url', 10, 2);
```

&nbsp;

## `wp2html_change_file_path`

This filter is used to manipulate the path where static HTML is saved.  
このフィルターは静的HTMLを保存するパスを操作するために利用します。

### Example.

```
function func_wp2html_change_file_path( $path ) {
    // Do something to process.
    return $path;
}
add_filter( 'wp2html_change_file_path', 'func_wp2html_change_file_path', 10, 1);
```

&nbsp;

## `wp2html_detoxify_path`

This filter is called when a path is detoxified.  
このフィルターはパスが無害化される時に呼び出されます。

### Example.

```
/**
 * @param string $path       The detoxified path.
 * @param string $input_path The input path. Maybe even multi-line.
 * @param bool   $multiline  $input_path is multi-line or not.
 */
function func_wp2html_detoxify_path( $path, $input_path, $multiline ) {
    // Do something to process.
    return $path;
}
add_filter( 'wp2html_detoxify_path', 'func_wp2html_detoxify_path', 10, 3);
```

&nbsp;

## `wp2html_remove_home_from_url`

This filter is used to exclude the `home` URL from the given URL. If they are not well excluded, use this filter.  
このフィルタは指定されたURLから `home` のURLを除くためのものです。もしうまく除かれていなかったら、このフィルタを利用してください。

### Example.

```
function func_wp2html_remove_home_from_url( $url ) {
    // Do something to process.
    return $url;
}
add_filter( 'wp2html_remove_home_from_url', 'func_wp2html_remove_home_from_url', 10, 1);
```

&nbsp;

## `wp2html_create_paths_from_database`

This filter is used to manipulate the list of generated WordPress paths.  
このフィルタは生成されたWordPressのパスの一覧を操作するために使います。

### Example.

```
/**
 * @param array $paths
 */
function func_wp2html_create_paths_from_database( $paths ) {
    // Do something to process.
    return $paths;
}
add_filter( 'wp2html_create_paths_from_database', 'func_wp2html_create_paths_from_database', 10, 1);
```

&nbsp;

## `wp2html_change_base_path`

This filter changes the base path to output static HTML.  
このフィルターは静的HTMLを出力するベースパスを変更します。

### Example.

```
function func_wp2html_change_base_path( $path ) {
    // The path must not end with a slash.
    // パスはスラッシュで終えてはなりません。
    return '/var/www/html/test';
}
add_filter( 'wp2html_change_base_path', 'func_wp2html_change_base_path', 10, 1);
```
