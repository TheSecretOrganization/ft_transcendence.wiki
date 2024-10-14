All routes start with `/api/`
# Auth
module: `ft_auth`
route: `/auth/`
|route|method|fields|description|
|-----|------|------|-----------|
|`/login/`|POST|`username`, `password`|Login the user corresponding to the `username` and `password`.|
|`/logout/`|GET|None|Logout the user currently logged.|
|`/register/`|POST|`username`, `password`|Register the user with the corresponding `username` and `password`.|
|`/password/update/`|POST|`current_password`, `new_password`|Update the password of the current user with the `new_password` if the `current_password` correspond to his actual password.|

# Friends
module: `friends`
route: `/friends/`
|route|method|fields|description|
|-----|------|------|-----------|
|`/invite/`|POST|`target`|Send a friend invite to the target by his username from the currently logged user.|
|`/accept/`|POST|`invite_id`|Accept the friend invite corresponding to the `invite_id`.|
|`/deny/`|POST|`invite_id`|Deny the friend invite corresponding to the `invite_id`.|
|`/delete/`|POST|`invite_id`|Set the invite status corresponding to the `invite_id` to `DELETED`.|