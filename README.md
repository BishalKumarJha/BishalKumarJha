# Bishal Kumar Jha, EIT: portfolio website

A one-page portfolio site. The text lives in small JSON files, so you can edit everything through
[Pages CMS](https://app.pagescms.org) without touching code. GitHub rebuilds the resume PDF and
publishes the site after every change.

## Where things are

| Path | What it holds |
| --- | --- |
| `content/` | Text for each section: profile, what I do (capabilities), projects, experience, education, skills, licenses, publications |
| `images/` | Project figures and your photo |
| `files/Bishal_Jha_Resume.pdf` | The resume the site links to. Rebuilt automatically from `resume/resume.tex` |
| `resume/resume.tex` | LaTeX source of the resume. Paste your Overleaf file here to update it |
| `index.html` | Page layout, colors and behavior |
| `.pages.yml` | The forms Pages CMS shows |
| `.github/workflows/deploy.yml` | Builds the resume and publishes to GitHub Pages |

## Everyday edits

- **Add a project or your photo:** sign in at app.pagescms.org, open this repository, and use the Projects or Profile form.
  Turn on **Full case study** for your best three or four projects. They show every drawing large near the top, and the
  rest appear as cards below. Drag projects in the list to change their order.
- **Update the resume:** open `resume/resume.tex` on GitHub, click the pencil, paste your Overleaf source, and commit.
- **Check that it worked:** the Actions tab shows a green check when the site is live again, usually within two minutes.
  A red X on "Rebuild the resume PDF" means LaTeX hit an error. The rest of the site still publishes, and the old PDF
  stays until the LaTeX builds again.

## Hosting

- **GitHub Pages:** Settings, then Pages, then Source: GitHub Actions.
- **Netlify:** connect this repository with no build command, then add a repository variable `HOST` with the value `netlify`
  (Settings, then Secrets and variables, then Actions, then Variables) so GitHub stops publishing its own copy.

The full setup guide, including the free .com.np domain, is in the "Portfolio website setup guide" doc.
