Welcome to the LetsGo wiki!

steps to install prometheus on mac
``
Sudo brew install node_exporter
Sudo Launchctl load /Library/LaunchDaemons/com.prometheus.node_exporter.plist
Sudo launchctl start com.prometheus.node_exporter OR Sudo launchctl stop com.prometheus.node_exporter
Sudo launchctl list | grep com.prometheus.node_exporter
Curl http://localhost:9100/metrics
``