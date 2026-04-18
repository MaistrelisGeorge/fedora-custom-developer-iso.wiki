<!-- obsidian --><h1 data-heading="Build Pipeline">Build Pipeline</h1>
<h2 data-heading="Environment">Environment</h2>
<ul>
<li><strong>Host OS:</strong> Fedora 43</li>
<li><strong>Build mode:</strong> <code>--no-virt</code> (lorax runs Anaconda directly on host)</li>
<li><strong>RAM allocated:</strong> 8192 MB</li>
<li><strong>vCPUs:</strong> 4</li>
<li><strong>Image size:</strong> 20480 MB (virtual disk during build; final ISO ~4-5 GB compressed)</li>
</ul>
<h2 data-heading="Step-by-Step Build Process">Step-by-Step Build Process</h2>
<h3 data-heading="1. Prerequisites">1. Prerequisites</h3>
<pre><code class="language-bash">sudo dnf install -y lorax-lmc-novirt pykickstart git
</code></pre>
<h3 data-heading="2. Get Fedora Kickstarts">2. Get Fedora Kickstarts</h3>
<pre><code class="language-bash">cd ~/fedora-iso-builds
git clone https://pagure.io/fedora-kickstarts.git
cd fedora-kickstarts &#x26;&#x26; git checkout f43 &#x26;&#x26; cd ..

ksflatten \
  --config fedora-kickstarts/fedora-live-workstation.ks \
  -o flat-workstation-base.ks
</code></pre>
<h3 data-heading="3. Pre-build Cleanup">3. Pre-build Cleanup</h3>
<p>Run before every build to avoid conflicts from previous attempts:</p>
<pre><code class="language-bash">sudo pkill -f anaconda 2>/dev/null
sudo pkill -f livemedia-creator 2>/dev/null
sudo pkill -f qemu 2>/dev/null
sudo umount -l /mnt/sysimage/run/user/0 2>/dev/null
sudo umount -l /mnt/sysimage/run 2>/dev/null
sudo umount -l /mnt/sysimage 2>/dev/null
sudo rm -f /run/user/0/anaconda.pid
sudo rm -rf /var/tmp/lmc-*
</code></pre>
<h3 data-heading="4. SELinux">4. SELinux</h3>
<pre><code class="language-bash">sudo setenforce 0   # before build
sudo setenforce 1   # after build — always restore
</code></pre>
<h3 data-heading="5. Build Command">5. Build Command</h3>
<pre><code class="language-bash">systemd-inhibit --what=idle:sleep \
sudo livemedia-creator \
  --make-iso \
  --iso=/home/georgemaistrelis/fedora-iso-builds/Fedora-Everything-netinst-x86_64-43-1.6.iso \
  --ks=/home/georgemaistrelis/fedora-iso-builds/my-dev-workstation.ks \
  --resultdir=/home/georgemaistrelis/fedora-iso-builds/gnome-v1.4 \
  --logfile=/home/georgemaistrelis/fedora-iso-builds/gnome-v1.4.log \
  --project="FedDev" \
  --volid="FEDDEV43" \
  --iso-only \
  --iso-name="fedora-dev-gnome-v1.4.iso" \
  --releasever=43 \
  --ram=8192 \
  --vcpus=4 \
  --image-size=20480 \
  --no-virt
</code></pre>
<p><strong>Flag explanations:</strong></p>

Flag | Purpose
-- | --
--make-iso | Produce a bootable ISO file
--iso | The Fedora netinstall ISO used as installer media
--ks | The kickstart file describing what to install
--resultdir | Output directory for the final ISO
--logfile | Build log location
--no-virt | Run Anaconda on host (no QEMU VM)
--ram=8192 | Memory for the install process
--vcpus=4 | CPU cores for package installation
--image-size=20480 | Virtual disk size in MB during build
systemd-inhibit | Prevents host from sleeping during multi-hour build


<h3 data-heading="6. Test">6. Test</h3>
<pre><code class="language-bash">qemu-system-x86_64 \
  -enable-kvm \
  -m 4096 \
  -cpu host \
  -smp 4 \
  -cdrom /home/georgemaistrelis/fedora-iso-builds/gnome-v1.4/fedora-dev-gnome-v1.4.iso
</code></pre>
<hr>