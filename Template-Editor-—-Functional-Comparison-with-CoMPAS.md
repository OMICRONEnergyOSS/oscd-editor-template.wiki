This page compares the functionality of `OMICRONEnergyOSS/oscd-editor-template` with the Template Editor maintained in `com-pas/open-scd`.

The purpose is not simply to identify features present in one editor and absent from the other. The two implementations have diverged over time, while shared OpenSCD libraries have also continued to evolve.

Consequently, functionality implemented directly inside the CoMPAS Template Editor may now be available, wholly or partially, through shared OpenSCD infrastructure such as `@openscd/scl-lib` and `oscd-scl-dialogs`.

The purpose of this comparison is therefore to:

- identify functionality available in each implementation;
- identify capabilities added or retained in the CoMPAS implementation after the implementations diverged;
- determine whether equivalent capabilities now exist in shared OpenSCD infrastructure;
- identify genuine feature gaps in `oscd-editor-template`;
- determine the appropriate architectural location for any missing functionality;
- avoid requiring future contributors to reconstruct these relationships again.

This is a high-level comparison. Individual differences should be verified against the implementations and covered by tests before being treated as requirements for `oscd-editor-template`.

## Implementations compared

### `oscd-editor-template`

Repository:

`OMICRONEnergyOSS/oscd-editor-template`

This implementation was forked from `OpenEnergyTools/scl-template` and subsequently adapted to the newer modular OpenSCD architecture.

Its editing model is deliberately generic where possible. Rather than maintaining dedicated wizards for every `DataTypeTemplates` element, it delegates creation and editing to reusable SCL editing infrastructure and emits EditV2 edits.

### CoMPAS Templates

Repository:

`com-pas/open-scd`

Primary implementation:

```text
packages/plugins/src/editors/Templates.ts
```

with supporting functionality under:

```text
packages/plugins/src/editors/templates/
```

It is distributed through `@compas-oscd/plugins`.

This implementation retains dedicated Template-specific editing functionality originating from the historical OpenSCD Template Editor and developed further within CoMPAS.

## High-level comparison

| Area | `oscd-editor-template` | CoMPAS Templates | Investigation |
| --- | --- | --- | --- |
| View `DataTypeTemplates` | Yes | Yes | — |
| `LNodeType` editing | Generic editing infrastructure | Dedicated wizard | Compare available fields and validation |
| `DOType` editing | Generic editing infrastructure | Dedicated wizard | Compare SDO/DA creation behaviour |
| `DAType` editing | Generic editing infrastructure | Dedicated wizard | Compare BDA creation behaviour |
| `EnumType` editing | Generic editing infrastructure | Dedicated wizard | Compare enum value handling |
| Element creation | Generic SCL creation dialog | Template-specific wizards | Significant difference |
| Element deletion | Edit-based | Action-based | Compare reference safety |
| ID/reference maintenance | Present | Present/needs detailed comparison | Requires explicit testing |
| NSD integration | No Template-specific integration identified | Yes, particularly for `LNodeType` creation | Check `scl-lib` capabilities before identifying as a plugin gap |
| SCL template assistance | No Template-specific templates | Uses `templates.scd` | Determine whether still necessary with current shared libraries |
| EditV2 | Yes | No | Architectural difference |
| Material Web | Yes | No; MWC-based | Architectural difference |
| Generic reusable editing | Primary approach | Limited by dedicated wizard model | Architectural difference |
| Template-specific domain behaviour | Relatively limited | Substantial | Determine which behaviour is already available elsewhere |

## `LNodeType`

This appears to be one of the most significant areas of divergence.

### `oscd-editor-template`

`LNodeType` creation and editing are delegated to generic SCL editing infrastructure.

The Template Editor itself therefore does not need to understand the complete IEC 61850 model governing the contents of an `LNodeType`.

This has an important architectural advantage: improvements to generic `LNodeType` editing can potentially benefit every consumer of that editing infrastructure rather than being implemented specifically for the Template Editor.

The resulting functionality is, however, limited by what the shared editing infrastructure understands.

### CoMPAS

CoMPAS contains a dedicated `LNodeType` wizard.

Its Template Editor loads resources including:

```text
xml/templates.scd
xml/IEC_61850-7-4_2007B5.nsd
xml/IEC_61850-7-420_2019A4.nsd
```

