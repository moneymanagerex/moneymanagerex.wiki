1. Delete the relevant section from the .gitmodules file.  The section would look similar to:
~~~~~~
[submodule "3rd/mongoose"]
	path = 3rd/mongoose
	url = https://github.com/cesanta/mongoose.git
~~~~~~
2. Stage the .gitmodules changes via command line using:
~~~~~~
	git add .gitmodules	
~~~~~~
3. Delete the relevant section from .git/config, which will look like:
~~~~~~
[submodule "3rd/mongoose"]
	url = https://github.com/cesanta/mongoose.git
~~~~~~
4. Run:	
~~~~~~
	git rm --cached 3rd/mongoose	
~~~~~~
5. Delete the now untracked submodule files:
~~~~~~
	rd /S /Q 3rd\mongoose	
~~~~~~
6. 
~~~~~~
	git submodule add --force https://github.com/cesanta/mongoose.git 3rd/mongoose
~~~~~~
7. revert changes for the .gitmodules file:
~~~~~~
	git checkout -- .gitmodules	
~~~~~~
8. Update the submodule to specific tag:
~~~~~~
	cd 3rd\mongoose
	git reset --hard 6.5 
~~~~~~
9. Finally just commit the changes:
~~~~~~
git commit -m "fix(mongoose): upgrade to v 6.5"
git push -u origin master
~~~~~~