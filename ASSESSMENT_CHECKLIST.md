# Data Science Portfolio Assessment Checklist

Use this checklist against the six Moodle grading criteria before posting the portfolio URLs. A local file or successful test is evidence only for the item it directly verifies.

| Criterion | Points | Evidence to check | Status |
|---|---:|---|---|
| Project repository and organization | 15 | Public `data-science-project` repository has a root project index and a self-contained project folder with its notebook, `requirements.txt`, source data instructions, tests, and figures. Commit messages describe the change. | Verified locally; confirm project folder opens on GitHub |
| README and reproducibility | 25 | `data-science-project/projects/bike-sharing-demand-analysis/README.md` states the question, dataset provider and CC BY 4.0 terms, methods, findings, limitation, dependencies, and run steps. A clean environment completes the documented commands. | Verified after move: 7 tests pass and notebook completes |
| Analysis and visualizations | 20 | Notebook outputs support the written findings. The monthly, temperature, and weather charts have readable titles and labels. The temperature scale and rentals/day unit are explained. | Verified: all seven code cells ran; README results match |
| Portfolio content and presentation | 15 | `index.md` introduces the student and skills, explains the question, approach, findings, limitations, repository link, and honest project status. | Published and checked at the live Pages URL |
| GitHub Pages deployment and testing | 15 | Published site opens; both images and the project-subfolder link work. One classmate reviewed purpose, finding, and limitation. The site status was updated in response and published in commit `b7ab6be21c17cca86078739e2bb1c8665f7ff2eb`. | Site and images load; recheck nested project link after Portfolio update |
| Submission, reflection, and responsible sharing | 10 | Individual Class A forum post contains both URLs and an approximately 200-word reflection. Feedback and its commit are identified. No credentials, personal contact details, or restricted data are public. AI use is declared accurately. | Forum post and final privacy review pending |

## Final checks

- [x] The nested project README instructions pass in a fresh project virtual environment.
- [x] All notebook cells run from top to bottom from the repository root with the nested project folder and regenerate all three figures.
- [x] README findings equal the values printed by the executed notebook.
- [x] GitHub Pages URL opens and displays both images.
- [ ] Portfolio link opens the new nested project location after the latest update is published.
- [x] A classmate's feedback on purpose, main finding, and limitation has been recorded anonymously.
- [x] The public project status agrees with the completed notebook and seven passing tests.
- [x] The project README and notebook describe the multi-project folder layout.
- [x] Record the feedback-response commit ID `b7ab6be21c17cca86078739e2bb1c8665f7ff2eb`.
- [x] `PEER_FEEDBACK.md` records the actual feedback and matching status-improvement commit `b7ab6be21c17cca86078739e2bb1c8665f7ff2eb`.
- [ ] Current portfolio files do not expose the school email; existing Git history still contains it and has not been rewritten. Secrets and restricted-material scan passed for the delivery files.
- [ ] The Moodle post is made in the student's own Class A registration forum, not a pair or team forum.
- [ ] The post includes the live portfolio URL, project URL, approximately 200-word reflection, feedback note, and truthful AI-use declaration.

## Moodle post draft

Discussion title: `My Data Science Portfolio Details`

- Live portfolio website: `https://tan-min-fai-micky.github.io/data-science-portfolio/` (verify it opens after Pages deployment)
- Project repository: `https://github.com/TAN-MIN-FAI-MICKY/data-science-project/tree/main/projects/bike-sharing-demand-analysis`
### Reflection draft

Review and personalize this draft before posting. The course requires approximately 200 words.

> This portfolio demonstrates how I organize a data science project, prepare a dataset, summarize results with Python, and communicate findings through visualizations. My project examines how season, weather, and normalized feeling temperature relate to daily bike rentals in Washington, D.C. I used the UCI Bike Sharing Dataset, pandas, NumPy, Matplotlib, seaborn, and Jupyter Notebook. I added tests for data preparation and summaries, documented the dataset citation and license, and wrote instructions so another student can reproduce the analysis. In the two-year dataset, September 2012 had the highest monthly average at 7,286 rentals per day, while January 2011 had the lowest at 1,232. Feeling temperature had a positive Pearson correlation of 0.63 with daily rentals. Clear or partly cloudy days averaged more rentals than light rain or snow days. These are associations, not evidence that weather or temperature caused demand to change. The analysis covers one bike-sharing system and a limited period, so the results may not generalize to other places or years. A classmate's feedback led me to align the website status with the completed rerun and tests. My next improvement is to compare weekday and hourly patterns and examine calendar effects.

- Peer feedback: the anonymous classmate's review and identified status improvement are recorded in `PEER_FEEDBACK.md`; add this response commit ID after it is created.
- AI use declaration: state the AI assistant and exact model actually used. Do not copy the sample model name from Moodle.
