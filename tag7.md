# PR conflict
git switch -c test-konflikt
notepad README.md
git commit -am "Titel A"
git switch main
notepad README.md
git commit -am "Titel B"
git merge test-konflikt