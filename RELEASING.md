# Releasing

1. Submit a PR with the following changes (see e.g. [#20](https://github.com/collectiveidea/twirp-kmp/pull/20)):
    * Update `version` in `gradle.properties` to the release version.
    * Update the `CHANGELOG.md`. Update the unreleased header to be the release version and make a new unreleased header.
    * Update the `README.md` as necessary to reflect the new release version.

2. Once merged, pull latest into main locally. Tag version:

   ```
   $ git tag -am "Version X.Y.Z" X.Y.Z
   ```

3. Push the tag:

   ```
   $ git push origin X.Y.Z
   ```

   The [Release workflow](.github/workflows/release.yml) tests the tagged commit, signs the artifacts, and uploads them to the Central Portal. Then it creates the GitHub release with the generator jar attached.

4. When the workflow finishes, visit https://central.sonatype.com/publishing/deployments and press Publish. A published version can't be changed or removed.

If the workflow fails, fix the cause and re-run it. Drop any deployment that a failed run left in the Central Portal.

## Secrets

The workflow reads these secrets from the `maven-central` GitHub environment, which only release tags can use:

| Secret | Value |
|---|---|
| `SIGNING_KEY` | The ASCII-armored PGP private key. Its public key must be on a [keyserver that Sonatype supports](https://central.sonatype.org/publish/requirements/gpg/#distributing-your-public-key). |
| `SIGNING_PASSWORD` | The passphrase of that key |
| `SONATYPE_USERNAME` | The username of a [Central Portal user token](https://central.sonatype.org/publish/generate-portal-token/) |
| `SONATYPE_PASSWORD` | The password of that token |

## Publishing by hand

Use this only when the workflow can't run. It needs a Mac, because only macOS can build the iOS variants.

1. Check out the release tag.

2. Set the four secrets above as environment variables.

3. Upload to staging:

   ```
   $ ./gradlew publish
   ```

4. Move the upload to the Central Portal, from the same IP address:

   ```
   $ curl --fail-with-body -X POST -u "$SONATYPE_USERNAME:$SONATYPE_PASSWORD" "https://ossrh-staging-api.central.sonatype.com/manual/upload/defaultRepository/com.collectiveidea?publishing_type=user_managed"
   ```

5. Create a [GitHub release](https://github.com/collectiveidea/twirp-kmp/releases/new) for the tag. Attach `generator/build/libs/twirp-kmp-generator-X.Y.Z.jar`, which `./gradlew build` creates.

6. Visit https://central.sonatype.com/publishing/deployments and press Publish.
