# Ontology Runtime + RAG/OAG

This repository now separates concerns into three layers:

- `platform`: generic ontology runtime
- `domain-civil-aviation`: civil-aviation semantics
- `app-flight-monitor`: the monitoring app and its page/view assembly

## Recommended flow

```mermaid
flowchart LR
    U["User Question"] --> Q["Intent + entity parsing"]
    Q --> D["Domain ontology mapping<br/>Flight, Warning, WeatherEvent, HandlingPlan"]
    D --> P["Platform runtime<br/>views, links, actions, security"]
    D --> V["Vector / keyword retrieval"]
    P --> C["Structured context"]
    V --> C
    C --> L["LLM / Agent"]
    L --> R["Answer + citations + next actions"]
```

## Why the layering matters

- The platform layer is stable and reused across projects.
- The domain layer captures aviation semantics without UI concerns.
- The app layer turns ontology objects into concrete workbench pages such as a flight detail page.