and makes these available during `LNodeType` creation.

This allows the creation process to use IEC 61850 domain information rather than treating `LNodeType` purely as a generic SCL XML structure.

### Investigation

This should be investigated as a priority.

The relevant question is not simply whether the CoMPAS wizard should be ported.

Instead:

> What user-facing capability does the CoMPAS wizard provide, and how much of the underlying IEC 61850 functionality is already available through current shared OpenSCD libraries?

`@openscd/scl-lib` in particular must be included in this investigation. It has subsequently gained dedicated `DataTypeTemplates` functionality, including operations concerned with inserting and updating `LNodeType` structures and processing NSD-derived information.

Areas to examine include:

- selection of standardized logical node classes;
- available DO definitions for a selected LN class;
- use of NSD information;
- creation of mandatory and optional DOs;
- namespace/version handling;
- generation of initial structures from standardized definitions;
- validation performed during creation;
- which of these operations already exist in `@openscd/scl-lib`;
- which can already be exposed through `oscd-scl-dialogs`;
- which, if any, genuinely require Template Editor-specific implementation.

## `DOType`

### `oscd-editor-template`

`DOType` creation and editing use the generic SCL editing mechanism.

The editor itself does not contain a dedicated `DOType` wizard.

### CoMPAS

CoMPAS retains dedicated `DOType` wizard functionality.

This includes domain-specific handling of the contents of a `DOType`, including its `DA` and `SDO` children.

It also has access to the bundled SCL template information used by the Template Editor.

### Investigation

Compare at least:

- creation of `DA`;
- creation of `SDO`;
- `cdc` handling;
- allowed child structures;
- default values;
- generated identifiers;
- validation;
- whether template information restricts or assists available choices;
- handling of references from `SDO@type`.

For each difference, determine whether the required model operation already exists in `@openscd/scl-lib` or whether the required structure can already be produced by `oscd-scl-dialogs`.

The goal should be to identify behaviour that is genuinely missing from the modern stack rather than functionality merely implemented in a different layer.

## `DAType`

### `oscd-editor-template`

`DAType` editing is delegated to generic editing infrastructure.

### CoMPAS

CoMPAS provides dedicated `DAType` wizard functionality, including manipulation of `BDA` children.

### Investigation

Compare:

- creation and editing of `BDA`;
- `bType` handling;
- structured `BDA` references;
- default values;
- validation;
- identifier generation;
- reference maintenance when a referenced `DAType` changes.

Particular attention should be given to nested structured data types. Testing should not assume that DA structures are only one level deep.

Again, distinguish between:

- functionality already provided by `@openscd/scl-lib`;
- structures already supported by `oscd-scl-dialogs`;
- missing reusable functionality;
- functionality genuinely belonging to `oscd-editor-template`.

## `EnumType`

### `oscd-editor-template`

`EnumType` and its `EnumVal` children are handled through the generic editing infrastructure.

### CoMPAS

CoMPAS contains a dedicated `EnumType` wizard.

### Investigation

Compare:

- creation of `EnumVal`;
- ordinal handling;
- prevention or detection of duplicate ordinals;
- ordering;
- editing of existing values;
- deletion;
- identifier changes;
- references from `DA` and `BDA` elements using `bType="Enum"`.

This area may be relatively straightforward to support generically, but behaviour should be verified rather than assumed.

Where CoMPAS provides additional behaviour, determine whether it represents reusable SCL model logic, generic dialog validation, or genuinely Template-specific UI behaviour.

## Creation behaviour

This is one of the fundamental differences between the implementations.

### `oscd-editor-template`

The general model is:

```text
user requests creation
        |
        v
generic SCL editing infrastructure
        |
        v
EditV2
```

The Template Editor is therefore primarily responsible for presenting and navigating `DataTypeTemplates`, not for implementing the rules governing every element it displays.

### CoMPAS

The general model is closer to:

```text
user requests creation
        |
        v
Template-specific wizard
        |
        +--> templates.scd
        |
        +--> NSD/domain information
        |
        v
OpenSCD Action
```

This allows richer specialized creation behaviour but places more IEC 61850 knowledge directly inside the Template Editor implementation.

## Reference maintenance

