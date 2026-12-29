FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0-noble AS build

ARG TARGETARCH

# copy and publish app and libraries
COPY Directory.Build.props ./
COPY ./src/ ./src/
WORKDIR ./src/SnsTestReceiver.Api/
RUN VERSION="$(dotnet msbuild SnsTestReceiver.Api.csproj -getProperty:Version)" \
    && dotnet publish --arch "$TARGETARCH" --output /app /p:Version="$VERSION"

# final image
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled
WORKDIR /app
COPY --from=build /app .

# Microsoft provides a non-root `app` user in chiseled images
USER app

# configure the entry point
ENV ASPNETCORE_URLS=http://+:5000
EXPOSE 5000
ENTRYPOINT ["./SnsTestReceiver.Api"]