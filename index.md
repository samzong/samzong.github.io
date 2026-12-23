---
layout: home

hero:
  name: Samzong
  tagline: Engineer for AI-native systems.<br>Building Dify.
  image:
    src: /ghibili-style.jpeg
    alt: Samzong
  actions:
    - theme: brand
      text: GitHub
      link: https://github.com/samzong
    - theme: alt
      text: About
      link: /about

tools:
  - name: recall
    repo: recall-org/Recall
  - name: gmc
    repo: samzong/gmc
  - name: combe
    repo: samzong/combe
  - name: confer
    repo: samzong/confer
  - name: lathe
    repo: lathe-cli/lathe
---

<div class="now">
  <span class="cmd">$ whoami</span><br>samzong · Los Angeles<br><br>
  <span class="cmd">$ now</span><br>building <a href="https://github.com/langgenius/dify">dify</a> @ langgenius<br>ex daocloud<br><br>
  <span class="cmd">$ tools</span>
  <div class="tool-cards">
    <template v-for="tool in $frontmatter.tools" :key="tool.name">
      <a v-if="tool.repo" :href="'https://github.com/' + tool.repo">
        {{ tool.name }} <span aria-hidden="true">↗</span>
        <small>{{ tool.repo }}</small>
      </a>
    </template>
  </div>
</div>