Changes to IDs within `DataTypeTemplates` can affect references elsewhere in the template hierarchy.

Examples include:

```text
DO@type       -> DOType@id
SDO@type      -> DOType@id

DA@type       -> DAType@id
BDA@type      -> DAType@id

DA@type       -> EnumType@id
BDA@type      -> EnumType@id
```

depending on the relevant `bType` and SCL structure.

`LNodeType` is similarly referenced from logical nodes through their type information.

Reference maintenance therefore deserves explicit comparison rather than being considered incidental UI behaviour.

### Known concern in `oscd-editor-template`

The current implementation contains reference-update selectors inherited through the `scl-template` lineage that require review.

For example, DOType reference maintenance has used a selector equivalent to:

```text
LNodeType > DO[type="<id>"],
DOType > SDO[name="<id>"]
```

An `SDO` references its `DOType` through `SDO@type`, making the second selector suspicious.

Likewise, DAType handling has used a `BDA@name` selector where the relevant type reference would normally be represented by `BDA@type`.

These behaviours should not be changed solely on the basis of this observation. They should first be verified against the supported SCL schemas and covered with tests.

### Investigation

Reference tests should cover at least:

- `DO -> DOType`;
- `SDO -> DOType`;
- `DA -> DAType`;
- `BDA -> DAType`;
- `DA -> EnumType`;
- `BDA -> EnumType`;
- logical node references to `LNodeType`;
- nested structures;
- multiple references to the same type;
- renaming a type with no references;
- deletion of a referenced type.

Before implementing reference maintenance directly in the plugin, determine whether the relevant operation belongs in `@openscd/scl-lib`. Reference discovery and generation of the corresponding edits are SCL model operations and may be useful to consumers other than the Template Editor.

The desired outcome should be schema-valid EditV2 edits without direct document mutation.

## NSD integration

CoMPAS's use of NSD information initially appears to be one of the most important differences from `oscd-editor-template`.

However, this must not automatically be classified as a missing Template Editor feature.

`@openscd/scl-lib` has evolved since the implementations diverged and contains `DataTypeTemplates` and NSD-related functionality. The current capabilities of that library therefore need to be compared with the historical functionality embedded in the CoMPAS wizards.

This distinction is important:

```text
SCL XSD
   |
   +--> what XML structures are valid

NSD / IEC model data
   |
   +--> standardized IEC 61850 model information

scl-lib
   |
   +--> reusable operations over that model

oscd-scl-dialogs
   |
   +--> reusable user interaction for constructing/editing SCL

oscd-editor-template
   |
   +--> DataTypeTemplates-specific workflow and presentation
```

The desired architecture should avoid moving model knowledge into the editor simply because an older implementation placed it there.

### Investigation

For every NSD-assisted behaviour in CoMPAS:

1. Identify the actual user capability.
2. Identify the model operation required to provide it.
3. Check whether `@openscd/scl-lib` already provides that operation.
4. Check whether `oscd-scl-dialogs` already exposes it, wholly or partially.
5. If the model operation is missing but reusable, consider adding it to `scl-lib`.
6. If the interaction is generic but missing, consider adding it to `oscd-scl-dialogs`.
7. Add code directly to `oscd-editor-template` only where the behaviour represents a Template Editor-specific workflow.

NSD support must also be evaluated across supported IEC 61850 editions rather than assuming the NSD resources bundled by CoMPAS represent every document the editor may encounter.

## `templates.scd`

The CoMPAS implementation also loads a bundled:

```text
xml/templates.scd
```

This appears to provide predefined SCL structures used by its dedicated creation wizards.

`oscd-editor-template` does not currently use an equivalent Template-specific resource.

### Investigation

The contents and use of `templates.scd` should be examined separately from the UI implementation.

Questions include:

- Which structures are sourced from it?
- Are they defaults, examples or normative structures?
- Which IEC 61850 edition are they intended for?
- How are IDs generated or adapted?
- Are structures copied directly or transformed?
- Is the same knowledge now represented by `@openscd/scl-lib` or its NSD-derived data?
- Could the same structures be generated using `scl-lib` operations?
- Does `oscd-scl-dialogs` already provide equivalent structure initialization?
- Does using these templates impose assumptions inappropriate for other distributions?

