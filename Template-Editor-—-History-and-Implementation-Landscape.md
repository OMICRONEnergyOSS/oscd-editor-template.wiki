## Overview

`oscd-editor-template` is an OpenSCD editor plugin for viewing and editing the `DataTypeTemplates` section of an IEC 61850 SCL document.

There are several closely related Template Editor implementations in the OpenSCD ecosystem. They share a common history, but have diverged over time in both functionality and architecture.

This page documents that history and explains how `oscd-editor-template` relates to the other significant implementation maintained within CoMPAS.

It is intended to help developers understand:

* where `oscd-editor-template` came from;
* why multiple Template Editor implementations exist;
* how the implementations have diverged;
* the architectural trade-offs between them;
* functionality that may exist in one implementation but not another.

A separate functional comparison should be maintained for developers interested in identifying features that could potentially be shared or ported between the implementations.

---

## Common origins

The Template Editor originated as part of the original OpenSCD application.

Historically, OpenSCD was structured as a monorepo containing both the application and many of its plugins. The Template Editor was therefore not originally an independent package: its implementation lived alongside the rest of OpenSCD.

As the OpenSCD ecosystem evolved, different projects extracted, maintained and developed this functionality independently.

Two important lines survive today:

```text
             Original OpenSCD Template Editor
                          |
              +-----------+-----------+
              |                       |
              v                       v
   OpenEnergyTools/scl-template    com-pas/open-scd
              |                    Templates editor
              |                       |
              v                       v
 OMICRONEnergyOSS/              @compas-oscd/plugins
 oscd-editor-template           Templates.js
```

These implementations should therefore be considered **divergent descendants of a common OpenSCD implementation**, rather than one simply being a newer release of the other.

---

## OpenEnergyTools `scl-template`

As OpenSCD became more modular, the Template Editor was extracted into the independent:

`OpenEnergyTools/scl-template`

repository.

This extraction also changed the responsibilities of the plugin.

Rather than owning all of the specialized wizard implementations required to manipulate `DataTypeTemplates`, `scl-template` became a comparatively lightweight editor that relied upon the surrounding OpenSCD infrastructure for generic SCL element creation and editing.

For example, creation of elements such as `LNodeType`, `DOType` and `DAType` was delegated through OpenSCD's generic wizard mechanisms.

This reduced the amount of Template-specific editing code contained in the plugin, but also meant that some specialized behaviour from other descendants of the original Template Editor was not necessarily present.

---

## OMICRON `oscd-editor-template`

`OMICRONEnergyOSS/oscd-editor-template` was forked from `OpenEnergyTools/scl-template`.

It continues the lightweight/modular approach of `scl-template`, while adapting the plugin to the newer OpenSCD architecture used by `oscd-shell` and related modules.

Among other changes, this includes migration towards:

* Lit rather than the older `lit-element` package;
* Material Web rather than MWC;
* scoped custom elements where required;
* the newer OpenSCD API packages;
* EditV2;
* reusable SCL editing components such as `oscd-edit-dialog`.

Consequently, `oscd-editor-template` deliberately does not contain its own complete implementation of every editor or wizard required to manipulate SCL template elements.

Where possible, generic SCL editing functionality is delegated to reusable OpenSCD components.

This reduces duplication and coupling between the Template Editor and the editing infrastructure used elsewhere in OpenSCD.

---

## The CoMPAS Template Editor

CoMPAS maintains another descendant of the original OpenSCD Template Editor in:

`com-pas/open-scd`

Its source currently resides under:

```text
packages/plugins/src/editors/Templates.ts
```

with supporting Template-specific code under:

```text
packages/plugins/src/editors/templates/
```

The resulting plugin is distributed as part of:

```text
@compas-oscd/plugins
```

and can therefore appear in applications as an import similar to:

```ts
import '@compas-oscd/plugins/dist/editors/Templates.js';
```

This can initially make it appear to be an unrelated or newer Template Editor package. In reality, it represents another branch of the same historical OpenSCD functionality.

---

## Different directions

The two implementations have evolved according to different architectural priorities.

### `oscd-editor-template`

The OMICRON implementation emphasizes modularity and reuse of shared OpenSCD infrastructure.

Its general direction is:

```text
Template-specific UI
        |
        v
shared SCL editing components
        |
        v
      EditV2
```

This keeps the Template Editor relatively small and avoids implementing editing behaviour that can be provided generically elsewhere.

It also allows the plugin to participate in the newer modular OpenSCD ecosystem without requiring the historical OpenSCD application infrastructure.

### CoMPAS Templates

The CoMPAS implementation retains substantially more Template-specific editing functionality.

Its supporting code includes dedicated wizards for areas such as:

* `LNodeType`;
* `DOType`;
* `DAType`;
* `EnumType`.

It also makes use of resources such as SCL templates and IEC 61850 NSD information when creating certain template structures.

