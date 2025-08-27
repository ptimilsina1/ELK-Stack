# Elastic Stack (ELK) Setup Guide

This guide walks you through installing and configuring the Elastic Stack (Elasticsearch, Kibana, and Filebeat) on a Linux system.

## Prerequisites

- Ubuntu/Debian-based Linux system
- Root or sudo privileges
- Java 8 or higher (Elasticsearch requirement)
- At least 4GB RAM recommended

## Step 1: Install and Configure Elasticsearch

### Add Elasticsearch Repository

First, add the Elasticsearch GPG key and repository:

```bash
# Add GPG key
sudo wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -

# Add repository
echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-8.x.list
```

### Install Elasticsearch

```bash
# Update package list
sudo apt-get update

# Install Elasticsearch
sudo apt-get install elasticsearch
```

**Important:** During installation, note the auto-generated password for the `elastic` user that appears in the output.

### Configure Elasticsearch Service

```bash
# Start Elasticsearch
sudo systemctl start elasticsearch

# Enable Elasticsearch to start at boot
sudo systemctl enable elasticsearch

# Check status
sudo systemctl status elasticsearch

# Stop Elasticsearch (if needed)
sudo systemctl stop elasticsearch
```

### Verify Elasticsearch Installation

```bash
# Test Elasticsearch is running
sudo curl https://localhost:9200/_cat/indices?v \
  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic
```

Enter the password when prompted.

## Step 2: Install and Configure Kibana

### Install Kibana

```bash
# Install Kibana
sudo apt-get install kibana
```

### Configure Kibana

Edit the Kibana configuration file:

```bash
sudo vi /etc/kibana/kibana.yml
```

Key configurations to modify:
- `server.host:` - Set to your server IP or "0.0.0.0" for all interfaces
- `elasticsearch.hosts:` - Ensure it points to your Elasticsearch instance
- `elasticsearch.username:` and `elasticsearch.password:` - Set credentials

### Manage Kibana Service

```bash
# Start Kibana
sudo systemctl start kibana

# Enable Kibana to start at boot
sudo systemctl enable kibana

# Check status
sudo systemctl status kibana

# Stop Kibana (if needed)
sudo systemctl stop kibana
```

## Step 4: Install and Configure Logstash

Logstash is a data processing pipeline that ingests data from multiple sources simultaneously, transforms it, and then sends it to Elasticsearch. It's particularly useful for parsing and enriching log data.

### Install Logstash

```bash
# Install Logstash
sudo apt-get install logstash
```

### Configure Logstash

Logstash uses pipeline configuration files to define how data flows through the system. These files are typically stored in `/etc/logstash/conf.d/`.

```bash
# Create a basic pipeline configuration
sudo nano /etc/logstash/conf.d/beats-pipeline.conf
```

**Sample Logstash Pipeline Configuration:**
```ruby
# Input section - receives data from Beats
input {
  beats {
    port => 5044
  }
}

# Filter section - processes and enriches the data
filter {
  # Parse syslog messages
  if [fields][logtype] == "syslog" {
    grok {
      match => { "message" => "%{SYSLOGTIMESTAMP:timestamp} %{IPORHOST:server} %{PROG:program}(?:\[%{POSINT:pid}\])?: %{GREEDYDATA:message}" }
      overwrite => [ "message" ]
    }
    
    date {
      match => [ "timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
    }
  }
  
  # Parse Apache access logs
  if [fields][logtype] == "apache" {
    grok {
      match => { "message" => "%{COMBINEDAPACHELOG}" }
    }
    
    date {
      match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
    }
    
    # Convert response code to integer
    mutate {
      convert => { "response" => "integer" }
      convert => { "bytes" => "integer" }
    }
  }
  
  # Parse Nginx access logs
  if [fields][logtype] == "nginx" {
    grok {
      match => { "message" => "%{NGINXACCESS}" }
    }
  }
  
  # Add GeoIP information for web logs
  if [clientip] {
    geoip {
      source => "clientip"
      target => "geoip"
    }
  }
  
  # Remove unnecessary fields
  mutate {
    remove_field => [ "agent", "ecs", "log", "input", "host" ]
  }
}

# Output section - sends processed data to Elasticsearch
output {
  elasticsearch {
    hosts => ["localhost:9200"]
    user => "elastic"
    password => "your-password-here"
    ssl => true
    cacert => "/etc/elasticsearch/certs/http_ca.crt"
    index => "logstash-%{+YYYY.MM.dd}"
  }
  
  # Optional: Output to stdout for debugging
  # stdout { codec => rubydebug }
}
```

