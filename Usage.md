## Simple usage

1. Click the WP2HTML link in the sidebar, go to the plugins page.
2. Set the options and the pages not generated, the pages to add.
3. Click the Save button.
4. Then you will see a list of paths in bottom of page. Check the paths.
5. Click the Genarate button.
6. Genarated the static HTMLs.

## Notice

### Accessibility

If you generate static HTML at the same level as WordPress `home` , then this plugin will refer to that static HTML and you will not be able to get the WordPress page.  
In that case, comment out the line in `.htaccess` as follows to refer to the WordPress page.

```
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
RewriteBase /
RewriteRule ^index\.php$ - [L]
# RewriteCond %{REQUEST_FILENAME} !-f
# RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
# END WordPress
```

### Assets

If you export to a different path from WordPress, CSS, Javascript, and images will not be exported. Please prepare them separately.

&nbsp;

&nbsp;

***

# 日本語

## 簡単な使い方

1. 管理画面のサイドバーにある「WP2HTML」というリンクをクリックして、プラグインのページに移動します。
2. オプション・生成しないページ・追加したいページを設定します。
3. 「保存」ボタンをクリックします。
4. そうするとページ下部にパスの一覧が表示されます。パスをチェックしてください。
5. 「生成」ボタンをクリックします。
6. 静的HTMLが生成されます。

## 注意

### アクセスについて

もしWordPressの `home` と同一階層に静的HTMLを生成してしまうと、その後このプラグインはその静的HTMLを参照してしまうので、WordPressのページを取得できなくなります。  
その時は以下のように `.htaccess` の行をコメントアウトしてWordPressのページを参照するようにしてください。

```
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
RewriteBase /
RewriteRule ^index\.php$ - [L]
# RewriteCond %{REQUEST_FILENAME} !-f
# RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
# END WordPress
```

### アセット類

WordPressと別のパスに書き出す場合は、CSSやJavascriptや画像は書き出されません。別途用意してください。