## TL;DR
* Write a manifest describing your injector
* Give it a name of "intellij-compat.xml" and put inside META-INF folder in your library jar
* Put injector source files alongside with the manifest

## Manifest
An example manifest goes like this:
```
<intellij-compat>
    <scala-plugin since-version="2016.2.1" until-version="2016.3.0">
        <psi-injector interface="org.jetbrains.plugins.scala.lang.psi.impl.toplevel.typedef.SyntheticMembersInjector"
         implementation="com.foo.bar.Implementation">
            <source>META-INF/Implementation.scala</source>
            <source>META-INF/Foo.scala</source>
        </psi-injector>
    </scala-plugin>
</intellij-compat>
```
Where:
* `since-version` and `until-version` stand for versions of Scala plugin on which given injector should be loaded
* `interface` attribute of `psi-injector` tag basically specifies an extension point in Scala plugin
* `implementation` attribute specifies an actual class of your injector which will be loaded by plugin
* `source` tags are used to specify source root paths(or single source files) for your injector to be compiled
* note that there can be multiple `scala-plugin` sections if you wish to support multiple versions of IDEA as well as multiple `psi-injector` sections inside `scala-plugin`

## Usage
After opening a project of modifying libraries, Scala plugin will scan for libraries with a "intellij-compat.xml" file.

If this file exists and is a valid injector manifest, Scala plugin will then notify the user that one can activate code analysis extensions provided by the library and suggest reviewing sources of the injector to decide whether to use it or not.

If user accepts the code, it will then be compiled and saved to the injector cache.
Compiled injectors can be managed from the "Extensions" tab on Scala plugin settings page.

## Known issues
* XML - this will likely be replaced by SBT if performance drops are negligible enough
* injectors are currently managed on per-jar basis rather than per-injector