### Create Additional Pipeline Configurations

**1. JSON Log Processing:**
```bash
sudo nano /etc/logstash/conf.d/json-pipeline.conf
```

```ruby
input {
  beats {
    port => 5045
  }
}

filter {
  if [fields][format] == "json" {
    json {
      source => "message"
    }
    
    # Parse timestamp if present
    if [timestamp] {
      date {
        match => [ "timestamp", "ISO8601" ]
      }
    }
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    user => "elastic"
    password => "your-password-here"
    ssl => true
    cacert => "/etc/elasticsearch/certs/http_ca.crt"
    index => "json-logs-%{+YYYY.MM.dd}"
  }
}
```

**2. Database Log Processing:**
```bash
sudo nano /etc/logstash/conf.d/database-pipeline.conf
```

```ruby
input {
  # Monitor MySQL slow query log
  file {
    path => "/var/log/mysql/mysql-slow.log"
    type => "mysql-slow"
    codec => multiline {
      pattern => "^# Time:"
      negate => true
      what => "previous"
    }
  }
  
  # Monitor PostgreSQL logs
  file {
    path => "/var/log/postgresql/postgresql-*.log"
    type => "postgresql"
  }
}

filter {
  if [type] == "mysql-slow" {
    grok {
      match => { "message" => "(?m)^# Time: %{TIMESTAMP_ISO8601:timestamp}.*?^# User@Host: %{USER:user}\[[^\]]+\] @ (?:(?<clienthost>\S*) )?\[(?<clientip>(?:%{IP})?)\].*?^# Query_time: %{NUMBER:query_time:float} Lock_time: %{NUMBER:lock_time:float} Rows_sent: %{NUMBER:rows_sent:int} Rows_examined: %{NUMBER:rows_examined:int}.*?(?:^use %{DATA:database};.*?)?^(?<query>(?:SELECT|INSERT|UPDATE|DELETE|REPLACE|CREATE|DROP|ALTER|CALL).*?)(?=^# Time:|^# Tcp port:|^$|\Z)" }
    }
    
    date {
      match => [ "timestamp", "yyyy-MM-dd HH:mm:ss" ]
    }
  }
  
  if [type] == "postgresql" {
    grok {
      match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} \[%{INT:pid}\] %{WORD:level}: %{GREEDYDATA:message}" }
      overwrite => [ "message" ]
    }
    
    date {
      match => [ "timestamp", "yyyy-MM-dd HH:mm:ss.SSS zzz" ]
    }
  }
}

output {
  if [type] == "mysql-slow" {
    elasticsearch {
      hosts => ["localhost:9200"]
      user => "elastic"
      password => "your-password-here"
      ssl => true
      cacert => "/etc/elasticsearch/certs/http_ca.crt"
      index => "mysql-slow-%{+YYYY.MM.dd}"
    }
  }
  
  if [type] == "postgresql" {
    elasticsearch {
      hosts => ["localhost:9200"]
      user => "elastic"
      password => "your-password-here"
      ssl => true
      cacert => "/etc/elasticsearch/certs/http_ca.crt"
      index => "postgresql-%{+YYYY.MM.dd}"
    }
  }
}
```

### Configure Logstash Settings

```bash
# Edit main Logstash configuration
sudo nano /etc/logstash/logstash.yml
```

**Key Logstash Settings:**
```yaml
# Node name
node.name: logstash-server

# Pipeline settings
pipeline.workers: 4
pipeline.batch.size: 125
pipeline.batch.delay: 50

# Path settings
path.data: /var/lib/logstash
path.logs: /var/log/logstash
path.settings: /etc/logstash

# Pipeline configuration path
path.config: /etc/logstash/conf.d/*.conf

# Reload configuration automatically
config.reload.automatic: true
config.reload.interval: 3s

# Log level
log.level: info

# JVM settings (adjust based on your system)
# These are set in /etc/logstash/jvm.options
```

### Configure JVM Settings

```bash
# Edit JVM options for Logstash
sudo nano /etc/logstash/jvm.options
```

