# Khatavani documentation preview

This public repository is being prepared for the documentation site. It does
not replace the existing site or manage its custom domain.

The manually triggered workflow builds the `develop` documentation from
`pawancse/khatavani` and publishes a preview under `/khatavani-pages/dev/`.
Only documentation build output is published. Do not put credentials, private
application data, or lifecycle scripts in this repository.

While the source repository is public, the workflow can read it using the
default GitHub token. Before making the source repository private, an owner
must configure `DOCS_SOURCE_TOKEN` as a repository secret with read-only
contents access limited to the source repository, and verify a run using that
credential by selecting `require_source_token` in the workflow. Never commit or
share the credential. While the source is public, a successful run does not
prove that the token has been granted access to the repository after it becomes
private; verify its repository selection and permissions separately.

The preview base path is not suitable for the existing custom domain. Moving
the live site requires a separately reviewed cutover, a `/dev/` production
build, verification of Pages and branch protections under the account plan,
and explicit approval for any custom-domain or DNS change.
