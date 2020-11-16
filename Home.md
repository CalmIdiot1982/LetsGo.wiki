Welcome to the LetsGo wiki!

steps to install prometheus on mac
``
1. Sudo brew install node_exporter
2. Sudo Launchctl load /Library/LaunchDaemons/com.prometheus.node_exporter.plist
3. Sudo launchctl start com.prometheus.node_exporter OR Sudo launchctl stop com.prometheus.node_exporter
4. Sudo launchctl list | grep com.prometheus.node_exporter
5. Curl http://localhost:9100/metrics
``

find network port status
* netstat -an -f inet -p tcp | grep '8500'
 
System wide
* /etc/environment List of unique assignments, allows references. Perfect for adding system-wide directories like /usr/local/something/bin to PATH variable or defining JAVA_HOME. Used by PAM and SystemD.
* /etc/environment.d/*.conf List of unique assignments, allows references. Perfect for adding system-wide directories like /usr/local/something/bin to PATH variable or defining JAVA_HOME. The configuration can be split into multiple files, usually one per each tool (Java, Go, NodeJS). Used by SystemD that by design do not pass those values to user login shells.
* /etc/xprofile Shell script executed while starting X Window System session. This is run for every user that logs into X Window System. It is * a good choice for PATH entries that are valid for every user like /usr/local/something/bin. The file is included by other script so use POSIX shell syntax not the syntax of your user shell.
* /etc/profile and /etc/profile.d/* Shell script. This is a good choice for shell-only systems. Those files are read only by shells in login mode.
* /etc/<shell>.<shell>rc. Shell script. This is a poor choice because it is single shell specific. Used in non-login mode.

User session
* ~/.pam_environment. List of unique assignments, no references allowed. Loaded by PAM at the start of every user session irrelevant if it is an X Window System session or shell. You cannot reference other variables including HOME or PATH so it has limited use. Used by PAM.
* ~/.xprofile Shell script. This is executed when the user logs into X Window System system. The variables defined here are visible to every X application. Perfect choice for extending PATH with values such as ~/bin or ~/go/bin or defining user specific GOPATH or NPM_HOME. The file is included by other script so use POSIX shell syntax not the syntax of your user shell. Your graphical text editor or IDE started by shortcut will see those values.
* ~/.profile, ~/.<shell>_profile, ~/.<shell>_login Shell script. It will be visible only for programs started from terminal or terminal emulator. It is a good choice for shell-only systems. Used by shells in login mode.
* ~/.<shell>rc. Shell script. This is a poor choice because it is single shell specific. Used by shells in non-login mode.