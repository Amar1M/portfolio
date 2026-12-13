# Amar M S — portfolio

Responsive, static portfolio for Amar M S. The layout blends an illustrated workstation inspired by the visual references with project evidence drawn from the résumé and public GitHub repositories. Experience now includes the current Cloud Support Intern role at SEOAK Innovations Pvt. Ltd. (hybrid, Sep 2026–Mar 2027), with the work scope taken from the supplied offer letter.

## Featured GitHub projects

- [KisanMandi](https://github.com/Amar1M/kisanmandi) — market-price intelligence, data validation and advisory prototype.
- [Flask on AWS EC2](https://github.com/Amar1M/cloud-devops-cicd-flask-aws) — Dockerized Flask app with a GitHub Actions deployment pipeline.
- [Resume Analyzer live app](https://resume-analyzer-production-98966088.up.railway.app/) · [GitHub repo](https://github.com/Amar1M/resume-analyzer) — deployed resume-review tool with rule-based scoring and optional job-description tailoring.
- [Student Management System](https://github.com/Amar1M/student-management-system) — Java console/web app with shared core, JSON API and live demo.

ShilpSetu was removed as requested. Cultivation Management System remains as a résumé-listed project; I did not find a matching public repository for it on the profile.

## Run locally

Open `index.html` in a browser or run:

```bash
python3 -m http.server 8000
```

## Publish on GitHub Pages

This is a static site with no build step or backend. Upload `index.html`, `resume.pdf`, and `README.md` into a repository you own, then choose **Settings → Pages → Deploy from a branch → main → /(root)**. GitHub will show the public Pages URL when deployment completes.

## Accuracy and privacy notes

- KisanMandi’s current repository README reports 125 tests and 91% coverage; the résumé says 137 tests passed locally. The portfolio currently uses the repository figures so its project card agrees with GitHub. Please reconcile those counts if you want a single definitive test number.
- The CI/CD repository README reports an 85% image-size reduction and an approximately two-minute deployment. These are labeled as repository-reported outcomes in the page.
- `resume.pdf` in this upload folder is a refreshed public copy: phone number removed, SEOAK Innovations internship added, and ShilpSetu removed. The original attachment remains unchanged outside this folder.
