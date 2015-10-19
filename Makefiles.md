sample Makefile, with some Python specific logic
```
VERSION = $(shell cat VERSION)
SED = sed
ifeq ($(shell uname), Darwin)
	SED = gsed
endif

help:
	@echo "help"
	@echo "-------------------------------------------------------"
	@echo "make help     this help"
	@echo "make clean    remove temporary files"
	@echo "make test     run test suite"
	@echo "make release  prep a release and upload to PyPI"


gh-pages:
# delete and recreate the existing "gh-pages" branch
	git branch -D $@ 2>/dev/null || true
	git checkout -b $@
# create static files:
	grunt build
# add them to the repo (wouldn't normally do this)
	git add -f css/app.css
	git commit -m "deploy to $@"
# have to use `-f` because you're not deploying master:
	git push origin -f $@
	git checkout -
	git branch -D $@


# To bump versions, edit the `VERSION` file and then run `make version`, or
# programmatically: `echo "1.2.3" > VERSION && make version`
.PHONY: version
version:
	@$(SED) -i -r /version/s/[0-9.]+/$(VERSION)/ setup.py
	@$(SED) -i -r /__version__/s/[0-9.]+/$(VERSION)/ blahblahblah.py

# Release instructions
# 1. bump VERSION
# 2. run `make release`
# 3. `git push --tags origin master`
# 4. update release notes
release: clean version
	@git commit -am "bump version to v$(VERSION)"
	@git tag $(VERSION)
	@-pip install wheel > /dev/null
	python setup.py sdist bdist_wheel upload
```