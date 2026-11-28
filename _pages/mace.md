---
title: "Physics-based and MACE-assisted Hamiltonian Construction"
layout: single
classes: wide
permalink: /mace/
author_profile: true

sidebar:
  nav: "projects"
---

<div id="github-repository">
  <div id="repo-files">Loading repository files...</div>

  <div class="repo-readme">
    <h3>📖 README.md</h3>
    <div id="readme-content">Loading README...</div>
  </div>
</div>

<style>
#github-repository {
  border: 1px solid #d0d7de;
  border-radius: 8px;
  overflow: hidden;
  font-size: 15px;
}

.repo-file {
  display: block;
  padding: 12px 16px;
  border-bottom: 1px solid #d0d7de;
  text-decoration: none !important;
}

.repo-file:hover {
  background: rgba(120, 120, 120, 0.08);
}

.repo-readme {
  padding: 20px;
}

.repo-readme h3 {
  border-bottom: 1px solid #d0d7de;
  padding-bottom: 12px;
}

#readme-content img {
  max-width: 100%;
  height: auto;
}

#readme-content pre {
  overflow-x: auto;
}
</style>

<script src="https://cdn.jsdelivr.net/npm/marked/lib/marked.umd.js"></script>
<script src="https://cdn.jsdelivr.net/npm/dompurify@3/dist/purify.min.js"></script>

<script>
const OWNER = "JINSUK-MO";
const REPO = "Korea-University-MSE-13R-KACE-Automated-computational-science";

const api = `https://api.github.com/repos/${OWNER}/${REPO}`;

async function loadRepository() {
  const files = document.getElementById("repo-files");
  const readme = document.getElementById("readme-content");

  try {
    const infoResponse = await fetch(api);
    if (!infoResponse.ok) throw new Error("Repository unavailable");

    const info = await infoResponse.json();
    const branch = info.default_branch;

    const response = await fetch(`${api}/contents?ref=${encodeURIComponent(branch)}`);
    if (!response.ok) throw new Error("File list unavailable");

    const entries = await response.json();

    files.textContent = "";

    entries.sort((a, b) =>
      (a.type === "dir" ? 0 : 1) -
      (b.type === "dir" ? 0 : 1)
    );

    for (const item of entries) {
      const link = document.createElement("a");
      link.className = "repo-file";
      link.href = item.html_url;
      link.target = "_blank";
      link.rel = "noopener noreferrer";
      link.textContent =
        (item.type === "dir" ? "📁 " : "📄 ") + item.name;

      files.appendChild(link);
    }

    const rawBase =
      `https://raw.githubusercontent.com/${OWNER}/${REPO}/${branch}/`;

    const rawResponse = await fetch(rawBase + "README.md");
    if (!rawResponse.ok) throw new Error("README unavailable");

    const markdown = await rawResponse.text();
    readme.innerHTML = DOMPurify.sanitize(marked.parse(markdown));

    // Resolve relative images and links from README.md
    readme.querySelectorAll("img[src]").forEach(img => {
      const src = img.getAttribute("src");
      if (!/^(https?:|data:|\/)/i.test(src)) {
        img.src = rawBase + src.replace(/^\.\//, "");
      }
    });

    readme.querySelectorAll("a[href]").forEach(link => {
      const href = link.getAttribute("href");
      if (!/^(https?:|mailto:|#|\/)/i.test(href)) {
        link.href =
          `https://github.com/${OWNER}/${REPO}/blob/${branch}/` +
          href.replace(/^\.\//, "");
      }
    });

  } catch (error) {
    files.textContent = "Unable to load repository.";
    readme.textContent = error.message;
  }
}

loadRepository();
</script>