The existence of `templates.scd` should not by itself be interpreted as functionality that `oscd-editor-template` needs to reproduce.

## Deletion and dependency handling

Deleting a `DataTypeTemplates` element can leave invalid references elsewhere in the SCL document.

Both implementations should therefore be examined for their behaviour when deleting referenced types.

Important cases include:

- deleting a referenced `LNodeType`;
- deleting a referenced `DOType`;
- deleting a referenced `DAType`;
- deleting a referenced `EnumType`;
- deleting types referenced multiple times;
- dependencies between types being deleted together.

The comparison should distinguish between:

1. preventing an unsafe deletion;
2. warning the user;
3. automatically deleting or changing references;
4. producing an edit that leaves the document invalid.

Reference discovery and dependency analysis should also be checked against `@openscd/scl-lib` before implementing new traversal logic inside `oscd-editor-template`.

## Validation

The implementations have different opportunities for validation.

The CoMPAS implementation can encode domain-specific restrictions directly into its dedicated wizards.

`oscd-editor-template`, through generic editing infrastructure, can instead benefit from reusable schema and model validation.

These approaches are complementary.

The comparison should therefore distinguish:

- XSD/schema validation;
- SCL cross-reference validation;
- IEC 61850 semantic/model validation;
- UI constraints intended merely to prevent obviously invalid input.

A behaviour present in a CoMPAS wizard should not automatically be copied until it is clear which category it belongs to and whether equivalent validation already exists in shared infrastructure.

## Architectural differences

Some differences are intentional and should not be treated as missing functionality.

| Concern | `oscd-editor-template` | CoMPAS Templates |
| --- | --- | --- |
| Component framework | Lit | Older `lit-element` architecture |
| Material components | Material Web | MWC |
| Edit API | EditV2 | Actions |
| Editing UI | Shared/generic | Dedicated wizards |
| CoMPAS application dependencies | No | Yes |
| Domain logic location | Prefer reusable modules | Primarily plugin/wizards |
| Distribution model | Independent plugin | Part of `@compas-oscd/plugins` |

Modernizing `oscd-editor-template` should not mean reproducing the architecture of the CoMPAS implementation.

The CoMPAS implementation should primarily be treated as a source of **behaviour and domain knowledge**.

## Determining where a missing capability belongs

A feature deficit in `oscd-editor-template` does not necessarily imply that code should be added to `oscd-editor-template`.

Each capability identified in CoMPAS should be classified according to responsibility.

### `@openscd/scl-lib`

Functionality belongs here when it represents reusable knowledge or manipulation of the IEC 61850/SCL model.

Examples may include:

- interpreting NSD information;
- determining standardized LN structures;
- constructing or updating `DataTypeTemplates` structures;
- finding references between template types;
- generating edits required to maintain those references;
- determining valid structures independently of a particular UI.

This functionality should not depend on the Template Editor or on a particular component framework.

### `oscd-scl-dialogs`

Functionality belongs here when it represents reusable interaction for constructing or editing SCL elements.

Examples may include:

- presenting schema-derived fields;
- initializing required child structures;
- presenting choices obtained from model information;
- validating user input;
- translating user choices into schema-valid edits.

A dialog capability that is useful when editing the same SCL element outside the Template Editor should generally not be implemented exclusively in `oscd-editor-template`.

### `oscd-editor-template`

Functionality belongs directly in the plugin when it is specific to the workflow of navigating or manipulating `DataTypeTemplates`.

Examples may include:

- presentation and navigation of the template hierarchy;
- Template Editor-specific commands;
- coordinating several reusable model/dialog operations into a Template-specific workflow;
- contextual actions whose meaning exists specifically within this editor.

The plugin may orchestrate capabilities from the other layers without owning their underlying IEC 61850 logic.

### Classification model

For every apparent CoMPAS advantage, the investigation should therefore produce something similar to:

