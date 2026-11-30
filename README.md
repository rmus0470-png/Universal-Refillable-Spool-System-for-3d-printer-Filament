# Universal Refillable Spool System for 3D Printer Filament

> # ⚠️ CRITICAL MATERIAL WARNING: DO NOT PUT PETG SPOOLS IN A FILAMENT DRYER
>
> **Do not use this printed spool, or any spool printed from PETG, in a filament dryer.**
>
> PETG can soften, creep, and deform under sustained heat and the load of a wound filament spool. A spool that appears rigid at room temperature may deform in a dryer, potentially preventing it from rotating and damaging the spool or filament.
>
> **Use a spool printed from a higher-temperature-resistant material that is suitable for the actual dryer temperature and duration.** Verify the material's heat resistance and the printed spool's design before use. Do not assume a material is safe just because another spool made from the same material survived a different drying cycle.
>
> This warning is based on a documented failure in which a PETG-printed spool softened/deformed in a filament dryer and developed a notch that prevented rotation.

A modular, reusable spool system intended to make 3D-printer filament refills easier to use across different manufacturers and spool widths.

## Project Goals

The goal is to develop a **universal, configurable, reusable spool system** that can accommodate different filament refill dimensions through interchangeable components rather than requiring a completely different spool for every refill.

The project is being developed around the following goals:

- **Reduce spool waste:** Provide a reusable spool that can be kept and reused when filament is purchased as a refill, rather than repeatedly discarding or accumulating disposable spool assemblies.
- **Accommodate different refill widths:** Use a modular center section whose width can be adjusted to suit the measured width of a filament refill.
- **Accommodate different refill cores:** Develop replaceable bushings or adapters so the same main spool system can work with different cardboard or plastic core diameters.
- **Allow core-specific fit features:** Make it possible to adapt details such as internal notches and engagement features to differences between refill manufacturers and production batches.
- **Use a simple configuration process:** Keep the eventual user-facing inputs to a small number of measurements and choices. The CAD model should calculate the dependent dimensions and geometry automatically wherever possible.
- **Keep the design parametric:** Use a document-level FreeCAD spreadsheet to control key dimensions and their relationships, reducing the need to manually edit multiple sketches when the spool configuration changes.
- **Make the assembly mechanically unambiguous:** The current design direction uses distinct male and female end interfaces rather than two interchangeable, identical ends. The center section will mate with the corresponding interfaces.
- **Design for support-free printing where practical:** Shape the thread-to-ledge transitions and other overhangs with the intended print orientation in mind, while preserving reliable engagement and fit.
- **Validate before finalizing:** Test the mating parts, thread engagement, clearances, and printability with smaller prototypes before committing to full-size components.

## Current Design Direction

The current concept is a three-part modular assembly:

1. **Notched / male end assembly:** One end has its own specific engagement geometry.
2. **Non-notched / female end assembly:** The opposing end has complementary but intentionally different geometry. The two ends are not intended to be simple mirrored copies.
3. **Interchangeable center section:** Connects the two ends and is intended to provide adjustable refill width.

The exact interface arrangement, thread terminations, bevel dimensions, and restraining-fin geometry are still being developed and tested. These are design-in-progress details, not finalized specifications.

## Parametric Design

The FreeCAD model is being organized around a spreadsheet of named parameters and descriptions. The intention is to distinguish a small number of user inputs from internal dimensions derived from those inputs.

A future configuration workflow should ideally ask the user for only the measurements needed to identify the refill and the desired spool configuration. It should then calculate the center-section width, mating geometry, and other dependent dimensions.

## Project Status

This is an active design and prototyping project. The current work focuses on completing the mating interfaces, refining thread ends and support-free transitions, testing a compact prototype, and verifying that the modular width and restraining features respond correctly to parameter changes.

Dimensions and geometry may change as testing progresses. Refer to the current FreeCAD source and project documentation for the latest design state.

## Credits

The thread-method tutorial being studied during development is by **MangoJelly Solutions**:
https://youtu.be/Gd9F6gplsL4?is=k5Ef_MmIAr0k89dl
