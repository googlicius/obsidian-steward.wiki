**Interactive widgets** are stateful HTML project widgets where **humans and models take turns**. After you play (or press Start), Steward runs a **widget actor** agent that can query the board and commit a move via host tools—not by clicking in the iframe.

This builds on [Widgets and visualizations](Widgets-and-visualizations): you need a working project under `Steward/Widgets/{widgetId}/` with `getState` / `setState` first. The bundled **interactive-widget** skill (and **stateful-widget** before it) guide the agent when creating these.

## What you get

Ask Steward for something like:

```
/ Make a tic-tac-toe game I can play against you.
```

Steward creates (or updates) a project with:

1. **`main.js`** — shared move functions, `registerAction` / `registerQuery`, and UI that calls `setState`.
2. **`Definition.md`** — below the host **manifest** block: `actions`, optional `queries`, `actors`, and one `agent` block per model actor.
3. Persistable **`state.json`** — game `data` plus a host-owned **`session`** once a model turn starts.

Watch model turns live in **`Steward/Playground.md`** (after the first model turn). There is no Playground link on the widget itself.

## How it works (host ↔ iframe)

Obsidian’s markdown preview mounts the widget through **WidgetPostProcessor**:

1. Finds a `stw-widget-project` fence and resolves `Steward/Widgets/{widgetId}`.
2. Asks **WidgetService** to bundle the project and build a sandboxed iframe (`srcdoc`).
3. Injects `window.stw` (state, assets, session, actions/queries).
4. Bridges postMessages: state saves, asset requests, `applyAction`, and `dispatchQuery`.

On the service side:

| Piece                       | Role                                                                              |
| --------------------------- | --------------------------------------------------------------------------------- |
| **WidgetService**           | Facade: bundle, mount, hot-reload, action/query bridge into the iframe            |
| **WidgetDefinitionService** | Reads and validates YAML fences in `Definition.md`                                |
| **WidgetStateService**      | Persists `state.json` (`data` + host `session`)                                   |
| **WidgetOrchestrator**      | Turn scheduling after human `setState` (intents, move end-turn, next model actor) |
| **WidgetSessionService**    | Session conversations, Playground embed, model turn prompts and tool wiring       |

Human clicks never call the host by action name. They run locally in the iframe, then **`setState`** crosses to the host. Model turns use **`widget_query`** (read-only) and **`widget_action`** (one committing move path), which the host dispatches into registered handlers.

## Interactive `window.stw` APIs

Stateful APIs (`getState`, `setState`, `getAsset`) are covered in [Widgets and visualizations](Widgets-and-visualizations). Interactive projects add:

| API                                           | Description                                                                                                                                  |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `window.stw.getSession()`                     | Read-only session (`actor`, `turnIndex`, `phase`, optional `moveLog` / `conversationTitle`), or `null` before the first model turn.          |
| `window.stw.getActors()`                      | `{ mode, turnOrder, actors }` from `Definition.md`, or `null` if the project is not interactive. Injected at mount—not stored in `data`.     |
| `window.stw.setState(data, options?)`         | Saves **data**. Optional **`options.intent`**: `'reset'`, `'start'`, `'reset_and_start'`. Optional **`options.move`** for gameplay metadata. |
| `window.stw.registerAction(name, fn)`         | Handler the **host** runs on model **`widget_action`**. Name must match `actions` in `Definition.md`.                                        |
| `window.stw.registerQuery(name, fn)`          | Read-only handler for model **`widget_query`**. Must not call `setState`. Host built-in: **`get_state`**.                                    |
| `window.stw.dispatchAction` / `dispatchQuery` | Iframe bridges for host/debug; human UI should call shared functions directly.                                                               |

### Reset vs start vs move

| Goal                  | Call                                                         | Triggers model?                  | Clears `session`? |
| --------------------- | ------------------------------------------------------------ | -------------------------------- | ----------------- |
| Reset only            | `setState(data, { intent: 'reset' })`                        | No                               | Yes               |
| Start only            | `setState(data, { intent: 'start' })`                        | Yes when `turnOrder[0]` is model | No                |
| Reset + start         | `setState(data, { intent: 'reset_and_start' })`              | Yes when `turnOrder[0]` is model | Yes               |
| Normal human move     | `setState(data)` (with move metadata as needed)              | Yes when next actor is `model`   | No                |
| Clear session on disk | Edit `{projectPath}/state.json` and remove the `session` key | No                               | Yes               |

Mount never starts a model turn and does not write `session`. The first model turn happens after **Start** / **reset_and_start**, or after a human move when the next actor is a model.

### Handler contracts

**Actions** (`registerAction`): return `{ ok: false, error }` or `{ ok: true }` after calling **`setState`** on success. Human clicks call the same shared function inside the iframe—not `registerAction`.

**Queries** (`registerQuery`): return `{ ok: false, error }` or `{ ok: true, data }`. Pure reads only. Per model turn, the actor may call **`widget_query`** zero or more times, then **`widget_action`**.

## Session lifecycle

