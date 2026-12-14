# ADA-AutoFix-Test-Mirror

Hosts the GitLab and Bitbucket Auto Fix test shops on GitHub Pages, because
GitLab Pages needs a verified account and Bitbucket has no free hosting.
The code (and every Auto Fix pull request) lives in the source repos; this
repo only copies their `docs/` folder every 5 minutes.

| Shop | Source repo | Live site |
|---|---|---|
| DriveDeal (cars) | https://gitlab.com/vinothrajm1/ADA-AutoFix-Test-GitLab | https://vinothrajm0407.github.io/ADA-AutoFix-Test-Mirror/gitlab/ |
| FreshBite (food) | https://bitbucket.org/ada_test_tool/testing_tool | https://vinothrajm0407.github.io/ADA-AutoFix-Test-Mirror/bitbucket/ |

`version.txt` on the site shows which commits are live. GitHub pauses
scheduled workflows after 60 days without a push here; re-enable it under
Actions if that happens.
