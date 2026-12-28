# cfd-lite-ci

Public CI workflows only. Source lives in the private `yfzoyz/cfd-lite` repo;
workflows check it out with the `CFD_LITE_PAT` Actions secret
(fine-grained PAT, Contents read-only on cfd-lite) and run build/smoke/
compat/named-test/musl jobs. Test tunnel variables come from the source
repo's `.ci/test-tunnel.env` and are masked before use; logs never print
tokens or test hostnames.

Trigger: Actions -> build -> Run workflow (optional `ref` input).
