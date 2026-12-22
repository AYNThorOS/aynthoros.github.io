# aynthoros.github.io

Publishes the Thor OS website at **https://aynthoros.github.io**.

The site's code is in a private repository, AYNThorOS/thoros-website. This repository only holds the workflow that builds it, because only a repository with this name can serve the organisation's root address. The release notes shown at [/changelog](https://aynthoros.github.io/changelog) and the analytics collector are public, in [AYNThorOS/thoros-public](https://github.com/AYNThorOS/thoros-public), which the website includes as a submodule.

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml):

1. checks out the website (its `main`, or any ref given when run by hand) and its `thoros-public` submodule;
2. runs its checks (`npm run check`);
3. builds it with analytics sent to `https://stats.ilovekt.com/v1/events` (see [thoros-public/telemetry](https://github.com/AYNThorOS/thoros-public/tree/main/telemetry));
4. deploys it to GitHub Pages, with `build.txt` holding the website commit that is live.

It runs on every push here and every hour; the hourly run does nothing unless the website's `main` has a commit that is not live yet. To publish now, or another ref:

```sh
gh workflow run deploy.yml -R AYNThorOS/aynthoros.github.io            # main
gh workflow run deploy.yml -R AYNThorOS/aynthoros.github.io -f ref=v1.0.0
```
