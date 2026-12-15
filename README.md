# GitHub practice

Correct one word in `practice.md`, save it on a new branch in your own fork, and open a pull request for a maintainer to review.

You only need a browser and a GitHub account.

## Try it

Sign in to GitHub.

1. **Make your own copy of this repository.** Scroll to the top of this page and select **Fork** at the top right. A fork is your own copy on GitHub.

   ![Fork button outlined in yellow between Watch and Star in the repository header.](images/fork-button.jpg)

   Choose your own account, then select **Create fork**.

   ![Create fork button outlined in yellow at the bottom of the fork form.](images/create-fork-button.jpg)

   GitHub opens your copy. Check that your username appears beside `github-training` at the top. If you already have a fork, open your account's `github-training` repository.

2. **Open `practice.md` in your copy.** On the **Code** tab, find the file list above the README. Open **practice.md** in a new browser tab so you can keep these instructions available.

   In the **practice.md** tab, select **Edit this file**, the pencil at the top right above the file's text.

   ![Edit this file pencil icon outlined in yellow at the right end of the file toolbar.](images/edit-file-button.jpg)

3. **Correct the spelling in `practice.md`.** In the sentence “Everyone is welcome to make a contributon.”, change `contributon` to `contribution`. Leave the rest unchanged.

4. **Preview your correction.** Select **Preview** at the top left of the editor. Read the sentence and check the spelling.

   ![Preview tab outlined in yellow beside Edit in the file editor.](images/preview-button.jpg)

   If you need to change it, select **Edit**, make the correction, and select **Preview** again.

5. **Save your change on a new branch.** Select **Commit changes…** at the top right of the editor.

   ![Commit changes… button outlined in yellow beside Cancel changes in the file editor.](images/commit-changes-button.jpg)

   Write your own short **Commit message** describing the correction. Start with a verb such as “Fix” or “Correct”.

   Select **Create a new branch for this commit and start a pull request**. Name the branch `fix-practice-spelling`, then select **Propose changes**. A branch keeps your proposed edit separate from `main`.

   ![New-branch option selected, branch name fix-practice-spelling entered, and Propose changes button outlined in yellow.](images/new-branch.jpg)

6. **Check where your pull request will go.** GitHub opens a comparison page. Select **compare across forks** if the repository selectors are hidden.

   Set **base repository** to **TobiasNyhuus/github-training** and **base** to **main**. Set **head repository** to **your own fork** and **compare** to **fix-practice-spelling**.

   ![Example comparison page with the base repository and branch controls outlined on the left and the head repository and branch controls outlined on the right.](images/pull-request-comparison.jpg)

   Scroll down to the file comparison. Check that `practice.md` is the only changed file and that `contributon` becomes `contribution`, with no other changes.

7. **Open your pull request.** In **Add a title**, write a short title in your own words. In **Add a description**, explain what you changed and why. If the form is not shown yet, select **Create pull request** above the comparison to open it.

   Select the green **Create pull request** button in the completed form. GitHub opens your request with its own number and **Conversation** page.

   ![Example pull-request form with a title and an explanation of the spelling correction. The final Create pull request button is outlined in yellow.](images/create-pull-request.jpg)

## What happens next

You have opened a **pull request**: a proposal for a maintainer to review. The training repository's `main` stays unchanged until the request is approved and merged.

**Erik or Tobias reviews your request.** They may approve it or ask you to make a change. Only a maintainer merges an approved request. The training repository requires a pull request and at least one approving maintainer review before `main` can change.

For this exercise, leave your pull request open. Opening it completes the exercise; merging is not required, so the spelling exercise stays available to everyone.