**Sample JVM Configuration:**
```
# Initial and maximum heap size
-Xms1g
-Xmx1g

# GC settings for better performance
-XX:+UseG1GC
-XX:MaxGCPauseMillis=50
-XX:G1HeapRegionSize=16m

# Enable GC logging
-XX:+PrintGCDetails
-XX:+PrintGCTimeStamps
-XX:+PrintGCDateStamps
-XX:+PrintClassHistogram
-XX:+PrintTenuringDistribution
-XX:+PrintGCApplicationStoppedTime
```

### Manage Logstash Service

```bash
# Start Logstash
sudo systemctl start logstash

# Enable Logstash to start at boot
sudo systemctl enable logstash

# Check Logstash status
sudo systemctl status logstash

# Stop Logstash
sudo systemctl stop logstash

# Restart Logstash
sudo systemctl restart logstash
```

### Configure Beats to Send Data to Logstash

Now update your Beats configurations to send data to Logstash instead of directly to Elasticsearch:

**Update Filebeat Configuration:**
```bash
sudo nano /etc/filebeat/filebeat.yml
```

```yaml
# Comment out or disable Elasticsearch output
#output.elasticsearch:
#  hosts: ["localhost:9200"]

# Enable Logstash output
output.logstash:
  hosts: ["localhost:5044"]

# Add custom fields to identify log types
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/syslog
    - /var/log/auth.log
  fields:
    logtype: syslog
  fields_under_root: false

- type: log
  enabled: true
  paths:
    - /var/log/apache2/access.log
  fields:
    logtype: apache
  fields_under_root: false

- type: log
  enabled: true
  paths:
    - /var/log/nginx/access.log
  fields:
    logtype: nginx
  fields_under_root: false
```

### Test Logstash Configuration

```bash
# Test configuration syntax
sudo /usr/share/logstash/bin/logstash --config.test_and_exit --path.settings /etc/logstash

# Run Logstash in debug mode
sudo /usr/share/logstash/bin/logstash --path.settings /etc/logstash --config.reload.automatic --log.level debug
```

### Monitor Logstash Performance

```bash
# Check Logstash API for stats
curl -XGET 'localhost:9600/_node/stats?pretty'

# Check pipeline stats
curl -XGET 'localhost:9600/_node/stats/pipeline?pretty'

# Monitor Logstash logs
sudo tail -f /var/log/logstash/logstash-plain.log
```

### Verify Data Flow

```bash
# Check if Logstash indices are being created
curl -X GET "localhost:9200/_cat/indices/logstash-*?v" \
  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic

# Search for processed logs
curl -X GET "localhost:9200/logstash-*/_search?pretty&size=5" \
  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic
```

### Logstash Grok Patterns

Common Grok patterns for log parsing:

```ruby
# Custom patterns file
sudo nano /etc/logstash/patterns/custom_patterns
```

```
# Custom application patterns
MYAPP_TIMESTAMP %{YEAR}-%{MONTHNUM}-%{MONTHDAY} %{TIME}
MYAPP_LOGLEVEL (DEBUG|INFO|WARN|ERROR|FATAL)
MYAPP_LOGLINE %{MYAPP_TIMESTAMP:timestamp} \[%{MYAPP_LOGLEVEL:level}\] %{GREEDYDATA:message}
```

Use custom patterns in your pipeline:
```ruby
filter {
  grok {
    patterns_dir => ["/etc/logstash/patterns"]
    match => { "message" => "%{MYAPP_LOGLINE}" }
  }
}
```

## Step 5: Install and Configure Filebeat (Updated)

### Install Filebeat

```bash
# Install Filebeat
sudo apt-get install filebeat
```

### Configure Filebeat

Edit the Filebeat configuration file:

```bash
sudo vi /etc/filebeat/filebeat.yml
```

#### Key Configuration Sections:

**1. Filebeat Inputs Section:**
```yaml
#=========================== Filebeat inputs =============================
filebeat.inputs:
- type: log
  enabled: true  # Change from false to true
  paths:
    - /var/log/*.log
```

**2. Kibana Section:**
```yaml
setup.kibana:
  host: "localhost:5601"
```

**3. Elasticsearch Output Section:**
```yaml
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "your-password-here"
  ssl:
    certificate_authorities: ["/etc/elasticsearch/certs/http_ca.crt"]
```

