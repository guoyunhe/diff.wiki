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

## Retrieve

URL `/link`

Method `GET` and `POST`

Request:

* `url`
* `id`

Response:

* `id`
* `url`
* `differences`
    * `id`
    * `url`

## Delete

Delete a link and all diff relation of it.

URL `/link/delete`

Method `POST`

Request

* `link_id`

# Difference APIs

## Create

URL `/diff/add`

Method `POST`

Request

* `link_id`
* `link`

Return

* `diff_id`

## Delete

URL `/diff/delete`

Method `POST`

Request

* `diff_id`

# User APIs

## Create

URL `/user/create`

## Delete

URL `/user/delete`

Method `POST`

Request

* `user_id`
* `delete_content`: boolean. If delete all content (links and diffs) added by this user.

## Undelete

URL `/user/undelete`

Method `POST`

# Statistics Views

## All Links

## All Diffs

## All Users