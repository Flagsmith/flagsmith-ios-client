# Builds the SDK from source with its steps file under the Swift harness of the Flagsmith SDK
# behavioural spec. See https://github.com/Flagsmith/sdk-spec/tree/main/harness/swift
FROM docker.io/library/swift:6.1-noble@sha256:2f011429ef0f255f22fab7f0860c613a669b7d770ac69d2477c8d76df724288e AS build
WORKDIR /sdk
COPY . .
COPY --from=harness . /harness
RUN swift build --package-path /harness --configuration release \
    && cp "$(swift build --package-path /harness --configuration release --show-bin-path)/sdk-spec-harness" /usr/local/bin/

FROM docker.io/library/swift:6.1-noble-slim@sha256:2c70e5565d5fdddd4fae9024f634ec769cac2dc62cdb4a2fc759764b289e244d
COPY --from=build /usr/local/bin/sdk-spec-harness /usr/local/bin/
ENTRYPOINT ["sdk-spec-harness"]
