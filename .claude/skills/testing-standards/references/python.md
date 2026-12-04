# Python / pytest

Python-specific application of the testing standards in [`../SKILL.md`](../SKILL.md).

## Layout

- Unit tests live under `tests/unit/`, mirroring the source package (`<pkg>/a/b.py` -> `tests/unit/a/test_b.py`). `tests/` is the one root for every kind of test, so a shared `conftest.py` sits there; the `unit/` level keeps test packages from clashing with `tests/files/` and makes plain which tests are unit tests.
- Other kinds of test get their own folder beside `unit/`. Validation tests live in `tests/validation/` while they exist, so retiring them is deleting one folder.
- Golden files, only for tests that compare rendered output: `tests/files/output/{test_name}.{ext}` holds the whole expected output. A stored input file (`tests/files/input/{test_name}.yaml`, or the real file type when the test mirrors a loaded file) is for a large structured input reused across tests, not one per case; small or near-identical inputs are built inline and varied with `pytest.mark.parametrize`.
- Reference implementation: jackrussell `parsontf/tests/` (`common.py`'s `ParsonTfTest` harness, per-stack tests under `tests/stacks/`, fixtures under `tests/testdata/`), which compare whole synthesized output against stored fixtures.

## Models and inputs

- Inputs and outputs are pydantic models (an official library type where one exists), built with `Model(**data)` from inline data, or from the shared input file when one exists.
- Settings come from the service's single settings loader, passed in; tests construct the settings object directly with the values they need.

## Mocks

- Mock clients are small classes implementing the narrow interface the code uses, recording each call (method, arguments, body) for assertions; prefer them to `MagicMock` so the recorded shape stays explicit.
- Inject them through the function or constructor parameter the code requires.
- Capture logs with an injected logger or `caplog`, asserting the expected record and its fields.

## Running

- Through the repo's pre-commit hooks, or `uv run pytest` where the repo uses uv.
