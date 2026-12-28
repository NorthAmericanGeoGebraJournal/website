---
layout: default
title: Submit
---

<span class="eyebrow">Authors</span>

# Submit a Manuscript

<p class="page-lead">
The North American GeoGebra Journal welcomes work on the use of GeoGebra in
mathematics education, K&ndash;16. There are no submission fees and no
publication fees, at any stage.
</p>

<div class="notice info">
<span class="notice-icon">&#9432;</span>
<div>
<strong>Open peer review begins 1 September 2026.</strong>
From its founding in 2012 until that date, NAGJ used double-blind review, with
the identities of authors and reviewers concealed from one another. Manuscripts
reviewed from 1 September 2026 onward are reviewed openly, as described on this
page. See <a href="{{ '/about.html' | relative_url }}">About</a> for the full
policy.
</div>
</div>

<p>
<strong>How it works:</strong> you write your paper in Markdown from our
<a href="https://github.com/NorthAmericanGeoGebraJournal/article-template" target="_blank" rel="noopener">article template</a>,
then open a submission issue on our
<a href="https://github.com/NorthAmericanGeoGebraJournal/editorial/issues/new/choose" target="_blank" rel="noopener">editorial repository</a>.
From 1 September 2026, review happens there in the open &mdash; with named
reviewers and a permanent, citable record.
</p>

<p>
You can write your manuscript offline in any text editor. To submit, it needs to
live in a GitHub repository so the journal can build and review it &mdash; but
that does <em>not</em> require git or the command line: start from the template
in your browser and upload your <code>paper.md</code> and figures by drag and
drop. New to GitHub, or would rather not? Say so in the submission issue and
we'll set the repository up for you.
</p>

Submission and peer review happen on GitHub. From 1 September 2026 they happen
in the open. Before you begin, please know what that means:

- **Review is public and signed, from 1 September 2026.** The review
  conversation takes place in a public GitHub issue, reviewers are named, and
  the thread is permanent and citable &mdash; whether the paper is accepted or
  not.
- **You write in Markdown.** You submit a `paper.md` file; the journal builds the
  typeset PDF for you, in the NAGJ house style.
- **A GeoGebra applet is welcome but not required.** A paper that gives the
  construction commands, or figures a reader can follow, is complete without one.
  Where a resource does exist, you host it (normally on geogebra.org) and we
  record its permanent URL. We do not host applets.

## How to submit

<div class="card">
<div class="card-title">Step 1 &middot; Start from the template</div>
<p>
Create your manuscript from the article template. Click <strong>Use this
template</strong> to get your own repository with <code>paper.md</code>,
a bibliography, a figures folder, and a workflow that builds your PDF. Make the
repository <strong>public</strong>; the journal's tools cannot read a private one.
</p>
<a class="btn primary" href="https://github.com/NorthAmericanGeoGebraJournal/article-template" target="_blank" rel="noopener">
Get the article template &nearr;
</a>
</div>

<div class="card">
<div class="card-title">Step 2 &middot; Write your paper</div>
<p>
Write in <code>paper.md</code> using Markdown for text and LaTeX for
mathematics. Edit it on GitHub, or upload it with <strong>Add file &rarr; Upload
files</strong>. Every change starts a build: open the <strong>Actions</strong>
tab, click the latest run, and download <strong>paper</strong> to see your
article in the journal's style. See the <a href="#preparation">preparation guidelines</a> below.
</p>
</div>

<div class="card">
<div class="card-title">Step 3 &middot; Open a submission issue</div>
<p>
When your manuscript is ready, open a submission issue in the editorial
repository and paste your repository's URL into the form. The form walks you through the author checklist and records your
consent to open review. An editor checks scope and conflicts, then assigns
reviewers.
</p>
<a class="btn primary" href="https://github.com/NorthAmericanGeoGebraJournal/editorial/issues/new/choose" target="_blank" rel="noopener">
Open a submission issue &nearr;
</a>
</div>

<h2 id="preparation">Manuscript preparation</h2>

Your `paper.md` front matter carries the article's metadata &mdash; it becomes
the PDF, the article page, and the citation record. Include:

- **Title**
- **Authors** &mdash; name, affiliation, ORCID and email where available; mark
  the corresponding author
