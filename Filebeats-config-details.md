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


2019-01-06T00:01:06.006Z] [com.spring.filters.CustomFilter] [localhost-startStop-2] [28] [INFO ] inside filter destroy

%{TIMESTAMP_ISO8601:date}\s%{JAVACLASS:className}\s%{WORD:method}\s%{NUMBER:lineNumber}\s%{LOGLEVEL:logLevel}\s%{GREEDYDATA:message}

filter{
grok{
	match=>{"message"=>"\[%{TIMESTAMP_ISO8601:date}\]\s\[%{JAVACLASS:className}\]\s\[%{DATA:Thread}\]\s\[%{NUMBER:lineNumber}\]\s\[%{LOGLEVEL:logLevel}\s\]\s%{GREEDYDATA:message}"}
	}
}

\[%{TIMESTAMP_ISO8601:date}\]\s\[%{JAVACLASS:className}\]\s\[%{DATA:Thread}\]\s\[%{NUMBER:lineNumber}\]\s\[%{LOGLEVEL:logLevel}\s\]\s%{GREEDYDATA:message}

https://www.youtube.com/watch?v=FZeN_wIh_pM

(?<ClinetIP>[\[\w\s*\]]+)
\[%{TIMESTAMP_ISO8601:date}\]\s\[%{JAVACLASS:className}\]\s\[%{DATA:Thread}\]\s\[%{NUMBER:lineNumber}\]\s(?<ClinetIP>[\[\w\s?\]]+)\s%{GREEDYDATA:message}
With Regular Expression :
\[%{TIMESTAMP_ISO8601:date}\]\s\[%{JAVACLASS:className}\]\s\[%{DATA:Thread}\]\s\[%{NUMBER:lineNumber}\]\s\[(?<ClinetIP>[\w\s?]+)\]\s(?<message>[\w\s]+)

%{TIMESTAMP_ISO8601:date}\,%{NUMBER:lineNumber}\s\[%{DATA:Thread}\]\s(?<loggerName>[\w\s?]+)\s%{JAVACLASS:className}\s\-\s%{GREEDYDATA:message}

https://www.elastic.co/guide/en/elasticsearch/reference/current/_updates_to_policies_not_managing_indices.html

https://www.elastic.co/guide/en/elasticsearch/reference/current/index-lifecycle-management.html

 "%{TIMESTAMP_ISO8601:logTime}\[(?<logLevel>[\w\s?]+)\]\[%{DATA:Thread}\]\[\]\[(?<serviceClass>[\w\.?]+)\s%{JAVACLASS:className}\.(?<mothod>[\w]+)\(%{NUMBER:lineNumber}\)\]"
   "%{TIMESTAMP_ISO8601:logTime}\[(?<logLevel>[\w\s?]+)\]\[%{DATA:Thread}\]\[\]\[%{JAVAFILE:name}\s%{JAVACLASS:className}\.(?<mothod>[\w]+)\(%{NUMBER:lineNumber}\)\]"

https://www.tutorialkart.com/opennlp/apache-opennlp-tutorial/
https://opennlp.apache.org/docs/1.9.1/manual/opennlp.html#tools.namefind.recognition


X-pack-->for elasticsearch and kibana(Auth,graphs and sql query ....)

allocation?v
shards?v



https://stackoverflow.com/questions/10665096/how-to-add-external-jar-to-maven-webapp-project

https://stackoverflow.com/questions/21800726/using-spring-mvc-test-to-unit-test-multipart-post-request

https://serverfault.com/questions/311610/how-to-increase-the-size-of-http-post-request-in-websphere

https://www.ibm.com/support/knowledgecenter/SS4GSP_6.2.0/com.ibm.udeploy.tutorial.doc/topics/quickstart_createCompProcess.html