### Setup and Start Filebeat

```bash
# Setup Filebeat (configure dashboards and index templates)
sudo filebeat setup -E "setup.kibana.host=localhost:5601"

# Start Filebeat
sudo systemctl start filebeat

# Enable Filebeat to start at boot
sudo systemctl enable filebeat

# Check status
sudo systemctl status filebeat
```

### Manage Filebeat Modules

```bash
# List available modules
sudo filebeat modules list

# List enabled modules
sudo ls /etc/filebeat/modules.d

# Enable system module
sudo filebeat modules enable system

# Edit system module configuration (optional)
sudo nano /etc/filebeat/modules.d/system.yml
```

## Step 4: Verification and Access

### Verify All Components

```bash
# Check Elasticsearch indices
sudo curl https://localhost:9200/_cat/indices?v \
  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic

# Check all services status
sudo systemctl status elasticsearch kibana filebeat
```

### Access Kibana Web Interface

1. Open your browser and navigate to: `http://YOUR_SERVER_IP:5601`
2. Login with:
   - **Username:** `elastic`
   - **Password:** [Password noted during Elasticsearch installation]

## Step 7: Complete Service Management (Updated)

### Stop All Services (Including Logstash and All Beats)

```bash
sudo systemctl stop elasticsearch kibana logstash filebeat metricbeat auditbeat packetbeat
```

### Start All Services (Including Logstash and All Beats)

```bash
sudo systemctl start elasticsearch kibana logstash filebeat metricbeat auditbeat packetbeat
```

### Restart All Services (Including Logstash and All Beats)

```bash
sudo systemctl restart elasticsearch kibana logstash filebeat metricbeat auditbeat packetbeat
```

### Check All Services Status

```bash
sudo systemctl status elasticsearch kibana logstash filebeat metricbeat auditbeat packetbeat
```

## Step 6: Install Additional Beats (Updated for Logstash)

The Elastic Stack includes several other "Beats" for collecting different types of data. Here's how to install and configure the most common ones:

### Metricbeat (System and Service Metrics)

Metricbeat collects metrics from your systems and services.

```bash
# Install Metricbeat
sudo apt-get install metricbeat

# Enable Metricbeat to start at boot
sudo systemctl enable metricbeat

# Configure Metricbeat
sudo nano /etc/metricbeat/metricbeat.yml
```

**Key Metricbeat Configuration (with Logstash option):**
```yaml
# Enable system module
metricbeat.modules:
- module: system
  metricsets:
    - cpu
    - load
    - memory
    - network
    - process
    - process_summary
  enabled: true
  period: 10s

# Option 1: Output directly to Elasticsearch
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "your-password-here"
  ssl:
    certificate_authorities: ["/etc/elasticsearch/certs/http_ca.crt"]

# Option 2: Output to Logstash for processing
#output.logstash:
#  hosts: ["localhost:5044"]

# Kibana setup
setup.kibana:
  host: "localhost:5601"
```

```bash
# Setup Metricbeat dashboards
sudo metricbeat setup -E "setup.kibana.host=localhost:5601"

# Start Metricbeat
sudo systemctl start metricbeat

# Check status
sudo systemctl status metricbeat
```

### Auditbeat (Security Events and File Integrity)

Auditbeat monitors file integrity and security events.

```bash
# Install Auditbeat
sudo apt-get install auditbeat

# Enable Auditbeat to start at boot
sudo systemctl enable auditbeat

# Configure Auditbeat
sudo nano /etc/auditbeat/auditbeat.yml
```

**Key Auditbeat Configuration:**
```yaml
# Enable modules
auditbeat.modules:
- module: auditd
  audit_rule_files: [ '${path.config}/audit.rules.d/*.conf' ]
  audit_rules: |
    # Watch for changes to system files
    -w /etc/passwd -p wa -k identity
    -w /etc/group -p wa -k identity
    -w /etc/shadow -p wa -k identity

- module: file_integrity
  paths:
  - /bin
  - /usr/bin
  - /sbin
  - /usr/sbin
  - /etc

# Output to Elasticsearch
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "your-password-here"
  ssl:
    certificate_authorities: ["/etc/elasticsearch/certs/http_ca.crt"]

# Kibana setup
setup.kibana:
  host: "localhost:5601"
```

