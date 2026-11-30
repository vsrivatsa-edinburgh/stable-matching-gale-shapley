# Stable Match Lab

A browser-only interactive explorer for stable matching, using student-to-project allocation as the example.

## Run it

```sh
npm install
npm run dev
```

Run the matching and catalogue tests with:

```sh
npm test
```

## Set up a simulation

There is no preloaded sample run. Enter:

- The number of students.
- The number of projects.

The app automatically generates names, projects, supervisors, and complete rankings. Each student ranks every project, and each project's supervisor ranks every student. Projects have one place each, so there must be at least as many projects as students.

Choose one of four matching methods:

- **Student as proposer:** student-proposing Gale–Shapley; returns the student-optimal stable allocation.
- **Project as proposer:** project-proposing Gale–Shapley; returns the project-optimal stable allocation.
- **Egalitarian Stable Matching:** minimises the combined normalised dissatisfaction of the two sides.
- **Sex-Equal Stable Matching:** minimises the gap between the two sides' average normalised satisfaction.

The preference lists are randomised for each run, while each method is deterministic for a fixed set of rankings. Complete lists plus enough projects guarantee every student gets a project. The app automatically creates about one supervisor for every three projects.

## Explore the report

The report includes student and supervisor rank distributions with counts and percentages, separate #1-choice counts for both sides, a per-supervisor/per-project breakdown, searchable student and project lookups, and a CSV download. Lists paginate after 10 entries. Selecting a project or student in a supervisor breakdown scrolls to the allocation lookup. Change the matching algorithm directly in the report to recalculate the allocation from the same rankings without generating a new scenario. Balanced-method results also show average satisfaction for both sides and their objective score. Use **Randomise again** to keep the student/project counts and selected algorithm while generating a different scenario.

For balanced methods, satisfaction is normalised per preference list: first choice is 100%, last choice is 0%, and a one-item list receives 100%. This gives both sides equal weight even when their list lengths differ. All returned allocations are checked for stability. With up to 8 projects, the app checks all possible allocations and finds the exact optimum among stable allocations. Above that size, it uses both proposer-side outcomes plus 8–80 deterministic constrained Gale–Shapley searches, scaled to the instance size, then returns the best stable candidate it found. This larger-instance search is a heuristic and does not guarantee a global optimum; it is not an approximation with a proven ratio.

## Why this applies to Edinburgh MSc Informatics dissertation allocation

The University of Edinburgh's MSc Informatics dissertation process has a related allocation problem: students discuss project fit with potential supervisors and rank projects for which they are suitable. The published guidance says students should be marked suitable for at least five projects. Workload is not a factor in this allocation, and getting a first choice is not guaranteed.

This simulator helps explain the stable-matching ideas behind project allocation, but it is not a replica of the University's DPMT process. It simplifies suitability screening into complete preference rankings and gives each project one place.

- [Edinburgh MSc Informatics dissertation: Selecting projects](https://opencourse.inf.ed.ac.uk/diss/selecting-projects)
- [Edinburgh MSc Informatics dissertation: Allocation of projects and supervisors to students](https://opencourse.inf.ed.ac.uk/diss/allocation-of-projects-and-supervisors-to-students)

First-choice outcomes can differ between students and supervisors even when list lengths and group sizes are equal: they are different preference rankings, and the algorithm is student-proposing. For example, with two students both preferring P1 over P2, P1 preferring S2 over S1, and P2 preferring S1 over S2, the stable result gives one student and both supervisors their first choice.

## Algorithm and complexity

In student-proposing deferred acceptance, students propose to projects in preference order. Each project tentatively holds its highest-priority applicant and rejects the rest. Rejected students try their next choice until there are no more proposals. The result is stable and student-optimal among stable allocations. Project-proposing deferred acceptance reverses the proposing side and returns the project-optimal stable allocation.

For balanced objectives, each side's rank is mapped to normalised satisfaction, and the selected stable matching minimises either combined dissatisfaction or the difference between average satisfaction. Exact optimisation by exhaustive checking is used only when there are at most 8 projects; larger runs use the heuristic described above. The Sex-Equal Stable Matching optimisation is NP-hard in general, so larger results are explicitly not presented as globally optimal.

The classical Stable Marriage Problem is **not NP-complete**: Gale–Shapley solves it in polynomial time. With `n` students and `n` projects, either proposer-side algorithm makes at most `n²` proposals. With `S` students and `P` projects, the proposal bound is `O(S × P)`. Some different variants, such as maximum-cardinality stable matching with ties and incomplete lists, are also NP-hard/NP-complete.

## Licence

MIT. See [LICENSE](LICENSE).
