# Frontend components

How to shape UI components so a screen reads top-down and stays easy to change.

## Size and split

- **Small reusable pieces, not one big component.** Generic presentational pieces take
  plain props (a section header, a card row); thin feature components compose them.
  About 150 lines at most per component, no nested ternaries, early returns, named handlers.
  *Why: a reviewer has to see what a component does in one screen.*
- **Data in hooks, logic in pure functions, components only render.**

## Component shape

- **The main component reads as an outline of the screen.** Hooks at the top, then one
  child component per section, then dialogs:

  ```tsx
  const CourseForm = ({ detail }: CourseFormProps) => {
    const { form, trackUpload } = useCourseFormContext()
    const title = useWatch({ control: form.control, name: 'title' })

    return (
      <Paper component="form">
        <CourseInfoSection control={form.control} title={title} … />
        <CourseDetailSection control={form.control} title={title} … />
      </Paper>
    )
  }
  ```

- **Sections live at module level or in their own file — never inside another component's
  body.** Export a section only when another file uses it.
  *Why: a component defined during render is a new type every render, so the framework
  remounts it — an input loses focus on each keystroke and local state (an upload in
  progress) resets. If the user sketches inner components, build them outside and say why.*
- **No render-function props for layout** (`renderLayout(content, footer)`). The page or
  screen component is the layout: it renders header, tabs, content and footer itself, and
  each mode's footer is its own component.
  *Why: a layout function built inside the page is hard to follow; turning it into a
  component defined inside the page remounts everything under it.*
- **State that content and footer both need goes in a provider/context**, read by each —
  not passed back up through callback props such as `onDirtyChange`.
  *Why: the page can then read the same state directly, and the callbacks disappear.*

## View and edit mode

- **One form component serves both modes; each field picks its look.** Edit mode renders
  the editable field; view mode renders a read-only text box — label above, greyed text
  that wraps, a chevron on dropdown-type fields, `-` when empty, a unit (hours, etc.) only
  when there is a value. Both read the same form values, so there is one data source.
  *Why: disabled editable widgets make a poor view — a disabled select cuts long text with
  `…` and cannot be opened, multi-selects turn into chips, and page tests written for the
  read-only text break.*
- **Format view values for reading**, not as the form stores them (`12`, not `12.0`).
- **One file per field when a section grows long** (past ~150 lines): move each field to a
  sub-folder (`fields/TitleField.tsx`, … plus a small shared `types` file). The section
  file keeps only the composition.

## Layout

- **Fields that must line up share one grid.** Use one `repeat(4, minmax(0, 1fr))` grid and
  span wide fields, never two grids with different track counts.
  *Why: `fr` splits the space left after the gaps, so a 3-track row above a 4-track row
  never aligns; plain `1fr` also lets long content widen its column.*

## Tests

- **A change to what a component renders runs the page tests that mount it**, not only the
  component's own unit tests — search the feature's page tests for the component or route
  and run them before pushing.
  *Why: switching view-mode fields to dropdowns passed the unit tests and broke a page test
  that a reviewer caught after the push.*

