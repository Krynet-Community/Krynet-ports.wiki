<html><head></head><body><h1>Krynet Community Ports — Maintainer Wiki</h1><blockquote><p><strong>Krynet Community Ports</strong> is an independent collection of community ports, alternative clients, integrations, experiments, compatibility projects, developer tooling, and related software for the Krynet ecosystem.</p><p>This wiki explains how the repository is organized, how to maintain individual ports, how to add platforms, how dependencies are handled, and how to avoid turning a multi-platform repository into an unmaintainable mess.</p></blockquote><hr><h1>1. What This Repository Is</h1><p><code>Krynet-ports</code> is the <strong>community software repository</strong> for projects targeting different platforms and environments around the Krynet ecosystem.</p><p>The repository currently contains platform-specific areas for:</p><pre><code class="language-text">Android
Linux
Windows/Krynet
iOS
macOS
</code></pre><p>It also contains:</p><pre><code class="language-text">dependencies
.gitmodules
LICENSE
README.md
</code></pre><p>The repository currently has a separate top-level directory for each major platform area rather than putting every implementation into one common source tree.</p><p>The important distinction is:</p><pre><code class="language-text">Krynet-ports
    │
    ├── Platform-specific ports
    ├── Alternative implementations
    ├── Integrations
    ├── Experiments
    └── Supporting dependencies
</code></pre><p>This is a <strong>collection of projects</strong>, not one universal application architecture.</p><hr><h1>2. Official vs Community Software</h1><p>Krynet Community Ports is independent community software.</p><p>It is <strong>not</strong>:</p><ul><li><p>official Krynet software</p></li><li><p>part of Krynet, LLC</p></li><li><p>an official Krynet partner</p></li><li><p>the official Krynet UGC Program</p></li><li><p>an official Krynet Store organization</p></li><li><p>automatically reviewed or endorsed by Krynet</p></li></ul><p>The repository's own README explicitly establishes this independent status.</p><p>Do not describe a project in this repository as official unless an official Krynet source explicitly establishes that relationship.</p><hr><h1>3. Repository Structure</h1><p>Current top-level structure:</p><pre><code class="language-text">Krynet-ports/
│
├── Android/
├── Linux/
├── Windows/
│   └── Krynet/
├── iOS/
├── macOS/
│
├── dependencies/
│
├── .gitmodules
├── .gitignore
├── LICENSE
└── README.md
</code></pre><p>The exact contents of each platform directory may change.</p><p>When adding or removing a project, update the documentation so this overview remains useful.</p><hr><h1>4. The Most Important Rule</h1><h2>Keep projects separated by responsibility.</h2><p>Do not turn the repository into:</p><pre><code class="language-text">Android code
    ↓
Linux code
    ↓
Windows code
    ↓
random shared fixes
    ↓
macOS workaround
</code></pre><p>with undocumented dependencies between them.</p><p>Prefer:</p><pre><code class="language-text">Krynet-ports
│
├── Android
│   └── Android-specific projects
│
├── Linux
│   └── Linux-specific projects
│
├── Windows
│   └── Windows-specific projects
│
├── macOS
│   └── macOS-specific projects
│
├── iOS
│   └── iOS-specific projects
│
└── dependencies
    └── explicitly managed shared dependencies
</code></pre><p>A maintainer should be able to look at a directory and understand <strong>what owns the code inside it</strong>.</p><hr><h1>5. Where Do I Make This Change?</h1>
Change | Start here
-- | --
Android-specific behavior | Android/
Linux-specific behavior | Linux/
Windows-specific behavior | Windows/Krynet/
macOS-specific behavior | macOS/
iOS-specific behavior | iOS/
Shared external dependency | dependencies/ / .gitmodules
Organization-wide policy | Root README.md
Repository-wide license | LICENSE
Ignore/build artifacts | .gitignore

<hr><h1>43. The One Rule to Remember</h1><blockquote><p><strong>Treat every port as a real software project with a clearly defined owner, platform, upstream relationship, dependency set, build process, compatibility target, and security boundary.</strong></p></blockquote><p>The repository is intentionally broad.</p><p>That is its strength, but it also means maintainers cannot rely on one universal implementation model for every project.</p><p>Keep the boundaries clear:</p><pre><code class="language-text">Krynet-ports
│
├── Android
│   └── Android projects
│
├── Linux
│   └── Linux projects
│
├── Windows/Krynet
│   └── Windows projects
│
├── macOS
│   └── macOS projects
│
├── iOS
│   └── iOS projects
│
└── dependencies
    └── explicitly managed shared dependencies
</code></pre><p><strong>A port should be understandable without reverse-engineering the entire repository.</strong></p><p><strong>An update should be reproducible.</strong></p><p><strong>A platform limitation should be documented rather than hidden.</strong></p><p><strong>A dependency should be deliberate rather than accidental.</strong></p><p><strong>And a community project should never be presented as official Krynet software without explicit confirmation from Krynet itself.</strong></p><hr><h2>Repository Status</h2><p>This wiki describes the maintenance model around the repository's current top-level structure. The repository currently contains the platform directories and dependency/submodule structure documented above, but individual projects may evolve independently.</p><p>When the repository structure changes, update this page and the relevant project documentation.</p></body></html>