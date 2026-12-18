# Website maintenance

- Edit homepage content in `index.markdown`. Site settings are in `_config.yml`, templates are in `_layouts/` and `_includes/`, and styles are in `assets/main.scss` and `_sass/`.
- Verify affiliations, publication details, dates, and links against authoritative public sources before editing.
- Review the diff and run `bundle exec jekyll build` before deploying. Deploy only with explicit approval. After deployment, verify that GitHub Pages built the intended commit, the live homepage returns HTTP 200 with the expected content, and `/AGENTS.md` returns HTTP 404.
- Keep credentials, private data, and confidential material out of the repository and site.
