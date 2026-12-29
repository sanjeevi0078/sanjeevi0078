<a href="https://sanjeevi0078.github.io/"><img src="assets/hero.svg" width="100%" alt="I connect dots that don't usually meet. A South Indian kolam draws itself as one closed line around a diamond of dots."></a>

I'm **Sanjeevi Uthchav S**, a final-year AI and Data Science student (Honours in Cybersecurity) in Dindigul, Tamil Nadu. Most of what I build asks one question: **can this result be trusted?** Often the first thing I catch is my own mistake.

[Website](https://sanjeevi0078.github.io/) · [LinkedIn](https://www.linkedin.com/in/sanjeevi-uthchav-1362162ba) · [ORCID](https://orcid.org/0009-0003-0222-5182) · [CV](https://sanjeevi0078.github.io/Sanjeevi_Uthchav_Sriram_CV.pdf)

## Things I caught

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sanjeevi0078/reachlm"><img src="https://raw.githubusercontent.com/sanjeevi0078/reachlm/master/docs/assets/hero.svg" alt="ReachLM: it used to say safe, and it was wrong."></a>
<h3><a href="https://github.com/sanjeevi0078/reachlm">ReachLM</a></h3>
Checks whether your code can actually reach a known vulnerability. After publishing it I attacked it with 209 test programs and found it had dismissed <b>144 of 175</b> real cases. The redesign dismisses <b>none</b> of them, and sends 145 to a human because it can't be sure.
<br><br><sub>Python · TypeScript · static analysis · <a href="https://doi.org/10.5281/zenodo.24749720">preprint</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sanjeevi0078/rt-autodiff"><img src="https://raw.githubusercontent.com/sanjeevi0078/rt-autodiff/main/docs/assets/hero.svg" alt="rt-autodiff: Rust counted zero allocations. The binary had four mallocs."></a>
<h3><a href="https://github.com/sanjeevi0078/rt-autodiff">rt-autodiff</a></h3>
Gradients for robot controllers on chips with no operating system. While building it I found Rust's experimental autodiff quietly calling <code>malloc</code> where the allocator reports zero, and reported it as <a href="https://github.com/rust-lang/rust/issues/168037">rust-lang/rust#168037</a>.
<br><br><sub>Rust <code>no_std</code> · LLVM Enzyme · <a href="https://crates.io/crates/rt-autodiff">crates.io</a> · <a href="https://doi.org/10.5281/zenodo.25525336">preprint</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sanjeevi0078/ghostfix"><img src="https://raw.githubusercontent.com/sanjeevi0078/ghostfix/main/docs/assets/hero.svg" alt="GhostFix: 90 planes, one spot, 25 knots."></a>
<h3><a href="https://github.com/sanjeevi0078/ghostfix">GhostFix</a></h3>
Looks for GPS spoofing in a day of public flight data. On 27 December 2026, <b>90 aircraft</b> at cruising height all reported being within 1 km of one point near Myanmar, at about 25 knots. In <b>70%</b> of those reports the GPS still called itself healthy. Consistent with spoofing, not proof of it.
<br><br><sub>Java 21 · Python · 3.48 GB streamed, never unpacked · <a href="https://adsb.lol">data: adsb.lol</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sanjeevi0078/puttrunet"><img src="https://raw.githubusercontent.com/sanjeevi0078/puttrunet/main/docs/assets/hero.svg" alt="PuttruNet: 3,952 questions, and this medicine book fully answers 578."></a>
<h3><a href="https://github.com/sanjeevi0078/puttrunet">PuttruNet</a></h3>
Asks a 1992 book of Siddha medicine the 16 questions a clinical trial needs answered, for each of 247 recipes. It fully answers <b>578 of 3,952</b>. Along the way a language model wrote <b>20 recipes from memory</b>; a provenance test caught them, and they are kept as evidence.
<br><br><sub>Python · OCR · graph neural networks · final-year team project</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sanjeevi0078/oncofind"><img src="https://raw.githubusercontent.com/sanjeevi0078/oncofind/main/docs/assets/hero.svg" alt="oncofind: this gene does nothing, yet three of 17 tests say it matters."></a>
<h3><a href="https://github.com/sanjeevi0078/oncofind">oncofind</a></h3>
Searches real cancer cohorts for genes linked to survival. Trying 17 ways to split patients makes a useless gene look important in <b>36%</b> of simulated studies. With the correction it is <b>5.6%</b>.
<br><br><sub>Python · NumPy · TCGA data · <a href="https://pypi.org/project/oncofind/">PyPI</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sanjeevi0078/elevare"><img src="https://raw.githubusercontent.com/sanjeevi0078/elevare/main/docs/assets/hero.svg" alt="Elevare: one raw idea in, six steps later, a report."></a>
<h3><a href="https://github.com/sanjeevi0078/elevare">Elevare</a></h3>
Rebuilt from a six-step workflow into a durable agent runtime for founders. Every tool call goes through one audited choke point: contract, policy, append-only log, human approval. It runs on a <b>local</b> model, so nothing leaves the machine. 11 tools, 5 recorded decisions, 4 CI eval gates. Still a prototype: not deployed, no users, no live model scores yet.
<br><br><sub>Python · LangGraph · PostgreSQL · FastAPI · MCP</sub>
</td>
</tr>
</table>

## Also

- **[Bukpod](https://apps.apple.com/app/id6850575884)**, on the App Store: an iPad reading room where you define hard words in your own words. Designed, built and launched solo, with AI-assisted development.
- **[IST-CBM](https://doi.org/10.5281/zenodo.22159092)**, preprint, co-author: an activity-recognition model that must explain each answer through 15 body measures.
- **TechoTrace**: a digital forensics tool for a National Investigation Agency problem. [Smart India Hackathon 2024 Grand Finale](https://alumniapi.mic.gov.in/api/certificates/14702/61889). The code isn't public.
- **AWS**: [Certified Data Engineer – Associate](https://aws.amazon.com/verification). I co-lead a student builder group and mentored [50 students who passed both AWS foundational exams](https://www.linkedin.com/posts/sanjeevi-uthchav-1362162ba_aws-awscertified-mentorship-ugcPost-7537051973297029120-mIDE/).

<details>
<summary><b>Why the red floor and the white line?</b></summary>
<br>

That's a [kolam](https://en.wikipedia.org/wiki/Kolam), drawn at doorsteps in Tamil Nadu in rice flour. You place the dots first, then loop one line around all of them until it closes. The one above is generated by code and checked to be a single closed line. [My website](https://sanjeevi0078.github.io/) draws you a new one on every visit.

</details>
