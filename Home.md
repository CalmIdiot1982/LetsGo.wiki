Welcome to the LetsGo wiki!

steps to install prometheus on mac
``
1. Sudo brew install node_exporter
2. Sudo Launchctl load /Library/LaunchDaemons/com.prometheus.node_exporter.plist
3. Sudo launchctl start com.prometheus.node_exporter OR Sudo launchctl stop com.prometheus.node_exporter
4. Sudo launchctl list | grep com.prometheus.node_exporter
5. Curl http://localhost:9100/metrics
``