# UPM Maven Plugin
[![Central](https://img.shields.io/maven-central/v/com.linked-planet.maven/upm-maven-plugin.svg?label=central)](https://central.sonatype.com/search?q=ktor-client-awesome-logging&namespace=com.linked-planet)
![Build Status](https://github.com/linked-planet/upm-maven-plugin/workflows/Maven/badge.svg)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Provides Maven goals to interact with Atlassian UPM REST API.

## Configuration
```
<plugin>
    <groupId>com.linked-planet.maven</groupId>
    <artifactId>upm-maven-plugin</artifactId>
    <version>VERSION</version>
    <configuration>
        <!-- mandatory parameters -->
        <baseUrl>https://jira.example.com</baseUrl>
        <username>admin</username>
        <password>admin</password>
        <!-- optional parameters -->
        <timeoutMillis>10000</timeoutMillis>
    </configuration>
</plugin>
```

### Authentication

Either `username`/`password` or `accessToken` must be configured. If your Jira instance
is behind SSO and does not support username/password login, use a Personal Access Token
instead:
```
<configuration>
    <baseUrl>https://jira.example.com</baseUrl>
    <accessToken>my-personal-access-token</accessToken>
</configuration>
```
If both are configured, `accessToken` takes precedence and `username`/`password` are ignored.

## Upload plugin JAR file
```
mvn upm:uploadPluginFile -DpluginKey="my-plugin" -DpluginFile="my-plugin-1.0.0.jar"
```
Plugin file path is either absolute or relative to `pom.xml` directory.

Before uploading, the cluster upgrade state (`/rest/api/2/cluster/zdu/state`) is checked.
The upload is aborted unless the state is `STABLE`, since installing plugins while Jira
Data Center is in upgrade mode can corrupt UPM state. If the state cannot be retrieved,
the upload is aborted as well. This requires a Jira Data Center instance and a user
with system administrator permissions.

### Optional parameters

| Parameter | Default value | Purpose |
| --------- | ------------- | ------- |
| waitForSuccessMillis | 60000 | How long to wait for installation success after file upload |

Note that we cannot detect whether the plugin failed to install for certain.
We can detect that it did not enable within the given `waitForSuccessMillis`.

## Trigger re-index
Atlassian Jira will complain if not re-indexed after changes to plugins.
The plugin therefore provides a command that can be used to re-index Jira after
plugin installation. Note however that in most cases, this is not necessary and
probably even a bad idea for busy sites.

Caveat: Reindex is pointless if triggered before plugin installation finishes.
To avoid this, use `waitForSuccessMillis` when uploading the plugin file.

```
mvn upm:reindex
```

### Optional parameters

| Parameter | Default value | Purpose |
| --------- | ------------- | ------- |
| waitForSuccessMillis | 60000 | How long to wait for reindex to finish; Build will still succeed if exceeded |
