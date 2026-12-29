# Banner and social preview image

[Socialify][socialify] draws a 1280 by 640 image from a public GitHub repository: its name, description, language and logo.
The kit uses it as a generator only. Download the image and commit it; do not link a README to `socialify.dev`, which is not
an allowed image host (rule 4 of [blocks/INDEX.md][index]). The Socialify README says that its design and domain can change
without notice and suggests downloading the images where that is a problem.

## Make the image

1. Open `https://socialify.dev/OWNER/REPO`, with your GitHub owner and repository name.
2. Choose the theme, font, pattern and logo. Leave stars, forks, issues and pull requests off: a downloaded image keeps the
   numbers of the day it was made.
3. Download it as PNG and save it in your repository, for example as `assets/banner.png`.

The same image from the command line. On 2026-12-29 this URL answered 200 with a 1280 by 640 PNG for `wei/socialify`:

```sh
curl -fL --create-dirs -o assets/banner.png "https://socialify.dev/OWNER/REPO/png?description=1&font=Inter&language=1&name=1&owner=1&pattern=Plus&theme=Light"
```

Look at the image before you commit it. The description comes from the repository's About text on GitHub.

## Use it as the README banner

Use the `banner` variant of [blocks/hero.md][hero], on the lean or the full track:

```md
<img src="assets/banner.png" alt="REPO in large type under the GitHub and TypeScript logos" width="400">
```

A width of 400 gives a height of 200 px, the cap of the hero row. The alt text describes your image, not the project.

## Use it as the social preview

GitHub shows this image when someone shares a link to the repository. It is a repository setting, not a file in the repository:

1. On the main page of the repository, open **Settings**.
2. Under "Social preview", click **Edit**, then **Upload an image...**.

GitHub accepts PNG, JPG and GIF files under 1 MB and recommends 1280 by 640 pixels for best display
([GitHub Docs][social-preview]). Socialify also offers WebP, which is not on that list.

[socialify]: https://github.com/wei/socialify
[index]: ../blocks/INDEX.md
[hero]: ../blocks/hero.md
[social-preview]: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview
