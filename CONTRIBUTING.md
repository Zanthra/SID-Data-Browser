
# Git & Deployment Workflow

## Branch Overview
* **`develop`** — Integration & local debugging. All feature branches merge here first.
* **`staging`** — Deployment staging. Release-ready code goes here; the deployer pulls from and commits deployment fixes to this branch.
* **`main`** — Live production mirror. Strictly matches what is currently running on the web server.

---

## Standard Workflow

1. **Develop & Test (`feature/*` → `develop`)**
   * Branch off `develop` for new work, merge back into `develop`.
2. **Stage for Release (`develop` → `staging`)**
   * Once `develop` is stable, merge it into `staging`.
3. **Deploy (`staging` → Web Server)**
   * The deployer pulls `staging` to the server and commits any fixes directly to `staging`.
4. **Update Live Record (`staging` → `main`)**
   * Once verified live on the server, create Pull request and merge `staging` into `main`.
5. **Sync Back (`staging` → `develop`)**
   * If any fixes were committed directly to `staging`, merge `staging` back into `develop`.