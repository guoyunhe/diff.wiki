# Home (View)

URL `/`

Method GET

# Link

## View Link (View)

URL `/link`

Method `GET`

Request

* `link`: the full URL of web page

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