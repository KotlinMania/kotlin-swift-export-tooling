# Immutable release procedure

1. Run the manual `ci.yml` workflow at the final PR revision. It rebuilds twice,
   checks the actual POM's complete worker closure, audits the packaged SDK helper,
   and executes the pinned real Native/Swift consumer. Preserve every raw log.
2. Merge the PR through GitHub, then run that same workflow on exact merged main.
   Both runs must succeed on identical source trees. A source change requires a
   new final-revision check.
3. Use the matching verified `distribution-a` from CI or reproduce it locally.
   `verification/release-artifacts.json` must match every byte.
4. Production releases publish **only through CI and tag creation** (`release: [released]` in `.github/workflows/publish.yml`), using GitHub Actions repository secrets installed by:

   ```sh
   python3 /Volumes/stuff/Projects/kotlinmania/tools/scaffold/maintenance/setup_publish_secrets.py KotlinMania/kotlin-swift-export-tooling
   ```

   Create the matching `v<version>` GitHub release on verified `main`: `publish.yml` reproduces the release twice, runs all producer checks, invokes `tools/producer publish-ci` (signing via in-memory PGP, uploading to Sonatype Central Portal, polling until `PUBLISHED`, and waiting for Maven Central availability), and then runs `tools/producer verify-published` to cryptographically verify the independently retrieved Central artifacts and detached `.asc` signatures.
5. After `publish.yml` succeeds, verify independently from Maven Central:

   ```sh
   tools/producer verify-published --output build/central-retrieval
   ```

   Verify each detached signature against the existing trusted signing public key as well as the recorded checksums. Retain the public key fingerprint and verification result. The retrieval script checks contents/checksums and preserves signatures; signature presence alone is not cryptographic proof.
6. Hand the immutable Maven coordinate, six checksums, helper invocation, SDK
   audit and exact CI/retrieval receipts to the existing consumer owners. The
   ByteArray update requires Byteorder's three unchanged real Swift cases with
   the published bytes, followed by that repository's final release gates. The
   ProcMacro2 three-case regression remains required by this tooling's CI.
   Neither consumer acceptance nor broader selection follows automatically
   from the producer fixtures.
## Local validation install (not a publication)

`./gradlew publishToMavenLocal -PdistributionDirectory=build/distribution-a`
uses the standard `maven-publish` flow (as serde-kotlin) to install the six
verified artifacts into the local Maven
repository — default `~/.m2/repository`, or an isolated absolute path via
`-Dmaven.repo.local`. When no local distribution exists, the build first
retrieves the published release artifacts from Maven Central and verifies
each byte against the same frozen fingerprints, so the bare command works
without a local reproduction. A `verifyDistribution` gate then runs: the receipt
against the frozen `verification/release-artifacts.json` fingerprints, every
file byte-for-byte by checksum, and the POM identity; the deep archive and
licensing audits run in the Java release pipeline and the Gradle gate
(`tools/producer check-distribution`), and the frozen fingerprints are only
written after those pass. The generated POM is replaced with the frozen
verified POM bytes so the install is byte-identical to the audited release.
Consumers resolve the local repository restricted to `io.github.kotlinmania`
(`mavenLocal()` under the same `maven.repo.local` path). This exists only for
consumer validation of the exact release bytes; it is not a publication,
produces no release evidence, and never replaces step 4 above or the
independent Central retrieval checks.
