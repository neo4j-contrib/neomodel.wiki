We should really automate some of this.

1. Get the latest code:

```
$ git checkout master
$ git pull
```

2. Get the tag of the last release

```
$ git describe --abbrev=0 --tags
```

3. Inspect the changes since then and update the Changelog

``
$ git log 3.2.9...
$ vi Changelog
``

Change log format like so

```
Version <NEW_VERSION_HERE> 2018-10-04                                                  
 * Add check for wiping db on test run - Athanasios
 * Correct function name in doc string - Henry Jordan
```

4. Update the version number in setup.py

```
$ vi setup.py
```

5. Commit the changes, tag and push

```
$ git commit -a -m "<VERSION_NUMBER> release"
$ git tag <VERSION_NUMBER>
$ git push --tags
```