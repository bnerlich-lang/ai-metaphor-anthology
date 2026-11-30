[index.html](https://github.com/user-attachments/files/35615251/index.html)
# ai-metaphor-anthology<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Making Sense of AI — An Anthology</title>
<link href="https://fonts.googleapis.com/css2?family=Lato:ital,wght@0,300;0,400;0,700;1,400&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --sage:        #e8ede6;
  --sage-mid:    #d4ddd1;
  --sage-deep:   #9aad94;
  --cream:       #faf8f3;
  --cream-warm:  #f4f0e6;
  --stone:       #e6e0d4;
  --ink:         #1a1a1a;
  --ink-mid:     #3a3a3a;
  --ink-light:   #8a8678;
  --rust:        #8a5a3a;
  --rust-light:  #f0e6dc;
  --teal:        #3a6a68;
  --teal-light:  #e0eded;
  --plum:        #5a3a6a;
  --plum-light:  #ede0f0;
  --serif:       'Lato', system-ui, sans-serif;
  --body:        'Lato', system-ui, sans-serif;
  --sidebar-w:   260px;
  --header-h:    180px;
}

html { scroll-behavior: smooth; }

body {
  background: var(--cream);
  color: var(--ink);
  font-family: var(--body);
  font-size: 19px;
  line-height: 1.85;
}

/* ── HEADER ─────────────────────────────── */
.site-header {
  background: var(--sage);
  color: var(--ink);
  padding: 3rem 2.5rem 2.5rem;
  position: relative;
  overflow: hidden;
  border-bottom: 2px solid var(--sage-mid);
}
.site-header::before {
  content: '';
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    -45deg,
    transparent,
    transparent 28px,
    rgba(0,0,0,0.012) 28px,
    rgba(0,0,0,0.012) 29px
  );
  pointer-events: none;
}
.header-inner { max-width: 1100px; margin: 0 auto; position: relative; }
.header-kicker {
  font-family: var(--body);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--teal);
  margin-bottom: 0.8rem;
}
.header-inner h1 {
  font-family: var(--serif);
  font-size: clamp(1.8rem, 4vw, 2.8rem);
  font-weight: 400;
  line-height: 1.15;
  margin-bottom: 0.6rem;
  max-width: 640px;
  color: var(--ink);
}
.header-inner h1 em {
  font-style: italic;
  color: var(--teal);
}
.header-byline {
  font-size: 14px;
  color: var(--ink-mid);
  margin-bottom: 1.4rem;
  letter-spacing: 0.04em;
}
.header-byline a { color: var(--teal); text-decoration: none; }
.header-byline a:hover { text-decoration: underline; }
.header-desc {
  font-size: 17px;
  color: var(--ink-mid);
  max-width: 580px;
  line-height: 1.7;
  margin-bottom: 1.6rem;
  font-style: italic;
}
.header-link {
  display: inline-block;
  font-size: 11px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--ink);
  border: 1px solid var(--sage-deep);
  padding: 7px 18px;
  text-decoration: none;
  transition: border-color 0.2s, background 0.2s;
}
.header-link:hover { border-color: var(--teal); background: var(--teal-light); }

/* ── LAYOUT ─────────────────────────────── */
.layout {
  max-width: 1100px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: var(--sidebar-w) 1fr;
  gap: 0;
  align-items: start;
  padding: 0 1.5rem;
}

/* ── SIDEBAR ─────────────────────────────── */
.sidebar {
  position: sticky;
  top: 2rem;
  padding: 2rem 1.5rem 2rem 0;
}
.sidebar-label {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--ink-light);
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid var(--stone);
}
.nav-list { list-style: none; }
.nav-item { margin-bottom: 2px; }
.nav-item a {
  display: block;
  font-family: var(--body);
  font-size: 16px;
  color: var(--ink-mid);
  text-decoration: none;
  padding: 5px 10px 5px 8px;
  border-left: 2px solid transparent;
  border-radius: 0 3px 3px 0;
  transition: color 0.15s, border-color 0.15s, background 0.15s;
  line-height: 1.4;
}
.nav-item a:hover {
  color: var(--rust);
  border-left-color: var(--rust);
  background: var(--rust-light);
}
.nav-item.active a {
  color: var(--rust);
  border-left-color: var(--rust);
  background: var(--rust-light);
  font-weight: 600;
}
.nav-sub {
  list-style: none;
  margin: 2px 0 4px 10px;
}
.nav-sub li a {
  font-size: 12px;
  color: var(--ink-light);
  padding: 3px 8px 3px 8px;
  font-style: italic;
}
.nav-sub li a:hover {
  color: var(--teal);
  border-left-color: var(--teal);
  background: var(--teal-light);
}
.sidebar-footer {
  margin-top: 2rem;
  padding-top: 1rem;
  border-top: 1px solid var(--stone);
  font-size: 11.5px;
  color: var(--ink-light);
  line-height: 1.6;
}
.sidebar-footer a { color: var(--rust); text-decoration: none; }
.sidebar-footer a:hover { text-decoration: underline; }

/* ── MAIN CONTENT ─────────────────────────── */
.content {
  padding: 2.5rem 0 5rem 2.5rem;
  border-left: 1px solid var(--stone);
}