| Capability | CoMPAS | `scl-lib` | `oscd-scl-dialogs` | Actual gap | Likely owner |
| --- | --- | --- | --- | --- | --- |
| Standard LN creation | Yes | Investigate existing LNodeType/NSD APIs | Investigate | TBD | Likely `scl-lib` + dialog |
| NSD model access | Yes | Partial/existing support | N/A | TBD | `scl-lib` |
| Required structure initialization | Wizard-specific | Investigate | Existing generic initialization should be compared | TBD | Dialog/library |
| DOType creation | Dedicated wizard | Investigate | Generic creation exists | TBD | Shared infrastructure |
| Reference-safe type rename | Investigate | Investigate | N/A | TBD | Likely `scl-lib` |
| Template navigation | Yes | N/A | N/A | No | Template Editor |

The entries marked `Investigate` or `TBD` are intentional. They should only be replaced with definitive claims after the corresponding APIs and behaviours have been inspected and tested.

## Feature-gap analysis process

The CoMPAS implementation should be used as a historical source of requirements, not as the target architecture.

For each additional CoMPAS capability:

```text
CoMPAS behaviour
       |
       v
What does this allow the user to do?
       |
       v
Does the modern stack already support it?
       |
       +--> @openscd/scl-lib?
       |
       +--> oscd-scl-dialogs?
       |
       +--> another shared module?
       |
       v
What is actually missing?
       |
       v
Where does that responsibility belong?
       |
       +--> model logic       -> scl-lib
       |
       +--> reusable SCL UI   -> oscd-scl-dialogs
       |
       +--> editor workflow   -> oscd-editor-template
```

This distinction is essential.

A large CoMPAS wizard may represent only a small missing capability in `oscd-editor-template` if most of its model and editing responsibilities are already provided by the modern shared stack.

Conversely, a small piece of CoMPAS code may expose an important IEC 61850 capability that the modern stack genuinely does not yet provide.

## Suggested investigation priorities

The highest-value areas currently appear to be:

1. **LNodeType creation and NSD integration**  
   Compare the CoMPAS behaviour against current `@openscd/scl-lib` LNodeType and NSD functionality. Identify the remaining user-facing deficit rather than assuming the CoMPAS wizard itself needs replacing.

2. **`templates.scd` usage**  
   Establish exactly what knowledge CoMPAS obtains from this file and whether that knowledge is now available from `scl-lib`, NSD processing or generic dialog structure initialization.

3. **Reference maintenance**  
   Verify renaming and deletion comprehensively and determine whether reference discovery/update belongs in `scl-lib`.

4. **DOType and DAType creation**  
   Compare CoMPAS's domain-specific assistance with the combined capabilities of `scl-lib` and `oscd-scl-dialogs`.

5. **EnumType behaviour**  
   Compare ordinal management, validation and reference handling, again separating model logic from UI behaviour.

6. **Deletion safety**  
   Establish behaviour for referenced types and determine the reusable model operations required to produce safe EditV2 edits.

## Desired outcome

The objective of this comparison is not to merge the two Template Editors or reproduce the CoMPAS wizards.

The preferred investigation path is:

```text
CoMPAS capability
       |
       v
identify user-visible behaviour
       |
       v
compare with modern OpenSCD stack
       |
       +--> @openscd/scl-lib
       |
       +--> oscd-scl-dialogs
       |
       v
identify the real deficit
       |
       v
choose the correct abstraction
       |
       +--> scl-lib
       +--> oscd-scl-dialogs
       +--> oscd-editor-template
       |
       v
schema-valid EditV2 edits
```

This allows useful functionality developed in the historical Template Editor to be retained without reintroducing its architectural coupling or duplicating functionality already available in the modern OpenSCD stack.

## Summary

The largest difference between the implementations is not simply the number of features.

The CoMPAS Template Editor contains substantial **Template-specific domain logic**, while `oscd-editor-template` deliberately relies more heavily on **generic reusable SCL editing infrastructure**.

Some functionality that appears to be missing when comparing the two plugins directly may no longer represent a genuine gap. `@openscd/scl-lib` and `oscd-scl-dialogs` have continued to evolve and may already provide some of the model operations and editing behaviour historically implemented directly by the CoMPAS wizards.

The hardening task is therefore to identify the **user capabilities** present in CoMPAS, compare them against the **combined capabilities of the modern OpenSCD stack**, and only then decide what remains missing and where that functionality belongs.

The strongest candidates for this investigation are NSD-assisted `LNodeType` creation, the role of `templates.scd`, type-reference maintenance, and specialized creation behaviour for `DOType`, `DAType` and `EnumType`.