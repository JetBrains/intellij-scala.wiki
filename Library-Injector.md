## Setting up the project

* Insert into `project/plugins.sbt`:
```Scala
addSbtPlugin("org.jetbrains" % "sbt-idea-plugin" % "2.2.4")
```
* define IDEA version you wish to build against, add plugin dependency and disable cross-paths
```Scala
ideaBuild in ThisBuild := "181.4203.519"
ideaExternalPlugins += IdeaPlugin.Id("Scala", "org.intellij.scala")
crossPaths := false
```

* set project name to your library name with an "-ijext" suffix and version to your library version

* enable extensions loading under `File | Settings | Languages & Frameworks | Scala | Extensions`

## Available extension points

- [`ScalaMacroTypeable`](https://github.com/JetBrains/intellij-scala/blob/ebb937570cdaadac9e8b74e2b3bd79de9e01b195/scala/scala-impl/src/org/jetbrains/plugins/scala/lang/macros/evaluator/ScalaMacroTraits.scala) - provide return types for whitebox macro - [example](https://github.com/JetBrains/intellij-scala/blob/ebb937570cdaadac9e8b74e2b3bd79de9e01b195/scala/scala-impl/src/org/jetbrains/plugins/scala/lang/macros/evaluator/impl/ShapelessMaterializeGeneric.scala#L15)
- [`ScalaMacroExpandable`](https://github.com/JetBrains/intellij-scala/blob/ebb937570cdaadac9e8b74e2b3bd79de9e01b195/scala/scala-impl/src/org/jetbrains/plugins/scala/lang/macros/evaluator/ScalaMacroTraits.scala) - provide expansions for whitebox macro - [example](https://github.com/JetBrains/intellij-scala/blob/ebb937570cdaadac9e8b74e2b3bd79de9e01b195/scala/scala-impl/src/org/jetbrains/plugins/scala/lang/macros/evaluator/impl/ShapelessProductArgs.scala#L35)
- [`SyntheticMembersInjector`](https://github.com/JetBrains/intellij-scala/blob/e786675a239be513f66070797898c38cf9e0a7d2/scala/scala-impl/src/org/jetbrains/plugins/scala/lang/psi/impl/toplevel/typedef/SyntheticMembersInjector.scala#L22) - inject members into classes\objects\traits - [example](https://github.com/JetBrains/intellij-scala/blob/cb982abc94dcbd9897a1aeadd58f0f49eec500bb/scala/scala-impl/src/org/jetbrains/plugins/scala/lang/psi/impl/toplevel/typedef/MonocleInjector.scala#L10)
- [`BundledInspectionBase`](https://github.com/JetBrains/intellij-scala/blob/7721e3dbf5a73acb4f95f8f9fd75100ef94b9048/scala/scala-impl/src/org/jetbrains/plugins/scala/codeInspection/bundled/BundledInspectionBase.scala#L10) - custom code inspections
- more to come  

## Manifest
An example manifest goes like this:
```
<intellij-compat>
    <name>Shapeless support</name>
    <description>This provides type inference for shapless macros</description>
    <version>3.2.2-1</version>
    <vendor>JetBrains</vendor>
    <ideaVersion since-build="2018.1.0" until-build="2018.2.0">
        <extension interface="org.jetbrains.plugins.scala.lang.macros.evaluator.ScalaMacroTypeable"
                   implementation="org.jetbrains.shapeless.ShapelessMaterializeGeneric">
            <description>Support for Generic macro</description>
        </extension>
    </ideaVersion>
</intellij-compat>
```
Where:
* `since-version` and `until-version` stand for versions of IntelliJ IDEA on which given injector should be loaded
* `interface` attribute of `extension` tag basically specifies an extension point in Scala plugin
* `implementation` attribute specifies an actual class of your injector which will be loaded by plugin
* note that there can be multiple `ideaVersion` sections if you wish to support multiple versions of IDEA as well as multiple `extension` sections inside `ideaVersion`

## Usage
After opening a project of modifying libraries, Scala plugin will search for libraries via ivy using the patterns specified in "Settings -> Scala -> Extensions -> Manage search patterns"

If such libraries have been found and have a valid injector manifest, Scala plugin will then notify the user that one can activate code analysis extensions provided by the library and suggest enabling them.

## Example project
There is a sample project that one can import and play with [here](https://github.com/mutcianm/ijext-sample-project)