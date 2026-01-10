# Personal blog site - static HTML exported from Drupal

## Aims

- Share solutions to problems I've found that I rarely see
- To write - I love writing
- Immerse myself in Drupal again
- Create a environmentally low-impact site - there's no need to have a dynamic site for this
- Create a low-maintenance site - the public site is static so there are no security updates to be applied. I can update Drupal locally at my leisure.
- Update my frontend skills

## Static generation

Run this from the root directory:

```
./scripts/generate-static-site
```

The script lists the files in the static directory after generation so we can check it's worked.

### Development note

My use-case here may be unusual, as the site is constantly in development, and being worked on by the developer and content editor who are the same person. This means I want debugging on, and then want to create content and export that content, all on the same instance of the site.

`settings.local.php` turns on Twig debugging. I've added a check to prevent `settings.local.php` from being loaded during static generation. Then, as [Tome only exports pages that have changed i.e. what's cached](https://www.drupal.org/project/tome/issues/3023453#comment-12917230), the script runs a cache clear to ensure that no pages are left in the cache with debugging before export.

My approach to static generation will not scale well, but for my use-case it's not a problem. I'm not going to optimise too early but if there were many pages then we would be unnecessarily regenerating pages that have not changed.
