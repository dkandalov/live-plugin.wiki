 - **"intellijeval" package renamed to "liveplugin"**. The reason is that "intellijeval" was a random name which didn't communicate the purpose of the plugin. Renaming will probably affect only PluginUtil imports. After installation LivePlugin will suggest to do find-and-replace for all plugins to use new package. Look for message in **Event Log**. (If you have something really valuable in plugins folder, please do a backup.)
 - **plugins are initialised in background thread**. The main reason is to avoid blocking UI. As a result implicit "event" variable is not passed to scripts anymore (it probably wasn't very useful anyway).
 - **experimental support for Scala and Clojure plugins** (plugin.scala and plugin.clj; see LivePlugin Toolwindow -> Settings -> Languages Support). It's based on scala/clojure repl and is limited to one file. Please note that Scala might need more permgen space that IntelliJ has by default, increase it if needed. 

Scala plugin example: https://gist.github.com/dkandalov/5921340

Clojure plugin example: https://gist.github.com/dkandalov/5943754