# Securing Agentic AI Workflows: Static Rule Auditing and Runtime Firewalling for Model Context Protocol (MCP) Ecosystems

**Author:** Mr. Girish Ramesh Kukreja, Cybersecurity Researcher  
**Affiliation:** MMS (Systems Specialization), H. & G. H. Mansukhani Institute of Management, University of Mumbai  
**DOI:** [10.5281/zenodo.25284512](https://doi.org/10.5281/zenodo.25284512)  
**Paper PDF (Zenodo):** [Download IEEE Paper PDF](https://zenodo.org/records/25284512/files/Girish_Kukreja_MCP_Security_IEEE_Paper.pdf?download=1)  
**Contact:** kukrejaagirish@gmail.com | [LinkedIn](https://www.linkedin.com/in/girish-ramesh-kukreja-a12b37365) | [Hashnode](https://girishkukreja.hashnode.dev)

---

## Abstract

As AI coding assistants and Model Context Protocol (MCP) servers gain autonomous access to local filesystems, command shells, and enterprise OAuth tokens, they introduce novel attack surfaces beyond conventional prompt injection. Adversaries can embed invisible Unicode tag steganography inside agent instruction files (`.cursorrules`, `CLAUDE.md`, `SKILL.md`), poison MCP tool manifests, or abuse overprivileged OAuth grants through shadow AI integrations.

This repository hosts the IEEEtran LaTeX source, empirical benchmark summary, and open-access Zenodo record for a three-stage defense-in-depth architecture implemented in zero-dependency Python 3:

1. **SHURI** ([`shuri-mcp-security`](https://github.com/kukrejaagirish/shuri-mcp-security)): Pre-execution static scanner for AI rule files and MCP configurations (Unicode Tag U+E0000–U+E007F decoding, Trojan Source Bidi detection, SARIF 2.1.0 output).
2. **A.E.G.I.S.** ([`aegis-ai-firewall`](https://github.com/kukrejaagirish/aegis-ai-firewall)): Runtime JSON-RPC 2.0 stdio firewall enforcing eight OWASP LLM & MCP 2025 rules across session traces and tool manifests.
3. **L.O.K.I.** ([`loki-oauth-defense`](https://github.com/kukrejaagirish/loki-oauth-defense)): OAuth consent phishing and shadow AI token governance engine mapped to MITRE ATT&CK.

## Empirical Benchmark Summary (200 Iterations)

| Engine | Testbed | Mean (ms) | p95 (ms) | Score / Verdict | Findings |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **SHURI v1.0.0** | Vulnerable Repo | 0.268 | 0.272 | 0/100 (BLOCKED) | 7 |
| **SHURI v1.0.0** | Hardened Repo | 0.218 | 0.184 | 100/100 (PASS) | 0 |
| **A.E.G.I.S. v1.0.0** | Attack Trace (5 ev.) | 0.147 | 0.142 | THREAT_CONTAINED | 4 blocked |
| **A.E.G.I.S. v1.0.0** | Clean Trace (3 ev.) | 0.044 | 0.050 | CLEAN | 0 blocked |
| **A.E.G.I.S. v1.0.0** | Poisoned Manifest | 0.050 | 0.056 | FAIL | 2/3 poisoned |
| **L.O.K.I. v1.0.0** | Compromised Tenant | 0.070 | 0.079 | 0/100 (BLOCKED) | 13 |
| **L.O.K.I. v1.0.0** | Hardened Tenant | 0.045 | 0.051 | 100/100 (PASS) | 0 |

All 18 unit tests pass across the three repositories (SHURI: 5/5 in 0.002s, A.E.G.I.S.: 7/7 in 0.003s, L.O.K.I.: 6/6 in 0.002s).

## Files

- `Girish_Kukreja_MCP_Security_IEEE_Paper.tex` — IEEEtran LaTeX source
- [Published IEEE Paper PDF on Zenodo](https://zenodo.org/records/25284512) (`10.5281/zenodo.25284512`)
