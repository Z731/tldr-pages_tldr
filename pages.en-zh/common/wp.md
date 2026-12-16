# wp

## English introduction

> The official command-line interface to manage WordPress instances.
> More information: <https://wp-cli.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print information about the operating system, shell, PHP, and WP-CLI (`wp`) installation:

`wp --info`

- EN (no matching Chinese example): Update WP-CLI:

`wp cli update`

- EN (no matching Chinese example): Download a fresh WordPress installation to current directory, optionally specifying the locale:

`wp core download --locale={{locale}}`

- EN (no matching Chinese example): Create basic `wpconfig` file (assuming database on `localhost`):

`wp config create --dbname={{dbname}} --dbuser={{dbuser}} --dbpass={{dbpass}}`

- EN (no matching Chinese example): Install and activate a WordPress plugin:

`wp plugin install {{plugin}} --activate`

- EN (no matching Chinese example): Replace all instances of a string in the database:

`wp search-replace {{old_string}} {{new_string}}`

- EN (no matching Chinese example): Import the contents of a WordPress Extended RSS (WXR) file:

`wp import {{path/to/file.xml}}`
