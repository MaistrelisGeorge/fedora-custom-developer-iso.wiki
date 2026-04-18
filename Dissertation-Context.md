<!-- obsidian --><h1 data-heading="Dissertation Context">Dissertation Context</h1>
<h2 data-heading="Research Question">Research Question</h2>
<blockquote>
<p><em>"Assessing Desktop Linux for the Workplace"</em></p>
</blockquote>
<p>The FedDev 43 ISO directly tests whether a Linux desktop environment can be configured, automated, and deployed to a professional developer standard.</p>
<h2 data-heading="How Each Feature Supports the Dissertation">How Each Feature Supports the Dissertation</h2>

Feature | Academic Argument
-- | --
Pre-installed dev toolset | Addresses adoption barrier: "Linux requires too much setup"
GNOME dconf defaults | System-wide config without Active Directory — viable enterprise tool
/etc/skel dotfiles | Zero-cost user onboarding — every user gets consistent environment
Rootless Podman containers | Security-superior to Docker; enterprise credibility (RHEL default)
Reproducible build pipeline | Auditable, version-controlled, disaster-recoverable OS image
Interactive ISO Builder | One tool → multiple department-specific variants
GUI Builder (Zenity) | Addresses "Linux is command-line only" criticism
QEMU/KVM validation | Enterprise-standard evidence-based testing
MOTD + dev-check | Self-documenting environment; lowers cognitive load


<h2 data-heading="Case Study Connections">Case Study Connections</h2>
<p><strong>French Gendarmerie (72,000 workstations, Ubuntu):</strong> Demonstrated Linux workplace deployment at scale. FedDev 43's automated build supports the argument that this is reproducible on Fedora.</p>
<p><strong>Munich LiMux (14,000 workstations, then reverted):</strong> Failure attributed partly to management tooling gaps. The Interactive ISO Builder addresses exactly this — IT teams can maintain department-specific ISO variants from one codebase.</p>
<p><strong>Schleswig-Holstein (25,000 workstations, ongoing):</strong> Germany's active Linux migration. FedDev 43 demonstrates the developer subset of such a migration is technically straightforward.</p>
<h2 data-heading="Key Technical Contribution">Key Technical Contribution</h2>
<p>The project's main original contribution is demonstrating the <strong>full automation stack</strong>:</p>
<pre><code>Kickstart (config as code)
    → livemedia-creator (reproducible build)
        → Interactive CLI Builder (profile selection)
            → Zenity GUI (non-expert accessibility)
                → QEMU validation (evidence-based testing)
</code></pre>
<p>This stack shows that Linux workplace deployment is not just technically feasible but can be made accessible and auditable at a level comparable to enterprise Windows imaging tools.</p>