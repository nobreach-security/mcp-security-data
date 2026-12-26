# MCP and AI agent security open data

Two data sets for teams building or connecting AI agents: every security relevant behaviour of the Model Context Protocol across its released revisions, and a blast radius model that counts the attack paths planted text can take through reference agents.

Published by [NoBreach Security](https://www.nobreachsecurity.com/). A scheduled job refreshes the files every day from the live pages on nobreachsecurity.com, which read the public sources listed under each data set.

## Data sets

### MCP security requirements, revision by revision

Which MCP security requirements apply at the revision I implement, and what changes when I upgrade?

* Live page: https://www.nobreachsecurity.com/tools/mcp-revision-security-matrix/
* Files: [`data/mcp-revision-security-matrix.csv`](data/mcp-revision-security-matrix.csv) and [`data/mcp-revision-security-matrix.json`](data/mcp-revision-security-matrix.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `matrix` | `group`, `behaviour`, `who`, `transport`, `r20241105`, `r20250326`, `r20250618`, `r20251125`, `r20260728`, `review` |
| `cells` | `behaviour`, `revision`, `word`, `file`, `page` |
| `upgrades` | `behaviour`, `from`, `to`, `change` |
| `watch` | `latest`, `draftChanges`, `changedFiles` |

</details>

<details><summary>Method and limits</summary>

Method:

1. We read each released revision of the specification and recorded, for each security relevant behaviour, the requirement word the text uses (MUST, SHOULD or MAY, in the sense of RFC 2119 and RFC 8174 [27]), or the changelog's word when a feature was added, replaced, deprecated or removed [5]. A behaviour becomes a row only when the specification text uses a requirement word for it or a changelog entry describes it.
2. Every cell cites the file of that revision it was read from. A cell that the revision does not address says not stated.
3. The upgrade view compares two revisions cell by cell: a requirement that appears is new, a stronger word is tightened, a weaker word is loosened, and a feature marked deprecated or removed is listed with its earliest removal from the deprecated features registry [7].
4. Once a day a script reads the documentation index for the list of revisions and the latest one [1], and stores a fingerprint of every file the matrix cites. When a fingerprint differs from the one we verified, the rows that cite that file are marked review due. When scripts run, the page also asks this site's feed for the latest revision, read from the same index at most once an hour.

Limits:

* This is a reading of the specification, not the specification. Follow the cited file before you rely on a cell.
* Authorization is optional in MCP: its rows apply when an HTTP implementation supports authorization. Servers on stdio take credentials from the environment instead.
* SDKs and hosts can lag behind a revision or go beyond it. The matrix says what the text asks, not what any implementation does.
* The draft changes at any time and is not a column. Its changes are watched and counted, not read into cells.
* Extensions outside the core protocol are left out unless the core text refers to them for security.

</details>

<details><summary>Sources</summary>

1. Model Context Protocol project. [Model Context Protocol: documentation index (list of revisions)](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/docs.json). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
2. Model Context Protocol project. [Model Context Protocol: Key changes, revision 2025-03-26](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-03-26/changelog.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
3. Model Context Protocol project. [Model Context Protocol: Key changes, revision 2025-06-18](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-06-18/changelog.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
4. Model Context Protocol project. [Model Context Protocol: Key changes, revision 2025-11-25](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-11-25/changelog.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
5. Model Context Protocol project. [Model Context Protocol: Key changes, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/changelog.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
6. Model Context Protocol project. [Model Context Protocol: Changelog of the draft](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/draft/changelog.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
7. Model Context Protocol project. [Model Context Protocol: Deprecated features registry, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/deprecated.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
8. Model Context Protocol project. [Model Context Protocol: Transports, revision 2024-11-05](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2024-11-05/basic/transports.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
9. Model Context Protocol project. [Model Context Protocol: Transports, revision 2025-03-26](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-03-26/basic/transports.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
10. Model Context Protocol project. [Model Context Protocol: Transports, revision 2025-06-18](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-06-18/basic/transports.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
11. Model Context Protocol project. [Model Context Protocol: Transports, revision 2025-11-25](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-11-25/basic/transports.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
12. Model Context Protocol project. [Model Context Protocol: Streamable HTTP transport, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/basic/transports/streamable-http.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
13. Model Context Protocol project. [Model Context Protocol: Authorization, revision 2025-03-26](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-03-26/basic/authorization.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
14. Model Context Protocol project. [Model Context Protocol: Authorization, revision 2025-06-18](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-06-18/basic/authorization.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
15. Model Context Protocol project. [Model Context Protocol: Authorization, revision 2025-11-25](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-11-25/basic/authorization.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
16. Model Context Protocol project. [Model Context Protocol: Authorization, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/basic/authorization/index.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
17. Model Context Protocol project. [Model Context Protocol: Authorization security considerations, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
18. Model Context Protocol project. [Model Context Protocol: Client registration, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/basic/authorization/client-registration.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
19. Model Context Protocol project. [Model Context Protocol: Tools, revision 2024-11-05](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2024-11-05/server/tools.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
20. Model Context Protocol project. [Model Context Protocol: Tools, revision 2025-03-26](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-03-26/server/tools.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
21. Model Context Protocol project. [Model Context Protocol: Tools, revision 2025-06-18](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-06-18/server/tools.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
22. Model Context Protocol project. [Model Context Protocol: Tools, revision 2025-11-25](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-11-25/server/tools.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
23. Model Context Protocol project. [Model Context Protocol: Tools, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/server/tools.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
24. Model Context Protocol project. [Model Context Protocol: Elicitation, revision 2025-06-18](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-06-18/client/elicitation.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
25. Model Context Protocol project. [Model Context Protocol: Elicitation, revision 2025-11-25](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2025-11-25/client/elicitation.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
26. Model Context Protocol project. [Model Context Protocol: Elicitation, revision 2026-07-28](https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/main/docs/specification/2026-07-28/client/elicitation.mdx). The MCP specification is licensed under Apache-2.0 (older contributions MIT) and its documentation under CC BY 4.0 (licence file read on 9 December 2026). We store the revision dates and a fingerprint of the file; the matrix is our own reading, citing the file. Accessed 2026-12-09.
27. IETF. [RFC 8174: Ambiguity of uppercase and lowercase in RFC 2119 key words](https://www.rfc-editor.org/rfc/rfc8174). IETF Trust licence: cited and linked, no text reproduced. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

### Agent blast radius: what planted text could make your agent do

If something my agent reads turns hostile, what is the worst it can make the agent do?

* Live page: https://www.nobreachsecurity.com/tools/agent-blast-radius/
* Files: [`data/agent-blast-radius.csv`](data/agent-blast-radius.csv) and [`data/agent-blast-radius.json`](data/agent-blast-radius.json). The JSON carries the data date (`dataDate`), the method and the sources.

<details><summary>Columns in the CSV</summary>

The first column, `table`, names the table each row belongs to. Columns a table does not use are empty.

| table | columns |
|---|---|
| `reference-paths` | `agent`, `source`, `sink`, `consequence`, `tier`, `tierNumber`, `owasp` |
| `tier-rules` | `capability`, `none`, `internal`, `personal`, `secrets` |
| `ranked-changes` | `agent`, `step`, `change`, `before`, `after` |

</details>

<details><summary>Method and limits</summary>

Method:

1. Each input is a capability with one of three roles: a source of text the operator does not control, the most sensitive data in reach, or something the agent can do. A path is one source joined to one capability, and every pair is a path, because planted text in any source can steer any tool [5].
2. The tier of a path comes from a printed table of capability by data in reach. Sending with private data in reach is disclosure, rated by the data; sending with none is a message in the user's name. Running code is high, and critical with secrets in reach. Changes, deletions and payments are critical. Memory and hand offs are moderate, because the instruction comes back later.
3. Approval by a person lowers every action path by one tier; it does not touch the links an answer renders. An outbound allow list lowers sending and rendering by one tier. No tier falls below low.
4. Exposure is the sum of the tier numbers. Changes are ranked greedily: at each step the change that removes the most exposure, preferring a kind of change not used yet, so the list offers different levers.
5. The Rule of Two panel counts how many of the three properties named by its authors the session holds: untrusted input, sensitive reach, and changing state or communicating outward [3]. The lethal trifecta names the same pattern for data leaving [4].
6. OWASP entries are mapped by identifier and short title only, from the agentic list [1] and the LLM list [2]. Tool annotations in MCP are hints a client must not trust from an untrusted server [6], so the mapper asks what a tool can do, not what it says.

Limits:

* It is a worst case at the level of capabilities. It gives no probability and does not see your tool code, scopes, prompts or data.
* No path does not mean safe. Misuse by a user, a model that errs on its own, and a poisoned model or package are outside this model.
* Approval reduces a path and does not remove it: people approve what they are shown, and can confirm a warning without reading it [3].
* Tiers are our judgement, printed so they can be argued with. A team with a different appetite for risk can read the table and re rate a path.

</details>

<details><summary>Sources</summary>

1. OWASP GenAI Security Project. [OWASP Top 10 for Agentic Applications for 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/). Published under CC BY-SA 4.0. We use identifiers and short titles only, with a link, and write every description ourselves. Accessed 2026-12-09.
2. OWASP GenAI Security Project. [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/). Published under CC BY-SA 4.0. We use identifiers and short titles only, with a link, and write every description ourselves. Accessed 2026-12-09.
3. Meta AI. [Agents Rule of Two: a practical approach to AI agent security](https://ai.meta.com/blog/practical-ai-agent-security/). Public blog post of 31 October 2025, cited for its three properties. No text is copied. Accessed 2026-12-09.
4. Simon Willison's Weblog. [The lethal trifecta for AI agents: private data, untrusted content, and external communication](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). Public blog post of 16 June 2025, cited for the idea it names. No text is copied. Accessed 2026-12-09.
5. UK National Cyber Security Centre. [Prompt injection is not SQL injection (it may be worse)](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection). Crown copyright under the Open Government Licence v3.0; blog post of 8 December 2025, cited for its design position only. Accessed 2026-12-09.
6. Model Context Protocol. [Model Context Protocol specification, revision 2026-07-28: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools). Specification under Apache-2.0 and documentation under CC BY 4.0; cited for the rule on untrusted tool annotations. Accessed 2026-12-09.

The figures are aggregates computed from the sources above on the date shown. They are general information, not advice on a particular product.

</details>

## Reuse and citation

The compiled data in this repository is released under [CC BY 4.0](LICENSE). You may reuse it, including commercially, as long as you credit NoBreach Security and link to the live page of the data set. The public documents behind the data keep their own terms, given under Sources for each data set.

Suggested citation:

> NoBreach Security, "name of the data set", data as of the `dataDate` in the file, link to its live page, licensed CC BY 4.0.

GitHub also offers a ready citation under **Cite this repository**.

## Corrections

Found a date or figure that does not match its source? Open an issue with a link to the source that shows it.

## Not advice

The figures restate public documents in plain words and are general information, not advice on a particular product. Check the cited document before you rely on a date.

## Need it applied to your product?

NoBreach Security does this work at fixed published prices:

* [MCP server review](https://www.nobreachsecurity.com/ai-security/#ai-mcp)
* [AI agent security review](https://www.nobreachsecurity.com/ai-security/#ai-agent-review)
