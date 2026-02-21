# Konflux Reproducibility Experiment
This repository contains a small local experiment I performed to understand
why container builds from identical source can produce different image digests.

The purpose of this work is to:

- Reproduce non-deterministic container builds locally
- Inspect the OCI image structure
- Identify the exact source of entropy
- Test whether fixing the build timestamp improves reproducibility

This is a minimal, focused experiment intended to isolate timestamp-related
metadata differences in OCI images.
---
## Environment

System: Ubuntu  
Tools used:
- buildah
- jq
- git
---

## Containerfile Used

I intentionally used a minimal deterministic example:

```
FROM alpine:3.19
RUN echo "hello world" > /hello.txt
```

The RUN instruction does not depend on time and should produce identical
filesystem content across builds.

---

## Experiment 1 — Two Default Builds

Two builds were performed using `--no-cache`:

```
buildah bud --no-cache -t repro:test .
buildah push repro:test oci:results/oci1

buildah bud --no-cache -t repro:test .
buildah push repro:test oci:results/oci2
```

### Comparing OCI Blob Digests

```
sha256sum results/oci1/blobs/sha256/* | sort > default1.txt
sha256sum results/oci2/blobs/sha256/* | sort > default2.txt
diff default1.txt default2.txt
```

### Observation

- The base filesystem layer blob was identical.
- The config blob digest differed.
- The manifest digest differed.

This means the overall image was not reproducible,
even though the filesystem content was the same.

---

## Root Cause Investigation

To determine what changed:

1. Extract manifest digest from `index.json`
2. Extract config digest from the manifest
3. Compare the two config JSON blobs

Example comparison:

```
jq . <config_blob_1> > config1.json
jq . <config_blob_2> > config2.json
diff config1.json config2.json
```

### Result

The only meaningful difference between the two config files was:

```
"created": "<timestamp>"
```

The `created` timestamp differed between builds.

This timestamp difference caused:

- Different config digest
- Different manifest digest
- Different final image digest

The filesystem layer itself remained unchanged.

---

## Experiment 2 — Fixed Timestamp

To test mitigation, I rebuilt using a fixed epoch:

```
EPOCH=1700000000

buildah bud --no-cache --timestamp $EPOCH -t repro:test .
buildah push repro:test oci:results/oci3

buildah bud --no-cache --timestamp $EPOCH -t repro:test .
buildah push repro:test oci:results/oci4
```

### Comparison

```
diff results/fixed1.txt results/fixed2.txt
diff -r results/oci3 results/oci4
```

### Result

No differences were observed.

The two OCI layouts were byte-identical.

---

## Findings

From this minimal example:

1. The filesystem layer can be deterministic.
2. Default Buildah behavior injects a dynamic `created` timestamp.
3. That timestamp alone is sufficient to change the final image digest.
4. Supplying `--timestamp` removes this specific entropy source.
---

## Why This Matters

This experiment confirms that timestamp metadata
is one concrete and reproducible source of entropy.

---

## Next Steps

Planned follow-up work:

- Introduce `RUN date` to demonstrate layer-level entropy
- Evaluate `SOURCE_DATE_EPOCH`
- Compare behavior with Docker builds
- Study timestamp propagation in Tekton tasks

