網站分公開與後台兩部分。

公開部分是繼承 `base.html`，包括以下的頁面：

* `index.html`
* `contents/*`
* `events/*`
* `registration/*` (除了重設密碼標單 `password_change_form.html` 屬於後台，另外有些非 HTML 的 templates)
* `sponsors/*`

其他部分都是後台，繼承 `dashboard_base.html`。

2017 的做法會把這兩部分拆得更開，後端維持用 Bootstrap 3，但前端會交給 @linmic 另外刻。目前（20161215）`dashboard_base.html` 還是繼承 `base.html`，所以之後要把這裡再釐清，看是變成完全不同的兩個繼承樹，還是要讓它們再有一個更上層的 parent。