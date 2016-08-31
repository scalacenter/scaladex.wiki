## How come my project is not indexed ?

### Supported Repositories

We currently only support Bintray and Maven Central partially via JCenter. JCenter will be able to find artifacts on Maven Central that was previously resolved for a developper (think repository proxy). You can try to resolve your project artifacts via the [JCenter repository](http://jcenter.bintray.com/). For example with sbt:

```scala
resolvers := Resolver.jcenterRepo
libraryDependencies += "com.example" %% "foo" % "1.2.3"
```

### Invalid poms

See https://github.com/sbt/sbt/issues/2566

### Missing scmInfo / Not on Github

We group projects by github url (organization/repository). We find this information in the scm tag. Create a PR against [claims.json](https://github.com/scalacenter/scaladex-data/blob/master/claims.json) to associate releases with projects in case you published without a scm tag.

