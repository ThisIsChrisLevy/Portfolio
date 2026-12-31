# Personal site

Plain HTML and CSS. There is nothing to install or build. Open `index.html` in a browser to preview it.

## 1. Your files

Everything in `assets/` is ready to publish.

- `resume.pdf`: the resume link on both pages
- `soa-report.pdf`: the SOA report
- `soa-certificate.png`: the SOA certificate

To update your resume, save the new one as `resume.pdf` and replace the old file.

## 2. When the interest rate project is done

Edit the last section of `projects.html`. Put the chart in `assets/` and add your code link.

## 3. Put it online with GitHub Pages

1. Create a public GitHub repository named `ThisIsChrisLevy.github.io`.
2. Choose **Add file > Upload files** and drag in everything inside this folder, including `assets/`. `index.html` must sit at the top level, not inside another folder.
3. Commit to `main`.
4. Go to **Settings > Pages**. Under **Source** choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
5. After a few minutes the site is live at `https://ThisIsChrisLevy.github.io/`.

Any other repository name also works; the address is then `https://ThisIsChrisLevy.github.io/REPO_NAME/`. Links are written as `assets/...` without a leading slash so they work in both cases.

Everything in a public repository is public, including old versions of files. Don't upload raw case data.
