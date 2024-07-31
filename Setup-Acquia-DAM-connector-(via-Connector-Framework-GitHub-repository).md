This page contains all information needed to setup Acquia connector from Github in your environment

## Setup repository

1. Prepare environment

-   [Node v20](https://nodejs.org/en) is installed
    > node -v # to check existing node version
-   [Yarn v1.22.19](https://classic.yarnpkg.com/lang/en/docs/install/) is installed
    > yarn -v # to check existing yarn version

2. Clone [repository](https://github.com/chili-publish/studio-connector-framework)
3. Install dependencies via `yarn install` command in the root of cloned repository

## Install connector cli

Check if you have latest version of our connector CLI package installed:

```bash
connector-cli -v
```

If not available, install it globally via:

```bash
npm install @chili-publish/connector-cli -g
```

To check that you setup repo and CLI correctly perform info command from the root of the repository directory:

```bash
connector-cli info src/connectors/acquia 
```

where `src/connectors/acquia` is a path to the connector relatively to the root of the repository directory


## Publish connector

To publish or update connector consider to use `connector-cli publish ...` command

Connector has two required runtime settings that needs to be specified during `publish` command

- `BASE_URL` is API base url of Acquia backend (Usually it's `https://api.widencollective.com`)
- `PREVIEW_BASE_URL` is base URL for assets preview (Usually it's `https://<sitename>.widen.com`, i.e. my Acquia instance is available on https://chiligrafx.acquiadam.com, so `PREVIEW_BASE_URL` equals to `https://chiligrafx.widen.com`)

Additionally, consider to specify these URLs as `--proxyOption.allowedDomains`

Final command call might look following:

- For Sandbox environment:

```bash
connector-cli publish src/connectors/acquia \
   -n "GivenConnectorName" \
   -b https://<ENVIRONMENT NAME>.chili-publish-sandbox.online/grafx \
   -e <ENVIRONMENT NAME> \
   -ro BASE_URL=https://api.widencollective.com \
   -ro PREVIEW_BASE_URL=https://<sitename>.widen.com \
   --proxyOption.allowedDomains api.widencollective.com \
   --proxyOption.allowedDomains <sitename>.widen.com \
```

- For Production environment

```bash
connector-cli publish src/connectors/acquia \
   -n "GivenConnectorName" \
   -b https://<ENVIRONMENT NAME>.chili-publish.online/grafx \
   -e <ENVIRONMENT NAME> \
   -ro BASE_URL=https://api.widencollective.com \
   -ro PREVIEW_BASE_URL=https://sitename.widen.com \
   --proxyOption.allowedDomains api.widencollective.com \
   --proxyOption.allowedDomains sitename.widen.com \
```

## Configure authentication

To be able properly work with connector authentication configuration is required. The connector supports following authentication types

- `staticKey` [recommended for output generation - `server` authorization usage]
- `oAuth2AuthorizationCode` (aka. User Impersonation) [recommended for Studio integration - `browser` authorization usage]
- `oAuth2ResourceOwnerPassword` [recommended for output generation - `server` authorization usage]

```bash
connector-cli set-auth src/connectors/acquia ...
```

IMPORTANT: 
 - For `oAuth2ResourceOwnerPassword` you should specify `bodyFormat` as `applicationJson` to work properly
 - For `oAuth2AuthorizationCode` you should provide `specCustomization` with following values:
    ```json
    "specCustomization": {
      "requestContentType": "applicationJson",
      "codeParameterName": "authorization_code"
    }
    ```

### Example of --auth-data-file for `oAuth2ResourceOwnerPassword`

```json
{
  "name": "arbitrary-string-identification-name",
  "clientId": "DAMoAuth2ClientId",
  "clientSecret": "DAMoAuth2ClientSecret",
  "username": "DAMUsername",
  "password": "DAMPassword",
  "tokenEndpoint": "https://<site>/api/rest/oauth/token",
  "scope": "",
  "bodyFormat": "applicationJson"
}
```

### Example of --auth-data-file for `oAuth2AuthorizationCode`

```json
{
  "name": "arbitrary-string-identification-name",
  "clientId": "DAMoAuth2ClientId",
  "clientSecret": "DAMoAuth2ClientSecret",
  "scope": "",
  "authorizationServerMetadata": {
    "authorization_endpoint": "https://<site>/allowaccess",
    "token_endpoint": "https://api.widencollective.com/v2/oauth/access-token",
    "token_endpoint_auth_methods_supported": ["client_secret_post"]
  },
  "specCustomization": {
    "requestContentType": "applicationJson",
    "codeParameterName": "authorization_code"
  }
}
```

