[![Released Version][maven-img]][maven]

# OpenTracing Feign Instrumentation

> **Deprecated:** this project is no longer maintained and will be archived.
> OpenTracing has been superseded by [OpenTelemetry](https://opentelemetry.io/), and Feign now ships
> tracing support in [feign-micrometer](https://github.com/OpenFeign/feign/tree/master/micrometer)
> through `MicrometerObservationCapability`. Please migrate to it.

## Migrating

Replace `feign-opentracing` with `feign-micrometer` and a Micrometer Tracing bridge.
Use `micrometer-tracing-bridge-otel` for OpenTelemetry, or `micrometer-tracing-bridge-brave` for Brave/Zipkin:

```xml
<dependency>
  <groupId>io.github.openfeign</groupId>
  <artifactId>feign-micrometer</artifactId>
  <version>13.19</version>
</dependency>
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
  <version>1.8.0</version>
</dependency>
```

Before:

```java
import feign.Feign;
import feign.opentracing.TracingClient;

GitHub github = Feign.builder()
    .client(new TracingClient(feignCompatibleClient, tracer))
    .target(GitHub.class, "https://api.github.com");
```

After:

```java
import feign.Feign;
import feign.micrometer.MicrometerObservationCapability;
import io.micrometer.observation.ObservationRegistry;
import io.micrometer.tracing.Tracer;
import io.micrometer.tracing.handler.PropagatingSenderTracingObservationHandler;
import io.micrometer.tracing.propagation.Propagator;

ObservationRegistry observationRegistry = ObservationRegistry.create();
observationRegistry.observationConfig()
    .observationHandler(new PropagatingSenderTracingObservationHandler<>(tracer, propagator));

GitHub github = Feign.builder()
    .client(feignCompatibleClient)
    .addCapability(new MicrometerObservationCapability(observationRegistry))
    .target(GitHub.class, "https://api.github.com");
```

`tracer` and `propagator` are the `Tracer` and `Propagator` created by the bridge you picked.
`PropagatingSenderTracingObservationHandler` creates a client span for each request and injects the
trace context into the outgoing headers.

With Spring Boot the `ObservationRegistry` and tracing handlers are auto-configured once a bridge is on
the classpath, so inject the `ObservationRegistry` bean and pass it to `MicrometerObservationCapability`.

See the [feign-micrometer README](https://github.com/OpenFeign/feign/tree/master/micrometer) for the
observation name, key values and how to customize them with a `FeignObservationConvention`.

### HystrixFeign

There is no replacement for `TracingConcurrencyStrategy` in this repository. Hystrix itself is in
maintenance mode; trace context propagation across threads is handled by the Micrometer Tracing bridge
together with [Micrometer Context Propagation](https://github.com/micrometer-metrics/context-propagation).

## Legacy usage

OpenTracing instrumentation for Feign client. This instrumentation creates a client span for each outgoing request.

### Feign
```java
Feign feign = Feign.builder()
    .client(new TracingClient(feignCompatibleClient, tracer))
    .build();

```

### HystrixFeign
```java
TracingConcurrencyStrategy.register();
```
and create feign client like it is described above.

## Development
```shell
./mvnw clean install
```

## Release
Follow instructions in [RELEASE](RELEASE.md)

   [maven-img]: https://img.shields.io/maven-central/v/io.github.openfeign.opentracing/feign-opentracing.svg?maxAge=2592000
   [maven]: http://search.maven.org/#search%7Cga%7C1%7Cfeign-opentracing
