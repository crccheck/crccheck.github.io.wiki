sample Makefile, with some Python specific logic
```
VERSION = 0.0.0

help:
	@echo "help"
	@echo "-------------------------------------------------------"
	@echo "make help     this help"
	@echo "make clean    remove temporary files"
	@echo "make test     run test suite"
	@echo "make release  prep a release and upload to PyPI"


gh-pages:
# delete and recreate the existing "gh-pages" branch
	-git branch -D gh-pages 2>/dev/null
	git checkout -b gh-pages
# create static files:
	grunt build
# add them to the repo (wouldn't normally do this)
	git add -f fuckinga.*
	git commit -m "deploy to gh-pages"
# have to use `-f` because you're not deploying master:
	git push origin -f gh-pages
	git checkout -
	git branch -D gh-pages

version:
	@sed -i -r /version/s/[0-9.]+/$(VERSION)/ setup.py
	@sed -i -r /__version__/s/[0-9.]+/$(VERSION)/ blahblahblah.py

# Release instructions
# 1. bump VERSION above
# 2. run `make release`
# 3. `git push --tags origin master`
# 4. update release notes
release: clean version
	@git commit -am "bump version to v$(VERSION)"
	@git tag $(VERSION)
	@-pip install wheel > /dev/null
	python setup.py sdist bdist_wheel upload
```