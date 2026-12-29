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
This section is only for maintainers configuring this repository's release workflow. Users of the SDK or Docker image do not need to configure NuGet Trusted Publishing, Docker Hub authentication, or GitHub Actions secrets.

When a commit is pushed to `main`, GitHub Actions publishes the SDK version set in `src/SnsTestReceiver.Sdk/SnsTestReceiver.Sdk.csproj` to NuGet, builds/pushes a multi-platform Docker image tagged `latest` and with that version's major number, and creates a GitHub Release with generated notes. A pull-request workflow requires the SDK version to increase from `main` and checks that the assembly and file versions match it.

For repository maintainers setting up publishing:
- Configure NuGet Trusted Publishing on nuget.org for repository owner `ignas-sakalauskas`, repository `SnsTestReceiver`, and workflow file `publish.yml`. Leave the environment unset. Add the NuGet profile username (not email) as the repository Actions secret `NUGET_USER`.
- Add these repository Actions secrets for Docker Hub publishing:
  - `DOCKERHUB_USERNAME`: the Docker Hub account that owns `ignassakalauskas/sns-test-receiver`.
  - `DOCKERHUB_TOKEN`: a Docker Hub access token for that account.

The Docker Hub credentials are used only by GitHub Actions to publish images; they are not needed to pull or run the public image.

## Notes
- If you use a different programming language, you can still use the `SnsTestReceiver`, however you need to write your own SDK.

## Localstack 4.x
- Legacy 4.x Localstack is used because its the last version without the need to use subcription keys.
