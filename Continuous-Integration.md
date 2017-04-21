# About

This project uses [Travis CI](https://travis-ci.org/) for generating Linux builds and [Appveyor](https://www.appveyor.com/) for generating Windows builds.

On a successful Travis build in `master`, the repo tag `latest` is reset to master. This automatically triggers a Travis and Appveyor build for the `latest` tag. When tags build successfully, the built binaries are pushed to [releases](https://github.com/KhronosGroup/COLLADA2GLTF/releases).

## Permissions

In order to do this seamlessly, Travis and Appveyor need to be able to make changes to your repositories. We can give them permission to do so by generating encrypted access tokens which can be safely placed into the publicly viewable build configurations without exposing real passwords and authentication tokens.

## Generating your own secure tokens

If you want to set up CI for your own fork, you can follow these instructions to generate your own secure tokens.

### Travis

Travis has a general purpose [tutorial](https://docs.travis-ci.com/user/encryption-keys/) on generating encryption keys that you may also find useful, as well as information about [deployment](https://docs.travis-ci.com/user/deployment/releases/) to GitHub releases.

1. [Install Ruby](https://www.ruby-lang.org/en/downloads/)
2. Install the Travis CLI in Ruby
  * `gem install travis`
3. Generate a personal access token for deploying to releases
  * On GitHub, go to your account settings
  * Under developer settings, select `Personal Access Tokens`
  * Click the `Generate new token` button
  * Give your token a description, and for OAuth scope, select either `repo` or `public_repo`
  * Click the `Generate token` button
  * Copy the token to your clipboard 
4. Encrypt the token with the Travis CLI
  * `travis encrypt <token> --add deploy.api-key`
5. Replace the key in `.travis.yml`
  * Set `deploy:api_key:secure:<encrypted_token>`
  * Don't lose the raw token, you need it later for Appveyor, or else you will have to generate a new token
6. Generate a personal access token for modifying the `latest` tag
  * Follow the steps in **3**, but this time for scope, select `write:repo_hook`
7. Encrypt the token for the variable `$GH_TOKEN`
  * `travis encrypt GH_TOKEN=<token>`
8. Update the `.travis.yml` configuration
  * In `after_success`, see the block `if [ "$TRAVIS_BRANCH" == "master" ]`
  * In the last line of this block, change the url to match your fork (e.g. `github.com/KhronosGroup/COLLADA2GLTF` -> `github.com/MyUsername/COLLADA2GLTF`)
  * Set `env:global:secure:<encrypted_token>`
  * **DO NOT** replace the variable `${GH_TOKEN}` with your token in `after_success`. This variable is set as a global environment variable when travis decrypts the key we just added

**Optional**: You could potentially generate one token with both OAuth scopes. I chose to separate them since Appveyor doesn't need `write:repo_hook` permissions.

### Appveyor

Appveyor has information about [deployment](https://www.appveyor.com/docs/deployment/github/) to GitHub releases which you may find helpful.

1. Copy the `repo` or `public_repo` token you generated for Travis. (If you didn't do this, or you need a new token, follow [Travis](#travis) step **3**)
2. After signing into Appveyor, in the account drop-down, select `Encrypt data` under `Tools`
3. Paste your token into the form and encrypt it
4. Replace the key in `appveyor.yml`
  * `deploy:auth_token:secure:<encrypted_token>`
