# callum-mcdowell.github.io

This is my personal GitHub Pages site, which I use to host a blog "where I occasionally blog about cool or useful things I learned or did".

## Develop

Run the site locally by following the instructions in [Dockerfile](./Dockerfile).

The site contents are in `docs/`.

Post timestamps use the format `date "+%Y-%m-%d %H:%M:%S %z"`.

## Deploy

Push `main` to origin. A GitHub actions runner will automatically deploy the latest version on `main`.
