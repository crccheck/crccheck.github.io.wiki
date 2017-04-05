NOTE: This is really out of date. I keep Makefile snippets in https://github.com/crccheck/yoyo/tree/master/snippets now

sample Makefile, with some Python specific logic.

NOTE: there should be hard tabs in here but the Markdown processing turns them into spaces.

```
VERSION := $(shell cat VERSION)
SED = sed
ifeq ($(shell uname), Darwin)
	SED = gsed
endif

help: ## Shows this help
	@echo "$$(grep -h '#\{2\}' $(MAKEFILE_LIST) | sed 's/: #\{2\} /	/' | column -t -s '	')"

install: ## Install requirements
	@[ -n "${VIRTUAL_ENV}" ] || (echo "ERROR: This should be run from a virtualenv" && exit 1)
	pip install -r requirements.txt

requirements.txt: ## Regenerate requirements.txt
requirements.txt: requirements.in
	pip-compile $< > $@

# TODO use prerequisites
gh-pages: ## Publish to the Github Pages branch
# Delete and recreate the existing "gh-pages" branch
	git branch -D $@ 2>/dev/null || true
	git checkout -b $@
# Create static files:
	grunt build
# Add them to the repo (wouldn't normally do this)
	git add -f css/app.css
	git commit -m "deploy to $@"
# Ot's ok to force push here:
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