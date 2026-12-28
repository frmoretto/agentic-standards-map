# Method

## Note on the use of AI assistance

The author used large language model assistants for source retrieval, for checking quotes, dates and states against the original pages where these could be read in full (partial readings are declared in the Evidence appendix), for drafting entries under the author's direction and for editing. Drafts were also reviewed by separate model passes acting as adversarial reviewers. The author reviewed every statement and its source before publication. Work files and the change log are retained. No pass to remove traces of machine assistance was applied to this text. The version covered by this note is the one stated in the header and in AI-USE.md. The tools, uses and version covered are declared in full in [AI-USE.md](AI-USE.md).

## Inclusion

An item is included if its public texts define or discuss how an agent finds, identifies, pays or transacts with a seller, a product or a service. Items that touch the subject without being on that path are listed as context entries.

Entries are grouped by the kind of body behind them: W3C, IETF, GS1, UN/CEFACT, other standards bodies (CEN/CENELEC, IEEE and ISO), AAIF, the Linux Foundation (with the projects of its Joint Development Foundation, such as DIF), independent projects (for example schema.org, ARD, the OpenID Foundation and the positions of browser vendors) and industry. Industry groups the protocols and programmes published by companies or industry consortia; EMVCo and the FIDO Alliance are consortia.

Not covered: 3GPP (its agent discovery work is surveyed in draft-jimenez-dawn-discovery-landscape-00), ETSI, ITU-T and ISO/IEC JTC 1/SC 42.

## Scope

This map documents public standardisation activity, specifications and declared commitments. It does not measure market adoption, transaction volume, cross-protocol interoperability or the reliability of deployed implementations. Implementation claims are reported only where supported by dated public evidence and are not treated as evidence of interoperability.

llms.txt is cited in the entry ard (a Lighthouse audit) and is not assessed in this version.

## Rules

1. **Public sources only.** Every statement points to a public URL and the date it was read. No private correspondence, paraphrased or not.
2. **Committed, not predicted.** "Committed next" means a deliverable, a scheduled event or an intention declared by the responsible body, with a date where one was given. Estimates by individual participants are not listed.
3. **No proposals.** Gaps and overlaps are recorded as facts. What to do about them belongs elsewhere.
4. **Dated.** Each entry carries `as of` and `verified` dates.
5. **Existing surveys are cited, not redone.** Where a survey covers ground (for example draft-jimenez-dawn-discovery-landscape), the map links it and covers only what it leaves out.

## How an entry is written

Each core entry has the same fields: Status (two sentences at most, with its "as of" date); Relevance to commerce; Committed next (declared items only); Boundary (what the item declares out of scope); Author participation (only where the author of this map took part, see Disclosure); Sources (primary URLs). Context entries have a short status, a line of relevance and sources.

## Source classes

Every source is tagged with one of four classes, shown in the text: **normative text** (specification, charter, schema, repository rule); **official decision or commitment** (merged change, press release, ballot, announcement); **maintainer or chair statement**; **participant or third party**. A statement of a participant or a third party is never presented as the position of the venue. Open proposals by third parties are in their own appendix, with author, date and state.

## How to read the negatives

A negative is always written as "not found in [corpus, date]": it describes the texts that were searched, not the world. What was read and what was not is in the appendix "Evidence and coverage".

## What an automated observation reports

