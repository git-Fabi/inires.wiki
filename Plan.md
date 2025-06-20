* github api
* flock, semantic kernel
* workflow: issue created -> pipeline triggered -> Inires triggered -> Retrieve Repo -> read repo and ticket -> create solution -> metric -> create branch -> create pull request
* Agents: read issue, read repo, create issue suggestion, write suggestion

1. [GitHub Issue Created]
             ↓
2. [Agent 1: Issue Parser]
             ↓
3. [Agent 2: Repo Reader]
             ↓
4. [Agent 3: Solution Generator]
             ↓
5. [Create New Branch via API]   ← 🧱 THIS happens BEFORE writing
             ↓
6. [Agent 4: Writer]
    → Commits to branch via Git CLI or GitHub API
             ↓
7. [Create Pull Request]


**The goal here is that the project itself should not be dependent on github. It should be possible to integrate the tool into the pipeline and everything else except parsing some information is handling from the tool.**