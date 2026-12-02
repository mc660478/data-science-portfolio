# ZHU LINGJING — Data Science Portfolio

## About Me

Hi, I'm ZHU LINGJING, a student in CISC7204. This is the first time I've made a portfolio website, so I kept it simple. On this page I show one small analysis from this course, plus a quick note about my ongoing semester project.

## Technical Skills

- Python (pandas, Matplotlib)
- Jupyter Notebook
- Basic descriptive statistics and data visualization
- Git and GitHub (still getting used to it)

## Project Showcase

### Penguin Measurements: Comparing Three Antarctic Species

**Research question:** How do body mass, flipper length and bill length differ among the three penguin species (Adelie, Chinstrap, Gentoo)?

**Status:** Completed. This is a small standalone project built around the full workflow: getting public data, cleaning it, and making readable charts.

**Data:** The public [palmerpenguins](https://github.com/allisonhorst/palmerpenguins) dataset (CC0 licence), collected at Palmer Station, Antarctica. The CSV came from the official repository.

**Findings:** After dropping 2 rows with missing values, 342 penguins remain. Gentoo are clearly the biggest: on average 5076 g, about 37% heavier than Adelie (3701 g), with flippers about 27 mm longer (217.2 mm vs 190.0 mm). Adelie and Chinstrap have almost the same body mass, but Chinstrap bills are about 10 mm longer on average. In the scatter plot Gentoo separates cleanly, while Adelie and Chinstrap overlap on flipper length and differ on bill length.

**Limitation:** The penguins were sampled around three islands near Palmer Station between 2007 and 2009, so the results describe that sample and period only. They may not apply to other colonies or later years.

![Body mass by species](figures/body_mass_boxplot.png)

The boxplot shows the size gap: the whole Gentoo box sits above the other two species, and Adelie and Chinstrap overlap a lot.

![Bill length vs flipper length](figures/bill_vs_flipper_scatter.png)

The scatter plot separates the species more clearly than the numbers in a table do: Gentoo points sit in the upper right, Chinstrap points have long bills but small bodies.

**Project repository:** [data-science-project](https://github.com/mc660478/data-science-project)

## Also Ongoing: My Semester Project

My semester project (proposed in my Assignment 01 preliminary proposal) studies Macao's housing market using DSEC statistics. My first small step was comparing the residential property price index in Q3 2020–2025, which showed the index falling about 28.8% over that period. That earlier analysis now lives in the `semester-project-macao/` folder of the same repository. I will update this page as the project moves forward.

## What I Plan to Improve Next

A classmate read an earlier version and said the line chart in my semester project needed a clearer explanation, so I rewrote that section; the change is in commit [dc78aff](https://github.com/mc660478/data-science-portfolio/commit/dc78aff). Next, I want to keep expanding the ongoing semester project and update this page with those results. I would also like to learn a bit more pandas so I can go beyond mean values and simple charts.

*Update: this page was revised to feature the completed penguin analysis as the main showcase, with my earlier semester-project step kept as a separate ongoing section.*
