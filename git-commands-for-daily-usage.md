## git commands for daily usage

<table>
  <tr bgcolor="#FFFFFF">
    <th align="left">git clone </th>
    <th>copy a git repository</th>
    <th><a target="new" href="http://git-scm.com/book/en/Git-Basics-Getting-a-Git-Repository#Cloning-an-Existing-Repository">book</a></th>
    <th><a target="new" href="http://git-scm.com/docs/git-clone">git clone</a> &nbsp;</th>
  </tr>
  <tr>
    <th><a target="new" href="https://git-scm.com/book/en/v2/Git-Branching-Rebasing">Git Book: Rebasing</a></th>
    <th><a target="new" href="https://git-scm.com/docs/git-rebase">git rebase</a></th>
  </tr>
</table>
<br>

git clone https://github.com/moneymanagerex/moneymanagerex mmex

git submodule update --init

git reset --hard<br>
git reset --mixed

git log --all --pretty=format:"%h %cd %s (%an)" --since='7 days ago'

### Branches
git checkout -b vomikan_dev

git push origin vomikan_dev

git checkout master

git branch -D vomikan_dev

git push origin --delete vomikan_dev

### Submodule update:
cd ChartNew.js
git checkout master
git pull origin master
Now go back to the main project, stage the submodule and commit that:
~~~~~
cd ..
git add ChartNew.js
git commit -m "Updating the submodule 'ChartNew.js' to the latest version"
~~~~~
Now push your new version of the main project:
~~~~~
git push origin master
~~~~~
### Tags
~~~~~
git tag -l
git tag -a v1.2.8 -m "ver. 1.2.8 release"
git push origin v1.2.8
~~~~~
