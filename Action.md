# Action

## `save_post`

When you save a post, you can trigger the action.

`functions.php`

```
add_action( 'save_post', function( $post_id, $post ) {
  do_action( 'wp2html_action_when_the_post_is_saved', $post_id, $post );
}, 10, 2 );
```

&nbsp;

&nbsp;

***

# 日本語

## `save_post`

投稿を保存する時、アクションを動作させることが出来ます。  
コードは上記を参照してください。