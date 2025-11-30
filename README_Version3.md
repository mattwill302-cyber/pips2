# Domino Blocks (pips2)

Domino Blocks is a small puzzle: place eight 1×2 dominos into a 4×4 grid so that each of the four 2×2 blocks meets its target sum. The puzzle is generated from a valid (hidden) tiling, so every puzzle is solvable.

How to create the repository and publish (one-shot using GitHub CLI)
1. Open a terminal and create a new folder, then save the files above into it.
2. Run these commands (you need git and the GitHub CLI 'gh' installed and authenticated):

# initialize, commit, create remote repo and push main
git init
git add .
git commit -m "Initial commit: Domino Blocks game"
gh repo create mattwill302-cyber/pips2 --public --source=. --remote=origin --push

3. After push, the workflow will run (Actions → Deploy) and publish gh-pages. Wait for the Actions run to finish.
4. Visit: https://mattwill302-cyber.github.io/pips2/

Alternative (manual):
- Create a repository named pips2 (public) in the GitHub web UI.
- Push these files to the repo's main branch.
- The included GitHub Actions workflow will deploy to gh-pages and publish the site. You can also enable Pages from Settings → Pages and set the source to gh-pages (root) if needed.

Notes
- The .nojekyll file prevents GitHub Pages from processing the site with Jekyll (helps if you use underscores or static assets).
- If you prefer, I can instead give you a script that runs all commands automatically or provide a drag-and-drop bundle you can upload in the GitHub UI.
