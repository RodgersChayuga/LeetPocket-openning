# Github Collaboration Instructions

Please follow these steps carefully for both the **mobile** and **backend** repositories:

- Mobile repo: `leetpocket-mobile-repo`  
- Backend repo: `leetpocket-api`  

---

## 1. Check Your Account
Before starting, ensure your Github account has access to the repositories and the latest changes are pulled.

---

## 2. Branching Workflow

1. **Start from `main`:**  
   The `main` branch is the most up-to-date. Make sure you are on `main`.

2. **Create `development` branch:**  
   From `main`, create a branch named:  
   ```bash
   git checkout -b development


3. **Create your feature/fix branch:**
   From `development`, create a branch for your work. For example:

   ```bash
   git checkout -b your-own-branch-to-fix-the-issue
   ```

4. **Merge rules:**

   * **Do NOT merge your branch directly into `main`.**
   * Once your work is complete, merge it into `development` instead:

   ```bash
   git checkout development
   git merge your-own-branch-to-fix-the-issue
   ```

> ⚠️ **Note:** This branching workflow applies to both repositories.

---

## 3. Troubleshooting Bus and Gate Roles

* These roles are **native roles** in the system.
* Check their functionality thoroughly in both mobile and backend systems.

---

## 4. Solution Requirement

* Ensure **continuous tapping** occurs **once the strip has started** **and** **the Gate session has begun**.
* This will fix the issue with Bus and Gate role interactions.

---

### Summary

1. Pull latest from `main`.
2. Create `development` branch.
3. Create your own feature/fix branch from `development`.
4. Work on the issue.
5. Merge into `development` (never into `main`).
6. Test Bus and Gate roles with continuous tapping.