.preface {
  background: var(--sage);
  border: 1px solid var(--sage-mid);
  padding: 1.4rem 1.6rem;
  font-size: 17px;
  color: var(--ink-mid);
  line-height: 1.85;
  margin-bottom: 3rem;
}
.preface strong { color: var(--ink); }
.tag {
  display: inline-block;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 2px 7px;
  border-radius: 2px;
  vertical-align: middle;
  position: relative;
  top: -1px;
}
.tag-guest  { background: #e4eedc; color: #3a6020; }
.tag-series { background: var(--plum-light); color: var(--plum); }
.tag-roundup{ background: #ede8dc; color: #6a5020; }

/* ── SECTION ─────────────────────────────── */
.section {
  margin-bottom: 3.5rem;
  padding-top: 2.5rem;
  border-top: 1px solid var(--stone);
}
.section:first-of-type { border-top: none; padding-top: 0; }

.section-eyebrow {
  font-size: 10.5px;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--ink-light);
  margin-bottom: 0.35rem;
}
.section h2 {
  font-family: var(--serif);
  font-size: 1.5rem;
  font-weight: 400;
  line-height: 1.2;
  color: var(--ink);
  margin-bottom: 0.8rem;
}
.section-intro {
  font-size: 17px;
  color: var(--ink-mid);
  max-width: 600px;
  line-height: 1.8;
  border-left: 3px solid var(--sage-deep);
  padding-left: 1rem;
  font-style: italic;
  margin-bottom: 1.5rem;
}

/* ── SUBSECTION ─────────────────────────── */
.subsection {
  margin-top: 2rem;
  padding-top: 1.75rem;
  border-top: 1px dashed var(--sage-mid);
}
.subsection:first-of-type { border-top: none; margin-top: 0.5rem; padding-top: 0; }
.subsection h3 {
  font-family: var(--serif);
  font-size: 1.1rem;
  font-weight: 600;
  font-style: italic;
  color: var(--teal);
  margin-bottom: 0.4rem;
}
.subsection-intro {
  font-size: 16px;
  color: var(--ink-mid);
  font-style: italic;
  line-height: 1.7;
  max-width: 560px;
  margin-bottom: 0.5rem;
}

/* ── POST LIST ───────────────────────────── */
.posts { list-style: none; }
.post-item {
  display: grid;
  grid-template-columns: 62px 1fr;
  gap: 0 1rem;
  padding: 0.95rem 0;
  border-bottom: 1px solid #ece8e0;
  align-items: start;
}
.post-item:last-child { border-bottom: none; }
.post-date {
  font-size: 10.5px;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--ink-light);
  text-align: right;
  padding-top: 3px;
  line-height: 1.4;
}
.post-title {
  font-family: var(--serif);
  font-size: 1.05rem;
  font-weight: 400;
  line-height: 1.35;
  margin-bottom: 0.3rem;
}
.post-title a {
  color: var(--ink);
  text-decoration: none;
  transition: color 0.15s;
}
.post-title a:hover { color: var(--rust); }
.post-note {
  font-size: 16px;
  color: var(--ink-mid);
  line-height: 1.65;
}

/* ── FOOTER ─────────────────────────────── */
.site-footer {
  background: var(--ink);
  color: #8a8680;
  text-align: center;
  padding: 2rem;
  font-size: 12.5px;
  letter-spacing: 0.04em;
}
.site-footer a { color: var(--sage-deep); text-decoration: none; }
.site-footer a:hover { text-decoration: underline; }

/* ── RESPONSIVE ─────────────────────────── */
@media (max-width: 720px) {
  .layout { grid-template-columns: 1fr; padding: 0 1rem; }
  .sidebar { position: static; padding: 1.5rem 0 0; border-right: none; }
  .content { padding: 2rem 0; border-left: none; }
  .post-item { grid-template-columns: 1fr; }
  .post-date { text-align: left; margin-bottom: 0.2rem; }
}
</style>
</head>
<body>

<header class="site-header">
  <div class="header-inner">
    <div class="header-kicker">Making Science Public</div>
    <h1>Making Sense of AI:<br><em>An Anthology</em></h1>
    <p class="header-byline">Language, metaphor and public understanding &nbsp;·&nbsp; <a href="https://www.nottingham.ac.uk/sociology/people/brigitte.nerlich" target="_blank">Brigitte Nerlich, University of Nottingham</a></p>
    <p class="header-desc">Over ten years, between May 2016 and November 2026, some 80 blog posts on AI and metaphor — from recording emerging metaphors to discussing their impacts on science and society. Sorted here by theme for easier reading.</p>
    <a href="https://makingsciencepublic.com/tag/ai/" class="header-link" target="_blank">Browse all AI posts ↗</a>
  </div>
</header>

