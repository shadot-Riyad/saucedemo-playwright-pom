<h1 align="center">🎭 SauceDemo Login Tests</h1>

<p align="center"><i>Module 9 assignment: a Playwright framework with Page Object Model.</i></p>

## 📌 About

The same login steps run for different users. The users are kept in `data/users.json`, so adding a case does not need a new test.

## ✅ What Is Tested

🟢 A valid user reaches the products page<br>
🔒 A locked out user sees an error<br>
❌ A wrong password shows an error

## 📁 Where Things Are

`data/` users  ·  `pages/` page classes  ·  `tests/` test file

## ▶️ Run It

```bash
npm install
npx playwright install chromium
npm run test:login
npx playwright show-report
```

---

<h3 align="center">🤝 Let’s Connect</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/shadot-riyad7"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTQuOTggMy41YTIuNSAyLjUgMCAxIDEgMCA1IDIuNSAyLjUgMCAwIDEgMC01ek0zIDkuNzVoNFYyMUgzek05LjUgOS43NWgzLjgzdjEuNTRoLjA1Yy41My0xIDEuODQtMi4wNiAzLjc5LTIuMDYgNC4wNSAwIDQuOCAyLjY3IDQuOCA2LjEzVjIxaC00di01YzAtMS4xOS0uMDItMi43Mi0xLjY2LTIuNzItMS42NiAwLTEuOTEgMS4zLTEuOTEgMi42M1YyMWgtNHoiLz48L3N2Zz4%3D&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.facebook.com/Shadot.Riyad"><img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook"></a>
  <a href="https://shadot-riyad.github.io/Riyad_v5.2/"><img src="https://img.shields.io/badge/Portfolio-0D9488?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
</p>

<p align="center"><sub>Shadot Hossan Riyad</sub></p>
