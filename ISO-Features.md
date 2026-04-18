<!-- obsidian --><h1 data-heading="ISO Features">ISO Features</h1>
<h2 data-heading="Package Summary (v1.4 Final)">Package Summary (v1.4 Final)</h2>
<h3 data-heading="Base System">Base System</h3>
<ul>
<li>Fedora 43 Workstation (<code>@^workstation-product-environment</code>)</li>
<li>Kernel + modules + extra modules</li>
<li>Full locale support (<code>glibc-all-langpacks</code>)</li>
<li>GNOME Initial Setup, livesys-scripts, anaconda-live</li>
<li>SELinux enforcing, locked root, SSH disabled</li>
</ul>
<h3 data-heading="Developer Toolset">Developer Toolset</h3>
<pre><code>git             # version control
python3         # Python 3 interpreter
python3-pip     # Python package manager
nodejs          # Node.js runtime
npm             # Node package manager
podman          # rootless container runtime
buildah         # container image builder
skopeo          # container image inspector
toolbox         # Fedora container dev environment
bat             # syntax-highlighted cat replacement
ripgrep         # fast regex search
fzf             # fuzzy finder
fd-find         # modern find replacement
jq              # JSON processor
tree            # directory tree viewer
tmux            # terminal multiplexer
htop            # process monitor
vim-enhanced    # full Vim
gcc / gcc-c++   # C/C++ compilers
make            # build automation
ShellCheck      # bash script linter
openssh-clients # SSH client
curl / wget     # HTTP tools
</code></pre>
<h3 data-heading="GNOME Defaults (via dconf)">GNOME Defaults (via dconf)</h3>

Setting | Value
-- | --
Theme | Dark mode (prefer-dark)
Clock | Shows weekday
Nautilus | Hidden files visible, list view
Touchpad | Tap to click


<h3 data-heading="&#x60;/etc/skel&#x60; (auto-applied to all users)"><code>/etc/skel</code> (auto-applied to all users)</h3>
<p><strong><code>.bashrc</code>:</strong></p>
<ul>
<li><code>ll</code> → <code>ls -lah</code></li>
<li><code>gs</code> → <code>git status</code></li>
<li><code>gp</code> → <code>git pull</code></li>
<li><code>dc</code> → <code>dev-check</code></li>
<li>Auto-displays MOTD on terminal start</li>
</ul>
<p><strong><code>.gitconfig</code>:</strong> Template with <code>main</code> default branch</p>
<p><strong><code>.vimrc</code>:</strong> Line numbers + syntax highlighting</p>
<h3 data-heading="&#x60;dev-check&#x60; Script"><code>dev-check</code> Script</h3>
<pre><code class="language-bash">$ dev-check
=== Dev Environment Check ===

Git:    git version 2.47.x
Node:   v22.x.x
Python: Python 3.13.x
Podman: podman version 5.x.x
rg:     ripgrep 14.x.x
fzf:    0.x.x
</code></pre>
<h3 data-heading="MOTD">MOTD</h3>
<pre><code>FedDev 43 - Developer Environment Ready
Run 'dev-check' to verify installed tools
</code></pre>
<hr>