```bash
# Setup Auditbeat dashboards
sudo auditbeat setup -E "setup.kibana.host=localhost:5601"

# Start Auditbeat
sudo systemctl start auditbeat

# Check status
sudo systemctl status auditbeat
```

### Packetbeat (Network Traffic Analysis)

Packetbeat captures network traffic and analyzes application layer protocols.

```bash
# Install Packetbeat
sudo apt-get install packetbeat

# Enable Packetbeat to start at boot
sudo systemctl enable packetbeat

# Configure Packetbeat
sudo nano /etc/packetbeat/packetbeat.yml
```

**Key Packetbeat Configuration:**
```yaml
# Network interface to monitor
packetbeat.interfaces.device: any

# Protocols to monitor
packetbeat.protocols:
- type: http
  ports: [80, 8080, 8000, 5000, 8002]

- type: mysql
  ports: [3306, 3307]

- type: pgsql
  ports: [5432]

- type: redis
  ports: [6379]

- type: mongodb
  ports: [27017]

# Output to Elasticsearch
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "your-password-here"
  ssl:
    certificate_authorities: ["/etc/elasticsearch/certs/http_ca.crt"]

# Kibana setup
setup.kibana:
  host: "localhost:5601"
```

```bash
# Setup Packetbeat dashboards
sudo packetbeat setup -E "setup.kibana.host=localhost:5601"

# Start Packetbeat
sudo systemctl start packetbeat

# Check status
sudo systemctl status packetbeat
```

### Other Useful Beats

Here are other Beats you might find useful:

```bash
# Heartbeat (Uptime monitoring)
sudo apt-get install heartbeat-elastic

# Winlogbeat (Windows event logs - for Windows systems)
# Not available on Linux

# Functionbeat (Serverless environments)
# Requires separate installation method
```

### Manage All Beats Services

```bash
# Check status of all Beats
sudo systemctl status filebeat metricbeat auditbeat packetbeat

# Stop all Beats
sudo systemctl stop filebeat metricbeat auditbeat packetbeat

# Start all Beats
sudo systemctl start filebeat metricbeat auditbeat packetbeat

# Restart all Beats
sudo systemctl restart filebeat metricbeat auditbeat packetbeat
```

### Verify Data Collection

```bash
# Check indices created by different Beats
sudo curl https://localhost:9200/_cat/indices?v \
  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic | grep -E "(filebeat|metricbeat|auditbeat|packetbeat)"
```

Expected indices:
- `filebeat-*` - Log data
- `metricbeat-*` - System and application metrics
- `auditbeat-*` - Security events and file integrity data
- `packetbeat-*` - Network traffic data

## Step 8: Log Management and Troubleshooting (Updated)

### Check All Service Logs (Including Logstash)

```bash
# Elasticsearch logs
sudo ls /var/log/elasticsearch/
sudo tail -f /var/log/elasticsearch/elasticsearch.log

# Kibana logs
sudo tail -f /var/log/kibana/kibana.log

# Logstash logs
sudo tail -f /var/log/logstash/logstash-plain.log
sudo tail -f /var/log/logstash/logstash-slowlog-plain.log

# Filebeat logs
sudo ls /var/log/filebeat/
sudo tail -f /var/log/filebeat/filebeat

# Metricbeat logs
sudo tail -f /var/log/metricbeat/metricbeat

# Auditbeat logs
sudo tail -f /var/log/auditbeat/auditbeat

# Packetbeat logs
sudo tail -f /var/log/packetbeat/packetbeat
```

### Common Configuration Files

- **Elasticsearch:** `/etc/elasticsearch/elasticsearch.yml`
- **Kibana:** `/etc/kibana/kibana.yml`
- **Logstash:** `/etc/logstash/logstash.yml` and `/etc/logstash/conf.d/*.conf`
- **Filebeat:** `/etc/filebeat/filebeat.yml`
- **Metricbeat:** `/etc/metricbeat/metricbeat.yml`
- **Auditbeat:** `/etc/auditbeat/auditbeat.yml`
- **Packetbeat:** `/etc/packetbeat/packetbeat.yml`

## Security Considerations

1. **Change default passwords** after installation
2. **Configure firewall rules** to restrict access to ports 9200 (Elasticsearch) and 5601 (Kibana)
3. **Enable SSL/TLS** for production environments
4. **Create dedicated users** for different applications instead of using the elastic superuser

