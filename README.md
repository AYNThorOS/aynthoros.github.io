# aynthoros.github.io

Publishes the Thor OS website at **https://aynthoros.github.io**.

The site's code lives in [AYNThorOS/thoros-website](https://github.com/AYNThorOS/thoros-website). This repository only holds the workflow that builds it, because only a repository with this name can serve the organisation's root address.

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml):

1. checks out the website (its `main`, or any ref given when run by hand);
2. runs its checks (`npm run check`);
3. builds it with analytics sent to `https://stats.ilovekt.com/v1/events` (see the website's `docs/analytics.md`);
4. deploys it to GitHub Pages, with `build.txt` holding the website commit that is live.

It runs on every push here and every hour; the hourly run does nothing unless the website's `main` has a commit that is not live yet. To publish now, or another ref:

```sh
gh workflow run deploy.yml -R AYNThorOS/aynthoros.github.io            # main
gh workflow run deploy.yml -R AYNThorOS/aynthoros.github.io -f ref=v1.0.0
```
