# Flows (ordered steps)

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> ignore `flows` and skip the `flow` action.

A flow is an ordered list of steps that brings a person through a task: set up
a profile, finish an order, answer a few questions. Each step names a screen
(or actions to run) and a condition, `when`. The `flow` action shows **the
first step whose `when` is true**. Nothing about a "current step" is stored:
after a restart, on another device, or when a value changes, the same rule
gives the right step.

These flows are not the navigation flows of `navigation.flows`
([navigation.md](navigation.md)), which are the app's root stacks.

```json
{
  "flows": {
    "setup": {
      "steps": [
        { "id": "name",   "screen": "setupName", "when": "{{!profileName}}" },
        { "id": "region", "run": [ { "type": "runOperation", "operation": "setRegion" } ], "when": "{{!profileRegion && skipRegion}}" },
        { "id": "age",    "screen": "ageCheck",  "when": "{{profileAge < 18}}", "transition": { "preset": "popup" } }
      ],
      "done": [ { "type": "openRoute", "path": "/home" } ],
      "pending": "{{profileLoading}}"
    }
  }
}
```

| Key | Type | Description |
|-----|------|-------------|
| `flows` | object | Flows by id, in `app.json` |

## Flow

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `steps` | Step[] | required | In order. The first step whose `when` is true is the one shown |
| `done` | Action / Action[] | | Runs when no step is left (no `when` is true) |
| `pending` | [boolean](variables.md#boolean-coercion)/expression | `false` | While true, the flow waits: a `flow` action runs once it turns false |
| `history` | `push` / `replace` | `push` | `push`: each step is pushed (or presented) over the one before, so a person can go back to it. `replace`: a pushed step takes the place of the step under it, and a presented step closes the step presented before it |
| `title`, `screens`, `hidden` | | | How tools show the flow; engines ignore them. See [Describing a flow](#describing-a-flow) |

With `history: "replace"` the replaced step stays on screen until the new step's
transition has played: the push animates **from the replaced step** (its keyed
parts leave, its shared keys morph into the new step's), and only then is it
gone, as `UINavigationController.setViewControllers(_:animated:)` animates from
the view controller on top to the new one. The screen under the replaced step
takes no part in the transition. Since 0.7.27; before it, the web renderer
animated from the screen under the replaced step.

## Step

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `id` | string | required | Unique in the flow. Read as `flow.<id>.step` and used by `from` |
| `screen` | string | | The screen to show. A step has `screen` or `run` |
| `run` | Action / Action[] | | Actions to run; then the list goes on with the next step |
| `when` | [boolean](variables.md#boolean-coercion)/expression | `true` | Over app variables (and the scope of the `flow` action) |
| `presentation` | Presentation | `push` | As in a [`navigation`](actions.md#navigate-to-screen) action: `push`, `sheet`, `fullScreen`… |
| `detents`, `grabber` | | | As in a `navigation` action, for a sheet |
| `transition` | Transition | | As in a `navigation` action: `{ "preset": "popup" }` shows the step as a popup |
| `params` | object | | Parameters of the screen, as in a `navigation` action |

## The `flow` action

```json
{ "type": "flow", "flow": "setup" }
```

| Property | Type | Description |
|----------|------|-------------|
| `flow` | string | The flow's id |
| `from` | string | A step id: only the steps after it are looked at. A step's own "Next" button passes its id |
| `transition` | Transition | The transition the step shown by this call plays, in place of the step's own `transition` (any of the [four forms](transitions.md#reference-forms)). Since 0.7.27; earlier engines play the step's |

What it does, in order:

1. It runs after the actions before it in the same list, so their writes count: a
   button that saves a name and then runs `flow` goes on past the name step.
2. While `pending` is true it waits, and `flow.<id>.isPending` is true. When `pending`
   turns false the flow goes on; a newer `flow` action for the same flow replaces a
   waiting one.
3. It goes through the steps (after `from`, when given) and takes the first whose
   `when` is true. A `run` step runs its actions and the search goes on with the
   next step, reading the values those actions wrote.
4. A `screen` step is shown with its `presentation` or `transition` and `params`. When
   that screen is already the one on top, nothing happens.
5. When no step is left, `done` runs.

A step whose `when` cannot be evaluated counts as false.

## Reading a flow

| Value | Description |
|-------|-------------|
| `flow.<id>.step` | The id of the step shown last, `""` before the first and after `done` |
| `flow.<id>.index` | Its position among the steps whose `when` was true when the run started, from 0 |
| `flow.<id>.count` | How many steps had a true `when` when the run started |
| `flow.<id>.isPending` | True while the flow waits for `pending` |

A run starts at a `flow` action when no step of that flow is on show, and ends when
`done` runs. `index` and `count` make a progress bar that does not jump back when a
step's `when` turns false once it is answered:

```json
{ "type": "label", "id": "setupProgress",
  "content": { "properties": { "text": "Step {{flow.setup.index + 1}} of {{flow.setup.count}}" } } }
```

An app variable named `flow` takes the place of these values.

## Describing a flow

Tools that show an app's structure (an editor's flow list, a map of every
screen) group the screens by flow. Three optional keys tell them more than the
steps do. Engines ignore them; they change nothing at runtime.

| Property | Type | Description |
|----------|------|-------------|
| `title` | string | The flow's name for people, such as `"Sign in"`. Without it, tools make one from the id |
| `screens` | string[] | Screens that belong to the flow besides its steps: the ones only its steps lead to, or ones a tool cannot find from the steps. A screen may be listed by several flows; each of them shows it |
| `hidden` | boolean | Tools leave the flow out of the app's structure: a flow for testing, or one that only serves another flow (list its screens in that flow's `screens`) |

```json
{
  "flows": {
    "checkout": {
      "title": "Checkout",
      "steps": [ { "id": "address", "screen": "address" }, { "id": "pay", "screen": "payment" } ],
      "screens": ["addressSearch", "orderPlaced"]
    }
  }
}
```

A navigation flow (`navigation.flows`, [navigation.md](navigation.md#flows))
takes the same three keys. A navigation flow and a flow of steps with one id
are one flow to a tool.

## Example: a step screen's button

```json
{
  "type": "button",
  "id": "saveName",
  "content": {
    "properties": { "title": "Continue" },
    "actions": { "tap": [
      { "type": "updateVariable", "variableName": "profileName", "value": "{{nameDraft}}" },
      { "type": "flow", "flow": "setup", "from": "name" }
    ] }
  }
}
```

## Lint

- A step whose `screen` is not a screen of the app.
- A flow without `done`.
- A step with neither `screen` nor `run`, or with both; two steps with one `id`.
- A `flow` action that names no flow of the app, or a `from` that is not a step of it.
