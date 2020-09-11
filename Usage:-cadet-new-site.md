Sets up default configuration and creates CMS relevant files for a new site.

## Usage

```
$ cadet new-site`
```

Run `cadet new-site` if:
- You are setting up a new project
- You are joining a project that is already using cadet.

You should only need to run this command _once_ during project setup.

## General processes:

- Checks for GitHub credentials
- Checks for Pantheon credentials
- Checks for local database (`cadet pull`) credentials

## Drupal processes:


## WordPress processes:

- Creates `wp-config-local.php` if Pantheon project