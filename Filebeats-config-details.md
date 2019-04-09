Welcome to the ELK-Stack wiki!

Filebeats input configurations

Step 1)enable input type (ex log...)
     i) - type: log
     ii) enabled: true
     iii) paths:
    - C:/apps/myapps/logs/spring.log

Step 2) configuration for multi line options(by default filebeat read single line at a time)
       If you want to merge multiple lines to single entry in filebeat.
      i)# Mutiline can be used for log messages spanning multiple lines. This is common
  # for Java Stack Traces or C-Line Continuation

  # The regexp Pattern that has to be matched. The example pattern matches all lines starting with [
  multiline.pattern: '^\[[0-9]{4}-[0-9]{2}-[0-9]{2}'

  # Defines if the pattern set under pattern should be negated or not. Default is false.
  multiline.negate: true

  # Match can be set to "after" or "before". It is used to define if lines should be append to a pattern
  # that was (not) matched before or after or as long as a pattern is not matched based on negate.
  # Note: After is the equivalent to previous and before is the equivalent to to next in Logstash
  multiline.match: after

https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-input-log.html

https://github.com/rahulsinghai/elasticsearch-ingest-attachment-plugin-example

https://www.elastic.co/guide/en/logstash/6.0/logstash-config-for-filebeat-modules.html#parsing-system

https://github.com/logstash-plugins/logstash-patterns-core/tree/master/patterns



