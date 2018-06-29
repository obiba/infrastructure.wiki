# Conventions

## Perform Release

1. Create a release branch and increment master version

```
mvn release:branch -DbranchName=magma-1.7.x
```

2. Switch to release branch and perform release

```
git checkout magma-1.17.x
mvn release:prepare release:perform
```