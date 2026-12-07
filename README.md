# Final Project: Predicting Hotel Booking Cancellations

A revenue manager for two hotels in Portugal wants to know which bookings are likely to be cancelled. In this project, you'll build a workflow that flags those bookings, test it on later and deliberately altered bookings, review whether it should be used, and document your findings for the revenue manager.

## Getting started
1. Clone this repository into your main course folder.
2. Open the repository folder in VS Code.
3. Open `Final_Project.ipynb` and select the Python kernel from your existing course `.venv`. You don't need a new environment or any new packages. The project uses numpy, pandas, matplotlib, and scikit-learn.
4. Read `DATA_GUIDE.md` before you write any code. It explains where the data came from, how the values were captured, and each column's role in the model.

## What's in this repository
| File | What it's for |
|---|---|
| `Final_Project.ipynb` | The project notebook: the team's requirements (R1–R9) and Parts A–H |
| `DATA_GUIDE.md` | Source, capture timing, column meanings and roles, required columns, and limits of the data |
| `data/hotel_bookings.csv` | 97,192 bookings arriving July 2015 – April 2017. Use these to build and test your workflow. |
| `data/new_bookings.csv` | 22,198 later bookings arriving May – August 2017. Use these only in Part F. |

The notebook reads the data files with relative paths. Keep both files unchanged in the `data` folder, and don't rename or move them.

## Plan
- **Week 15:** Parts A–E (readiness analysis, row rules and split, feature engineering, reusable workflow, evaluation). Commit and push your progress at the end of the week.
- **Week 16:** Parts F–H (new and altered data, responsible-use review, findings log, summary memo, and AI disclosure). Then submit.

## Submitting
Clear all outputs, restart the kernel, and click Run All. Fix any errors until every cell runs, then save the notebook with its outputs and commit and push. Open the repository on GitHub, confirm that the notebook shows your outputs, and submit the repository URL in the Final Project item in Blackboard. The full steps are at the end of the notebook and in Blackboard.

## Data
Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief*, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126. Licensed under CC BY 4.0. For this course, the rows were split by arrival date into the two files. No rows or values were changed. See `DATA_GUIDE.md` for details.
