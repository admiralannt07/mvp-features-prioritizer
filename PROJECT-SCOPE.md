# Workspace Scope

This workspace combines app development and UAS report preparation. The supporting data artifacts are included for runtime use or calculation reference; their generation remains a separate workstream.

## App

Build a general-purpose MVP feature-prioritization decision-support app. It ranks individual candidate features using SAW; it does not choose an optimal feature bundle. Suggestions depend on relevant knowledge-base evidence.

## Knowledge-Base Artifact

`data/knowledge-base/knowledge-base.jsonl` is the prepared, source-grounded reference used by the app. The app consumes this artifact; raw source processing and curation are outside this workspace.

## UTS SAW Reference

`data/uts-saw-reference/` contains a hypothetical catfish-farming case with five alternatives. It is for the academic SAW example and calculation comparison only. It is not part of the general-purpose knowledge base and is not an end-to-end app test case.

## UAS Report

The report plan focuses on the prototype, fixed functional scenarios, and agreement between Python SAW results and manual Excel calculations using the same inputs. It does not claim real-user validation or measured business impact. Follow the campus template when it is added to `docs/report/`.
