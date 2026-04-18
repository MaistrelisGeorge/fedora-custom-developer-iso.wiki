<!-- obsidian --><h1 data-heading="Interactive Builder">Interactive Builder</h1>
<h2 data-heading="CLI Builder (v1.6)">CLI Builder (v1.6)</h2>
<p><strong>Location:</strong> <code>tools/interactive-iso-builder.sh</code></p>
<h3 data-heading="Profiles">Profiles</h3>

Profile | Description
-- | --
Minimal | Basic dev tools + networking. GNOME defaults + dotfiles.
Developer | Full toolset. All extras enabled.
Enterprise | Dev tools + Python + CLI + build tools. No Node/containers.
Custom | User selects each package group and extra individually.


<h3 data-heading="Package Groups Available">Package Groups Available</h3>
<ul>
<li>Dev Basics (git, vim, tmux, htop, curl, wget)</li>
<li>Python (python3, python3-pip)</li>
<li>Node.js (nodejs, npm)</li>
<li>Containers (podman, buildah, skopeo, toolbox)</li>
<li>CLI Productivity (bat, ripgrep, fzf, fd-find, jq, tree)</li>
<li>Build Tools (gcc, gcc-c++, make, ShellCheck)</li>
<li>Networking (openssh-clients)</li>
</ul>
<h3 data-heading="Optional Extras">Optional Extras</h3>
<ul>
<li>GNOME system defaults (dconf)</li>
<li><code>/etc/skel</code> dotfiles</li>
<li>MOTD</li>
<li><code>dev-check</code> script</li>
</ul>
<h3 data-heading="How It Works">How It Works</h3>
<ol>
<li>User selects a profile or custom configuration</li>
<li>Script assembles <code>%packages</code> from selected groups</li>
<li>Script generates <code>%post</code> blocks for selected extras</li>
<li>Complete kickstart is written to <code>generated/generated-build.ks</code></li>
<li>Script runs <code>livemedia-creator</code> with correct flags</li>
<li>ISO is saved to <code>builds/gnome-TIMESTAMP/</code></li>
</ol>
<h2 data-heading="GUI Builder (v2)">GUI Builder (v2)</h2>
<p><strong>Location:</strong> <code>tools/gui-builder-v2.sh</code></p>
<p>Built with <strong>Zenity</strong> — provides a graphical menu system accessible from the GNOME file manager ("Run in Terminal").</p>
<h3 data-heading="Menu Options">Menu Options</h3>
<ol>
<li><strong>Setup</strong> — Clone kickstarts repo, run ksflatten</li>
<li><strong>Build</strong> — Launch CLI builder in a terminal window</li>
<li><strong>Test ISO</strong> — Select an ISO from a file dialog, launch in QEMU</li>
<li><strong>List Builds</strong> — Show all builds with sizes and dates</li>
<li><strong>Clean</strong> — Remove temporary build files</li>
</ol>
<p>The GUI builder is a wrapper around the CLI builder — it doesn't duplicate logic, it delegates to <code>interactive-iso-builder.sh</code> for all build operations.</p>
<hr>