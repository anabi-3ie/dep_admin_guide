# Maintaining this site (admin panel guide)

For the DEP team. You need no coding for routine edits.

## 1. Make a small text change (no software needed)

1. Open the page on the live site.
2. Click **Edit this page** (in the right hand column). GitHub opens the source file.
3. Make your change. Choose **Create a new branch and start a pull request**.
4. Ask a colleague to review and merge. The site updates by itself in a few minutes.

## 2. Make a bigger change (RStudio or VS Code)

1. Install Quarto and RStudio or VS Code once. Clone the repository.
2. Open the folder. Run `quarto preview` in the terminal. The site opens in your browser and refreshes as you save.
3. Edit the page. Check how it looks.
4. Commit to a new branch, push, open a pull request, ask for a review, merge.

## 3. Add a new chapter

1. Copy `_templates/new_chapter_page.qmd` into `chapters/` and rename it using the pattern `03_chapter_name.qmd`.
2. Fill in the header at the top (title, audience, last reviewed).
3. Write the page. The chapter table and the sidebar pick it up on their own.

For the EGM setup guide, add a page to `egm_setup/` and list it in the sidebar section of `_quarto.yml`.

## 4. Reuse text

* A block that appears on many pages goes in `_shared/`. Pull it in with `{{< include /_shared/name.qmd >}}`.
* A value that appears on many pages (a tool name, a link) goes in `_variables.yml`. Use it with `{{< var name >}}`.

## 5. Add images and clips

* Screenshots: crop, mark steps with numbered markers, save as PNG in `media/images/`, always add alt text.
* Short clips: silent, 20 to 60 seconds, MP4 (H.264), saved in `media/clips/`. Keep each file small.
* Longer videos: upload to YouTube as unlisted with captions, then embed. The exact patterns are shown on the Media examples page of the workflow guide.

## 6. Before you merge, check

Read `CONTENT_CHECKLIST.md`. This repository is public.

## 7. Twice a year

* Check that the build still passes (green tick on the Actions tab).
* Update the "last reviewed" date on pages you have checked.
* Review the Quarto version pinned in `.github/workflows/publish.yml`, test a newer version in a branch, then update the number.
* Click through the links on the homepage and in `_variables.yml`, including the link to the workflow guide.

## 8. First time set up of the repository

1. Create the repository on GitHub and push these files to the `main` branch.
2. In the repository, go to **Settings, Pages**, and set the source to **GitHub Actions**.
3. Go to the **Actions** tab, open the latest run and wait for the green tick. The address of the site appears in the run summary.
4. In **Settings, Branches**, add a rule for `main` that requires a pull request before merging.

## 9. Moving the repository to the 3ie organisation

1. In the repository, go to **Settings, General, Danger zone, Transfer**, and choose the 3ie organisation.
2. In the new location, repeat step 2 of section 8 (Pages source, GitHub Actions) and re-add the branch rule.
3. The site address changes with the owner name. Update these in both repositories:
   * `site-url` and `repo-url` in `_quarto.yml`
   * the link to the other site in `_quarto.yml` and `_variables.yml`
4. Push the change. Check the Actions tab shows a green tick.
5. Tell colleagues the new address. A custom address on a 3ie domain avoids this step in future.

## If the build fails

Open the **Actions** tab, click the failed run, and read the red step. The most common causes are a typo in the header of a page, a missing file in an include, or a broken image path.
