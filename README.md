# git-practice

This repository is designed as a sandbox for practicing various Git commands and workflows. Whether you're a beginner learning the basics or an experienced user wanting to experiment with advanced Git features, this repo provides a safe environment to do so without affecting critical projects.

## Purpose

The primary goal of `git-practice` is to provide a hands-on learning experience for Git. You can use this repository to:

*   Understand basic Git commands like `git add`, `git commit`, `git push`, `git pull`.
*   Practice branching and merging (`git branch`, `git checkout`, `git merge`).
*   Learn about rebasing (`git rebase`).
*   Experiment with undoing changes (`git reset`, `git revert`).
*   Work with remote repositories and collaboration workflows.

## How to Use This Repository

Follow these steps to start practicing Git:

1.  **Fork this repository (optional but recommended for personal experimentation):**
    If you plan to push your changes to your own remote repository without affecting the original `git-practice`, fork it first on GitHub.

2.  **Clone the repository to your local machine:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/git-practice.git
    cd git-practice
    ```
    (Replace `YOUR_USERNAME` with your GitHub username if you forked it, otherwise use the original owner's URL).

3.  **Make changes:**
    You can modify `app.txt` or create new files. For example, open `app.txt` and add a new line of text, or use the command line:

    ```bash
    echo "This is a new line for practice." >> app.txt
    ```

4.  **Check your changes (status):**
    ```bash
    git status
    ```

5.  **Stage your changes:**
    ```bash
    git add app.txt
    ```
    Or to stage all changes:
    ```bash
    git add .
    ```

6.  **Commit your changes:**
    ```bash
    git commit -m "feat: added a new line to app.txt for practice"
    ```

7.  **Push your changes to your remote repository (if you forked and want to save them):**
    ```bash
    git push origin main # or master, depending on your default branch name
    ```

## Example Exercises

Here are some ideas for what you can practice:

*   **Branching and Merging:**
    ```bash
    git checkout -b feature/my-new-feature
    # Make some changes in app.txt
    echo "Content for my new feature" >> app.txt
    git add .
    git commit -m "feat: implement my new feature"
    git checkout main
    git merge feature/my-new-feature
    git branch -d feature/my-new-feature
    ```

*   **Undoing a commit (Revert):**
    ```bash
    # Make a commit you later want to undo
    echo "Oops, this was a mistake." >> app.txt
    git add .
    git commit -m "bug: accidental change"
    # Then revert it, which creates a new commit that undoes the changes
    git revert HEAD
    ```

*   **Undoing a commit (Reset - use with caution!):**
    ```bash
    # Make a commit you want to entirely remove from history (only do this on unpushed commits!)
    echo "Temporary work." >> app.txt
    git add .
    git commit -m "temp: testing reset"
    # Reset the branch pointer, discarding the last commit and keeping changes in working directory
    git reset HEAD~1
    # Or discard changes completely (use with extreme caution!)
    # git reset --hard HEAD~1
    ```

Feel free to delete and re-clone the repository at any time if you want to start fresh with your Git practice!