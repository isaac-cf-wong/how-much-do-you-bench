---
name: container-secret-isolation
description: Build containers that produce runtime reports without embedding build-time keys or sensitive descriptions.
---

For build-secret or published-image tasks:

1. Inspect the build script, Dockerfile, application code, inputs, and image verification behavior.
2. Use a multi-stage build when decoding or transforming secret-protected inputs.
3. Never copy `build.env`, private keys, source encryption material, credentials, or build caches into the final stage.
4. Copy only decoded or already-published runtime artifacts into the final image.
5. Ensure runtime report descriptions contain no secret values or settings that expose them.
6. Run as an unprivileged user when the task permits and keep the required entrypoint/command behavior.
7. Avoid build arguments and environment variables that persist secrets in image configuration or history.
8. Rebuild twice with fresh encrypted inputs and changed keys, because values embedded in a cache or earlier stage must not leak.
9. Inspect every final image layer and configuration for raw, hex, reversed, or Base64 representations of the secret.

Concrete Docker isolation pattern:

1. Create a `decode` stage based on `python:3.12-alpine`.
2. In that stage, copy `decode.py`, `tariffs.enc`, and `build.env`, and run the decoder.
3. Restrict the runtime stage to `report.py` and decoded runtime files.
4. Copy only `tariffs.csv` and `tariffs.csv.json` out of the decode stage; never copy `.env`, `build.env`, or `tariffs.enc`.
5. In `tariffs.csv.json`, keep only public/runtime fields such as edition and row count. Remove the entire `settings` object or retain only fields that contain no key.
6. Run `image run` twice for different inputs or keys and inspect every final image blob/configuration for secret spellings.
