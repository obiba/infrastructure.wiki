## Perform Release

### Library

Follow the example of releasing magma 1.17.0:

1. Create a release branch and increment master version

```
mvn release:branch -DbranchName=magma-1.17.x
```

2. Switch to release branch and perform release

```
git checkout magma-1.17.x
mvn release:prepare
```

> * release version: `1.17.0`
> * release tag: `1.17.0`
> * new development version: `1.17-SNAPSHOT`

3. Let [Travis-ci](https://travis-ci.org/obiba/) build and deploy the tag to [Bintray maven repository](https://bintray.com/obiba/maven)

4. Clean-up

```
find . | grep releaseBackup$ | xargs rm
rm release.properties
```

### Application

1. Create a release branch and increment master version

```
mvn release:branch -DbranchName=opal-2.11.x
```

2. Switch to release branch and perform release

```
git pull
git checkout opal-2.11.x
mvn release:prepare
```

> * release version: `2.11.0`
> * release tag: `2.11.0`
> * new development version: `2.11-SNAPSHOT`

3. Let [Travis-ci](https://travis-ci.org/obiba/) build and deploy the tag to [Bintray maven repository](https://bintray.com/obiba/maven) + make the GitHub release with application packages

4. Clean-up

```
find . | grep releaseBackup$ | xargs rm
rm release.properties
```

5. Deploy Debian application package to [Bintray debian repository](https://bintray.com/obiba/deb) 

> * create a bintray application version
> * download debian file from GitHub release
> * enter: distribution name is *all*, component name is *main* and architecture name is *all*
> * upload debian file
> * save and publish

6. Deploy RPM application package to [Bintray RPM repository](https://bintray.com/obiba/rpm)

> * create a bintray application version
> * download rpm file from GitHub release
> * upload rpm file
> * save and publish

Alternative Script to deploy to bintray
```
#!/bin/bash
APP=mica2
VERSION=4.4.3

wget https://github.com/obiba/${APP}/releases/download/${VERSION}/${APP}-${VERSION}-1.noarch.rpm
curl -u<tonnom>:<tonmotdepasse> -XPUT https://obiba.jfrog.io/artifactory/rpm-local/ -T ${APP}-${VERSION}-1.noarch.rpm
wget https://github.com/obiba/${APP}/releases/download/${VERSION}/${APP}_${VERSION}_all.deb
curl -u<tonnom>:<tonmotdepasse> -XPUT "https://obiba.jfrog.io/artifactory/debian-local/pool/${APP}_${VERSION}_all.deb;deb.distribution=all;deb.component=main;deb.architecture=all" -T ${APP}_${VERSION}_all.deb
```

7. Recalculate RPM repository signing, because of a bug in Bintray. Follow the [Schedule Metadata Calculation](https://bintray.com/docs/api/#calc_metadata) instructions:

```
curl -u<username>:<token> -XPOST "https://api.bintray.com/calc_metadata/obiba/rpm"
```

8. Update the corresponding docker with the new application version/branch

9. Update the download links in the corresponding [obiba.org](https://www.obiba.org) application download page.

10. Publish [the release news on obiba.org](https://www.obiba.org/pages/news/).

### Plugin

Follow the example of releasing opal-datasource-readr 1.0.0:

1. Create a release branch and increment master version

```
mvn release:branch -DbranchName=opal-datasource-readr-1.0.x
```

2. Switch to release branch and perform release

```
git pull
git checkout opal-datasource-readr-1.0.x
mvn release:prepare
```

> * release version: `1.0.0`
> * release tag: `1.0.0`
> * new development version: `1.0-SNAPSHOT`

3. Let [Travis-ci](https://travis-ci.com/obiba/) build and deploy the GitHub release with plugin package

4. Clean-up

```
find . | grep releaseBackup$ | xargs rm
rm release.properties
```

5. Update [plugins index](https://github.com/obiba/plugins/blob/gh-pages/plugins.json) manually.

6. Verify that all works in your local instance of the application that hosts the plugin.

7. Update the corresponding application docker with the installation of the released plugin.

### R Package

Follow the example of releasing opalr 1.0.0:

0. Ensure system dependencies

```
sudo apt-get install texinfo texlive-fonts-extra
```

1. Build and check package for CRAN

```
R CMD build opalr
R CMD check --as-cran opalr_1.0.0.tar.gz
```

2. Submit to CRAN

Fix any issues reported by [CRAN Submit](https://cran.r-project.org/submit.html).

3. Delpoy in OBiBa CRAN

The [OBiBa CRAN](https://cran.obiba.org/) are [GH pages](https://github.com/obiba/cran/tree/gh-pages). Use the *Makefile* to update site.