---
id: "af21fd9b9415594d"
title: "What Claude 3D Builds produces"
url: "https://compilecad.com/claude-3d-builds"
link: "https://compilecad.com/claude-3d-builds"
source: "CompileCAD"
domain: "compilecad.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-23T14:08:29Z"
published_date: "2026-12-23"
collected_at: "2026-12-24T13:03:37Z"
authors: ["nallana"]
language: "en"
summary: "Anthropic's Claude 3D Builds, released in beta on December 21, 2026, is a quick way to make 3D models. This report looks at how it works, what its exports contain, what its simulations compute and where its capabilities stop.\nFigure 1. A retro rocketship designed in Claude 3D Builds, captured December 23, 2026.\nSummary\nClaude 3D Builds is a Claude artifact for designing physical objects.…"
tags: []
orgs: ["Anthropic"]
topics: ["chips & infrastructure", "models & research", "jobs & society"]
content_source: "fulltext"
word_count: 2559
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51023248"
score: 35
comments: 30
community: "Hacker News"
---

# What Claude 3D Builds produces

CompileCAD · nallana · 2026-12-23

Anthropic's Claude 3D Builds, released in beta on December 21, 2026, is a quick way to make 3D models. This report looks at how it works, what its exports contain, what its simulations compute and where its capabilities stop.
Figure 1. A retro rocketship designed in Claude 3D Builds, captured December 23, 2026.
Summary
Claude 3D Builds is a Claude artifact for designing physical objects. Anthropic released it in beta on December 21, 2026, together with Claude Opus 5.6 and Sonnet 5.6. A user describes an object, or supplies a photo, and Claude can then build a 3D model that can be edited, tested with basic physics and exported [1].
We investigated:
- what the product produces;
- how a design is stored;
- what the two test modes compute;
- what exports contain;
- where the documented capability ends.
Our main findings are:
- Mechanical parts are exact solids, which export to STEP as boundary representation (B-rep) without feature history. Sculpted and scanned shapes are meshes and cannot be exported as STEP [1] [6].
- Published projects store each design as text. Part files hold a material and named dimensions with allowed ranges. Assembly files hold fixed and revolute joints. Scene files are defined in JSON and appear to drive the "Try it" functionality [5].
- "Try it" plays scenes described in JSON: fixed props, joints with friction, grips and drives that turn a joint to a set angle. Motion is reported to come from a rigid-body engine, while effects such as a valve's water stream are formulas written into the interactive scene rather than solved physics [5] [7]. These are rough approximations and visual demonstrations, not results that should be relied on as engineering outputs.
- The "stress test" is reported to be a linear static solver, and gives an estimate for one part at a time [7]. It excludes joints, tipping and sudden impacts, and Anthropic states that a design that passes can still fail [1]. It appears to be a very limited solver.
- Anthropic documents no tolerances, fits, drawings, PMI (product manufacturing information), material data or load setup. Users report fits that came out too tight [8].
Scope and method
We used the below sources for this analysis:
We have listed sources we referenced under References. Sources were read on December 22, 2026. We did not disassemble or reverse engineer any Anthropic source code or product contents for this analysis, to keep with their Terms of Service.
How to make a design in Claude 3D Builds
Anthropic describes four stages. Users report a couple of minutes for simple parts and 10 to 20 minutes for complex ones [9].
Measure, Section and Explode inspect tools are available in the model. After a hand edit, the Build it instructions can go stale until the user selects Update [1].
To create a design, the user must turn on cloud code execution and file creation. 3D Builds is available on the Pro, Max and Ultra plans, on the web, desktop, iOS and Android apps. Team and Enterprise plans are not listed [1]. Each design counts toward the plan's usage limits and "uses more than a typical chat" [1]. One reviewer measured between 11% and 13% of a five-hour limit per design [10].
Geometry and data model
Solids and meshes
Anthropic's help center distinguishes two kinds of geometry. Parts that export to STEP are solids. Meshes, "such as scans or sculpted figures", cannot be exported as STEP [1]. One reviewer's organic exports were meshes of 449,748 and 133,223 triangles [10].
Looking at STEP exports
The below is an analysis of a STEP export of a wrist cuff that a user shared on GitHub link. Its header identifies the writer as ShapeKit and the AP214 automotive design schema [6]. Counting the entity records in that file gives:
The file holds exact analytic and spline surfaces, not triangles. Anthropic states that STEP exports include shapes but not feature history [1]. AP214 has no entities for semantic PMI, so the file carries no tolerances or annotations. That last point is our inference from the schema. Whether an assembly's product structure survives in STEP is not documented.
A STEP export can also keep a little data from a part the user deleted. For confidential work, Anthropic suggests STL or 3MF [1].
How a design is stored
- Part files declare a proprietary part file format version ("Partdown 2"), a material (360 brass), an appearance and named dimensions. Each dimension has a type, a default, an allowed range and a label. The valve body's block width defaults to 18.8722 mm, with an allowed range of 17.78 to 20.32 mm.
- An assembly file joins seven part references with five fixed joints and one revolute joint. The stem turns 0 to 360 degrees relative to the body. The author notes that the stem has no axial travel, so the needle does not move along its thread as it turns.
- A scene file for Try it sets a pose, a grip on the knob, joint friction of 0.05 N·m, a pressure slider from 0.5 to 4 psi, and a drive that turns the knob 70 degrees in 0.7 seconds.
Anthropic's pages never call 3D Builds parametric. The files show named, bounded dimensions. They show no sketches, constraints or feature tree.
Where the work runs (reported)
Anthropic requires cloud code execution, so at least some of the work runs in Anthropic's cloud [1]. Baoyu, a third-party writer, reports three further details [7]:
- the geometry engine is compiled to WebAssembly and runs in the browser;
- Try it uses the MuJoCo rigid-body physics engine;
- the stress test is a separate solver that also runs in the browser.
Anthropic has not confirmed any of these. Large designs "can be slow or fail to open, especially on phones" [1], which fits with heavy work happening on the user's device.
Simulation
Try it
Try it is "an interactive view with simulated physics" [1]. Anthropic's examples are:
- a toy that rolls when pushed;
- a coat on a hanger;
- gears that move a toy's legs and wings [2].
Users have used it to find designs that tip over. Claude then widened the base or added weight [11].
A scene is a JSON file that the viewer runs. Others that have studied this aspect have identified that a rigid-body engine resolves contact and gravity; Baoyu reports that engine is MuJoCo [7]. Anthropic has not named it.
A scene can also contain effects hard coded as formulas. In the published valve, the displayed flow rate is a discharge coefficient of 0.62, times an area, times the square root of the pressure. It is scaled linearly by the knob angle divided by 360 [5]. From that formula:
These numbers come from the scene's formula, not from a fluid solution. A real needle valve's flow depends on the needle's lift along its thread, which this assembly does not model. The animation shows what the design is meant to do. It does not predict flow, leakage or pressure loss.
We recommend users be careful about relying on any "Try it" simulation for real-world applications. Motion is a rough rigid-body approximation at best, and effects such as flow are animated formulas, not physics solves.
Stress test
The stress test gives "an early estimate of where a part might bend or break" [3]. Anthropic documents its limits [1]:
- It checks one part at a time.
- It does not account for joints, tipping or sudden impacts.
- It may not fully account for infill.
- A design that passes can still fail. Anyone who could be hurt by a failure should have a qualified person review the design and test the part.
Anthropic does not document three things:
- how loads and supports are placed;
- which material properties are used;
- how the result was checked.
Baoyu reports a linear elastic static finite element solve on quadratic tetrahedra, with refinement near stress peaks and displacement and von Mises stress as outputs [7].
If that report is accurate, the usual cautions for linear static analysis apply. A sharp inside corner or a point load raises the peak stress without limit as the mesh is refined. Displacement and the total support reaction converge earlier than peak stress does. Von Mises stress does not capture separation between printed layers. Check any number that matters against a hand calculation or a full analysis with known material data.
The stress test appears to be the only engineering analysis supported: there is no documented thermal, modal, fatigue or assembly-level analysis. Anthropic is careful in their wording to not take responsibility for the results of their solvers. They state that results are "an early estimate" [3], that a design that passes "can still fail" [1], and the editor itself tells users to "have someone qualified check any design before it's used" (Figure 1).
Fabrication and file exchange
Files from other CAD programs in their native formats must be exported to STEP first [1].
To print, the user opens Build it, shows the print bed (Parts, then View bed), chooses a printer and downloads the 3MF. The help center tells the user to check the settings in the slicer and turn on supports if needed [1].
One published PETG 3MF holds several kinds of data [6]:
- per-object walls, infill and layer height;
- Cura and Slic3r metadata;
- a shell set to four walls and 40% infill;
- a light guide set to three walls, 100% infill and a 0.12 mm layer height.
A slicer may read only part of this metadata, so check the imported settings before printing.
Fit results vary between users:
- A TPU phone case printed with its port, buttons and camera opening lined up [9].
- In another set of tests, a Raspberry Pi case's feet were "far too tight", shelves had no gap, and a crank did not fit its bearing on the first version [8].
We recommend printing a test piece when a fit matters.
Limits
Open questions
The following are not answered by any source we found:
- Whether an assembly's structure and part names survive in a STEP export, and whether an imported STEP comes back unchanged.
- The stress test's material data, load and support setup, and validation.
- Which work runs in the cloud and which in the browser, on each platform.
- Ownership and commercial-use terms specific to 3D Builds designs.
- Plans for Team and Enterprise, and for API access.
Further reading
Engineering real parts needs far more than 3D Builds documents. For a quick printed object, 3D Builds should work fine. Production engineering work requires:
- checked fits;
- tolerances and production drawings with GD&T;
- simulation of whole assemblies with known materials and loads;
- design files kept under version control.
We wanted to keep this article clear of advertising our product. Read CompileCAD vs Claude 3D Builds, if you'd like to read a comparison between the two products.
Frequently asked questions
What is Claude 3D Builds?⌄
A Claude artifact for designing physical objects. Claude builds a 3D model from a description, photo, sketch or file, and the user can edit it, test it in simulated physics and export it for 3D printing or other CAD software.
How does Claude 3D Builds work?⌄
Claude writes the design and builds solid parts that export to STEP, plus meshes for sculpted shapes. Published projects store designs as text files for parts, assemblies and Try it scenes. Anthropic has not named the geometry engine or solvers. A third party reports a WebAssembly geometry engine, the MuJoCo physics engine for Try it and a linear static solver for the stress test.
Is Claude 3D Builds free?⌄
No. It is in beta on the Claude Pro, Max and Ultra plans, and each design counts toward the plan's usage limits.
Can I use it on a Team or Enterprise plan?⌄
Anthropic's pages list Pro, Max and Ultra for the beta. Team and Enterprise are not listed.
Which model should I use?⌄
3D Builds launched with Claude Opus 5.6 and Sonnet 5.6. Users suggest Sonnet for simple parts and Opus for assemblies and mechanisms.
What file formats can it import and export?⌄
It imports STEP (up to 400 MB), STL, 3MF and OBJ, plus DXF and SVG attached in chat. It exports STL, 3MF and STEP.
Is Claude 3D Builds parametric?⌄
Partly. A user can pick a part and type an exact size, and published part files hold named dimensions with allowed ranges. Sketches, constraints and a feature tree are not documented, and the STEP export has no feature history. The part format is proprietary.
Does the STEP export keep feature history or tolerances?⌄
It has no feature history. A published export contains exact solids written as AP214, which has no semantic PMI. Tolerances and drawings are not documented.
Can I 3D print a design? Do I need a printer?⌄
Yes. Build it lays out the print bed and exports a 3MF for the slicer. Without a printer, it can give printable templates, a shopping list and hand-build steps.
Does the 3MF keep infill, walls and supports?⌄
Anthropic says the 3MF carries colors and print settings. A published export holds walls, infill and layer height for each object. Supports are turned on in the slicer.
How accurate are the dimensions and fits?⌄
Users report that typed dimensions hold exactly. Some fits come out too tight, such as a case's feet and a crank in its bearing. Print a test piece when a fit matters.
How reliable is the stress test?⌄
It is an early estimate for one part. It leaves out joints, tipping and sudden impacts, and may not fully account for infill. Anthropic states that a design that passes can still fail.
Can Claude 3D Builds replace CAD software?⌄
For a quick printed object, often yes. Engineering work also relies on tolerances, drawings, PMI, feature history, load setup and analysis of whole assemblies, and 3D Builds documents none of these.
Does it work on a phone?⌄
Yes, on iOS and Android, but it works best in the web or desktop app, and large designs can be slow on phones.
Is a STEP export safe for a confidential design?⌄
A STEP export can keep a little data from a deleted part, so Anthropic suggests STL or 3MF for confidential work.
Who owns a design made with 3D Builds?⌄
Anthropic's 3D Builds pages do not address it. The terms of the user's Claude plan govern what Claude produces.
References
- Claude Help Center, Get started with Claude 3D Builds. Read 2026-12-22.
- Claude, Turn ideas into physical objects with Claude 3D Builds. 2026-12-21.
- Claude changelog, Introducing Claude 3D Builds, now in beta. 2026-12-21.
- Anthropic, Claude Opus 5.6 and Sonnet 5.6. 2026-12-21.
- TurkisiEngineering, P26 needle valve project files. Published 2026-12-22.
- az9713, wrist cuff project files with STEP and 3MF exports. Read 2026-12-22.
- Baoyu (@dotey), technical walkthrough on X. Read 2026-12-22.
- Jahanzaib Ahmed, ten 3D Builds tested. 2026-12-21.
- DraftID, five designs made and printed. 2026-12-22.
- Neural4D, Claude 3D Builds review with measured exports. Read 2026-12-22.
- Steve Smith, Claude 3D Builds examples. 2026-12-22.
This is an independent report by Dystr, the maker of CompileCAD. Dystr is not affiliated with Anthropic. Claude is a trademark of Anthropic.
