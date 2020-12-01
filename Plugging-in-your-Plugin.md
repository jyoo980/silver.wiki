New plugins will not be enabled by default in the standard build of silicon, so you'll need to make a change [here](https://github.com/jyoo980/silver/blob/master/src/main/scala/viper/silver/frontend/SilFrontend.scala#L110). 

```Scala
  // Add another entry here for whatever plugin you want to include in the build
  private val defaultPlugins: Seq[String] = Seq(
    "viper.silver.plugin.standard.termination.TerminationPlugin",
    "viper.silver.plugin.standard.predicateinstance.PredicateInstancePlugin",
  )
```

Once this is done, run `sbt compile` from the root of the `silicon` directory and you should now have a version of Viper that runs your plugin.