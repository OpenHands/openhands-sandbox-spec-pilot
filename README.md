# OpenHands Enterprise Sandbox Spec pilot

The pilot brings E2B, Kubernetes Agent Sandbox, and private Windows EC2 desktops into the same Sandbox Spec picker. A new session uses the provider configured for its selected spec. The control plane records the provider so existing sessions can send pause, resume, and delete requests to the right backend.

On AWS, the pilot launched a private Windows VM through the shared router. OpenHands operated Notepad, saved a file, and read it back after pause and resume. Kubernetes claimed a prewarmed sandbox, and an E2B sandbox launched from an existing template and ran a command. See the [verification summary](VERIFICATION.md) for the scope of each check.

![Windows desktop with Paint open behind Notepad, which reads “OpenHands Enterprise is controlling this Windows desktop.”](https://github.com/user-attachments/assets/deb94004-c30c-4ae5-82c6-ab026155ddd7)

## Canvas patch

The [Canvas patch](patches/canvas.patch) adds the optional per-session Sandbox Spec picker, organization-scoped catalog paging, and the selected spec ID in the launch request. It is a client change that requires a compatible Enterprise backend with the selector enabled. The Enterprise backend changes are kept separately from this showcase.

Apply it in a clean [OpenHands Canvas](https://github.com/OpenHands/OpenHands) checkout at `86181e5a2b94407b9089d2894349bb3366e0daa5`, which is the base used for the build and tests. The patch also applies to the `v1.52.0` pin.

```bash
canvas_patch=/absolute/path/to/openhands-sandbox-spec-pilot/patches/canvas.patch
git apply --check "$canvas_patch"
git apply "$canvas_patch"
```

See [LICENSE](LICENSE) for the Canvas patch's upstream MIT notice.
