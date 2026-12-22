# Builds the SDK from source with its steps file under the Swift harness of the Flagsmith SDK
# behavioural spec. See https://github.com/Flagsmith/sdk-spec/tree/main/harness/swift
FROM docker.io/library/swift:6.4-noble@sha256:bebbd782deedca01bba833c13bc9c59fdedfe021d6ef297d257e2ea316998a64 AS build
WORKDIR /sdk
COPY . .
COPY --from=harness . /harness
RUN swift build --package-path /harness --configuration release \
    && cp "$(swift build --package-path /harness --configuration release --show-bin-path)/sdk-spec-harness" /usr/local/bin/

FROM docker.io/library/swift:6.4-noble-slim@sha256:4ac83d10b2403cabf73a006681de0b173b9cb6f9102239649bf7c8203615518f
COPY --from=build /usr/local/bin/sdk-spec-harness /usr/local/bin/
ENTRYPOINT ["sdk-spec-harness"]
