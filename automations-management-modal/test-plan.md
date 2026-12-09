# Test plan and results: the shared management modal and Automations on it

For [#352659](https://github.com/microsoft/vscode/pull/352659) (the shared component) and [#351850](https://github.com/microsoft/vscode/pull/351850) (the Automations modal on it).

Builds compared:

| Build | What |
| --- | --- |
| main | `28f5798b84b`, today's product, the reference for T1 and T5 |
| PR head | `976edea73b9`, #351850 before the move, the reference for T3 |
| PR A | #352659 at `2400ebb8886`. Captured at `5df4fde02e0`; the last commit only keeps the table's scrollbar in step with focus, covered by a unit test |
| PR B | #351850 at `a6f6ee8b2b9`. T1, T4, T5 and T6 captured at `be22185263a`, the commit before that fix; T3 and the keyboard and zoom checks in Code OSS run again at `a6f6ee8b2b9` |

Every scenario runs in Code OSS from a fresh throwaway profile, driven over CDP at 1440x900 and 2x, in Dark 2026 with Modern UI. Each state is compared three ways, plus console errors: pixels, every element's computed style, and the accessibility tree. Main and the PR head were each captured twice and compared with themselves first, to measure the noise. All 34 T1 states, 26 T5 states and 69 T3 states matched. Seeded data: no automations at all, six real automations on this computer's agent host (enabled and never run, turned off, a failed run, one time, an end date that passed, and one tied to a workspace), and the prototype sample catalogue.

## Results

| Test | Result |
| --- | --- |
| T1. Today's experience with the setting off | Pass. All 34 states match main on both PRs. |
| T2. The shared component | Pass. 30 unit tests, and every fixture variant renders without errors. |
| T3. Automations on the component | Pass. All 69 states match the PR head, apart from the intended differences listed there. |
| T4. Switching back and forth | Pass. No reload and no refresh, either way. |
| T5. Other modals and components | Pass. 26 of 26 states match main on PR A, and 25 of 26 on PR B. The other one is the Automations modal behind a dialog, which is meant to change. |
| T6. Experiment | Pass. |
| T7. CSS scope and performance | Pass. Every selector is scoped, nothing depends on stylesheet order, and the setting off costs nothing. |
| T8. CI and code checks | Pass. Every CI check is green on both PRs. |

## T1. Today's experience with the setting off

`chat.automations.modal` off and no experiment. Main against PR A and against PR B: **all 34 states match, on both PRs.**

The states: the Agents window at start; the Automations cards view empty and with the six automations; a running automation; a disconnected host; the history with its row actions and context menu; the card and header menus; the create dialog with every field, both pickers, validation and the customizations section; edit with Save and Cancel; Run Now from a card; templates; keyboard only through the header, cards and history; the accessibility help and Accessible View; the Sessions list with automation sessions and their menu; the chat composer with `/automate`; and the editor window's Run Automation and Manage Automations entry points.

Also: the existing tests for today's code pass unchanged, and a separate code review of every change outside the modal's own files found nothing that runs differently with the setting off. Export and the form's customizations error are tied to the setting, and faster customization loading moved to its own change.

## T2. The shared component

- 30 unit tests pass: rendering, sorting by click and keyboard with `aria-sort`, filters and search, navigation and pages, details open and close with focus, the draft form and draft protection, view state, Escape order, updates while a row is selected, the controls the details cover, the table's scrollbar following focus, disposal, and 5,000 rows.
- Every Component Explorer variant renders without errors in each of its themes: default, sorted, filtered, details open, empty, loading, a notice, a custom page, the form, a narrow width and 2,000 rows, in dark and light, plus high contrast dark and light for the default and details views.
- Keyboard only: Tab through the navigation, the state filter, facets, search, page actions, column headers and table; Left, Right, Home and End in the header; Enter and Space sort; Down Arrow enters the table. In Code OSS: Enter opens a row's details, Escape closes them and returns focus to the row, Shift+F10 opens the row's menu.
- With details open beside the table, focus never lands on a control they fully cover. A control they cover only in part stays reachable, with most of it in view.
- The accessibility tree names the navigation, the filter group, the state radio group, the column headers with their sort state, every row, and the details region; the current page is marked current.
- High contrast: focus stays visible on the current page and the selected filter, and hovering a control draws a dashed outline.
- 200% zoom stacks the layout, nothing is clipped, and every Tab stop is in view. When focus scrolls the table sideways, the table's scrollbar follows. Reduced motion stops spinners.
- The design system validator passes, and the design system viewer shows the component's page with its guidance, API and live fixture.

## T3. Automations on the component, setting on

PR B against the PR head: **all 69 states match, apart from the intended differences below.**

The states: landing on Session history; Templates; All automations, Personal, Cloud and Repository; sorting by every column both ways; the All, Enabled and Disabled filters and the facet menus; search; the environments popover; row hover, selection and keyboard focus; the row menu, More Actions and View options; details for a succeeded, a failed and a never run automation, with the prompt's Show more; Last run opening the session; Create with Agent; Create Manually with its pickers; edit, save, cancel, delete, duplicate, export, turning one off, Run Now and Run Again; closing and reopening where it was; a narrow window; light theme; high contrast dark and light; no automations at all; and real automations on this computer.

Intended differences, all small:

- Escape lets an open picker or quick input close first.
- Choosing a page in the sidebar announces its title.
- Column separators show in the header while you hover the table, instead of in the first row.
- High contrast: focus stays visible on the selected sidebar item and filter, and hovering a control draws an outline.
- Screen readers hear the current page as current instead of pressed, and the filter bar as a group. While details are open beside the table, the controls and columns they cover leave the tab order and the accessibility tree.
- The Manage Remotes link that never showed in the top bar is gone.
- At 200% zoom, a row that takes keyboard focus scrolls fully into view, and the table's scrollbar keeps up when focus scrolls the table sideways.
- Switch to Previous View is new in View options.

Outside the modal, two things differ in every state only because PR B is on a newer main: the sidebar's Automations, Chats and Done labels are a lighter weight, and a Notifications bell shows at the bottom right while a modal is open. Main shows the same.

Every existing Automations test passes; tests changed only where a selector moved or the move required it.

## T4. Switching back and forth

**Pass, both ways.**

- View options lists Switch to Previous View after Refresh cloud automations, and it works from the keyboard.
- Choosing it writes `"chat.automations.modal": false` to user settings. The modal closes and the cards and history view shows in its place.
- No reload: the page's time origin and a marker left in the window survive the switch. No refresh: probes on the catalogue refresh stay silent, while a Refresh does trigger them. No loading indicator shows.
- Focus moves to the cards view, and "Switched to the cards and history view." is announced.
- Turning the setting back on while the cards view shows opens the modal in place, with the same checks, focus on Session history, and "Switched to the Automations modal." announced.
- Unit tests cover the setting write, the refresh hand-off both ways, a failed write, and a hand-off nothing takes.

## T5. Other modals and components

Main against PR A and against PR B, setting off and on: **26 of 26 states match on PR A, and 25 of 26 on PR B.** The one that differs is expected: with the setting on, the Delete confirmation opens over PR B's Automations modal instead of main's older one. The dialog itself is the same.

The Customizations editor in both windows, Remote Environments, Language Models, a confirmation dialog, the command palette, a hover, a context menu and the Sessions list. The other modal editors on this computer were listed and either captured or noted as not reachable in a lab profile.

## T6. Experiment

**Pass.** With no user value, the `config.chat.automations.modal` treatment turns the modal on; a user value of false wins over it.

## T7. CSS scope and performance

- Every selector sits under its own root: the component's, the modal's, or the environments popover's, which opens outside the modal. The PR head had 203 of 244 unscoped. None ends in a tag or universal selector, none uses `:has()`, and nothing animates layout.
- The repo's CSS order scan finds no rule that depends on stylesheet order.
- Performance traces, medians of 3 runs: with the setting off, main and both PRs do the same work. With it on, the modal on the component does about the same work as before the move (see #351850 for the table), and the component's stylesheet costs the same per element as before the style pass.

## T8. CI and code checks

**Every CI check passes on both PRs' final commits, 25 of 25 each:** compile and hygiene, unit tests on Linux and Windows, the smoke and remote tests, the Component Fixtures screenshots, the Playwright fixture tests and CodeQL.

Typecheck, the layer checks, lint, stylelint, hygiene and the design system validator are clean on every changed file. The broad sessions and chat suites fail the same way on main and on the PRs on a busy machine (timeouts), with nothing new in Automations or the component.

## Videos

- [The empty state, start to finish](https://github.com/eli-w-king/ux-research-media/blob/main/automations-management-modal/v1-empty-state.mp4)
- [The full experience, ending with Switch to Previous View](https://github.com/eli-w-king/ux-research-media/blob/main/automations-management-modal/v2-full-experience.mp4)