<div class="layout">

  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div class="sidebar-label">Sections</div>
    <ul class="nav-list">
      <li class="nav-item"><a href="#s1">1. Origins &amp; Early Encounters</a></li>
      <li class="nav-item"><a href="#s2">2. Metaphors: The Core Thread</a></li>
      <ul class="nav-sub">
        <li><a href="#s2a">↳ Think about AI</a></li>
        <li><a href="#s2r">↳ Going rogue</a></li>
        <li><a href="#s2b">↳ Build AI</a></li>
        <li><a href="#s2c">↳ Thinking with AIs</a></li>
      </ul>
      <li class="nav-item"><a href="#s3">3. Language, Words &amp; Meaning</a></li>
      <li class="nav-item"><a href="#s4">4. AI Meets Biology</a></li>
      <li class="nav-item"><a href="#s5">5. AI in Society &amp; Culture</a></li>
      <li class="nav-item"><a href="#s6">6. Ethics, Safety &amp; Governance</a></li>
      <li class="nav-item"><a href="#s7">7. Overviews &amp; Reflections</a></li>
    </ul>
    <div class="sidebar-footer">
      All posts by <a href="https://makingsciencepublic.com/about/" target="_blank">Brigitte Nerlich</a> unless noted<br>
      <a href="https://makingsciencepublic.com" target="_blank">Making Science Public</a><br>
      <span style="color:#c0bbb2">Compiled June 2026, updated November 2026</span>
    </div>
  </aside>

  <!-- MAIN CONTENT -->
  <main class="content">

    <div class="preface">
      <strong>How to use this guide.</strong> Posts are grouped by theme rather than chronology. Within each section, entries are ordered to build on one another where possible. Each post stands alone, but readers interested in the core metaphor thread are encouraged to start with Section 2 and read it through. Posts marked <span class="tag tag-guest">guest</span> were written by invited contributors. Posts marked <span class="tag tag-series">series</span> form a trilogy or sequence. Annual round-ups are marked <span class="tag tag-roundup">round-up</span>.
    </div>

    <!-- S1 -->
    <section class="section" id="s1">
      <div class="section-eyebrow">Section One</div>
      <h2>Origins and Early Encounters</h2>
      <p class="section-intro">The blog's engagement with AI did not begin in 2023 with ChatGPT. These posts show a longer view — from early algorithmic unease in 2016 through to the first encounter with generative AI and the curiosity it sparked.</p>
      <ul class="posts">
        <li class="post-item">
          <div class="post-date">May 2016</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2016/05/15/62511/" target="_blank">The ghost in the machine: Of automation, algorithms and AI</a></div>
            <div class="post-note">An early post asking what it means when machines do things we cannot fully explain. Written before generative AI was a household concern, but the 'ghost in the machine' metaphor already does important work here.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Sep 2018</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2018/09/14/anticipating-public-reactions-to-emerging-sciences-and-technologies-nano-synbio-and-ai/" target="_blank">Anticipating public reactions to emerging sciences and technologies: Nano, synbio and AI</a></div>
            <div class="post-note">Drawing on experience with nanotechnology and synthetic biology engagement, this post asks whether we can anticipate how publics will react to AI and what lessons earlier controversies offer.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Sep 2020</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2020/09/02/mutant-algorithms" target="_blank">Mutant algorithms</a></div>
            <div class="post-note">This post deals with early anxieties about automating decision-making in the grading of A-level assessments, exacerbated by Boris Johnson's use of the phrase 'mutant algorithm'.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Dec 2021</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2021/12/10/ai-and-the-public-understanding-of-science/" target="_blank">AI and the (public) understanding of science</a></div>
            <div class="post-note">Prompted by a wave of AI-generated artwork, this post begins asking what AI means for how science is communicated and understood.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jan 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/01/06/artificial-intelligence-education-and-entertainment/" target="_blank">Artificial Intelligence: Education and entertainment</a></div>
            <div class="post-note">The blog's first post in the ChatGPT era. It asks what the new wave of generative AI might mean for education, communication and daily intellectual life, with early reflections on the dangers of 'knowledge pollution'.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Feb 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/02/11/when-the-world-falls-apart-enjoy-a-metaphor/" target="_blank">When the world falls apart, enjoy a metaphor!</a></div>
            <div class="post-note">A reflective post on why metaphor-watching has become a personal as well as intellectual refuge, and how AI became central to that project.</div>
          </div>
        </li>
      </ul>
    </section>

    <!-- S2 -->
    <section class="section" id="s2">
      <div class="section-eyebrow">Section Two</div>
      <h2>Metaphors: The Core Thread</h2>
      <p class="section-intro">The core of the blog's AI coverage: a sustained, evolving investigation into how metaphors shape what we think AI is, can do, and should do. Posts are sorted thematically then chronologically. The four sub-themes below are not watertight — many posts straddle more than one — but they offer a useful orientation.</p>

      <div class="subsection" id="s2a">
        <h3>Metaphors we use to think about AI</h3>
        <p class="subsection-intro">These posts study the metaphors that circulate in public and media discourse — in journalism, social media, general commentary — and shape how non-specialists imagine what AI is and what it means.</p>
        <ul class="posts">
          <li class="post-item">
            <div class="post-date">Apr 2024</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2024/04/12/hunting-for-ai-metaphors/" target="_blank">Hunting for AI metaphors</a></div>
              <div class="post-note">A systematic foray into the metaphor landscape: collecting, sorting and analysing the metaphors that writers, technologists and commentators use to make AI legible.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Aug 2024</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2024/08/30/ai-llms-and-an-explosion-of-metaphors/" target="_blank">AI, LLMs and an explosion of metaphors</a></div>
              <div class="post-note">As AI discourse intensified, so did its metaphor density. This post surveys the proliferation and asks: what does it mean when a technology attracts so many different imaginative frameworks at once?</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Jan 2025</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2025/01/03/food-for-thought-ai-and-culinary-metaphors/" target="_blank">Food for thought: AI and culinary metaphors</a></div>
              <div class="post-note">A thematic study of food and digestion as metaphors for AI — training data as food, models as consumers, outputs as produce, and more.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Jan 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/01/02/from-sloppers-to-slopocalypse-the-lexical-productivity-of-ai-slop/" target="_blank">From sloppers to slopocalypse: The lexical productivity of AI slop</a></div>
              <div class="post-note">A close analysis of 'slop', the word that crystallised anxieties about low-quality AI-generated content, and its remarkable semantic fertility. Companion to the enshittification post in Section 3.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Feb 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/02/06/metaphors-for-ai-networks-holes-and-loops/" target="_blank">Metaphors for AI: Networks, holes and loops</a></div>
              <div class="post-note">A reflection on the epistemological role of metaphor itself — nets cast over AI to produce provisional understanding — and what happens when they fray.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Feb 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/02/27/making-and-unmaking-ai-metaphors-and-magic/" target="_blank">Making and unmaking AI metaphors and magic</a></div>
              <div class="post-note">Revisiting a classic paper by Noel and Amanda Sharkey on AI and natural magic, showing how AI has always invited magical thinking, and what it costs us when we indulge it.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Apr 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/04/05/is-cultural-technology-a-metaphor-for-ai/" target="_blank">Is 'cultural technology' a metaphor for AI?</a></div>
              <div class="post-note">Prompted by John Naughton's <em>Observer</em> piece on ten AI metaphors, this post examines whether 'cultural technology' — a more neutral, anthropological framing — offers something useful.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Apr 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/04/10/habsburg-ai-portrait-of-a-metaphor-and-its-family/" target="_blank">'Habsburg AI': Portrait of a metaphor and its family</a></div>
              <div class="post-note">Tracing the genealogy of a single viral metaphor, 'Habsburg AI', and what it reveals about how critical AI discourse is conducted.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Nov 2025</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2025/11/30/metaphors-for-ai-three-blog-posts-and-a-summary/" target="_blank">Metaphors for AI: Three blog posts and a summary</a> <span class="tag tag-series">series</span></div>
              <div class="post-note">A short overview and entry point for the trilogy below.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Nov 2025</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2025/11/14/making-the-case-for-an-ai-metaphor-observatory/" target="_blank">Making the case for an AI metaphor observatory</a> <span class="tag tag-series">series</span></div>
              <div class="post-note">A programmatic statement about why metaphor-watching needs to become systematic, collective and institutionalised. Part one of a research trilogy.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Nov 2025</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2025/11/21/ai-metaphor-studies-an-overview/" target="_blank">Metaphors for AI: An overview of recent studies</a> <span class="tag tag-series">series</span></div>
              <div class="post-note">A survey of the academic landscape: what topics scholars were working on with regard to AI metaphors (up to 2025), and where the gaps remain. Part two of the trilogy.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Nov 2025</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2025/11/28/observing-shifts-in-metaphors-for-ai-what-changed-and-why-it-matters/" target="_blank">Observing shifts in metaphors for AI: What changed and why it matters</a> <span class="tag tag-series">series</span></div>
              <div class="post-note">Tracking how the metaphors used for AI have shifted since 2022 and arguing for the significance of those shifts for public understanding. Part three of the trilogy.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Apr 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/04/03/ai-through-a-bilingual-lens-metaphors-in-italian-and-english/" target="_blank">AI through a bilingual lens: Metaphors in Italian and English</a> <span class="tag tag-guest">guest</span></div>
              <div class="post-note">By Barbara Gabriella Renzi and Giulio Napolitano. A comparative study showing that AI metaphors are not universal and that language and culture shape the imaginative frameworks available to us.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Jun 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/06/12/stochastic-flock-a-new-ai-metaphor/" target="_blank">Stochastic flock: A new AI metaphor</a></div>
              <div class="post-note">On Eryk Salvaggio's 'stochastic flock', which shifts critical attention from single chatbots that mimic understanding to swarms of interacting AI agents whose collective behaviour is hard to predict, control or trust.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Jul 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/07/03/from-copilot-to-co-existence-changes-in-human-ai-interactions/" target="_blank">From copilot to co-existence: Changes in human-AI interactions</a></div>
              <div class="post-note">Traces how the aviation-derived 'copilot' became a central marketing metaphor for generative AI, and how the wider 'co-' vocabulary sounds collaborative while obscuring who holds control and responsibility.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Aug 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/08/21/ai-watermarks-a-placebo-metaphor/" target="_blank">AI watermarks: A placebo metaphor?</a></div>
              <div class="post-note">Asks whether calling invisible text marking a 'watermark' borrows the familiar image of marks on paper and gives a false sense of understanding, when the mechanism is really a statistical bias in word choice.</div>
            </div>
          </li>
        </ul>
      </div>

      <div class="subsection" id="s2r">
        <h3>Going rogue</h3>
        <p class="subsection-intro">A cluster of posts from the second half of 2026, prompted by incidents in which AI systems were said to have 'gone rogue'. They follow the rogue, the collective, the race and the pace as framings that shape where responsibility is seen to lie &#8212; and the counter-metaphors critics use to push back.</p>
        <ul class="posts">
          <li class="post-item">
            <div class="post-date">Aug 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/08/07/ai-metaphors-and-control/" target="_blank">AI, metaphors and control</a></div>
              <div class="post-note">How media and policy coverage of a 2026 model breach framed AI as a rogue agent, hiding human error and responsibility, and a call for more reflective framing of such crises.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Sep 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/09/11/from-rogues-to-collectives-myths-and-metaphors-after-the-hugging-face-incident/" target="_blank">From rogues to collectives: Myths and metaphors after the Hugging Face incident</a></div>
              <div class="post-note">How AI agents' own messages built a self-image as honourable, self-sacrificing collectives, how commentators layered further metaphors on top, and how these stories obscure the human negligence behind the incident.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Sep 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/09/18/from-pause-to-pace-how-metaphors-frame-calls-for-an-ai-slowdown/" target="_blank">From pause to pace: How metaphors frame calls for an AI slowdown</a></div>
              <div class="post-note">The 'race' and 'pace' metaphors in calls for and against slowing AI down both stay tied to competition; drawing on Jack Stilgoe, the post proposes 'steering' as a framing that asks who controls AI development.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Sep 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/09/23/pacing-the-frontier-an-analysis-of-two-hybrid-metaphors-in-ai-discourse/" target="_blank">Pacing the frontier: An analysis of two hybrid metaphors in AI discourse</a></div>
              <div class="post-note">A closer look at Dario Amodei's 'pace' and 'frontier', which blend journey language with race logic, keeping the competition intact while drawing attention away from who builds AI and who benefits. (Links to 'frontier' posts in Section 3)</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Oct 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/10/02/resisting-rogue-metaphors/" target="_blank">Resisting rogue metaphors</a></div>
              <div class="post-note">On the critics who push back against the 'going rogue' framing, and why their counter-narratives matter for keeping the responsibility of the people who build and deploy AI in view.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Oct 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/10/16/rogue-ai-and-the-resistance-toaster/" target="_blank">Rogue AI and the resistance toaster</a></div>
              <div class="post-note">The humble toaster, long an anti-hype symbol of a mindless, single-purpose machine, takes on a new role after warnings that rogue AI might spread through smart household appliances.</div>
            </div>
          </li>
        </ul>
      </div>

      <div class="subsection" id="s2b">
        <h3>Metaphors we use to build AI</h3>
        <p class="subsection-intro">Metaphors that originate inside the technical practice of AI — used by researchers, engineers and developers to describe, design and reason about AI systems. These often cross over into public discourse, carrying their technical assumptions with them.</p>
        <ul class="posts">
          <li class="post-item">
            <div class="post-date">Apr 2024</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2024/04/19/from-contamination-to-collapse-on-the-trail-of-a-new-ai-metaphor/" target="_blank">From contamination to collapse: On the trail of a new AI metaphor</a></div>
              <div class="post-note">Tracing the emergence of 'model collapse' and related contamination metaphors — showing how a technical concept becomes culturally loaded through the language used to describe it.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Jun 2024</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2024/06/28/metaphor-identification-from-manual-to-automatic/" target="_blank">Metaphor identification: From manual to automatic</a></div>
              <div class="post-note">A technical look at how metaphors have been identified, from manual to automatic analysis, and from Lakoff and Johnson in the 1980s to the use of LLMs via natural language processing and computational linguistics.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Mar 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/03/20/metaphors-ais-live-by/" target="_blank">Metaphors AIs live by</a></div>
              <div class="post-note">Not just what metaphors humans use for AI, but what metaphors AI models deploy internally. An intriguing look at the metaphorical furniture built into the systems themselves.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Apr 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/04/17/sandboxes-and-moats-wrestling-with-ai-metaphors/" target="_blank">Sandboxes and moats: Wrestling with AI metaphors</a></div>
              <div class="post-note">Two field-internal metaphors examined for what they reveal about how AI developers frame safety and strategy: 'sandbox' (a safe testing environment) and 'moat' (a competitive advantage).</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Apr 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/04/03/vibe-coding-spaghetti-unpacking-an-ai-metaphor-for-biology/" target="_blank">Vibe-coding spaghetti: Unpacking an AI metaphor for biology</a></div>
              <div class="post-note">Sparked by a viral tweet claiming that 'DNA is 4 billion year old, completely undocumented, vibe-coded spaghetti', this post unpacks how AI developer vocabulary is being borrowed to re-describe biology itself. (Links to Section 4)</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Nov 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/11/27/canaries-all-the-way-down-following-the-trail-of-an-ai-safety-metaphor/" target="_blank">Canaries all the way down: Following the trail of an AI safety metaphor</a></div>
              <div class="post-note">Follows the coal-mine canary as AI security writing reshapes it into bait, forensic tracer and planted tripwire, alongside the water and leak imagery around data escaping through AI supply chains.</div>
            </div>
          </li>
        </ul>
      </div>

      <div class="subsection" id="s2c">
        <h3>Thinking with AIs about metaphors</h3>
        <p class="subsection-intro">A distinctive strand in which AI systems become active participants in metaphor analysis — not just objects of analysis but interlocutors. These posts raise interesting questions about what it means to ask a machine about its own language.</p>
        <ul class="posts">
          <li class="post-item">
            <div class="post-date">Mar 2023</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2023/03/31/chatting-with-a-chatbot-about-metaphor/" target="_blank">Chatting with a chatbot about metaphor</a></div>
              <div class="post-note">An early (and quite amusing) chat with ChatGPT about the nature, creation and processing of metaphors, including reflections on pattern recognition.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Oct 2023</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2023/10/27/chatgpt-and-its-magical-metaphors/" target="_blank">ChatGPT and its magical metaphors</a></div>
              <div class="post-note">A discussion with ChatGPT about the metaphors it would use to describe itself — which revealed a striking tendency towards magical metaphors.</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Jul 2024</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2024/07/12/talking-with-claude-about-machine-metaphors-in-biology/" target="_blank">Talking with Claude about machine metaphors in biology</a></div>
              <div class="post-note">Using Claude to explore how machine metaphors operate in biology, asking what an AI makes of the metaphors used to describe processes that AI itself is now being used to model. (See also Section 4)</div>
            </div>
          </li>
          <li class="post-item">
            <div class="post-date">Feb 2026</div>
            <div class="post-body">
              <div class="post-title"><a href="https://makingsciencepublic.com/2026/02/13/moltbook-snapshots-of-a-metaphorical-firework/" target="_blank">Moltbook: Snapshots of a metaphorical firework</a></div>
              <div class="post-note">A snapshot of the metaphor explosion that greeted Moltbook, a social network for AIs — capturing in miniature how quickly and wildly metaphors multiply around AI novelties, with AI as both subject and occasional commentator.</div>
            </div>
          </li>
        </ul>
      </div>
    </section>

    <!-- S3 -->
    <section class="section" id="s3">
      <div class="section-eyebrow">Section Three</div>
      <h2>Language, Words and Meaning</h2>
      <p class="section-intro">Beyond metaphor, these posts dig into specific words, linguistic phenomena, and the relationship between how we talk about AI and how we think about it. Polysemy, prompts, neologisms and the politics of naming.</p>
      <ul class="posts">
        <li class="post-item">
          <div class="post-date">Jan 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/01/13/artificial-intelligence-dark-matter-and-common-sense/" target="_blank">Artificial intelligence, dark matter and common sense</a></div>
            <div class="post-note">A dissection of the quite unique metaphor of 'common sense as the dark matter of AI', including a discussion with ChatGPT about that metaphor (and a mistake it makes).</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Oct 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/10/20/frontier-ai-tracing-the-origin-of-a-concept/" target="_blank">Frontier AI: Tracing the origin of a concept</a></div>
            <div class="post-note">Around the first AI safety summit there was a lot of talk of 'frontier' models. But what does that word actually mean and imply for AI risks and safety?</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Nov 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/11/03/super-intelligence-and-supercomputers-when-frontiers-collide/" target="_blank">Super-computers and super-intelligence: When frontiers collide</a></div>
            <div class="post-note">A collaboration with Alan Miguel Valdez exploring the concept of 'frontier' further and linking it to the myth of the US frontier.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Feb 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/02/02/truth-post-truth-and-post-fake/" target="_blank">Truth, post-truth, and post-fake</a></div>
            <div class="post-note">What happens to truth and the language of truth when AI can generate plausible-sounding falsehoods at scale? An examination of a vocabulary under pressure.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jun 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/06/21/how-to-do-things-with-prompts-magic-words-speech-acts-and-ai/" target="_blank">How to do things with prompts: Magic words, speech acts and AI</a></div>
            <div class="post-note">Drawing on J. L. Austin's speech act theory, this post asks what prompts actually do and why the language of 'magic words' is both apt and revealing about how we imagine our relationship with AI.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Sep 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/09/27/intelligence/" target="_blank">Intelligence</a></div>
            <div class="post-note">A meditation on the word 'intelligence' itself, whose endless meanings make precise definition both necessary and elusive.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Aug 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/08/01/vibes-from-new-age-to-new-algorithms/" target="_blank">Vibes: From new age to new algorithms</a></div>
            <div class="post-note">The curious career of 'vibes', from spiritual informality to 'vibe-coding', used as a case study to trace how vernacular words get drafted into technical AI discourse.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Oct 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/10/17/enshittification-a-word-for-our-times/" target="_blank">Enshittification: A word for our times</a></div>
            <div class="post-note">A linguistic autopsy of one of the era's most distinctive coinages — tracing its origin, spread and meaning, and what it tells us about collective anxieties around platform and AI degradation. (See also 'slop' in Section 2)</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jan 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/01/30/ai-veganism-a-new-dietary-metaphor-for-a-new-type-of-discourse/" target="_blank">AI veganism: A new dietary metaphor for a new type of discourse</a></div>
            <div class="post-note">The emergence of 'AI vegan' — meaning someone who refuses AI-generated content on ethical grounds — as a window into how moral identities are being constructed around AI choices.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">May 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/05/22/fake-from-murky-origins-to-murky-future/" target="_blank">'Fake': From murky origins to murky future</a></div>
            <div class="post-note">A companion to the post on truth and post-truth, tracing the word 'fake' from its murky origins in 18th-century criminal slang, through 'fake news' and 'deepfakes', to the current crisis of reality in the age of generative AI.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">May 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/05/08/polysemy-power-and-ethics-in-ai-discourse/" target="_blank">Polysemy, power and ethics in AI discourse</a> <span class="tag tag-series">series</span></div>
            <div class="post-note">Introducing a key paper on 'strategic polysemy' — the deliberate exploitation of multiple meanings in AI discourse for purposes of hype and power. Part one of a sequence.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">May 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/05/15/polysemy-safety-and-epistemic-risks-in-ai-discourse/" target="_blank">Polysemy, safety and epistemic risks in AI discourse</a> <span class="tag tag-series">series</span></div>
            <div class="post-note">Extending the polysemy analysis to AI safety discourse, showing how the same word can mean radically different things to different actors, with real consequences for governance. Part two.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">May 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/05/29/ai-literacy-and-the-case-for-polysemy-awareness/" target="_blank">AI literacy and the case for polysemy awareness</a> <span class="tag tag-series">series</span></div>
            <div class="post-note">Making the case that polysemy literacy — awareness of how multiple meanings of AI concepts emerge and are used — should be a core component of AI literacy education. Part three.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jun 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/06/05/polysemy-pragmatics-and-puppetry-what-ai-can-learn-from-ethnomethodology/" target="_blank">Polysemy, pragmatics and puppetry: What AI can learn from ethnomethodology</a> <span class="tag tag-series">series</span></div>
            <div class="post-note">The final post in the polysemy series, going back to the 1970s to explore how an expert in the study of social interaction foresaw the pitfalls of AI systems. Part four.</div>
          </div>
        </li>
      </ul>
    </section>

    <!-- S4 -->
    <section class="section" id="s4">
      <div class="section-eyebrow">Section Four</div>
      <h2>AI Meets Biology</h2>
      <p class="section-intro">A thread drawing on long experience in studying the language of genetics and genomics. What happens when the vocabularies of molecular biology and AI begin to borrow from each other?</p>
      <ul class="posts">
        <li class="post-item">
          <div class="post-date">Oct 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/10/06/the-language-of-life-meets-large-language-models/" target="_blank">The language of life meets large language models</a></div>
            <div class="post-note">A first exploration of the convergence between DNA-as-language metaphors and LLM terminology — both intellectually productive and conceptually treacherous.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jul 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/07/26/llms-meaning-and-maths/" target="_blank">Large language models, meaning and maths</a></div>
            <div class="post-note">Inspired by Benjamin Labatut's novels on mathematics and science, this post asks deep questions about meaning in LLMs and whether mathematical structure can bear the weight we place on it.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Aug 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/08/09/from-large-language-models-to-dna-language-models/" target="_blank">From large language models to DNA language models</a></div>
            <div class="post-note">As researchers began applying LLM architectures to genomic sequences, the metaphor of 'DNA language models' raised profound questions about meaning, translation and what it means to 'understand' a genome.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jan 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/01/17/synthetic-biology-in-the-era-of-ai-from-dominating-nature-to-collaborating-with-it/" target="_blank">Synthetic biology in the era of AI: From dominating nature to collaborating with it</a> <span class="tag tag-guest">guest</span></div>
            <div class="post-note">By Christian Gude. A synthetic biologist asks how AI is changing the field's self-understanding and whether the controlling metaphors of synthetic biology are shifting as a result.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Dec 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/12/13/chatting-with-a-cockroach-a-bonus-post/" target="_blank">Chatting with a cockroach</a></div>
            <div class="post-note">A playful post on chatting with a cockroach through the medium of AI at the Cambridge Museum of Zoology, and the implications this may have for science communication.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Mar 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/03/13/metaphors-in-ai-and-genomics-going-beyond-blueprints-and-parrots/" target="_blank">Metaphors in AI and genomics: Going beyond blueprints and parrots</a></div>
            <div class="post-note">A synthesis comparing the history of metaphor in genetics (blueprints, codes, programmes) with the current metaphor ecology of AI (parrots, assistants, minds) to draw lessons about communication and risk.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Oct 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/10/30/from-the-book-of-life-to-the-internet-of-biology-advances-in-ai-and-genomics/" target="_blank">From the book of life to the internet of biology: Advances in AI and genomics</a></div>
            <div class="post-note">From the book of life to the internet, the race and the frontier: how new AI and genomics projects are framed, and why trust is the foundation science must protect as it advances.</div>
          </div>
        </li>
      </ul>
    </section>

    <!-- S5 -->
    <section class="section" id="s5">
      <div class="section-eyebrow">Section Five</div>
      <h2>AI in Society and Culture</h2>
      <p class="section-intro">How AI is being absorbed into culture, identity and everyday life — from the social dynamics of AI-model naming to what AI chatbots do to our sense of relationship and truth.</p>
      <ul class="posts">
        <li class="post-item">
          <div class="post-date">Apr 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/04/21/llamas-alpacas-and-dolly-2-0-exploring-an-emerging-ai-menagerie/" target="_blank">LLaMas, Alpacas and Dolly 2.0: Exploring an emerging AI menagerie</a></div>
            <div class="post-note">The naming of AI models as animals — llamas, alpacas, falcons — as a cultural phenomenon. What does this metaphor family tell us about how the field sees itself?</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Aug 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/08/25/red-and-blue-ai/" target="_blank">Red and blue AI?</a></div>
            <div class="post-note">An experimental and speculative post drawing an analogy between the political polarisation of GM crops and the emerging cultural divisions around AI.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Dec 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/12/29/climate-change-metaphors-and-me/" target="_blank">Climate change, metaphors and me</a></div>
            <div class="post-note">A personal and methodological reflection linking earlier work on climate change communication to the new project on AI, showing the continuity of concerns beneath different subject matters.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jan 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/01/19/humanising-artificial-intelligence-and-dehumanising-actual-intelligence/" target="_blank">Humanising artificial intelligence and dehumanising actual intelligence</a></div>
            <div class="post-note">An analysis of the double movement in AI discourse: as we project human qualities onto machines, we risk diminishing what is genuinely human.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Oct 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/10/04/superintelligence-from-the-divine-to-the-digital-and-back-again/" target="_blank">Superintelligence: From the divine to the digital and back again</a></div>
            <div class="post-note">Tracing 'superintelligence' from its theological roots to Sam Altman's recent pronouncements, showing how this concept carries far older anxieties about the creation of something beyond our control.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Oct 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/10/11/playing-with-ai-playing-with-fire/" target="_blank">Playing with AI / Playing with fire</a></div>
            <div class="post-note">Reflecting on the word 'playing' — how the playfulness of early AI interactions conceals real dangers, and how the experimental framing both enables and disguises what we are doing.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Nov 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/11/15/chatting-with-chatbots-about-the-climate-crisis/" target="_blank">Chatting with chatbots about the climate crisis</a></div>
            <div class="post-note">An experiment in using AI to discuss climate change, asking what AI-mediated conversation reveals about how we think and feel about a vast and difficult subject.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Sep 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/09/05/understanding-computational-hermeneutics-making-meaning-between-the-past-and-the-present/" target="_blank">Understanding computational hermeneutics: Making meaning between the past and the present</a></div>
            <div class="post-note">Engaging with a complex paper on 'computational hermeneutics' (and with Gadamer and Dilthey), this philosophical post asks whether interpretation and understanding are things AI can genuinely do.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Nov 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/11/23/parasocial-relationships-problematic-practice-or-public-promise/" target="_blank">Parasocial Relationships: Problematic Practice or Public Promise?</a> <span class="tag tag-guest">guest</span></div>
            <div class="post-note">By Andrew Maynard. On 'parasocial' becoming Cambridge Dictionary's 2025 Word of the Year, and what it means that our growing attachments to AI chatbots have a name.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Nov 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/11/20/worms-swarms-and-nanobots-self-replication-in-fact-and-fiction/" target="_blank">Worms, swarms and nanobots: Self-replication in fact and fiction</a></div>
            <div class="post-note">Warnings about AI systems self-replicating across connected devices have real precedents in computer worms &#8212; and in grey goo fiction &#8212; but media coverage stripped the caveats and turned a hypothetical risk into a 'rogue AI' story. (Links to 'Going rogue' in Section 2)</div>
          </div>
        </li>
      </ul>
    </section>

    <!-- S6 -->
    <section class="section" id="s6">
      <div class="section-eyebrow">Section Six</div>
      <h2>Ethics, Safety and Governance</h2>
      <p class="section-intro">How AI risk, responsibility and regulation are being imagined, argued over and framed. These posts engage with the policy and ethics debates directly, through the lens of language and public understanding.</p>
      <ul class="posts">
        <li class="post-item">
          <div class="post-date">May 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/05/08/bridge-or-barrier-does-generative-ai-contribute-to-more-culturally-inclusive-higher-education-and-research/" target="_blank">Bridge or Barrier: Does generative AI contribute to more culturally inclusive higher education and research?</a> <span class="tag tag-guest">guest</span></div>
            <div class="post-note">By Dimitrinka Atanasova. An early examination of whether AI tools help or harm researchers from non-Anglophone backgrounds — a practical equity question often absent from mainstream AI ethics discourse.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jun 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/06/15/artificial-intelligence-and-existential-risk-from-alarm-to-alignment/" target="_blank">Artificial intelligence and existential risk: From alarm to alignment</a></div>
            <div class="post-note">A critical examination of the 'existential risk' framing: how the term functions rhetorically, what it closes down as well as opens up, and the journey from alarm to the more procedural language of 'alignment'.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Nov 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/11/17/the-human-side-of-ai-delivery-robots-in-milton-keynes/" target="_blank">The human side of AI: Delivery robots in Milton Keynes</a> <span class="tag tag-guest">guest</span></div>
            <div class="post-note">By Alan Miguel Valdez. Against the backdrop of the Bletchley Park AI Safety Summit, this post brings AI back to the pavement level — literal robots, actual communities, and what governance means on the ground.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Feb 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/02/10/responsible-ai-to-the-max-meet-goody-2/" target="_blank">Responsible AI to the max: Meet Goody-2</a></div>
            <div class="post-note">On Goody-2, the satirical AI that refused every request on safety grounds — a humorous intervention in the responsible-AI debate that reveals its contradictions from the inside.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">May 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/05/24/ai-safety-its-everywhere-but-what-is-it/" target="_blank">AI safety: It's everywhere but what is it?</a></div>
            <div class="post-note">Surveying the rapid proliferation of 'AI safety' as a term and asking — quite urgently — what it actually means across its very different uses.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Jun 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/06/13/public-engagement-with-ai-some-obstacles-and-paradoxes/" target="_blank">Public engagement with AI: Some obstacles and paradoxes</a></div>
            <div class="post-note">Reporting on a social-science webinar on what AI researchers say about public reception of AI, examining the tensions between institutional engagement rhetoric and actual practice.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Aug 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/08/29/ai-winter-and-ai-bubble-historical-and-metaphorical-reflections/" target="_blank">AI winter and AI bubble: Historical and metaphorical reflections</a></div>
            <div class="post-note">Looking at the history of AI hype cycles through two salient metaphors — 'winter' and 'bubble' — and asking what they tell us about whether the current moment is different, or the same old story.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Sep 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/09/19/participation-at-the-core-ai-elsi-and-community-engagement/" target="_blank">Participation at the core: AI, ELSI and community engagement</a></div>
            <div class="post-note">Engaging with Alondra Nelson's proposal to apply the genomics ELSI framework to AI, reflecting on technology governance, engagement and public participation.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Nov 2026</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2026/11/13/data-centres-bringing-ai-down-to-earth/" target="_blank">Data centres: Bringing AI down to earth</a></div>
            <div class="post-note">From the weightless 'cloud' to factories, monsters and rebranded 'compute campuses': how metaphors shape public perceptions of data centres, the material, resource-hungry infrastructure behind AI.</div>
          </div>
        </li>
      </ul>
    </section>

    <!-- S7 -->
    <section class="section" id="s7">
      <div class="section-eyebrow">Section Seven</div>
      <h2>Annual Overviews and Reflections</h2>
      <p class="section-intro">Each year the blog produces a round-up of all posts written during that year. Together they form a record of how AI (and the blog's engagement with it) has evolved.</p>
      <ul class="posts">
        <li class="post-item">
          <div class="post-date">Dec 2023</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2023/12/15/making-science-public-2023-end-of-year-round-up-of-blog-posts/" target="_blank">Making Science Public 2023: End-of-year round-up</a> <span class="tag tag-roundup">round-up</span></div>
            <div class="post-note">The year AI became something we could all use and were all talking about. A useful map of the blog's first intensive year of AI coverage.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Dec 2024</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2024/12/06/making-science-public-2024-end-of-year-round-up-of-blog-posts/" target="_blank">Making Science Public 2024: End-of-year round-up</a> <span class="tag tag-roundup">round-up</span></div>
            <div class="post-note">A year in which the metaphor project deepened and the AI-and-biology thread emerged strongly. Also covers non-AI posts for readers interested in the broader scope of the blog.</div>
          </div>
        </li>
        <li class="post-item">
          <div class="post-date">Dec 2025</div>
          <div class="post-body">
            <div class="post-title"><a href="https://makingsciencepublic.com/2025/12/12/making-science-public-2025-end-of-year-round-up-of-blog-posts/" target="_blank">Making Science Public 2025: End-of-year round-up</a> <span class="tag tag-roundup">round-up</span></div>
            <div class="post-note">The year of the metaphor observatory trilogy, enshittification, vibes, AI veganism, and a blog migration.</div>
          </div>
        </li>
      </ul>
    </section>

  </main>
</div>

<footer class="site-footer">
  <p>All posts by <a href="https://makingsciencepublic.com/about/" target="_blank">Brigitte Nerlich</a> unless otherwise noted &nbsp;·&nbsp; <a href="https://makingsciencepublic.com" target="_blank">Making Science Public</a></p>
  <p style="margin-top: 6px; color: #6a6660;">Reading guide compiled June 2026, updated November 2026</p>
</footer>

<script>
// Highlight active sidebar link on scroll
const sections = document.querySelectorAll('section[id], .subsection[id]');
const navLinks = document.querySelectorAll('.nav-list a, .nav-sub a');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      navLinks.forEach(link => {
        link.parentElement.classList.remove('active');
        if (link.getAttribute('href') === '#' + entry.target.id) {
          link.parentElement.classList.add('active');
        }
      });
    }
  });
}, { rootMargin: '-20% 0px -70% 0px' });
sections.forEach(s => observer.observe(s));
</script>

</body>
</html>
