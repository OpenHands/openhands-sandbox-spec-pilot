# OpenHands Enterprise Sandbox Spec pilot

Start an OpenHands session in a Linux sandbox on E2B or Kubernetes, or in a private Windows desktop on EC2. This Enterprise pilot brings those options into one Sandbox Spec picker in Canvas.

On AWS, OpenHands launched a Windows VM, opened Notepad, and saved a file. After stopping and restarting the VM, it read the same file back.

![Windows desktop with Paint open behind Notepad, which reads “OpenHands Enterprise is controlling this Windows desktop.”](https://github.com/user-attachments/assets/deb94004-c30c-4ae5-82c6-ab026155ddd7)

## How it works

1. **Choose a Sandbox Spec.** Canvas shows the specs available to your organization and sends the selected spec ID when you start a conversation. If you leave the picker on its default option, Enterprise uses its configured default.
2. **Provision the environment.** Enterprise looks up the spec and hands the launch to the matching provider. The OpenHands Agent Server inside the sandbox runs the conversation and its tools.
3. **Keep lifecycle requests with the same provider.** Enterprise saves which backend provisioned the sandbox so pause, resume, and delete go back to that backend, even if the default changes later.

```mermaid
flowchart LR
    C[Canvas Sandbox Spec picker] --> R[Enterprise sandbox router]
    R --> K[Kubernetes Agent Sandbox]
    R --> E[E2B]
    R --> W[Windows EC2]
    K --> P[OpenHands Agent Server in a Linux pod]
    E --> M[OpenHands Agent Server in an E2B sandbox]
    W --> D[OpenHands Agent Server and desktop helper in a Windows VM]
```

| Provider | What happens at launch | What the pilot verified |
| --- | --- | --- |
| Kubernetes Agent Sandbox | The existing OpenHands adapter submits a `SandboxClaim`. The Kubernetes controller manages the Linux pod and its warm pool. | Claimed a prewarmed sandbox and reached the OpenHands Agent Server inside it. |
| E2B | The existing E2B adapter calls E2B directly to launch a Linux sandbox from a configured template. | Launched a sandbox, ran a command, and released it. |
| Windows EC2 | The new adapter launches a private Windows Server VM. The guest starts the OpenHands Agent Server and a desktop helper that can operate native apps. | Opened Notepad, saved a file, read it back after EC2 stop/start, and verified cleanup. |

Kubernetes Agent Sandbox handles **provisioning for the Kubernetes spec**. OpenHands still handles the conversation through its Agent Server. The pilot adds Kubernetes as a selectable path alongside other providers and leaves the choice of deployment default to the operator.

## Verification scope

The provider checks ran on isolated AWS fixtures. A deployed browser run from one picker across all three providers is still pending. Windows desktop automation was verified in the guest. Viewing it live in a browser still needs a private, browser-reachable TLS path and a deployed check. Windows currently uses cold starts. See the [verification summary](VERIFICATION.md) for the full results.

## Canvas patch

The [Canvas patch](patches/canvas.patch) adds the optional per-session Sandbox Spec picker, organization-scoped catalog paging, and the selected spec ID in the launch request. It is a client change that requires a compatible Enterprise backend with the selector enabled. The Enterprise backend changes are kept separately from this showcase.

Apply it in a clean [OpenHands Canvas](https://github.com/OpenHands/OpenHands) checkout at `86181e5a2b94407b9089d2894349bb3366e0daa5`, which is the base used for the build and tests. The patch also applies to the `v1.52.0` pin.

```bash
canvas_patch=/absolute/path/to/openhands-sandbox-spec-pilot/patches/canvas.patch
git apply --check "$canvas_patch"
git apply "$canvas_patch"
```

See [LICENSE](LICENSE) for the Canvas patch's upstream MIT notice.
