## Perform Release

Follow the example of releasing magma 1.17.0

1. Create a release branch and increment master version

```
mvn release:branch -DbranchName=magma-1.17.x
```

2. Switch to release branch and perform release

```
git checkout magma-1.17.x
mvn release:prepare
```

3. Let [Travis-ci](https://travis-ci.org/obiba/) build and deploy the tag to [Bintray maven repository](https://bintray.com/obiba/maven) + make the GitHub release with application packages

4. Deploy application packages to [Bintray debian repository](https://bintray.com/obiba/deb) and [Bintray RPM repository](https://bintray.com/obiba/rpm)