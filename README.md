# SnsTestReceiver
Simple API to receive and manage AWS SNS test notifications. It could be very useful in integration tests to assert if AWS SNS subscribers are receiving the expected notifications. The introductional blog post can be found [here](https://ignas.me/tech/snstestreceiver-introduction/).

## Setup

The setup consists of 3 simple steps.

### 1. Pull the Docker image
Add the following into your `docker-compose.yml` file:
```
  sns-test-receiver:
    image: ignassakalauskas/sns-test-receiver:latest
    container_name: sns-test-receiver
    environment:
      - AWS_DEFAULT_REGION=eu-west-1
      - AWS_ACCESS_KEY_ID=xx
      - AWS_SECRET_ACCESS_KEY=xx
    ports:
      - "5000:5000"
```
### 2. Setup SNS subscriber
Add `SnsTestReceiver` as SNS subscriber using HTTP protocol. For example, when using Localstack and AWS CLI:
```
awslocal sns create-topic --name api-notifications
awslocal sns subscribe --topic-arn "arn:aws:sns:eu-west-1:000000000000:notifications" --protocol http --notification-endpoint http://sns-test-receiver:5000/messages
```

### 3. Install the SDK
Install the [SnsTestReceiver.Sdk](https://www.nuget.org/packages/SnsTestReceiver.Sdk/) NuGet package into your test project.
```
dotnet add package SnsTestReceiver.Sdk
```

## Examples
See `example` folder.

## Publishing (repository maintainers)
When a commit is pushed to `main`, GitHub Actions publishes the SDK to NuGet, pushes a multi-platform Docker image tagged `latest` and with the SDK's major version, and creates a GitHub Release. Users of the SDK and public Docker image do not need to configure publishing credentials.

Repository maintainers must configure NuGet Trusted Publishing for repository owner `ignas-sakalauskas`, repository `SnsTestReceiver`, and workflow file `publish.yml` (leave the environment unset), then add the NuGet profile username as the `NUGET_USER` repository Actions secret. Docker publishing also requires the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`; these are used only by GitHub Actions to push the public image.

## Notes
- If you use a different programming language, you can still use the `SnsTestReceiver`, however you need to write your own SDK.

## Localstack 4.x
- Legacy 4.x Localstack is used because its the last version without the need to use subcription keys.