When this map, or a tool it cites, states what a site serves on an agentic surface, the observation names who asked (the client: its user agent and, where used, its Web Bot Auth signature), when, the class of the outcome and the evidence. The classes are: not asked, by choice (robots.txt excludes the path for that client); blocked (a 403 from a web application firewall or bot protection, or a 200 that serves a verification page); limited (a 429, with or without Retry-After, to be tried again later); absent (a 404, or a soft 404); present but of the wrong type (for example HTML where JSON is expected, the case Lighthouse pull request #17576 reports for llms.txt); server or network error (a 5xx, or a timeout). An absence is stated only as "not found by this client on this date", as negatives are above. Lighthouse pull request #17705, merged on 2026-12-18, goes in the same direction: for a 403 with known firewall or bot-protection headers, and for any 429, it shows a dedicated message; it keeps the error code ERRORED_DOCUMENT_REQUEST, so these cases cannot be counted apart from other errors, and a verification page served with a 200 is not covered.

## Internet-Drafts at the IETF

An Internet-Draft is not an IETF decision, and the map says which kind of draft it names. A **working group document** is a draft a working group has adopted; its name begins `draft-ietf-` followed by the group. An **individual Internet-Draft** has no working group: the datatracker lists it under "Individual Submissions" and shows no stream. Wherever the map names an individual draft it calls it individual, and an entry that exists only to list such drafts says so in its status. The datatracker states the standing of an individual draft in these words, copied on 2026-10-16 from the page https://datatracker.ietf.org/doc/draft-ranjbar-dane-did/: "This document is an Internet-Draft (I-D). Anyone may submit an I-D to the IETF. This I-D is not endorsed by the IETF and has no formal standing in the IETF standards process." The sentence holds for every individual draft in the map, including those named inside an entry whose organisation is IETF: that field names the venue of the work item (a charter, a list, a BoF), not an endorsement of the drafts the entry mentions. The group and the date of each draft named in the map were read on the datatracker (2026-10-13 to 2026-10-16). From version 1.11 the date given for a revision is the one the datatracker records, in UTC; it can be a day later than the date printed in the text of the draft.

## How the entries are kept current

From version 1.5 the entries are watched by automated checks that report to the author. They do not edit the map. The figures below are as of 2026-11-15.

- Every day, the events of the UCP repository (issues, pull requests, discussions and merges) are collected, together with a list of 72 followed public threads, 43 of them in the UCP repository.
- Every week, the sources cited by the entries (pages, Internet-Drafts, and specifications published from GitHub repositories) are compared with the date of reading recorded for each source in its entry.
- Every day, the public repositories of 15 groups are checked for new or changed agendas, minutes and charters.
- Every day, the new messages of 14 public mailing lists of the groups followed are listed: 7 of the IETF, 5 of the W3C and 2 of the OpenID Foundation.

Some of these reports are summarised by a language model. A summary only points to a source; it is never a source for the map.

The checks only report. A change to an entry is read again at the source by the author before it enters the map, and the entry records the date of that reading. Material that is not public never enters the map.

Before version 1.9 was published, its entries, seams, Disclosure and calendar were checked with the criteria of [Clarity Gate](https://clarity-gate.org/), a method of the author of this map: whether each statement of state has a source and a date of reading, whether what was not read at the source is marked as such, and whether the dates of an entry agree with each other. Statements found wanting were corrected where the text itself allowed it; those that need a new reading at the source are listed for version 1.10. The check reads the text; it does not make the entries Clarity Gated documents.

## Visit statistics

Visits to these pages are counted with Cloudflare Web Analytics. It sets no cookies and shows the author only aggregate figures (page views, visits, top pages, referring sites, country, browser and device type); the author does not see visitors' IP addresses.

## Versions and citation

The website is the living version and changes as venues move. Each DOI identifies a frozen snapshot: version 1.11 (2026-12-28) is the tag v1.11 of the repository and has the version DOI 10.5281/zenodo.25715144; version 1.10 (2026-12-21) is the tag v1.10 of the repository and has the version DOI 10.5281/zenodo.25477998; version 1.9 (2026-12-14) is the tag v1.9 of the repository and has the version DOI 10.5281/zenodo.25218669; version 1.8 (2026-12-07) is the tag v1.8 of the repository and has the version DOI 10.5281/zenodo.24924084; version 1.7 (2026-11-30) is the tag v1.7 of the repository and has the version DOI 10.5281/zenodo.24683250; version 1.6 (2026-11-23) is the tag v1.6 of the repository and has the version DOI 10.5281/zenodo.24468366; version 1.5 (2026-11-16) is the tag v1.5 of the repository and has the version DOI 10.5281/zenodo.24281006; version 1.4 (2026-11-09) is the tag v1.4 of the repository and has the version DOI 10.5281/zenodo.24073152; version 1.3 (2026-11-02) is the tag v1.3 of the repository and has the version DOI 10.5281/zenodo.23882108; version 1.2 (2026-10-26) is the tag v1.2 of the repository and has the version DOI 10.5281/zenodo.23655852; version 1.1 (2026-10-19) is the tag v1.1 of the repository and has the version DOI 10.5281/zenodo.23464332; version 1.0.1 (2026-10-14) is the tag v1.0.1 and has the version DOI 10.5281/zenodo.23377309; version 1.0.0 is the tag v1.0.0 and has the version DOI 10.5281/zenodo.23357362. The concept DOI 10.5281/zenodo.23357361 always resolves to the latest version; cite the version DOI for the text you read.

Changes verified by Friday evening enter the following Monday's release; a Monday with no change to citable content produces no new version. Corrections and proposals go through issues on the repository, one per entry, so that each change has a public trail.

Archive copies: snapshots of the cited sources were requested on 2026-10-14 from the Wayback Machine of the Internet Archive, and the failed ones were requested again, in part, on 2026-10-15. Of 576 distinct URLs of the entries and notes, 357 now have a snapshot (291 saved on request, 66 that already had a copy from 2026-10-01 or later), 211 failed (206 of them with an error of the service) and 8 were not requested (a login, a token, a placeholder or a Google Doc). Where a snapshot exists, `map.json` and the JSON of the entry carry it in an `archived` field next to the URL, and the entry page links it. A snapshot is a copy kept by a third party, taken at the time shown in its address; it is not the text read on the date of reading.

**Changelog.**

**1.11 (2026-12-28).** Three entries added (`agent-skills`, `mcp-skills`, `iso-tc321`); corrections and additions to the living version. Facts dated after Friday 2026-12-25 are deferred to 1.12, except corrections of the state of a source already cited.

New entries:

- `agent-skills`: the Agent Skills format (SKILL.md), hosted by AAIF. `mcp-skills`: the Skills extension of MCP (SEP-2640), at the Beta stage. `iso-tc321`: the ISO committee on transaction assurance in e-commerce and its technical report project on transactions assisted by generative AI; only data of state, read by the author in a browser.

Corrections of state:

- `ietf-wimse-aims`: the Workload Authorization Grant adopted by the working group (announced 2026-12-21); the Working Group Last Call on the architecture opened on 2026-12-14.
- `ietf-agentproto`: the first interim held on 2026-12-16, the use cases milestone done, and the individual use cases draft marked as replaced by the group document.
- `visa-tap`: the documentation moved to a new site, where the sentence on development and deployment is no longer found; quotes and matrix read again.
- `browsers-webmcp`: the position of Mozilla on WebMCP (issue #1412), neutral since 2026-08-05, is positive since 2026-12-16; also in the seams.
- `ucp`: pull request #1070 merged; the WebMCP binding (#1073) no longer marked draft and on the milestone 2027-03-30, also in `browsers-webmcp` and `w3c-webmcp-cg-report`.
- `ard`: the author's pull request #116 closed. `ietf-dawn`: two interim meetings with a date. `ietf-vcon`: an expired draft and a replaced one marked as such. `emilia-protocol`: the first words of the status, which called two the drafts current on 2026-10-08.
- Seams: the ARD discovery rule aligned to v1.0 in S1; an expired draft marked.

Additions:

- `ucp`: merges of 2026-12-19 to 2026-12-22, the notice of a breaking change (#1224), two new Tech Councils and three regional working groups.
- `w3c-webmcp-cg-report`: the report of 2026-12-24 and five merged changes to the API; a census of sites that register WebMCP tools, by Akshit Gupta (figures of the author, not verified by this map).
- `ietf-dawn`: draft-farrel-dawn-discovery-context-01, draft-farrel-dawn-terminology-09, draft-seethiraju-dawn-dan-02, draft-artamokhov-dawn-marketplace-discovery-04 and draft-yao-dawn-registrant-srp-00, from their texts. `ietf-dnsaid`: draft-ihsanullah-dnsid-02.
- `ietf-agentproto`: draft-krishnamoorthy-killhook-00 (also in the section on stopping an agent), draft-agentproto-context-management-architecture-01, draft-nandakumar-agentproto-pace-02, draft-konda-agentproto-evaluation-state-03 and draft-luzhnov-ocx-00.
- `ietf-audit`: draft-mih-scitt-agent-action-capsule-07, draft-romo-scitt-agentic-commerce-receipts-01 and two drafts by Anivar Aravind. `emilia-protocol`: three drafts of the same author.
- `ietf-individual-seller-drafts`: draft-abbas-vrp-offer-verification-00, proposed in issue #39.
- `ard`: draft-bu-dawn-ard-discovery-00. `mcp-server-card`: the work left before Server Cards ship (issue #62). `oidf-aauth`: four well-known names registered as provisional. `aaif-structure`: Agent Plugins accepted at the Growth stage. `trace`: unsigned plain records fail conformance at Level 0. `verifiable-intent`: read again, nothing changed.
- Seams: Elementor lists a site's UCP profile in its ARD catalog (S1).
- The repositories where the work is done, in five entries of groups: `ietf-agentproto`, `ietf-webbotauth`, `ietf-wimse-aims`, `w3c-agent-identity-registry-cg`, `w3c-ai-agent-protocol-cg`.
- Quotes: of the thirteen not found in the saved copies of their sources, ten were corrected; three remain in records of earlier statuses that are kept verbatim (`kyapay`, two, and `ietf-dnsaid`).
- Method: the dates of Internet-Drafts are those of the datatracker, in UTC.
- Disclosure: three new lines among the author's interests; contributions of the author from 2026-12-19 to 2026-12-25, among them revision -02 of the Internet-Draft.
- Calendar: the 60-day window moved to 2026-12-28; no row removed or added.
- Versions: the version DOI of 1.10 (10.5281/zenodo.25477998) added to the list of versions.

Deferred to 1.12:

- Facts dated after 2026-12-25; the document of the WIMSE group for the Workload Authorization Grant, not yet posted; the next revision of draft-mozleywilliams-dawn-dnsaid, still -00.
- OCSF, the OpenTelemetry conventions for generative AI and ODIS; schema.org pull request #5039; messages of the author to AAIF lists.
- The review of quote attributions and of the Clarity Gate points that need a new reading; the content of the proposed Agentic Web charter; the source changes reported by the weekly freshness check, except those of Visa, FIDO and the HTTP payment authentication drafts.

Not included, by decision: a separate entry for draft-luzhnov-ocx-00, draft-ashcroft-approval-record and draft-schrock-oauth-exact-action-identifiers.

**1.10 (2026-12-21).** No entry added; corrections and additions to the living version. Facts dated after Friday 2026-12-18 are deferred to 1.11, except corrections of the state of a source already cited and a correction of the short Disclosure.

Method and site:

- Method: a section on what an automated observation of an agentic surface reports (who asked, when, the class of the outcome and the evidence), with Lighthouse pull request #17705 as a step in the same direction.
- Site: visits to the pages are counted with Cloudflare Web Analytics, which sets no cookies; the footer says so instead of "No tracking, no scripts", and the Method has a section on visit statistics.
- Disclosure: a section "About and contact" at its head, linked from the footer of every page.
- Versions: the version DOI of 1.9 (10.5281/zenodo.25218669) added to the list of versions.

Corrections of state and additions:

- `ard`: specification v1.0, "Status: Release", dated 2026-12-17: a domain publishes its entries at /.well-known/ai-catalog.json, at /.well-known/ard.json or at both, and a first-time publisher should serve ai-catalog.json; the ARD entry is a subclass of the AI Catalog entry.
- `ucp`: Lodging Booking out of draft status (pull request #1257, merged 2026-12-17); pull requests #1176 and #976 (2026-12-13) and #1183 (2026-12-17) merged; pull request #1092 closed without merge.
- `ietf-dnsaid`: draft-ranjbar-dane-did described from its text: a DANE-EE key binding for DID verification keys under a DNSSEC-signed `_did` name, with no DID method of its own and no discovery.
- `oidf-authzen-agents`: COAZ-RAR adopted as a Working Group draft on 2026-12-17; the whitepaper's description of Web Bot Auth read in its full text.
- `ietf-aipref`: the vocabulary draft at -09 and pull request #258 merged (2026-12-14); draft-ovalles-ai-terms-03 read and summarised (issue #35).
- `ietf-webbotauth`: the scope of the charter as a co-chair stated it on the list on 2026-12-18 (anonymous authentication of bots in scope; identifying users behind bots out of it).
- `ietf-wimse-aims`: the call for adoption of the Workload Authorization Grant, opened on 2026-11-30, closes on 2026-12-21; its outcome was not announced by this version.
- `aaif-wg-agentic-commerce`: draft-krausz-verification-state at -04. `ietf-audit`: draft-sharif-agent-audit-trail at -12; the datatracker state of draft-izmaylov-agent-permission-receipts.
- Disclosure: the Verification Lease among the author's interests; a preprint of the author on SSRN (2026-10-19); contributions of the author from 2026-12-12 to 2026-12-18, among them revision -01 of the Internet-Draft; the participation field of `ucp` extended to 2026-12-18.
- Calendar: the 60-day window moved to 2026-12-21; two past rows removed; two DAWN interim meetings added.

Deferred to 1.11:

- Facts dated after 2026-12-18, among them the outcome of the call for adoption of the Workload Authorization Grant, a new revision of draft-cui-dawn-mdi-model and draft-krishnamoorthy-killhook.
- Drafts proposed for the map that need a reading: draft-schrock-agent-operation-continuity, draft-romo-scitt-agentic-commerce-receipts, draft-ashcroft-approval-record, draft-schrock-oauth-exact-action-identifiers, and a separate entry for draft-luzhnov-ocx.
- The review of quotes not found, of quote attributions and of the Clarity Gate points that need a new reading, in the entries that 1.10 does not touch; the content of the proposed Agentic Web charter; the source changes reported by the weekly freshness check.

Not included, by decision: Elementor pull request #38834 (open), and an adoption of A2A reported without a primary source.

**1.9 (2026-12-14).** Two entries added (`w3c-webai-ig`, `w3c-webagents-cg`); corrections and additions to the living version. Facts dated after Friday 2026-12-11 are deferred to 1.10, except corrections of the state of a source already cited.

Checks of this version:

- The entries, seams, Disclosure and calendar were checked with the criteria of Clarity Gate (see "How the entries are kept current"). Statements found wanting were corrected where the text itself allowed it: eight statements of state that had passed their date, and corrections in 28 entries (states dated, read dates aligned with the readings already recorded, internal contradictions resolved where the entry decides) and in the seams, the Disclosure and the calendar. Those that need a new reading at the source are listed for version 1.10.
- Of the ten quotes that the quote check of version 1.8 did not find in the saved copy of their source, eight were corrected; fifteen quotes written before this version, two of them in records of earlier statuses that are kept verbatim, are still not found in the saved copies of their sources, and their review is deferred to 1.10.
- The schema now says that `status_as_of` is the date of the oldest reading still behind `status`.

W3C, read on 2026-12-14:

- `w3c-agenticweb-wg`: the proposed charter went to Advisory Committee review on 2026-12-10, with public comments until 2027-01-15; the charter file changed again to 2026-12-09; the Agentic Web Community Group, named as the primary incubation venue, was launched on 2026-12-08. The same review in `w3c-agent-to-web-framework-cg`.
- `w3c-digital-policy-wg`: the proposed charter of the Digital Policy Platform Working Group went to Advisory Committee review on 2026-12-07, with public comments until 2027-01-13; the proposed charter read for agents.
- `w3c-agent-identity-registry-cg`: the minutes of the call of 2026-12-01 and the next call, on 2026-12-15.
- `w3c-gs1-ecommerce-workshop`: the workshop report is final (announced on 2026-12-10).
- `w3c-webai-ig` (new): the W3C Web & AI Interest Group. `w3c-webagents-cg` (new): the W3C Autonomous Agents on the Web Community Group.

IETF, read on the datatracker and in the public date indexes of the lists on 2026-12-14:

- `ietf-agentproto`: the use cases and requirements draft at -01 (2026-12-09); draft-konda-agentproto-evaluation-state at -03.
- `ietf-dawn`: new revisions of the terminology and DAN drafts; draft-liu-dawn-verifiable-local-discovery-00 among the open proposals.
- `ietf-wimse-aims`: replies to the call for adoption of the Workload Authorization Grant to 2026-12-11; no adoption state on the datatracker.
- `ietf-audit`: a next commitment whose date had passed removed; the expected-record draft, announced before IETF 127, is still not found.

Additions and corrections:

- `ucp`: the Shopping Tech Council minutes of 2026-12-11 (soft freeze of the milestone 2027-01-07 on 2026-12-21); pull requests #987 and #1097 merged; issues #515 and #682 closed; the charters of the BNPL and Card Network Tokenization groups approved to proceed with nominations; pull request #1216 and issue #1203 among the open proposals. Issue #340 among the open proposals of `acp`.
- `kya-os`: pull requests #357 and #361 merged (2026-12-05) and release 1.29.0; the request proof digest in seam S4.
- `oidf-aauth`: the minutes of the meeting of 2026-12-07. `pact`: two changes to the specification text (2026-11-17 and 2026-11-25). `kyapay`: the TPAC breakout proposal had no slot.
- `aaif-identity-trust`: the group's list read through its public archive; the operator confirmation for the second comparison round (2026-12-04).
- Seams: in S4, KYA-OS pull request #361; in S1, the DID Resolution, Poppy and KYAPay lines dated against their entries; the seams are still four.
- Disclosure: contributions of the author of this map from 2026-12-07 to 2026-12-11, among them an Internet-Draft; the presentation of this map to the W3C Web & AI Interest Group; the check with Clarity Gate, a method of the author; links to the AI KR CG Agentic AI Standards Landscape and its comparison note of 2026-12-09.
- Calendar: the 60-day window moved to 2026-12-14; two Advisory Committee reviews and a community group call added.

Deferred to 1.10:

- Facts dated after 2026-12-11, among them AIPREF pull request #258 (merged 2026-12-14), UCP pull requests #1176 and #976 (merged 2026-12-13), new SCITT drafts and the outcome of the call for adoption of the Workload Authorization Grant.
- The Clarity Gate points that need a new reading at the source; the fifteen quotes not found and the quotes whose attribution is to be reviewed.
- The content of the proposed Agentic Web charter beyond its dates and chairs.
- Changes of sources reported by the weekly freshness check and not yet qualified.

Not included, by decision: draft-craig-oauth-rar-payment-mandates, draft-nandakumar-agentproto-pace-authz, UCP Discussion #1130, an a16z analysis of agent buying, UCP pull request #496 and issue #947, Lighthouse pull request #17617, and the moderation of the IETF AUDIT list.

**1.8 (2026-12-07).** No entry added; corrections and additions to the living version. Facts dated after Friday 2026-12-04 are deferred to 1.9, except corrections of the state of a source already cited and contributions of the author of this map.

IETF, read on the datatracker and in the public date indexes of the lists on 2026-12-07:

- `ietf-agentproto`: draft-nassar-agentproto-trail-00 (TRAIL) read; the first virtual interim meeting, on 2026-12-16; pull request #87 of the use cases and requirements draft merged (2026-12-03).
- `ietf-aipref`: interim meetings from 2027-02-01 to 2027-02-04, in eight sessions.
- `ietf-wimse-aims`: a call for adoption of the Workload Authorization Grant on the WIMSE list (2026-11-30) and of the OAuth Actor Profile for Delegation on the OAuth list (2026-12-03).
- `ietf-webbotauth`: a second implementation report of httpsig-protocol-01 (2026-11-24) and an interop round against the current protocol draft (2026-12-04); pull request #22 of the crawler best practices merged (2026-12-03).
- `ietf-dawn`: draft-farrel-dawn-discovery-context-00 among the open proposals.
- `ietf-audit`, `ietf-dnsaid`, `mcp-server-card`, `ietf-vcon`, `ietf-dawn`, `ietf-webbotauth`: new revisions of cited drafts (gruszka -14, morrison -11, howe-vcon-lawful-basis -03, zhangb-dawn-entity-mdi -01, suresh-webbotauth-verification-outcome -03).

Additions and corrections:

- `ucp`: the milestone of the next version cut, titled 2026-12-08, renamed 2027-01-07 by 2026-12-01, and pull requests cited in the entry moved to 2027-03-30 on 2026-12-03; pull requests #866 (feed capability) and #985 merged; pull request #1183 (webmcp in the transport enum) among the open proposals; nomination windows of the proposed groups extended; an implementer's experimental flag on issue #1159. The same milestone correction in `browsers-webmcp` and `w3c-webmcp-cg-report`.
- `w3c-agenticweb-wg`: the draft charter read at its state of 2026-12-04: a new mission, the out-of-scope list rewritten, two community groups added to the coordination list and the TAG entry removed; `w3c-agent-to-web-framework-cg` read against it.
- `oidf-aauth`: the minutes of the first meeting (2026-11-30): initial chair and editor, the scope and six drafts adopted.
- `kya-os`: in seams S1 (`/.well-known/mcp`) and S4 (signed response proofs and audit receipts); the ratification text and the edits since, and release 1.27.0.
- `shopify` (AI Toolkit v2.6.0), `w3c-did-resolution` (Candidate Recommendation Draft of 2026-11-30), `x402` (pull request #1986 closed), `aaif-wg-agentic-commerce` (September report merged), `aaif-identity-trust` (two integrations moved to the Verified tier), `schemaorg-open-agent-commerce-items` (pull request #4957 merged, issue #4928 closed).
- `w3c-ai-agent-protocol-cg`: the TPAC item removed from the next commitments (TPAC has passed).
- Seams: in S3, APS section 4.4 on cumulative spend across a delegation subtree, and NTI-1 read again; in S1, an implementer's experimental flag for a media type of the UCP profile; KYA-OS in S1 and S4; the seams are still four.
- Disclosure: contributions of the author of this map from 2026-11-30 to 2026-12-07, among them a technical note on Zenodo; the minutes of an AAIF workstream that list this map among its resources.
- Calendar: the 60-day window moved to 2026-12-07.

Deferred to 1.9:

- Facts dated after 2026-12-04, among them KYA-OS pull request #361 (merged 2026-12-05), the evidence-link proposals of 2026-12-06 in UCP, ACP and A2A, Lighthouse pull request #17617 and WooCommerce pull request #71850.
- The AAIF mailing lists of the Security and Privacy and the Identity and Trust working groups, not read for this version, apart from one message of the author in Disclosure.
- Changes of sources reported by the weekly freshness check and not yet qualified.

Not included, by decision: draft-craig-oauth-rar-payment-mandates, draft-nandakumar-agentproto-pace-authz, UCP Discussion #1130 and an a16z analysis of agent buying.

**1.7 (2026-11-30).** One entry added (`kya-os`); corrections and additions to the living version. Facts dated after Friday 2026-11-27 are deferred to 1.8, except corrections of the state of a source already cited and contributions of the author of this map.

IETF, read again on the datatracker on 2026-11-30:

- `ietf-aipref`: the minutes of the two IETF 127 sessions (posted 2026-11-23): two issues on the attachment draft closed, a design team on attaching preferences in robots.txt, three options for the AI Use category discussed; pull requests #252, #253 and #262 merged, #258 and #260 open.
- `ietf-vcon`: the minutes of the IETF 127 session (posted 2026-11-24): the recharter to go forward with the privacy section restored, the adoption of two drafts to be taken to the list, an interim in December with no date.
- `ietf-webbotauth`: draft-suresh-webbotauth-verification-outcome-00 and an implementation report of httpsig-protocol-01 posted to the list by its author (2026-11-21); draft-mckenna-webbotauth-collection-attestation-03.
- `ietf-audit`, `ietf-dnsaid`, `ietf-dawn`, `ietf-wimse-aims`, `mcp-server-card`: new revisions of cited drafts (sharif -11, gruszka -12, mih-scitt -06, shankarlingam -03, zhang-dawn -10, zambo-aer1-wimse-mapping -03).

Additions:

- `kya-os`: new entry (context), the KYA-OS specification 1.0.0 kept in the repository of the DIF Trusted AI Agents Working Group, with its Entity Card profile and MCP binding; `dif-trusted-ai-agents` read again.
- `ucp`: the census of 2026-11-28 by Kin Lane in Discussion #867 (562 hosts serving a UCP profile, by platform; Wix from 205 hosts on 1 November to 21), included one day after the Friday cut-off, as announced in Discussion #867; the EU-law proposals #1132 to #1139 among the open proposals; issue #1159 on a media type for UCP profiles.
- `a2a-discovery`: pull request #2378 (the Agent Card at the root of the agent endpoint), merged into the branch dev-1.1 on 2026-11-27.
- `lf-ai-catalog`: release v0.9.0, the release candidate for 1.0 (2026-11-22).
- `aaif-wg-agentic-commerce`: a further Capability Map input among the open proposals.
- Seams: in S1, the missing media type of a UCP profile; in S3, a note on who answers for an agent (ARIA, ODIS, APS, NTI-1, KYA-OS) and on spending limits as an attribute of a delegation; the seams are still four.
- Disclosure: contributions of the author of this map from 2026-11-19 to 2026-11-30, among them an intervention recorded in the AIPREF minutes and a source check of the mappings of the W3C AI KR trust record.

Corrections:

- gs1-conformant-resolver: 400 case and linkType selection restored from the 1.2.1 text.
- Calendar: the 60-day window moved to 2026-11-30.

Deferred to 1.8:

- Facts dated after 2026-11-27 that were not announced for this version, among them a comment of 2026-11-30 on UCP issue #1159 and later UCP, WIMSE and agentproto threads.
- draft-craig-oauth-rar-payment-mandates and draft-nandakumar-agentproto-pace-authz; UCP Discussion #1130.
- Agent Name Service, WooCommerce pull request #70510, UCP pull request #1121, the membership of the Shopping Tech Council, AAIF identity and trust issue #13 and project proposals #72 and #73, the TPAC item of w3c-ai-agent-protocol-cg, a numbered seam for stopping an agent.
- Changes of sources reported by the weekly freshness check and not yet qualified.

**1.6 (2026-11-23).** One entry added (`oidf-aauth`); corrections and additions to the living version. Facts dated after Friday 2026-11-20 are deferred to 1.7, except corrections of the state of a source already cited (among them the minutes of IETF 127 posted after the meeting) and contributions of the author of this map.

IETF 127 (14 to 20 November 2026), read again on the datatracker on 2026-11-23:

- `ietf-agentproto`: the first session of the working group was held; the use cases draft was posted as draft-ietf-agentproto-usecases-requirements-00 (2026-11-20); no architecture draft was chosen.
- `ietf-audit`: the BoF was held; the minutes record that no working group is chartered for now and that a second BoF is to follow; the six polls of the session as recorded by the datatracker; the expected-record draft announced for before the meeting is not found on the datatracker and leaves the next steps.
- `ietf-webbotauth`: the changes agreed for the working group draft; tracking of users, sessions and sub-agents confirmed outside the charter.
- `ietf-wimse-aims`, `ietf-dawn`: sessions held, with their polls; no working group draft in DAWN.
- `kyapay`: section Issuer Records of kyapay-token-04 read; the draft was presented to the OAuth working group, with no call for adoption.
- `ietf-aipref`, `ietf-vcon`: sessions held; no minutes were posted by 2026-11-23, so their outcome is not reported; three pull requests merged into the AIPREF vocabulary draft on 2026-11-19.
- Calendar: the IETF 127 rows removed; the 60-day window moved to 2026-11-23.

Additions:

- `oidf-aauth`: the AAuth Working Group of the OpenID Foundation, from its public page (2026-11-11), charter and repository; first meeting on 2026-11-30.
- `pap`: the content of version 1.0 (specification section 4.1, operations section 8.1, change log) and Sierra's announcement of 2026-11-13, given as Sierra's statement; an individual IETF draft built on PAP among the open proposals.
- `ucp`: the WebMCP transport binding draft, regional working group charters (2026-11-20), food checkout announced as a draft, catalog recommendations, lodging proposals, the minutes of the Governing Council of 2026-11-13 and of the Shopping Tech Council of 2026-11-06, the feed capability approved and not merged by 2026-11-20, the Ask Operator extension.
- `w3c-agenticweb-wg`, `w3c-did-resolution`, `mcp-core`, `browsers-webmcp`, `lf-ai-catalog`, `aaif-identity-trust`, `aaif-wg-agentic-commerce`, `emvco-agentic-payments-framework`: explainers resolved by the Web Machine Learning CG, the DID Resolution draft of 2026-11-20 on relativeRef, the Events extension and the next MCP release date, WebMCP in Brave and in the MCP Apps SDK, ADR-0028 of AI Catalog, version 1 of Agent Identity Primitives, comments on issue #5, the EMVCo article on the public review.
- `ietf-webbotauth`: OpenAI's announcement of ChatGPT Wallet asks businesses to recognise Web Bot Auth signatures.
- Seams: a section "Unowned seam: stopping an agent", not numbered, from the public minutes of the AAIF Security and Privacy Working Group of 2026-11-10; the seams are still four.
- Disclosure: contributions of the author of this map not yet listed, from 2026-10-25 to 2026-11-23, among them comments on UCP, AIPREF and W3C lists, a presentation at the vcon session and interventions recorded in the AUDIT and OAuth minutes; a row of 2026-11-02 corrected.
- `map.json`: two top-level fields, `version` and `doi` (the version DOI once assigned, else the concept DOI), next to `generated`.
- For agents and tools: a link to the thematic views built on the data of this map, which are not part of the map.

Corrections:

- `ucp`: the census of 2026-10-30 by APIs.io counted 1 Wix host; Kin Lane has since corrected it on the measurements page of APIs.io (205 Wix hosts in the run of 2026-11-02, 204 of them already in the earlier list). RFC #550 and issue #904 were closed on 2026-11-20.
- `acp`, `lf-ai-catalog`, `shopify`, `ietf-dawn`, `ietf-audit`, `ietf-dnsaid`, `mcp-server-card`, `w3c-agent-identity-registry-cg`: an open proposal closed by its author, an issue closed, the latest toolkit release, new revisions of cited drafts, the minutes of a call found on the list.

Deferred to 1.7:

- Facts dated after 2026-11-20: the Web Bot Auth implementation report and draft-suresh-webbotauth-verification-outcome-00, the series of EU-law issues on UCP, new comments on AAIF identity and trust issue #13, new AAIF project proposals.
- The outcomes of the AIPREF and vcon sessions of IETF 127, until their minutes are posted.
- Agent Name Service, WooCommerce pull request #70510, UCP pull request #1121 and the membership of the Shopping Tech Council; draft-craig-oauth-rar-payment-mandates, which no entry covers.
- A numbered seam for stopping an agent.

Published on the site after 1.5 and before 1.6 (until now under "Since 1.5"), part of 1.6:

- `trace`: Correction to 1.5: version 1.5 said that MAINTAINERS.md no longer lists the two OPAQUE Systems spec editors; since 2026-10-15 it lists them under Emeritus and says that they remain owners of the agentrust-io organization. The status of 1.4 kept in the evidence carries a dated note.
- `ucp`: Correction to 1.5: pull request #890, merged on 2026-11-10, was still given as a draft in the open proposals and in the payment comparison row; the row now quotes the merged text on the record against which a dispute is resolved.
- `ucp`: nominations for the Local Services and B2B Procurement councils opened on 2026-11-14; Discussion #864 has eight comments, none from a maintainer; the Known Good page records a correction of 13 October to its checkout count.
- `accord-project`: a new commit and a release of the mttrbrts/agentic-obligations prototype on 2026-11-16.
- `iab-tech-lab-aamp`: the press release announces that the OpenProposal comment period was extended to 2026-11-10.
- `w3c-did-resolution`: Candidate Recommendation Draft of 2026-11-15.
- `ietf-webbotauth`: the working group draft is at revision -01 of 2026-10-29.
- `kyapay`: kyapay-token-04 and using-kyapay-tokens-03 (2026-11-16).
- `ietf-agentproto`: the charter page is now headed "Charter", no longer "Proposed Charter".
- `mcp-core`: the specification directory also holds 2024-11-05, missing from the list read on 2026-10-13.
- `pap`: the quotations of version 0.1 now point to the versioned pages of 0.1, since the unversioned addresses serve version 1.0; the boundary follows the Path to 1.0 page as it reads now.
- `aaif-identity-trust`: the address of a proofable/docs commit had a wrong last character in its hash; corrected.
- `emvco-agentic-payments-framework`: three EMVCo pages moved to /news-publications/; same content, new addresses.
- `w3c-did-wg`: the charter of the Decentralized Identifier Working Group was approved on 2026-11-16 and runs to 16 November 2028; the entry is no longer named a proposed charter.
- `w3c-did-methods-wg`: the charter of the DID Methods Working Group was approved on 2026-11-13 and runs to 3 November 2028; the entry is no longer named a proposed charter.
- Presentation: the table Payment protocols compared stays within the text column on wide screens; Where things stand becomes one card per item on narrow screens; the text of the cells did not change.
- Disclosure: a reply of the author of this map on the list of the W3C Agent Identity Registry CG (2026-10-26).
- Changelog of 1.5: one wording change in the line on the nine status rewrites.

**1.5 (2026-11-16).** No entry added; corrections and additions to the living version. Facts dated after Friday 2026-11-13 are deferred to 1.6, except corrections of the state of a source already cited, read again at the source on 2026-11-16 (among them version 1.0 of the Personal Agent Protocol, published on 2026-11-14).

Corrections:

- `pap`: version 0.4 published as the 1.0 release candidate (2026-11-11) and version 1.0 published and frozen on 2026-11-14; the content of 1.0 is left to a later version.
- `ucp`: issue #858 moved from the milestone 2026-12-08 to 2027-03-30 on 2026-11-09; pull requests #897 (food checkout) and #933 merged; WooCommerce pull requests #69577 and #70680 merged; labels of the Payments working group charters #1049 and #1050.
- `ietf-audit`: pull request #61 merged on 2026-11-10 with the VCON sentence reworded by a review suggestion; an Out-Of-Scope section added to the charter text (pull request #66).
- `ietf-dnsaid`: the DNS-AID draft replaced on 2026-11-02 by draft-mozleywilliams-dawn-dnsaid-00.
- `w3c-did-resolution`: Candidate Recommendation Drafts of 2026-11-09 and 2026-11-10.
- `w3c-webmcp-cg-report`: the published report is dated 13 November 2026; the charter deliverable that takes WebMCP as initial input.
- `w3c-agenticweb-wg`: the proposed chairs entered in the draft charter (2026-11-11); the security review label of the Strategy issue (2026-11-12).
- `w3c-gs1-ecommerce-workshop`: the TPAC breakout held on 2026-10-28 and the draft workshop report of 2026-11-10.
- `aaif-identity-trust`, `acp`, `shopify`, `trace`: a revised comparison record (2026-10-20), the OpenAI checkout pages now redirecting, the command-line client at 1.3.0, the maintainers file.

Additions:

- `ucp`: purchase options and subscription policy (pull request #890, merged on 2026-11-10); the reference price `list_price` (pull request #1016 with #1031, merged on 2026-11-09); the minutes of each council read in the folders, with the date each was added, at 2026-11-13.
- `ietf-audit`: the BoF agenda for IETF 127 (2026-11-08); the number of issues and pull requests of the architecture draft repository.
- `ietf-wimse-aims`: sections 10.1, 10.8 and 11 of revision -01.
- Status: nine entries whose status had grown into a list of readings (`ietf-vcon`, `ietf-agentproto`, `aaif-identity-trust`, `trace`, `ietf-webbotauth`, `w3c-did-resolution`, `ietf-audit`, `w3c-ai-agent-protocol-cg`, `ietf-dnsaid`) give the current state; the status of 1.4 is kept word for word in the evidence of each, as for `ucp` in 1.4.
- Calendar: the 60-day window moved to 2026-11-16, past rows removed, the IETF 127 times read again on the datatracker, the aipref sessions added.
- Disclosure: contributions of the author of this map from 2026-11-03 to 2026-11-13.
- Site: the home page gives the counts of entries, primary sources, links and seams, generated from the files at each build.

Deferred to 1.6:

- An EU Digital Product Passport Registry note for seams S1 and S2: the addresses of the guidelines are still not in a file that can be read again.
- The division of work between AUDIT and VCON written on the audit list on 2026-11-09: the message has not been read again by this map.
- A2A pull request #2378, the bazatap census, AAIF identity and trust issue #21, WooCommerce pull request #70510 (merged on 2026-11-13), UCP issue #969 (no schema.org or JSON-LD text found in it).
- Candidates read only in part by 2026-11-13: the NIST NCCoE agent identity and authorization project, LF Decentralized Trust, draft-peterson-stir-agentic, an interruption and revocation seam, AAuth and Mission-Bound Authorization.
- Revisions and changes after 2026-11-13, among them KYAPay -04 and -03, the DID Resolution draft of 2026-11-15 and the nominations for two UCP councils.

**Since 1.4 (not a numbered version).** Corrections to the living version, for the next numbered version.

- `gs1-web-vocabulary`: the status in 1.4 gave the reading date of the GS1 Web Vocabulary change log, 2026-11-09, in parentheses after its newest entry, 1.17.0, so that it read as the date of that version; the change log gives no dates and does not yet list 1.18 (read again on 2026-11-09).
- `ietf-wimse-aims`: the status in 1.4 gave revision 00 as the latest, from a reading on the morning of 2026-11-02; revision 01 was posted at 18:20 UTC the same day and expires 2027-05-06. The status now gives -01 and what it changes (read on 2026-11-09).
- Evidence: up to version 1.4, the public files and entry pages printed only the first sentence of each entry's evidence of reading (`read`, and `not_read`); in 52 of 64 entries the rest of `read` was left out, and in 5 the rest of `not_read`, including the 1.3 readings of `ucp` that the 1.4 changelog describes as kept word for word. From 2026-11-09 the evidence is published in full; the text of the 1.3 status of `ucp` is also in the v1.3 tag.

**1.4 (2026-11-09).** Two entries added (`gs1-epcis`, `gs1-web-vocabulary`); corrections and additions to the living version. Facts dated after Friday 2026-11-06 are deferred to 1.5, except corrections of the state of a source already cited (the move of the agentproto use cases draft to the working group stream on 2026-11-07) and contributions of the author of this map.

Between 1.3 and 1.4, on the living version:

- Site header: the one-line description of the map is shown under its name on every page; the home page no longer repeats the name and the tagline above its text, and each page has one h1 (presentation only, no change to the data).

Corrections:

- `x402` and seam S1: pull request #8 of the Domain Discovery working group and pull request #2979 of the core repository, which version 1.3 called no longer reachable (404 on 2026-11-02), are reachable and open again on 2026-11-09; the two open proposals are open again.
- `ietf-agentproto`: draft-agentic-ai-usecases-requirements is at -07, published on 2026-11-02, and on 2026-11-07 it moved to the IETF stream in the agentproto group as "Candidate for WG Adoption".
- `kyapay`: kyapay-token-03 and using-kyapay-tokens-02 (2026-11-02), still individual submissions; the -03 text replaces the -02 as source.
- `ietf-vcon`: draft-ietf-vcon-vcon-core is at -05 (2026-10-31).
- `w3c-did-resolution`: Candidate Recommendation Draft of 2026-11-03.
- `lf-ai-catalog`: pull request #117 merged on 2026-10-28 and pull request #91 closed without merge on 2026-10-29, both out of the open proposals.
- `a2a-core`: the Technical Steering Committee has nine seats since 2026-10-20, with Bloomberg.
- `ucp`: the status is rewritten as the state at 2026-11-06; the readings of 1.3 are kept word for word in the evidence. The passed target of issue #682 is replaced by the lodging milestone of 2026-12-08.
- `w3c-tpac-2026`: breakouts #22, #34, #69, #71 and #84 are recorded as held, on their published draft minutes; breakout #95 was not held.
- `w3c-digital-policy-wg`: the draft charter of the entry is unchanged since 2026-10-05; a second draft charter, Digital Policy Platform Working Group, sits next to it.

Additions:

- `gs1-epcis` and `gs1-web-vocabulary` (new entries, issues #27 and #29), and the relevance of `gs1-conformant-resolver` and `gs1-digital-link` rewritten from the standards (issues #23 and #25); read on ref.gs1.org on 2026-11-09. The EPCIS archive gives version 2.0.1, while the PDF it serves prints Release 2.0; an ISO/IEC 19987 equivalence is not stated on the pages read. Seam S2 gains both entries.
- `ucp`: governance from GOVERNANCE.md and TC_ELECTIONS.md (four councils, founders and seats, minutes published, the Local Services and B2B Procurement charters approved on 2026-11-04 and 2026-11-05, the domain working groups and two Payments working group charters proposed on 2026-11-05); lodging as a working draft on main, not in a published release, milestone 2026-12-08; identity linking pull request #998 (2026-10-31); a method note on the WooCommerce discovery fixes for censuses of `/.well-known/ucp`.
- `ard` and `ietf-dawn`: the three ARD drafts of 2026-10-30 taken to DAWN and on the IETF 127 agenda; third-party implementations declared in ard-spec issues; the `TrustManifest` key of the entry schema; the DAWN charter sentence on initial discovery only; current revisions of the individual DAWN drafts. The discovery paths counted on the home page are unchanged (ARD was already counted).
- `ietf-audit`: draft-gruszka-audit-decision-receipts-05; the state of the charter text on VCON (a review suggestion, not merged); the vCon AI agent extension draft.
- `ietf-vcon`: draft-birkholz-vcon-ai-agent-extension-00.
- `ietf-wimse-aims`: the AER-1 conformance corpus (issue #19); revisions of draft-hulea-wimse-agent-mandate and draft-zambo-aer1-wimse-mapping.
- `ietf-webbotauth`: agent-census pull request #143 (2026-11-01).
- `ap2`: issue #393, with the fact checked at the source that version 0.2.0 has no Intent Mandate.
- `pap`: versions 0.2 and 0.3; the reference implementation promised for about 2026-11-09 not published by 2026-11-06.
- `w3c-agenticweb-wg`, `w3c-webmcp-cg-report`, `w3c-ai-agent-protocol-cg`, `w3c-web-payment-security-ig`: TPAC minutes and the co-chairs' summary of breakout #22, the WebMCP resolutions of 2026-10-27, the state of the charter at 2026-11-06, the WebKit explainer of a digital credential payment method.
- `shopify`: toolkit release v2.3.0.
- Seams: ARD at DAWN and the Lighthouse `agentmap` directive, GS1 at breakout #22 (S1); schema.org identifiers over http and https (S2).
- Disclosure: contributions and presence of the author of this map from 2026-10-28 to 2026-11-07.
- Site: the current version as a pill next to the name in the header; the blue strip of the entry pages keeps the maintainer and the Introduction link.

Deferred to 1.5:

- An EU Digital Product Passport Registry note for seams S1 and S2: the guidelines were read by the author's chat on 2026-11-03 but their addresses could not be re-read for this version.
- UCP: purchase options (pull request #890, not merged, based on another branch); the lodging council minutes of 2026-11-03 (published 2026-11-07); issue #969; a row on schema.org-shaped attributes and published JSON-LD.
- A2A pull request #2378; the bazatap census; AAIF identity and trust issue #21; vCon pull request #43; WooCommerce agent readiness pull requests #70499 and #70509; KYAPay pull requests merged on 2026-11-02 (their text in the published revision not checked); the AUDIT agenda for IETF 127 (2026-11-08).
- The same status rewrite as `ucp` for nine other entries whose status has piled up readings.

Credit: Sven Böckelmann (issues #23, #25, #27 and #29; his disclosure is in the evidence of the four entries) and zambodotdev (issue #19).


**1.3 (2026-11-02).** No entry added; corrections and additions to the living version. Facts dated after Friday 2026-10-30 are deferred to 1.4 (among them UCP pull request #998 on identity linking, the UCP Governing Council minutes of 2026-10-30, draft-hulea-wimse-agent-mandate-01 and draft-zambo-aer1-wimse-mapping-02), except contributions of the author of this map and proposals made to this map in its own issues.

Corrections:

- `ucp`: pull request #634, the return policy extension, was merged into main on 2026-10-23; the entry said it was open.
- `ucp` and Calendar: the two dates of issue #924 (nominations by 2026-10-23, initial package on 2026-11-02) are removed: the issue was revised on 2026-10-23, nominations were due by 2026-10-30, and no date for a package remains.
- `w3c-agenticweb-wg`: after pull requests #901 and #907 to #910 (2026-10-29 and 2026-10-30) the draft charter has five normative deliverables and a threat model, no longer WebMCP alone, and two more out-of-scope items.
- `w3c-agent-identity-registry-cg`: the minutes the entry said were not found are in the group's repository; the minutes of 2026-10-20 and the next meeting (2026-11-17) are reported.
- `ietf-individual-seller-drafts`: the sentence quoted from draft-hood-agtp-merchant-identity is attributed to -02; it is not in -03.
- `x402` and seam S1: pull request #8 of the Domain Discovery working group and pull request #2979 of the core repository are no longer reachable (404 on 2026-11-02; how they were removed is not known); the entry keeps them among the open proposals, as closed, and says that the discussion on the content of `/.well-known/x402` continues in issue #11 of the working group.
- `w3c-tpac-2026`: TPAC is reported in the past; breakout #25 was canceled; no other session is recorded as held, since no minutes were found.
- Tools: `build_map.py --check` refuses a key repeated in the same mapping, which YAML would otherwise keep once and drop silently; it runs a self-test first.

Additions:

- `aaif-structure`: 305 members as AAIF states it, the AAIF Landscape at landscape.aaif.io, and the date of 2026-10-15 of the Ecosystem Architecture Map, passed with no release.
- `ucp`: the Identity Linking capability and the Loyalty extension; issue #947 (B2B Procurement charter); the release train decided by the Shopping Tech Council on 2026-09-25, with the difference between the dates in the minutes and the linked milestones; pull requests #1017 to #1020 on business identity and seller attribution; lodging booking and cancellation policy on main since 2026-09-24; a census by Kin Lane of 2026-10-30, cited with its licence (CC BY-NC-SA 4.0) and not incorporated; participation and Disclosure.
- Disclosure: contributions of the author of this map from 2026-10-23 to 2026-11-02 (UCP, W3C, Lighthouse, AI Catalog).
- `w3c-agenticweb-wg`: the W3C TAG Group Note "User Agents" (2026-10-22), as a statement; issues #905 and #906 open; participation (charter text proposed by the author of this map and merged with pull request #908).
- `w3c-ai-agent-protocol-cg`: the white paper and what it compares; the WebAgents Community Group meeting at TPAC with a talk by this group's co-chairs.
- `ard`: pull request #111, informative observability guidance; participation.
- `lf-ai-catalog`: participation.
- `ietf-dawn`: overlap with `ietf-dnsaid`; draft-king-dawn-requirements-02; draft-jakab-dawn-agent-discovery-mdns-01 (issue #18); the individual drafts draft-artamokhov-dawn-marketplace-discovery-01, draft-artamokhov-dawn-index-federation-01 and draft-dinuzzo-best-protocol-02, as candidates not counted on the home page.
- `mcp-server-card` and `ietf-dnsaid`: draft-morrison-mcp-dns-discovery-09, DNS discovery of MCP servers, with its author's disclosure (issue #22).
- `ietf-individual-seller-drafts`: draft-hood-agtp-merchant-identity-03 and draft-hood-agtp-commerce-01.
- `ietf-wimse-aims` and seam S4: AER-1, draft-zambo-aer1-26, execution receipts for agent tool calls (issue #19); draft-hulea-wimse-agent-mandate-00.
- Seam S3: the OAuth WG document draft-ietf-oauth-delegate-sd-jwt-00; the individual drafts draft-martinez-itp-agent-mandates-00 and draft-kroehl-agentic-trust-aae-02 (issue #20); prior work on attenuated delegation (SPKI, Macaroons, Biscuit, zcap, UCAN, AAuth).
- Seam S2: product classifications (ETIM, ECLASS, GS1 GPC), as distinct from product identity.
- `gs1-conformant-resolver`: the success path of the standard (redirect, linkType, linkset, default link, 300 Multiple Choices).
- `acp`: pull request #316 (dispute resolution extension) as an open proposal, with the note that its proposer publishes a policy under which it would resolve such disputes; issue #304 is now a Discussion.
- `ap2`: issue #338 (dispute-time evidence file) as an open proposal.
- `aaif-identity-trust`: the brief posted on issue #15 on 2026-10-31 after MintID's presentation to the AAIF Agentic Commerce Working Group, as a statement of the party; MintID stays an open proposal.
- `w3c-gs1-ecommerce-workshop`: the KYA-OS position statement and the three position-statement PDFs (issue #21).
- Home page: at least nine discovery mechanisms or publication paths, with `/.well-known/x402`.
- Repository: an issue template for proposing a new entry.
- Credit: proposals by Marc Molas (issue #15), ljakab (issue #18), zambodotdev (issue #19), MoltyCel (issue #20), H0BB5 (issue #21) and maxchop (issue #22).

Between 1.2 and 1.3, on the living version:

- `ietf-agentproto`: the IETF 127 session is scheduled on 2026-11-16, 14:00 to 16:00 San Francisco time, room Continental 5 (datatracker agenda, read on 2026-10-26).
- `ietf-webbotauth`: the IETF 127 session is scheduled on 2026-11-17, 16:30 to 18:30 San Francisco time, room Continental 4 (datatracker agenda, read on 2026-10-26).
- `ietf-audit`, `ietf-vcon`, `ietf-dawn`, `ietf-wimse-aims`: the IETF 127 sessions with day, time and room: AUDIT BoF and vcon on 2026-11-17, dawn on 2026-11-19, wimse on 2026-11-18 and 2026-11-19 (the second a joint session with OAUTH) (datatracker agenda, read on 2026-10-26).
- Calendar: the IETF 127 sessions of agentproto, AUDIT (BoF), vcon, webbotauth, wimse (two, the second a joint session with OAUTH) and dawn, read on the datatracker agenda on 2026-10-26.
- Site header: map name on every page, link to the repository, short introduction for visitors arriving on an inner page. External links open in a new tab and are marked.
- Site tables: dates kept on one line and long source URLs shown as short link text (the links are unchanged).
- Site layout: tables kept within the text column, header line and intro box aligned to it (links unchanged).
- `ucp`: the well-known URI suffix `ucp` is registered in the IANA Well-Known URIs registry (provisional, registered 2026-10-26); the registration request (issue #92) was closed on 2026-10-27 (registry read on 2026-10-27).
- Seam S1 and the home page: `/.well-known/ucp` is counted among the paths registered with IANA, with `agent-card.json`.
- Home page: IETF DAWN is described as a working group since 2026-10-22 (approved charter charter-ietf-dawn-01), no longer as a charter in external review.

**1.2 (2026-10-26).** One entry added; corrections and additions to the living version.

Corrections:

- `aaif-identity-trust`: the entry said on 2026-10-09 and 2026-10-13 that no release notes were found for the MintID tags; that was a misreading, since CHANGELOG.md is present in the tagged tree since public-v2026-10-06. Corrected on 2026-10-19 after issue #16, which also reported the merge of pull request #288 on 2026-10-13 and the independent run on issue #13; the status was re-read and is dated 2026-10-19.
- `aaif-identity-trust`: issue #16 is named in the text of the evidence instead of linked.
- `aaif-identity-trust`: the name of the entry was cut after "issue" wherever it was shown, including in version 1.1, because the YAML file read the rest as a comment; it is now quoted and shown in full.
- Tools: `build_map.py --check` refuses an unquoted value followed by " #", which YAML reads as a comment, and names file, key and line; it reads the source text, after a self-test.
- `ucp` and Disclosure: after the comments of the author of this map on PR #966, the entry reports what the PR author wrote on 2026-10-22 (an update pushed, then the merge into the branch of PR #634), no longer that the comments were acted on.

Additions:

- `ietf-audit`: adjacent work, the individual Internet-Draft draft-mih-scitt-agent-action-capsule-05 (read on the datatracker on 2026-10-21).
- `aaif-identity-trust`: a context entry for MintID, proposed in issue #15, is recorded under Open proposals; the PyPI records and the AAIF list messages it cites could not be read.
- New entry: `iab-tech-lab-aamp` (context), IAB Tech Lab AAMP 3.0 and OpenProposal, a draft whose public comment period ran until 2026-10-22; its proposals on a well-known manifest and on Web Bot Auth are listed as open proposals.
- `ietf-dawn`: the working group was formed on 2026-10-22 (charter-ietf-dawn-01; chairs Dapeng Liu and Frank Brockners, technical advisor Kehan Yao, Area Director Éric Vyncke); milestones of the approved charter; the entry was reviewed after the formation (no WG document yet, revisions of the individual drafts, the BoF and telechat states in the past tense), and seam S1 follows it.
- `ietf-dawn`: the individual draft draft-jakab-dawn-agent-discovery-mdns-00 (mDNS and DNS-SD on a local link), proposed in issue #18.
- `w3c-ai-agent-protocol-cg`: the meeting of 2026-10-21 and pull request #46 (open, no choice recorded between two approaches); participation and Disclosure.
- `ucp`: pull request #966 merged on 2026-10-22 into the branch of PR #634 (not into main), with the `not_accepted` wording of policy_return.json; #940 merged, #985 open; participation and Disclosure.
- `w3c-tpac-2026`, `w3c-agenticweb-wg`: slots of the breakouts on agents, breakout #22 on 2026-10-30 with a discussion of the Agentic Web charter proposed for it; the charter is still in refinement.
- `w3c-browser-testing-tools-wg`: the new charter of the Browser Testing and Tools Working Group (2026-10-20 or 2026-10-21 to 2028-10-20, as each W3C page states it), whose scope includes agentic browsing.
- `ietf-webbotauth`: draft-illyes-webbotauth-cbcp-01 (2026-10-22), cbcp PR #23 and protocol PR #140 merged, the individual draft draft-kelley-webbotauth-sail-00; participation and Disclosure.
- `ietf-audit`: issue #64 of the BoF preparation repository on an out-of-scope section; still a BoF with no charter on 2026-10-23.
- `ietf-agentproto`: the IETF 127 session is waiting for scheduling.
- `ietf-vcon`: the interim of 2026-10-22 (no minutes yet) and pull request #41 changed after it; participation and Disclosure.
- `ap2`: the AP2 documentation and the FIDO "Agentic AI" page on the FIDO working groups, each attributed to its source (issue #11).
- `a2a-discovery`: pull request #2240 merged on 2026-10-21 into the branch dev-1.1 (not into main): AI Catalog is the preferred discovery mechanism there; seam S1 follows it.
- `x402`: added to seam S1, with the Domain Discovery working group (PR #6 merged; PR #8 and issue #11 open) and PR #2979 open, proposed in issue #17.
- `aaif-structure`: ten hosted projects listed on aaif.io/projects, four of them announced on 2026-10-22.
- Calendar: the events of 2026-10-22 marked as held, the comment deadline of the DID WG charter (2026-11-05) added, and the rows checked again on 2026-10-23.
- `ietf-vcon`: pull request #41 merged on 2026-10-25 into main of the core draft repository; state of the charter on the datatracker re-read.
- Disclosure: the two rows on vCon pull request #41 give its state as merged on 2026-10-25.
- Credit: proposals by Michael Blake (issue #17), Marc Molas (issues #15 and #16), Alan Blount (issue #11) and ljakab (issue #18).

**1.1 (2026-10-19).** Two entries added; corrections and additions to the living version.

- New entries: `anp` (issue #6) and `accord-project` (issue #1).
- `a2a-core`, `a2a-discovery`: org corrected from Linux Foundation to AAIF; A2A joined AAIF as a hosted project (AAIF, 2026-08-17; Growth Stage, A2A blog of 2026-08-27) (issues #7 and #8).
- `mcp-core`, `mcp-server-card`: org corrected from Linux Foundation to AAIF; MCP is listed among AAIF's projects, and the Server Card is the work of an MCP Working Group (issues #9 and #10).
- `aaif-structure`: hosted projects listed from aaif.io/projects (issue #13).
- `ap2`: date of the donation and Google's announcement added, with the FIDO working groups named in the FIDO release; the wording of the status and of the governance row stays open in issue #11.
- `fido-agentic-standards`: Google's "donating" reported next to FIDO's "contributed" (issue #12).
- Proposals: A2A issue #2323 under `a2a-core` (issue #5); A2A issue #2043 under `a2a-discovery` (issue #4); did:dns issue #12 and draft-ranjbar-dane-did under `ietf-dnsaid` (issue #3); draft-ranjbar-dane-anchored-identity added to `ietf-dnsaid` (issue #2).
- IETF: individual Internet-Drafts are now labelled as individual wherever they are named, and the Method gives the Datatracker's wording on their standing; one entry no longer calls an individual submission an "Independent Submission".
- IETF revisions updated: `draft-agentic-ai-usecases-requirements` -04 (`ietf-agentproto`) and `draft-zhang-dawn-agent-discovery-framework` -07 (`ietf-dawn`), read on the datatracker on 2026-10-16.
- `w3c-ai-agent-protocol-cg`: overlap with `anp` added.
- 2026-10-16, update cadence: the header, the footer and the page for agents and tools say the map is updated weekly; Method and CONTRIBUTING state that numbered versions go out on Mondays.
- 2026-10-15, `dif-trusted-ai-agents`: org corrected to Linux Foundation, reported by a DIF participant on the AAIF Taxonomy list.
- 2026-10-15, CONTRIBUTING and issue template: proposals now state the proposer's role and any employer or commercial interest.
- 2026-10-15, header: the citable version and the date of the live site are shown separately.
- Credit: corrections proposed by Alan Blount (zeroasterisk) in issues #7-#13 and PR #14.

**1.0.1 (2026-10-14).** Corrections and additions to the living version; no entry was added or removed.

- DAWN: the example "discover all agents in this shop" is given as the example of the local network, not as a commercial example on the web; the example of the public Internet is "discover all agents of example.org, for all its customers/members".
- Seam S1: the redirect rules of UCP and of the Personal Agent Protocol are said to differ (different paths and different readers), not to be opposite.
- Home and S1: the count of discovery paths is eight (the home page counted seven and left out the poppy.json of the Personal Agent Protocol).
- Disclosure: the pull request on the W3C charter drafts is recorded as merged on 2026-10-13.
- UCP: the census figure called "row 2" is "row 2 and ucp.version present", as its author wrote on 2026-10-14.
- Calendar: three provisional TPAC breakout slots, with their source and the conversion to Rome time.
- AI-USE.md: the hash it carries is that of the bundle of the released version, and the export checks it against the tag.
- Disclosure: the presentation to the AAIF Agentic Commerce Working Group is recorded as given on 2026-10-14, with the list message of that day.
- Disclosure: the time of the DAWN list message of 2026-09-25 is removed; the date stays.
- IANA: a registration request for `ucp` has been open in the registry's repository since 2026-06-06 (issue #92), and is recorded in S1 and in the UCP entry.
- TPAC: the entry follows the breakout calendar of 2026-10-14 (85 sessions, all marked tentative).
- Sources: archive links in `map.json`, in the JSON of each entry and on the entry pages.
- Presentation: the table "Payment protocols compared" has four columns, short labels for the source links, and may be wider than the text column; the text of its cells did not change.