## Additional User Management

You can create additional users through:
1. Kibana Web Portal (Stack Management > Security > Users)
2. Elasticsearch API
3. Command line tools

## Troubleshooting Tips

1. **Service won't start:** Check logs and ensure proper permissions
2. **Can't connect to Elasticsearch:** Verify certificates and credentials
3. **Kibana connection issues:** Check Elasticsearch connectivity and credentials
4. **Filebeat not sending data:** Verify output configuration and log file permissions

## Step 9: Install and Configure ElastAlert2

ElastAlert2 is a framework for alerting on anomalies, spikes, or other patterns of interest from data in Elasticsearch. It allows you to set up automated alerts based on Elasticsearch queries.

### Prerequisites for ElastAlert2

```bash
# Install Python 3.8 and virtualenv if not already installed
sudo apt-get update
sudo apt-get install python3.8 python3.8-venv python3-pip virtualenv
```

### Install ElastAlert2

```bash
# Create a virtual environment with Python 3.8
virtualenv -p /usr/bin/python3.8 elastalert2

# Activate the virtual environment
source ~/elastalert2/bin/activate

# Navigate to the ElastAlert2 directory
cd elastalert2

# Install ElastAlert2
pip install elastalert2
```

### Configure ElastAlert2

```bash
# Create the ElastAlert index in Elasticsearch
elastalert-create-index

# Copy the example configuration file
sudo mv config.yaml.example config.yaml

# Edit the main configuration file
sudo nano config.yaml
```

**Sample config.yaml configuration:**
```yaml
# The Elasticsearch hostname for metadata writeback
# Note that every rule can have its own Elasticsearch host
es_host: localhost

# The Elasticsearch port
es_port: 9200

# The AWS region if using AWS Elasticsearch Service
# aws_region: us-east-1

# The AWS profile to use. Optional. If not provided, will use the default profile
# aws_profile: default

# Optional URL prefix for Elasticsearch
#es_url_prefix: elasticsearch

# Connect with TLS to Elasticsearch
use_ssl: True

# Verify TLS certificates
verify_certs: True

# GET request with body is the default option for Elasticsearch.
# If it fails for some reason, you can pass 'GET', 'POST' or 'source'.
# See http://elasticsearch-py.readthedocs.io/en/master/connection.html?highlight=send_get_body_as#transport
# for details
#es_send_get_body_as: GET

# Option basic-auth username and password for Elasticsearch
es_username: elastic
es_password: your-elasticsearch-password

# Path to CA cert for Elasticsearch
ca_certs: /etc/elasticsearch/certs/http_ca.crt

# The index on which to store the rule's metadata
writeback_index: elastalert_status

# If an alert fails for some reason, ElastAlert will retry
# sending the alert until this time period has elapsed
alert_time_limit:
  days: 2

# The Elasticsearch hostname and port for metadata writeback
# Note that every rule can have its own Elasticsearch host
rules_folder: examples/rules

# How often ElastAlert will query Elasticsearch
# The unit can be anything from weeks to seconds
run_every:
  minutes: 1

# ElastAlert will buffer results from the most recent
# period of time, in case some log sources are not in real time
buffer_time:
  minutes: 15

# The maximum number of alerts to send per execution
max_query_size: 10000

# The maximum time between queries, defaults to buffer_time
max_threads: 10

# Optional URL prefix for Kibana, if you are using Kibana for viewing your logs
kibana_url: http://localhost:5601
```

### Create Alert Rules

Navigate to the rules directory and create your alert rules:

```bash
# Go to the examples/rules directory
cd examples/rules/

# Create a Slack test rule
sudo nano slack_test.yaml
```

