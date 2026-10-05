name: Copy File

on:
  workflow_dispatch: # Allows you to run this manually from the Actions tab
  push:
    branches: [ main ] # Runs automatically when you push to main

jobs:
  copy-file-job:
    runs-on: ubuntu-latest
    permissions:
      contents: write # Grants permission to commit changes back to the repo

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Copy file
        run: |
          cp path/to/source.txt path/to/destination.txt

      - name: Commit and push changes
        run: |
          git config --global user.name "github-actions[bot]"
          git config --global user.email "github-actions[bot]@users.noreply.github.com"
          git add path/to/destination.txt
          git diff --quiet && git diff --staged --quiet || git commit -m "Automated file copy"
          git push