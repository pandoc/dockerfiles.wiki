Extracted from comments in #137, until such a time as this is fully automated:

For all steps, have this exported first:

```console
$ export PANDOC_VERSION=2.13
```

- [ ] Once the new release is out, run:

  ```console
  $ WITHOUT_CITEPROC=t WITHOUT_CROSSREF=t make ubuntu-freeze-file alpine-freeze-file
  ```

- [ ] Commit the results.

  ```console
  $ git add {alpine,ubuntu}/freeze/pandoc-$PANDOC_VERSION.project.freeze
  $ git commit -m "Create release=$PANDOC_VERSION"
  $ gh pr create --fill --draft
  ```

- [ ] Wait for a compatible pandoc-crossref version to be released, then:

  ```console
  $ WITHOUT_CITEPROC=t WITHOUT_CROSSREF=t make ubuntu-freeze-file alpine-freeze-file
  ```

- [ ] Add the new requirements (without changing any that have determined before)

  ```console
  $ git add -p
  $ git commit --ammend
  $ git reset --hard
  $ git push --force
  ```

- [ ] Update the README with the latest version info (this should be automated or the readme reworded so it isn't necessary to manually intervene)

- [ ] After merging and once CI finished, run:

  ```console
  $ make push-as-latest
  ```