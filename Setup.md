## Gradle

```groovy
repositories {
    mavenCentral()
    maven { url = 'https://repo.redlance.org/public' }
    maven { url = 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}

dependencies {
    implementation "io.github.doesa50hit:dicelib:1.0.0"
    implementation "com.zigythebird.playeranim:PlayerAnimationLibNeo:1.1.6+mc.1.21.1"
    implementation "software.bernie.geckolib:geckolib-neoforge-1.21.1:4.9.3"
}
```

## neoforge.mods.toml

```toml
[[dependencies.yourmodid]]
modId = "dicelib"
type = "required"
versionRange = "[1.0.0,)"
ordering = "AFTER"
side = "BOTH"
```

## Commands

The [Command Framework](Command-Framework) reads argument names from your method parameters, so compile with
`-parameters`:

```groovy
tasks.withType(JavaCompile).configureEach { options.compilerArgs << '-parameters' }
```