Its architecture therefore resembles:

```text
Template Editor
      |
      +-- LNodeType-specific wizard
      |
      +-- DOType-specific wizard
      |
      +-- DAType-specific wizard
      |
      +-- EnumType-specific wizard
```

This provides functionality specifically tailored to editing `DataTypeTemplates`, but also creates considerably stronger coupling between the Template Editor and its editing implementation.

The current CoMPAS implementation additionally retains dependencies associated with the older OpenSCD architecture, including MWC components, the older Actions API and OpenSCD wizard infrastructure.

---

## Neither implementation is simply "the newer one"

Version numbers between these implementations should not be used to determine which one supersedes the other.

They are independently maintained descendants.

A newer release of `@compas-oscd/plugins`, for example, does not imply that its Template Editor supersedes `oscd-editor-template`.

Likewise, architectural modernization in `oscd-editor-template` does not imply that it contains every feature currently available in the CoMPAS implementation.

The relevant distinction is therefore not:

```text
old -> new
```

but:

```text
                  common implementation
                         |
             +-----------+-----------+
             |                       |
             v                       v
      modular/shared            specialized/
      infrastructure            self-contained
             |                       |
             v                       v
 oscd-editor-template        CoMPAS Templates
```

---

## Trade-offs

The primary advantage of `oscd-editor-template` is architectural compatibility with the newer modular OpenSCD ecosystem.

It avoids bringing older OpenSCD application infrastructure into a distribution simply to provide Template editing. It also benefits from improvements made to shared editing components without requiring those improvements to be independently implemented within the Template Editor.

The trade-off is that extracting and generalizing the original functionality did not necessarily preserve every specialized behaviour developed elsewhere.

The CoMPAS implementation contains considerably more Template-specific editing logic. In particular, its dedicated wizards and use of template and NSD information can provide richer domain-specific creation behaviour.

The trade-off on that side is stronger coupling to the CoMPAS/OpenSCD application architecture and duplication of functionality that could potentially be provided by reusable SCL editing infrastructure.

---

## Choosing an implementation

For distributions based on the newer modular OpenSCD architecture, `oscd-editor-template` is intended to be the natural implementation.

Choosing the CoMPAS implementation solely because it has a newer package version is not recommended: its package version describes the CoMPAS package containing the plugin, not its position in a common Template Editor release sequence.

However, the CoMPAS implementation remains an important source of functionality and domain knowledge.

Features present there but missing from `oscd-editor-template` should be evaluated individually.

Where such functionality remains valuable, the preferred direction for `oscd-editor-template` is generally to determine whether it can be implemented through reusable OpenSCD infrastructure rather than copying the historical wizard architecture wholesale.

---

## Known areas for investigation

Comparison of the implementations has already identified functionality deserving further investigation.

One significant example is the CoMPAS implementation's use of SCL templates and IEC 61850 NSD information during creation of template elements, particularly `LNodeType`.

The CoMPAS implementation should therefore not simply be regarded as an obsolete version of the editor.

Instead, it represents a parallel implementation from which useful functionality may still need to be understood and, where appropriate, incorporated into the newer modular architecture.

There are also behaviours inherited through the `scl-template` lineage that should be reviewed independently for correctness. Reference maintenance during template identifier changes is one such area and should be covered by explicit tests before relying on the current behaviour.

---

## Related implementations

At the time of writing, the primary repositories relevant to this history are:

* `OpenEnergyTools/scl-template` — the extracted standalone Template Editor from which `oscd-editor-template` was forked.
* `OMICRONEnergyOSS/oscd-editor-template` — the modularized Template Editor described by this wiki.
* `com-pas/open-scd` — contains the independently maintained CoMPAS Template Editor under `packages/plugins/src/editors/Templates.ts`.
* `@compas-oscd/plugins` — the package through which the CoMPAS implementation is distributed.

Other historical forks or copies may have existed within organizations participating in the OpenSCD ecosystem. Repository moves, renames and changes to GitHub fork relationships make the complete historical fork graph difficult to reconstruct reliably.

The relationships documented above are therefore limited to those that can be established with confidence.

---

## Summary

`oscd-editor-template` and the CoMPAS Template Editor share a common OpenSCD heritage but should now be regarded as parallel implementations.

**`oscd-editor-template`** prioritizes modularity, shared infrastructure, EditV2 and compatibility with the newer OpenSCD architecture.

**CoMPAS Templates** retains richer Template-specific editing logic, including dedicated wizards and NSD/template-assisted functionality, but remains more closely coupled to the older OpenSCD/CoMPAS application architecture.

Neither implementation completely supersedes the other.

The long-term opportunity is to identify useful domain-specific functionality in the CoMPAS implementation and determine how that functionality can be supported cleanly within the modular OpenSCD architecture.
