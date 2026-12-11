# Pilot verification

Verification ran on isolated AWS fixtures.

| Check | Observed result |
| --- | --- |
| Shared catalog | The configured catalog returned Kubernetes, E2B, and Windows EC2 specs. The Windows spec was hidden from an organization outside the pilot allowlist. |
| Windows EC2 | A selected Windows spec launched one private VM through the shared router. The agent opened Notepad, typed and saved a file, then read the same file after EC2 stop/start. The test verified deletion and bootstrap-parameter cleanup. |
| Kubernetes | The client claimed an existing prewarmed sandbox and reached its Agent Server through the router. |
| E2B | A live sandbox launched from an existing template, executed a command, and was released. |
| Automated checks | 1,030 Enterprise backend tests, 16 Enterprise picker tests, and 283 Canvas tests passed. Both frontend production builds passed. |

A deployed browser run from the same picker across all three providers is still pending. On Windows, agent desktop automation was verified; live browser streaming still requires a private, browser-reachable TLS path and a deployed check. The Windows pilot uses cold starts. The Kubernetes check used its native warm pool.
