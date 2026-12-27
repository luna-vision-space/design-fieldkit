# State & role contract

Agree on how the system behaves independently of how it is drawn.

**Feature:**  
**Rule owner:**  
**Design / engineering review:**  
**Scope boundaries:**  

## States

| Machine state | User-facing label | Meaning | Allowed actions / roles | UI feedback |
|---|---|---|---|---|
| | | | | |

## Transitions

| Event / trigger | Actor | Before → after | Preconditions | Failure or retry behavior |
|---|---|---|---|---|
| | | | | |

## Cross-role agreement

- [ ] Frontend labels match the real state, not an optimistic action alone.
- [ ] Permissions are enforced by the responsible system, not merely hidden controls.
- [ ] In-flight, failed, duplicate, expired and terminal operations are addressed as applicable.
- [ ] Recovery, reversal and error messages communicate the next valid action.
- [ ] Existing unaffected states and interactions are named explicitly.

**Guardrails / unchanged flows:**  
**API or data contract reference:**  
**Known unknowns and owner:**  
**Reviewed by / date:**  
