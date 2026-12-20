# LJT-Homepage

Personal academic homepage of **Junteng Liu**, built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template (a fork of [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/)).

Junteng Liu is a first-year Ph.D. candidate at the HKUST NLP Group, Hong Kong University of Science and Technology, advised by Professor Junxian He. He graduated from Shanghai Jiao Tong University in June 2024. His research focuses on natural language processing and machine learning.

## Pages

- **About** (`/`) — personal details, academic background, research experience, publications, skills and contact information.
- **Publications** (`/publications/`) — full publication list.

## Editing

Site-wide settings (name, bio, email, GitHub, Google Scholar, X/Twitter) live in `_config.yml`. The About page is `_pages/about.md`, individual publications live in `_publications/`, and the navigation is defined in `_data/navigation.yml`.

## Running locally

```bash
bundle install
npm run build
bundle exec jekyll serve -l -H localhost
```

The site is then available at `http://localhost:4000/LJT-Homepage`.

## Deployment

The site is deployed with the `.github/workflows/jekyll.yml` workflow, which builds and publishes the site to GitHub Pages on every push to `master`. GitHub Pages must be enabled for the repository under **Settings → Pages** with **Source: GitHub Actions**.
