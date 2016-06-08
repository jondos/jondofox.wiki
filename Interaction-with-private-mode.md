* The add-on only works if at least one private window or private tab is opened. That status is called **privacy-aware mode** or short: **PA-Mode**.
* The **default mode** - or short: **D-Mode** - is active if all private tabs/windows are closed. In this mode, all settings changed by the add-on are undone and it won't do anything at all (exceptions see below...).
* Exception: Config settings that only work after browser restart will be KEPT by the add-on, even  in D-Mode". They will be set right after installation of the add-on. These are called **fixed prefs** .
* All settings and functions of the add-on can be individually altered using about:config settings starting with "extensions.jondofox.". Thereby, it is easy to help users to display certain web pages that are not compatible with one or more of the settings or functions. We moreover introduce sets of **compatibility prefs** (or corresponding **compatibility modes**) that will disable certain protection features for the current set of tabs (or only for the active tab, where possible). When new tabs are opened, the safe settings restored. That will help the user to avoid possibly harming "trial-and-error" practices.
* Browser-settings may be "hard-linked" to "extensions.jondofox."-settings. That means, the "extensions.jondofox."-setting has the very same name as the corresponding browser setting, e.g. "extensions.jondofox.font.blacklist.underline_offset" is hard-linked to "font.blacklist.underline_offset". **We call that "shadow preference" or short: "shadow pref"**
 If a shadow pref "extensions.jondofox."-setting is changed in PA-Mode, the corresponding config setting is immediately altered to the new value of the "extensions.jondofox."-setting.
* In PA-Mode, if the user changes just a browser pref but not the corresponding shadow pref, he must get a security warning. Moreover: The user shall NOT be able to change browser prefs that need a browser restart without changing the corresponding shadow pref. That restriction is valid both in PA-Mode AND in D-Mode!
* The original browser prefs from D-Mode are fully restored after leaving the "privacy-aware" mode. For this purpose, their values are stored in config-settings starting with "extensions.jondofox.restore." 



These principles where inspired by the following add-on:
https://addons.mozilla.org/de/firefox/addon/private-browsing-proxy/

Consequences in code:
* We need a central function that returns if at least on private window/tab is open. JonDoFox function may check the return value "live" and decide whether they should do something or not.
* We need a background function to catch all "trigger events" when the user switched between PA-Mode and D-Mode. This function must sent or restore the config settings regarding the new mode right in the second when the change is done.
* We maybe need to specifically handle special cases likebrowser crash/browser restart. It is important that the browser is always in the right state regarding the mode, and that the user does not loose his personal config settings from D-Mode!