- **Abstract** &mdash; roughly 200 words, one paragraph, no citations
- **Keywords**
- **Article type** &mdash; Research Article, Teaching Note, Classroom Activity,
  or Technical Note

The body then contains your text, mathematics, figures, and references. Do not
include volume, issue, or page numbers &mdash; the journal assigns those at
acceptance.

**The question reviewers care about most:** could a reader recreate what you
describe? Satisfy it with a linked GeoGebra resource, the construction commands,
or figures with a described procedure. Any one is enough; an applet is not
required.

<h2 id="ai-policy">Use of AI tools</h2>

Every submission must reflect human intention, expertise, and accountability.
AI tools have well-documented limits, and the authors, not the reviewers, answer
for what a manuscript says. This policy is adapted from the policy on AI use of
the Society for Industrial and Applied Mathematics (SIAM).

Authors must be human and able to defend every part of the submission. Each
co-author is accountable for the submission, its revisions, and the accepted
version. If a contributor is responsible for only one narrow part of the work,
say so in the manuscript's Acknowledgements and in the submission issue.

Every manuscript must include a section headed **Disclosure on AI use**, placed
before the references. It states which AI tools were used and for what, or that
none were used, and ends with the sentence "The authors assume responsibility
for all content." Grammar and spelling checkers need not be disclosed.

Any AI use in the following work must be disclosed and checked with particular
care.

- **Literature review and related work.** AI summaries can distort or invent
  what a paper claims. Make sure every description of prior work is accurate
  and that the review is complete.
- **Theorems, proofs, and derivations.** AI tools produce proofs that look
  plausible, are wrong, and are hard to check. The authors are responsible for
  the correctness of all mathematics.
- **GeoGebra constructions, scripts, and code.** AI-written commands or code can
  implement the wrong method or fail on cases nobody tested. Test them yourself,
  and make them available, as an applet, construction commands, or a public
  repository, so a reader can reproduce the work.
- **Data.** If AI tools generated or processed data, including classroom data,
  describe the method in enough detail to judge its validity and repeat it.
  Share the code and data where your ethics approval permits.
- **Figures.** Technical figures drawn directly by generative AI can contain
  invented detail. Produce figures by a process a reader can check, such as a
  screenshot of a construction or a plot from code. The authors are responsible
  for every figure being correct, and for any figure made or edited by AI not
  infringing copyright or trademark.
- **Citations.** AI tools invent references and misstate real ones. Cite only
  work you have read, and check that each citation supports the claim it is
  attached to.

Negligent or undisclosed use of AI, intentional or not, is grounds for an
integrity investigation under the journal's
<a href="https://github.com/NorthAmericanGeoGebraJournal/editorial/blob/main/policies/publication-ethics.md" target="_blank" rel="noopener">publication ethics policy</a>.
Possible outcomes are rejection, limits on future submissions to NAGJ,
notification of the authors' institutions, and correction or retraction of a
published article.

## Review and publication

<a href="https://github.com/NorthAmericanGeoGebraJournal/editorial/blob/main/checklists/author.md" target="_blank" rel="noopener">Author checklist</a>
&nbsp;&middot;&nbsp;
<a href="https://github.com/NorthAmericanGeoGebraJournal/editorial/blob/main/checklists/reviewer.md" target="_blank" rel="noopener">Reviewer checklist</a>
&nbsp;&middot;&nbsp;
<a href="{{ site.journal.reviewer_signup }}" target="_blank" rel="noopener">Volunteer to review</a>
&nbsp;&middot;&nbsp;
<a href="https://github.com/NorthAmericanGeoGebraJournal/editorial/blob/main/policies/review-process.md" target="_blank" rel="noopener">Review process</a>

From 1 September 2026, submitted manuscripts are reviewed openly by members of
the NAGJ editorial community. Articles published from 2027 (Volume 15) on are
released under
<a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a>,
with a permanent link back to their review record.

<div class="notice">
<span class="notice-icon">&#9432;</span>
<div>
New to GitHub, or unable to use a repository? That's fine &mdash; open a
submission issue anyway and note it there, or
<a href="{{ '/contact.html' | relative_url }}">contact the editor</a>, and we'll
help you through it.
</div>
</div>
