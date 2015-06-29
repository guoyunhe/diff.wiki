# Home (View)

Home page, a simple search box where you paste a URL to **diff** it.

URL `/`

Method `GET`

# Diff A Link (View)

URL `/diff`

Method `GET`

Request

* `url`: the full URL of web page
* `id`: id of stored link

NOTE: one of `url` and `id` paramater must be given.

# Link APIs

## Links (View)

## View/Diff a Link (View)

URL `/link`

Method `GET`



## Delete link (API)

Delete a link and all diff relation of it.

URL `/link/delete`

Method `POST`

Request

* `link_id`

# Diff

## View diff (View)

URL `/diff/[i:id]`

Method `GET`

## Add diff (API)

URL `/diff/add`

Method `POST`

Request

* `link_id`
* `link`

Return

* `diff_id`

## Delete diff (API)

URL `/diff/delete`

Method `POST`

Request

* `diff_id`

# User

## View user (View)

Show links, diffs and ratings of user.

URL `/user/[i:id]`

Method `GET`

## Delete user (API)

URL `/user/delete`

Method `POST`

Request

* `user_id`
* `delete_content`: boolean. If delete all content (links and diffs) added by this user.