**Sample slack_test.yaml rule:**
```yaml
# Alert when the rate of events exceeds a threshold

# (Required)
# Rule name, must be unique
name: JUSTME Alert Rule

# (Required)
# Type of alert.
# the frequency rule type alerts when num_events events occur with timeframe time
type: frequency

# (Required)
# Index to search, wildcard supported
index: filebeat-*

# (Required)
# Alert when this many documents matching the query occur within a timeframe
num_events: 3

# (Required)
# num_events must occur within this amount of time to trigger an alert
timeframe:
  hours: 1

# (Required)
# A list of Elasticsearch filters used for find events
# These filters are joined with AND and nested in a filtered query
# For more info: http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl.html
filter:
- query_string:
    query: "message:JUSTME"

# (Required)
# The alert is use when a match is found
alert:
- "slack"

# (required, slack specific)
# Slack webhook URL
slack_webhook_url: "https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK"

# (optional, slack specific)
slack_channel: "#alerts"
slack_username: "ElastAlert"
slack_emoji: ":ghost:"

# Alert subject for Slack
alert_subject: "ElastAlert: {0} Event(s) occurred in {1}"
alert_subject_args:
  - num_matches
  - hours

# Alert body for Slack
alert_text: |
  Found {0} events matching JUSTME in the last hour.
  
  Rule: {1}
  Time: {2}
alert_text_args:
  - num_matches  
  - rule.name
  - "@timestamp"

# Include fields in alert
include:
  - "@timestamp"
  - "message"
  - "host.name"
```

### Alternative Email Alert Rule

You can also create email alerts instead of Slack:

```bash
sudo nano email_test.yaml
```

```yaml
name: JUSTME Email Alert Rule
type: frequency
index: filebeat-*
num_events: 3
timeframe:
  hours: 1

filter:
- query_string:
    query: "message:JUSTME"

alert:
- "email"

# Email settings
smtp_host: smtp.gmail.com
smtp_port: 587
smtp_ssl: false
from_addr: your-email@gmail.com
smtp_auth_file: /path/to/smtp_auth_file.yaml

email:
- "alert-recipient@example.com"

alert_subject: "ElastAlert: {0} JUSTME Event(s) detected"
alert_subject_args:
  - num_matches

alert_text: |
  Found {0} events containing 'JUSTME' in the last hour.
  This may indicate suspicious activity.
  
  Time Range: {1} to {2}
alert_text_args:
  - num_matches
  - start_time
  - end_time
```

### Test and Run ElastAlert2

```bash
# Test the configuration
elastalert-test-rule examples/rules/slack_test.yaml --config config.yaml

# Run ElastAlert2 with a specific rule (for testing)
python -m elastalert.elastalert --verbose --rule examples/rules/slack_test.yaml --config config.yaml

# Generate test log entries to trigger the alert
sudo logger -t JUSTME "Test alert!!"
sudo logger -t JUSTME "Another test alert!!"
sudo logger -t JUSTME "Third test alert!!"
```

### Run ElastAlert2 as a Service

For production use, create a systemd service:

```bash
# Create service file
sudo nano /etc/systemd/system/elastalert2.service
```

```ini
[Unit]
Description=ElastAlert2
After=elasticsearch.service

[Service]
Type=simple
User=elastalert
Group=elastalert
WorkingDirectory=/home/elastalert/elastalert2
Environment=PATH=/home/elastalert/elastalert2/bin
ExecStart=/home/elastalert/elastalert2/bin/python -m elastalert.elastalert --config /home/elastalert/elastalert2/config.yaml --verbose
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
# Create elastalert user
sudo useradd -r -s /bin/false elastalert
sudo chown -R elastalert:elastalert ~/elastalert2

# Enable and start the service
sudo systemctl daemon-reload
sudo systemctl enable elastalert2
sudo systemctl start elastalert2
sudo systemctl status elastalert2
```

### Common ElastAlert2 Rule Types

**1. Frequency Rule** - Alerts when X events occur in Y time
```yaml
type: frequency
num_events: 5
timeframe:
  minutes: 10
```

**2. Spike Rule** - Alerts when event rate increases
```yaml
type: spike
spike_height: 2
spike_type: up
timeframe:
  minutes: 15
```

**3. Flatline Rule** - Alerts when no events occur
```yaml
type: flatline
threshold: 1
timeframe:
  hours: 1
```

**4. Any Rule** - Alerts on any match
```yaml
type: any
```

### Monitoring ElastAlert2

```bash
# Check ElastAlert2 logs
tail -f /var/log/elastalert/elastalert.log

# Check ElastAlert2 status in Elasticsearch
curl -X GET "localhost:9200/elastalert_status/_search?pretty" \
  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic

# View ElastAlert2 rules status
curl -X GET "localhost:9200/elastalert_status/_search?q=rule_name:slack_test&pretty" \
  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic
```

---

**Note:** Remember to replace placeholder values like Slack webhook URLs, email addresses, and passwords with your actual configuration values.