FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS build

ARG TARGETARCH
ARG VERSION=4.1.7

# copy and publish app and libraries
COPY ./src/ ./src/
WORKDIR ./src/SnsTestReceiver.Api/
RUN dotnet publish --arch $TARGETARCH --output /app /p:Version=$VERSION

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