## Se descargó el agente `.jar` oficial de JMX Exporter y se ubicó dentro del contenedor de Tomcat en un directorio accesible, cumpliendo con el requisito de integración
```
wget [https://repo1.maven.org/maven2/io/prometheus/jmx/jmx_prometheus_javaagent/0.19.0/jmx_prometheus_javaagent-0.19.0.jar](https://repo1.maven.org/maven2/io/prometheus/jmx/jmx_prometheus_javaagent/0.19.0/jmx_prometheus_javaagent-0.19.0.jar) -O /opt/tomcat/jmx_prometheus_javaagent.jar
```

## Se creó un archivo de configuración en formato YAML para indicarle al agente cómo procesar y formatear las métricas recopiladas
```
lowercaseOutputLabelNames: true
lowercaseOutputName: true
rules:
  - pattern: ".*"
```

## Se modificaron las variables de entorno de Tomcat para que la JVM arranque incluyendo el agente de JMX Exporter en el puerto 9404
```
export CATALINA_OPTS="$CATALINA_OPTS -javaagent:/opt/tomcat/jmx_prometheus_javaagent.jar=9404:/opt/tomcat/prometheus-jmx.yaml"
```

## Se ejecuta curl http://localhost:9404/metrics
```
# HELP jmx_exporter_build_info A metric with a constant '1' value labeled with the version of the JMX exporter.
# TYPE jmx_exporter_build_info gauge
jmx_exporter_build_info{version="0.20.0",name="jmx_prometheus_javaagent",} 1.0
# HELP jvm_memory_pool_allocated_bytes_total Total bytes allocated in a given JVM memory pool. Only updated after GC, not continuously.
# TYPE jvm_memory_pool_allocated_bytes_total counter
jvm_memory_pool_allocated_bytes_total{pool="Code Cache",} 1.5600384E7
jvm_memory_pool_allocated_bytes_total{pool="PS Eden Space",} 1.0219043184E10
jvm_memory_pool_allocated_bytes_total{pool="PS Old Gen",} 3.243268E7
jvm_memory_pool_allocated_bytes_total{pool="PS Survivor Space",} 2.4577456E7
jvm_memory_pool_allocated_bytes_total{pool="Compressed Class Space",} 2920656.0
jvm_memory_pool_allocated_bytes_total{pool="Metaspace",} 2.5879304E7
...
...
...
# HELP jmx_config_reload_failure_created Number of times configuration have failed to be reloaded.
# TYPE jmx_config_reload_failure_created gauge
jmx_config_reload_failure_created 1.780308196825E9
# HELP jmx_config_reload_success_created Number of times configuration have successfully been reloaded.
# TYPE jmx_config_reload_success_created gauge
jmx_config_reload_success_created 1.780308196824E9
# HELP jvm_memory_pool_allocated_bytes_created Total bytes allocated in a given JVM memory pool. Only updated after GC, not continuously.
# TYPE jvm_memory_pool_allocated_bytes_created gauge
jvm_memory_pool_allocated_bytes_created{pool="Code Cache",} 1.780308197582E9
jvm_memory_pool_allocated_bytes_created{pool="PS Eden Space",} 1.780308197575E9
jvm_memory_pool_allocated_bytes_created{pool="PS Old Gen",} 1.780308197582E9
jvm_memory_pool_allocated_bytes_created{pool="PS Survivor Space",} 1.780308197582E9
jvm_memory_pool_allocated_bytes_created{pool="Compressed Class Space",} 1.780308197582E9
jvm_memory_pool_allocated_bytes_created{pool="Metaspace",} 1.780308197582E9
```
**Se confirman los logs de django-prometheus**

## Se agregó el target de tomcat:9404 en el prometheus.yml para que lo detectara
```
- job_name: "tomcat"
  static_configs:
    - targets: ["tomcat:9404"]
```