| Event                                       | Writes `session`?               | Starts LLM?                     |
| ------------------------------------------- | ------------------------------- | ------------------------------- |
| Widget mounts                               | No                              | No                              |
| `intent: 'reset'`                           | Removes session                 | No                              |
| `intent: 'start'` / `'reset_and_start'`     | Yes when opening actor is model | Yes when opening actor is model |
| Human `setState` (valid move)               | Yes on first model turn         | Yes when next actor is model    |
| Model turn (orchestrator + session service) | Yes                             | Yes                             |

`phase` is `awaiting_input`, `thinking`, or `ended`. Use `getSession()` in `render()` for status text (e.g. “O is thinking…”). Do not store turn fields in `data`.

Example `state.json` after a model turn has started:

```json
{
  "version": 1,
  "updatedAt": "2026-06-17T00:00:00.000Z",
  "data": { "board": [null, null, null, null, null, null, null, null, null], "current": "X" },
  "session": {
    "conversationTitle": "tic-tac-toe__session_abc",
    "actor": "user",
    "turnIndex": 0,
    "phase": "awaiting_input",
    "moveLog": []
  }
}
```

## `Definition.md` interactive blocks

Project path, **manifest** fence, assets, and editing rules are the same as other project widgets—see [Widgets and visualizations](Widgets-and-visualizations) and [YAML blocks in markdown](YAML-blocks-in-markdown).

Put interactive fences **below** the manifest. Frontmatter `status` / `enabled` are host-maintained validation markers. Fix `status` before expecting model turns.

Every block needs `name` as the block type. At most one each of `actions`, `actors`, and `queries`.

### `name: actions`

Catalog of moves the host may dispatch. Keys must match `registerAction` names. Required when any `agent` block exists.

```yaml
name: actions
actions:
  playCell:
    description: Place mark for current player
    endTurn: true
    params:
      index:
        type: integer
        minimum: 0
        maximum: 8
```

`endTurn` defaults to `true`. Set `false` for auxiliary actions (undo, draw) that should not advance the roster yet. Param types: `integer`, `number`, `string`, `boolean`.

### `name: queries` (optional)

Read-only probes for the model. Built-in **`get_state`** always returns public `data` (omit `query` on `widget_query` to use it). Custom queries need matching `registerQuery` handlers.

```yaml
name: queries
queries:
  text_representation:
    description: ASCII board view for the model
  getLegalMoves:
    description: Returns indices of legal moves for the current player
```

### `name: actors`

Turn roster. Required when any `agent` exists.

| Field       | Description                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------------------- |
| `mode`      | `user_and_models` — wait for humans between models. `models_only` — chain model turns (host burst limit applies). |
| `turnOrder` | Ordered actor ids (2–N). Each id must exist under `actors`.                                                       |
| `actors`    | Map of id → `{ kind: human \| model }`. Every `model` needs a matching `agent` block with the same `id`.          |

### `name: agent`

One fence per model actor.

| Field          | Description                                                                     |
| -------------- | ------------------------------------------------------------------------------- |
| `id`           | Must match `actors.<id>` with `kind: model`.                                    |
| `instructions` | System prompts (plain text or wikilinks such as `[[#Actor instructions]]`).     |
| `actions`      | Subset of action names this actor may call.                                     |
| `queries`      | Optional subset of query names.                                                 |
| `tools`        | Optional Steward tools; `widget_action` and `widget_query` are always included. |
| `model`        | Optional LLM override; omit for the plugin default chat model.                  |

Prefer **one** instruction heading in `Definition.md` and link it from each agent.

## Model turn flow

1. Host builds a lean turn prompt: available queries, allowed actions, link to Playground conversation.
2. Model calls **`widget_query`** as needed (default `get_state`).
3. Model calls **`widget_action`** → host **`applyAction`** → iframe **`dispatchAction`** → registered handler → **`setState`**.
4. Actions with `endTurn: true` finish the roster slot; `endTurn: false` allow another action first.

Opening player: derive from `getActors().turnOrder[0]` mapped to your game tokens—do not hardcode.

## Minimal code pattern

```javascript
function playCell(index) {
  var state = window.stw.getState();
  // validate and apply move...
  window.stw.setState(state);
  return { ok: true };
}

window.stw.registerAction('playCell', function (params) {
  return playCell(params.index);
});

window.stw.registerQuery('getLegalMoves', function () {
  return getLegalMoves();
});

// Human click → local playCell → setState → host may run the next model actor
// Play again → setState(freshData, { intent: 'reset' }) or reset_and_start when the model opens
```

## Troubleshooting

| Symptom                        | Check                                                                                                                                 |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| Model never moves              | `Definition.md` `status` valid? `actions` + `actors` + `agent` present? Handlers registered? Session started via Start or human move? |
| Wrong opening player           | Map `turnOrder[0]` in JS; align human/model kinds with who should open.                                                               |
| Reset triggers AI unexpectedly | Use `{ intent: 'reset' }` only; use `reset_and_start` / `start` when you want a model opening.                                        |
| Query mutates board            | Queries must not call `setState`.                                                                                                     |
| Can't find model reasoning     | Open `[[Steward/Playground.md]]` after the first model turn.                                                                          |

For persistence, assets, and iframe basics, return to [Widgets and visualizations](Widgets-and-visualizations). For agent-oriented detail, see the [interactive-widget skill](https://github.com/googlicius/obsidian-steward/blob/main/standard-skills/widget/interactive-widget/SKILL.md).
