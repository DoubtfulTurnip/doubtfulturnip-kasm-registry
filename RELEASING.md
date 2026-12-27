# Releasing the Kasm registry

This is a source-based registry. The `1.1` default branch is the upstream Kasm registry template/schema line, **not** a semantic version of these registry contents. Existing Kasm installs continue to use the registry's GitHub Pages URL and the compatibility metadata in `workspaces/`.

For intentional, meaningful source/configuration revisions, use an explicit GitHub Release tagged `vMAJOR.MINOR.PATCH`. Do not tag ordinary documentation changes, routine dependency-only merges, or every automated rebuild. Do not tag the registry just to make a download button appear.

## Release checklist

1. Review the exact merged commit on the `1.1` branch. Identify the user-facing change and choose an independent SemVer bump (patch for fixes, minor for compatible additions, major for an incompatible change).
2. Confirm required GitHub checks passed and validate the generated registry and compatibility metadata.
3. Confirm redistribution permission for all material in the source archive, including template code, logos and other assets. The upstream template instructions describe creating public registries but do not provide a standalone repository-wide licence. Epagneul redistribution rights and individual asset rights remain unverified; do not describe a complete distributable snapshot until those questions are resolved.
4. Review the effect of a new tag on existing workflow triggers before creating it. A source release must not rebuild or republish container images merely to create the release. If workflow behaviour needs changes to avoid that side effect, review them separately and do not bypass gates.
5. Publish an intentional GitHub Release on the exact commit and provide plain-language release notes with changes, compatibility and limitations. The automatically generated source archives are sufficient when redistribution is confirmed. Do not attach container tarballs or duplicate the live registry as a binary download.
6. Reopen the release and verify the tag targets the reviewed commit, source archive links work, and normal registry access is unaffected.

Container images are managed independently in the [companion image repository](https://github.com/DoubtfulTurnip/kasm-custom-images). A registry version and a Kasm image compatibility tag are different things. Preserve the existing compatibility metadata.

Until these checks can be met, use the normal registry URL and review the commit history rather than publishing a release that suggests verified redistribution rights.
