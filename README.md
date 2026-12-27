# juliaelert.com

Plain HTML and CSS, no build step. Open `index.html` in a browser to preview.
Every push to `main` updates the live site.

## First-time setup

1. Push this folder to a **public** GitHub repo.
2. In the repo: Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.
3. On the same page, check that the custom domain is `juliaelert.com`. If not, enter it and save.
4. In Wix: Domains > the icon next to juliaelert.com > Manage DNS Records.
   Remove the existing A records for the bare domain and the existing `www` CNAME, then add:

   | Type  | Host name     | Value                          |
   | ----- | ------------- | ------------------------------ |
   | A     | (leave blank) | 185.199.108.153                |
   | A     | (leave blank) | 185.199.109.153                |
   | A     | (leave blank) | 185.199.110.153                |
   | A     | (leave blank) | 185.199.111.153                |
   | CNAME | www           | YOUR-GITHUB-USERNAME.github.io |

   Leave MX and TXT records alone; email uses them.
5. DNS changes can take a day or two. Once GitHub's check passes, tick **Enforce HTTPS** in Settings > Pages.

Keep the `CNAME` file. It tells GitHub which domain this site uses.
