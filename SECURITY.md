<h1 align="center">🛡️ Security Policy</h1>

<p align="center">
  <a href="#report-a-vulnerability">Report a vulnerability</a> ·
  <a href="#report-template">Report template</a> ·
  <a href="#supported-versions">Supported versions</a>
</p>

> [!IMPORTANT]
> **Please report security issues privately.** Keep technical details, screenshots, and proposed fixes out of public issues, discussions, and pull requests.

## Report a vulnerability

1. Open **Security and quality** in this repository and select **Report a vulnerability**.
2. Describe what happened, who could be affected, and how to reproduce the issue with test data.
3. Remove credentials, tokens, and personal data from any attachments, then select **Submit report**.

**Can’t find the button?** Open an issue asking only for a private contact. A single sentence is enough.

> What’s the best way to contact the maintainers privately about a security concern?

[GitHub’s guide to private reports ↗](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately)

## Report template

<details>
<summary><strong>Expand to copy the template</strong></summary>

```markdown
### Summary
Which component is affected? What went wrong?

### Environment
- Release or commit:
- Platform and relevant configuration:
- Permissions or other prerequisites:

### Steps to reproduce
1.
2.
3.

### Result
- Expected behavior:
- Actual behavior:

### Impact
Who could be affected, and what could someone access or change?

### Evidence (optional)
Include a minimal test case or a redacted log excerpt.
```

</details>

## Supported versions

| Version | Security updates |
| :--- | :--- |
| Latest stable release | ✅ Supported |
| Earlier releases | ⚠️ Backports are not guaranteed |
| Pre-release builds | 🧪 Reports welcome, fixes may ship in a later build |

If you found the issue in an older version, include the exact version in your report. You can submit it even if you can’t test the latest release.

## After you submit

Please use the private thread for follow-up questions and new findings. The maintainers may ask for more information to reproduce the issue or for help verifying a fix.

Before publishing a write-up, please agree on a disclosure date with the maintainers so users have time to update.

---

*Thank you for taking the time to help keep this project and its users safe.*
