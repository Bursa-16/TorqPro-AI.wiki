# TorqPro AI

**TorqPro AI** is an engineering platform for deterministic torque, preload, bolted-joint analysis, validation, and technical decision support.

The platform is designed to help engineers make fastening decisions more systematic, traceable, and easier to review while keeping critical engineering calculations separate from AI-generated interpretation.

> **Current Release:** v3.4.0

---

## What TorqPro AI Does

TorqPro AI brings several fastening-engineering activities into a single workflow:

- Torque and preload calculations
- Friction-sensitive tightening analysis
- Advanced bolted-joint analysis
- Bolt and clamped-part stiffness calculations
- Load distribution assessment
- Separation and residual clamp-force evaluation
- Axial operating-stress assessment
- Average bearing/contact pressure calculation
- Engineering charts and contextual diagrams
- Production and validation support
- Technical guidance and engineering knowledge support

---

## Engineering Philosophy

TorqPro AI follows a clear separation between:

### Deterministic Engineering Core

Critical engineering calculations are performed using defined mathematical models and engineering inputs.

Examples include:

- Tightening torque
- Preload
- Joint stiffness
- Load distribution factor
- Residual clamp force
- Separation load
- Axial stress
- Contact area
- Average contact pressure

### AI-Assisted Engineering Support

AI may assist with:

- Technical interpretation
- Knowledge retrieval
- Engineering guidance
- Documentation support
- Decision-context explanation

AI does **not** replace the deterministic calculation core.

---

## Main Modules

### Torque Calculation

Deterministic torque and preload analysis using bolt geometry, friction conditions, material properties, and engineering limits.

### OEM Torque Prediction

Engineering-oriented torque prediction and comparison workflows.

### Advanced Analysis

Extended bolted-joint analysis including:

- Plate and bolt stiffness
- Load distribution
- Separation assessment
- Residual clamp force
- Axial operating stress
- Average bearing/contact pressure

### Validation

Tools for engineering and production validation.

### Production

Support for tightening process tracking and problem management.

### Engineering Knowledge

Norm guidance, OEM information, FMEA support, and technical references.

---

## v3.4.0 Highlights

TorqPro AI v3.4.0 introduces major improvements in advanced bolted-joint engineering.

Highlights include:

- Advanced VDI 2230-based analysis workflow
- Axial operating stress assessment
- Residual clamp-force evaluation
- Separation load assessment
- Bolt and clamped-part stiffness calculations
- Average contact-pressure calculation
- Engineering charts
- Parameter-specific context diagrams
- Collapsible and resizable result panel
- Improved result readability
- Turkish / English runtime localization
- Private Docker deployment validation
- Same-origin API deployment architecture

---

## Engineering Standards

The platform uses engineering concepts and methodologies associated with standards and references such as:

- VDI 2230
- ISO 16047
- ISO 2320

The exact applicability depends on the selected module and calculation scope.

See:

**[Engineering Semantics and Limitations](Engineering-Semantics-and-Limitations)**

---

## Important

TorqPro AI should be used as an engineering decision-support platform.

Final engineering responsibility remains with the qualified engineer responsible for:

- joint design
- material selection
- load definition
- validation
- manufacturing process
- safety-critical approval

---

## Documentation

Start here:

- [Getting Started](Getting-Started)
- [Torque Calculation](Torque-Calculation)
- [Advanced Analysis](Advanced-Analysis)
- [Engineering Semantics and Limitations](Engineering-Semantics-and-Limitations)
- [Architecture](Architecture)
- [Release Notes](Release-Notes)

---

## Current Version

**TorqPro AI v3.4.0**,

# Getting Started

This guide introduces the basic TorqPro AI workflow.

---

## 1. Login

Open the TorqPro AI application and authenticate using your assigned account.

After login, the main engineering workspace becomes available.

---

## 2. Language

TorqPro AI supports runtime language switching between:

- Turkish
- English

The selected language affects application labels, guidance, and contextual engineering explanations.

Engineering symbols remain language-independent where appropriate.

Examples:

- `F_M`
- `F_A`
- `A_s`
- `Rp0.2`
- `Φ`
- `D_outer`

---

## 3. Main Navigation

The application is organized into several engineering areas.

### Calculation

- Torque Calculation
- OEM Torque Prediction
- Advanced Analysis

### Validation

- Check-List
- Cm/Cmk Capability
- Technical Validation

### Production

- Tool Tracking
- Problem Management

### Engineering Information

- OEM Norm Query
- Norm Guide
- FMEA Catalog

### Traceability

- Report
- Archive

---

## 4. Recommended Workflow

A typical workflow is:

**Define geometry → Define friction → Define material limits → Calculate torque/preload → Perform advanced joint analysis → Review validation results**

For a more detailed joint assessment:

1. Run the primary torque calculation.
2. Open Advanced Analysis.
3. Enter joint geometry.
4. Enter operating load.
5. Enter preload.
6. Define material properties.
7. Enter contact geometry.
8. Run the engineering analysis.
9. Review numerical results.
10. Review engineering diagrams and context visuals.

---

## 5. Parameter Context

TorqPro AI provides parameter-specific engineering context in selected calculation modules.

When a supported input field receives focus, the context panel can display:

- engineering symbol
- current value
- unit
- graphical interpretation
- engineering meaning

Examples include:

- Plate thickness
- Bolt length
- Operating load
- Preload
- Tensile stress area
- Proof stress
- Contact diameter
- Clearance-hole diameter

The context visualization is intended to reduce parameter-entry mistakes.

---

## 6. Result Interpretation

TorqPro AI distinguishes between:

- calculated engineering values
- engineering guidance
- warnings
- schematic visualizations
- AI-assisted interpretation

Do not treat a schematic diagram as a numerical finite-element result.

---

## 7. Before Using Results in Production

For critical applications, confirm:

- input data
- material properties
- friction range
- bolt geometry
- clamp geometry
- external loads
- assembly process
- applicable customer standard
- validation requirements

Production release should follow the organization's normal engineering approval process.

# Torque Calculation

The Torque Calculation module provides deterministic tightening torque and preload calculations based on engineering inputs.

---

## Geometry Inputs

### Diameter — `d`

Nominal bolt/thread diameter.

Unit:

`mm`

---

### Pitch — `P`

Thread pitch.

Unit:

`mm`

---

### Tensile Stress Area — `A_s`

Effective tensile stress area used in bolt stress calculations.

Unit:

`mm²`

Important:

`A_s` is an **area**, not a diameter.

---

### Effective Bearing Diameter — `D_w`

Effective diameter associated with the bearing/friction interface used by the torque model.

Unit:

`mm`

`D_w` should not automatically be interpreted as the physical outside diameter of a washer or bearing surface.

See:

[Engineering Semantics and Limitations](Engineering-Semantics-and-Limitations)

---

## Friction Inputs

TorqPro AI separates thread and bearing friction.

### Thread Friction

Typical input set:

- minimum
- nominal
- maximum

Symbolically associated with thread friction coefficient.

---

### Bearing Friction

Typical input set:

- minimum
- nominal
- maximum

Represents friction acting at the bearing surface under the bolt head or nut, depending on the joint configuration.

---

## Material / Target Inputs

### Proof Stress — `Rp0.2`

0.2% proof/yield stress used as a material property.

Unit:

`MPa`

`Rp0.2` is not a geometric parameter.

---

### Yield Utilization

Defines the intended utilization level relative to the selected material strength model.

The exact allowable value should follow the organization's engineering rules and applicable standards.

---

## Deterministic Calculation

Critical torque/preload outputs are calculated deterministically.

AI is not used to invent the tightening torque.

This distinction is fundamental to the TorqPro AI architecture.

---

## Torque and Preload

The tightening process creates bolt preload through the relationship between:

- thread geometry
- friction
- bearing friction
- bolt size
- material capacity
- applied torque

Because friction has a major influence on the torque-preload relationship, realistic friction assumptions are essential.

---

## Engineering Context Diagram

The Torque Calculation module includes contextual engineering visuals.

Depending on the selected parameter, the diagram can help explain:

- bolt diameter
- thread pitch
- tensile stress area
- effective bearing diameter
- friction interfaces
- proof stress

These visuals are engineering schematics.

They are not FEA models.

---

## Result Interpretation

The result panel may present:

- recommended tightening torque
- preload
- engineering context
- calculation guidance

Calculated values should always be reviewed together with:

- application loads
- assembly capability
- joint stiffness
- friction variation
- customer standards
- production validation data

---

## Related Pages

- [Advanced Analysis](Advanced-Analysis)
- [Engineering Semantics and Limitations](Engineering-Semantics-and-Limitations)

# Advanced Analysis

The Advanced Analysis module extends the basic torque/preload workflow into joint-level engineering analysis.

It is intended to help engineers evaluate how bolt preload, joint stiffness, operating load, and contact geometry interact.

---

## Input Groups

## Flange Geometry

### Plate Thickness — `t`

Represents the clamped-part thickness used by the simplified stiffness model.

Unit:

`mm`

---

### Bolt Length — `L`

Represents the effective bolt length used by the current stiffness calculation model.

Unit:

`mm`

---

## Load & Material

### Load Introduction Factor — `n`

Dimensionless model parameter associated with load introduction.

Important:

`n` is **not** the load distribution factor `Φ`.

---

### Operating Load — `F_A`

External axial operating load applied to the joint.

Unit:

`kN`

---

### Assembly Preload — `F_M`

Assembly preload introduced during tightening.

Unit:

`kN`

Important:

`F_M` is not the residual clamp force `F_K,res`.

---

### Temperature Difference — `ΔT`

Temperature difference available for engineering context.

Unit:

`°C`

The presence of `ΔT` in the UI does not automatically mean that every thermal effect is included in every current calculation model.

---

### Tensile Stress Area — `A_s`

Bolt tensile stress area.

Unit:

`mm²`

Used in axial stress assessment.

---

### Proof Stress — `Rp0.2`

Material proof/yield stress.

Unit:

`MPa`

Used for axial utilization comparison.

---

### Plate Material

Material selection associated with the clamped-part stiffness model.

Where available, the elastic modulus `E` is used as an engineering material property.

---

## Contact Geometry

### Outer Contact Diameter — `D_outer`

Outside diameter of the bearing/contact area.

Unit:

`mm`

Important:

`D_outer` is not identical to `D_w`.

---

### Clearance-Hole Diameter — `d_h`

Diameter of the clearance hole through the clamped part.

Unit:

`mm`

---

# Main Engineering Outputs

## Clamped-Part Compliance — `δp`

Represents clamped-part compliance in the simplified joint model.

---

## Bolt Compliance — `δb`

Represents bolt compliance.

---

## Load Distribution Factor — `Φ`

Represents the portion of external axial load transferred to the bolt according to the current stiffness-based model.

Conceptually:

`Φ` depends on the relationship between bolt and clamped-part stiffness.

---

## Additional Bolt Load — `ΔF_b`

Additional bolt force generated by the external operating load.

---

## Clamp-Force Loss — `ΔF_k`

Reduction in clamp force due to external loading.

---

## Residual Clamp Force — `F_K,res`

Remaining clamp force under operating load.

Conceptually:

`F_K,res = F_M - clamp-force loss`

The exact implementation follows the current TorqPro deterministic model.

---

## Separation Load — `F_A,sep`

Estimated external axial load associated with joint separation according to the current simplified model.

---

# Joint Stiffness

## Bolt Stiffness — `c_b`

Bolt axial stiffness.

Typical unit:

`kN/mm`

---

## Clamped-Part Stiffness — `c_p`

Equivalent stiffness of the clamped parts.

Typical unit:

`kN/mm`

---

## Stiffness Diagram

TorqPro AI provides a stiffness-based engineering diagram to help visualize the relationship between:

- bolt force
- clamp force
- preload
- external load
- deformation

The diagram is an engineering visualization of the deterministic model.

It is not an FEA deformation plot.

---

# Axial Operating Stress

## Operating Bolt Force

The operating bolt force combines preload with the additional bolt-force contribution from external loading.

---

## Axial Stress — `σ_axial`

Axial operating stress is calculated from bolt force and tensile stress area.

Conceptually:

`σ_axial = F_b,op / A_s`

Unit:

`MPa`

---

## Axial Utilization — `η_axial`

Axial utilization compares operating axial stress to `Rp0.2`.

Conceptually:

`η_axial = σ_axial / Rp0.2`

Important:

This is an **axial operating-stress assessment only**.

It is not a complete VDI 2230 yield assessment.

---

# Average Contact Pressure

## Contact Area — `A_contact`

Contact area is derived from the current bearing/contact geometry.

Unit:

`mm²`

---

## Average Contact Pressure — `p_avg`

Average bearing/contact pressure based on contact force and contact area.

Unit:

`MPa`

Important:

`p_avg` is an **average pressure**.

It does not represent:

- radial pressure distribution
- local contact-pressure peaks
- nonlinear contact mechanics
- FEA contact results

---

# Parameter Context

The Advanced Analysis module provides live context diagrams for:

- `t`
- `L`
- `n`
- `F_A`
- `F_M`
- `ΔT`
- `A_s`
- `Rp0.2`
- plate material
- `D_outer`
- `d_h`

The diagram updates based on input focus and current values.

---

# Engineering Limits of the Current Model

The current Advanced Analysis implementation should not be interpreted as:

- full VDI 2230 verification
- tightening-torsion equivalent stress analysis
- nonlinear FEA
- radial pressure-distribution analysis
- complete contact-mechanics simulation

See:

[Engineering Semantics and Limitations](Engineering-Semantics-and-Limitations)

# Engineering Semantics and Limitations

This page defines important engineering semantics used throughout TorqPro AI.

The purpose is to prevent visually similar parameters or results from being interpreted as equivalent engineering quantities.

---

# 1. Tensile Stress Area — `A_s`

`A_s` is the effective tensile stress area of the threaded fastener.

Unit:

`mm²`

It is used in stress calculations.

## Important

`A_s` is an **area**.

It must not be interpreted or displayed as a diameter.

---

# 2. Proof Stress — `Rp0.2`

`Rp0.2` represents the 0.2% proof/yield stress of the bolt material.

Unit:

`MPa`

It is a material property.

## Important

`Rp0.2` is not a geometric dimension.

---

# 3. Assembly Preload — `F_M`

`F_M` represents the preload introduced during assembly.

Unit:

`kN`

## Important

`F_M` is not the same as residual clamp force.

---

# 4. Residual Clamp Force — `F_K,res`

`F_K,res` represents clamp force remaining under external operating load.

It depends on:

- initial preload
- joint stiffness
- external load
- load distribution

Therefore:

`F_M ≠ F_K,res`

---

# 5. Operating Load — `F_A`

`F_A` represents external axial load acting on the joint.

It is distinct from:

- preload
- residual clamp force
- additional bolt force

---

# 6. Load Introduction Factor — `n`

`n` is a model parameter related to load introduction.

It must not be confused with:

`Φ`

which is the load distribution factor derived from stiffness relationships.

Therefore:

`n ≠ Φ`

---

# 7. Effective Bearing Diameter — `D_w`

`D_w` is an effective diameter used in the torque/friction model.

It is not automatically identical to the physical outside diameter of a contact surface.

---

# 8. Outer Contact Diameter — `D_outer`

`D_outer` represents the physical outside diameter of the bearing/contact area used by the contact-pressure model.

Therefore:

`D_outer ≠ D_w`

unless a specific engineering model explicitly establishes that equivalence.

---

# 9. Clearance-Hole Diameter — `d_h`

`d_h` represents the clearance-hole diameter through the clamped part.

Unit:

`mm`

It is a geometric parameter used by the contact-area model.

---

# 10. Axial Stress Assessment

TorqPro AI calculates axial operating stress:

`σ_axial`

and axial utilization:

`η_axial`

using the current deterministic model.

## Important Limitation

This is **not a full VDI 2230 yield assessment**.

The current axial utilization does not include every stress component required for a complete equivalent-stress evaluation.

In particular, tightening torsion is not included in the current axial-stress-only result.

---

# 11. Average Contact Pressure

TorqPro AI can calculate:

`p_avg`

Average bearing/contact pressure.

## Important

`p_avg` is not:

- radial pressure distribution
- peak contact pressure
- nonlinear contact solution
- FEA output

It is an average pressure derived from the deterministic contact-force and contact-area model.

---

# 12. Engineering Schematics

Several TorqPro visualizations illustrate:

- bolt geometry
- force direction
- contact area
- load introduction
- joint stiffness
- qualitative pressure behavior

These are engineering schematics.

They must not be interpreted as:

- finite-element results
- deformation contours
- stress contours
- validated pressure fields

---

# 13. VDI 2230 Scope

TorqPro AI uses VDI 2230 concepts and engineering relationships in selected calculations.

However, the presence of VDI-based calculations does not imply that every current workflow constitutes a complete end-to-end VDI 2230 verification.

Users should verify the required analysis depth for their application.

---

# 14. Engineering Responsibility

TorqPro AI is a decision-support platform.

The responsible engineer must confirm:

- load cases
- material data
- friction assumptions
- geometry
- manufacturing tolerances
- assembly capability
- customer requirements
- applicable standards
- validation requirements

before releasing a safety-critical bolted joint.

# TorqPro AI Architecture

TorqPro AI uses a modular architecture that separates deterministic engineering calculations, user-interface workflows, API services, and AI-assisted engineering support.

---

# High-Level Architecture

```text
User
  │
  ▼
React Engineering UI
  │
  ▼
Same-Origin /api
  │
  ▼
FastAPI Backend
  │
  ├── Deterministic Engineering Services
  ├── Validation Services
  ├── Authentication
  ├── Data / Knowledge Services
  └── AI Provider Gateway

Frontend
The primary web application uses React.

Main responsibilities include:
- engineering data entry
- workflow navigation
- result visualization
- engineering charts
- context diagrams
- TR/EN localization
- responsive layouts
- module guidance
Backend
The application backend uses FastAPI.

Responsibilities include:
- authenticated API endpoints
- deterministic engineering calculations
- validation logic
- data services
- audit / application services
- AI-provider integration where applicable
Deterministic Engineering Layer
Critical engineering calculations are kept separate from generative AI.

Examples include:
- torque/preload calculations
- compliance
- stiffness
- load distribution
- separation
- residual clamp force
- axial operating stress
- contact area
- average contact pressure
This separation is a core TorqPro AI design principle.
AI Provider Layer
AI-assisted functionality can support tasks such as:
- engineering knowledge assistance
- explanation
- technical guidance
- documentation
- knowledge retrieval
AI is not used as a substitute for deterministic engineering calculations.
Same-Origin API Architecture
The private deployment uses a same-origin architecture.

Conceptually:
Browser
   │
   ▼
TorqPro Web Application
   │
   └── /api
        │
        ▼
     FastAPI

This avoids exposing a separate public API endpoint to the browser in the validated private deployment model.
Docker Deployment
TorqPro AI can be deployed using Docker.

The validated private deployment architecture includes:
- application container
- FastAPI backend
- built React frontend
- health checks
- local loopback binding
- private network access
Private Tailscale Access
The validated private demo uses Tailscale Serve.

Conceptually:
Private Tailnet User
       │
       ▼
Tailscale HTTPS
       │
       ▼
127.0.0.1:8080
       │
       ▼
TorqPro Docker Container

The validated configuration is tailnet-only.

Public Funnel exposure is not required.
Authentication
TorqPro includes authenticated application access.

The private demo uses a controlled demo account for engineering evaluation.

Credentials and secrets are stored outside source control.

.env files and secret values must never be committed to the repository.
Localization
The React application supports runtime:
- Turkish
- English
Localization is integrated into the application shell and engineering modules.
Engineering Visualization Layer
Reusable visualization components support:
- force diagrams
- stiffness diagrams
- parameter context
- joint schematics
- contact geometry
- result charts
The visualization layer does not change the deterministic engineering formulas.


---

# 7. `Release-Notes.md`

```markdown
# Release Notes

# TorqPro AI v3.4.0

TorqPro AI v3.4.0 is a major engineering and UX expansion of the v3.3.x platform.

---

## Highlights

- Advanced bolted-joint analysis
- Axial operating stress assessment
- Separation safety assessment
- Residual clamp-force calculation
- Bolt and clamped-part stiffness calculations
- Average bearing/contact pressure
- Engineering charts
- Parameter-specific engineering context diagrams
- Improved result readability
- Collapsible/resizable result panel
- Runtime Turkish / English support
- Private deployment validation
- Same-origin API architecture improvements

---

## Advanced Analysis

New and extended engineering results include:

- `σ_axial`
- `η_axial`
- `F_K,res`
- `ΔF_k`
- `F_A,sep`
- `c_b`
- `c_p`
- `A_contact`
- `p_avg`

---

## Engineering Context

Contextual engineering diagrams are available for:

- Plate thickness `t`
- Bolt length `L`
- Load introduction factor `n`
- Operating load `F_A`
- Assembly preload `F_M`
- Temperature difference `ΔT`
- Tensile stress area `A_s`
- Proof stress `Rp0.2`
- Plate material
- Outer contact diameter `D_outer`
- Clearance-hole diameter `d_h`

The context panel responds to input focus and current values.

---

## Engineering Semantics

The release strengthens important distinctions:

- `A_s` is an area, not a diameter
- `Rp0.2` is a material property
- `F_M` is not `F_K,res`
- `D_outer` is not `D_w`
- `n` is not `Φ`

---

## Important Scope Notes

The axial stress result is not a full VDI 2230 yield assessment.

Tightening torsion is not included in the current axial-stress-only utilization result.

`p_avg` is average bearing/contact pressure.

It is not a radial pressure-distribution or FEA result.

Engineering context diagrams are schematic visualizations.

They are not FEA plots.

---

## UX Improvements

- Improved right-side engineering result rail
- Collapse / expand behavior
- Resizable desktop panel
- Improved numerical-result hierarchy
- Improved chart readability
- Stronger engineering-context visuals
- Live parameter focus visualization
- Improved responsive behavior

---

## Localization

Runtime Turkish and English support has been restored and expanded.

---

## Deployment

v3.4.0 was validated using:

- fresh source acceptance
- production frontend build
- Docker deployment
- application health checks
- authenticated login smoke test
- private Tailscale access
- final private browser acceptance

---

## Validation

Final verified release state:

- **32 / 32 frontend tests passed**
- Production build passed
- TypeScript typecheck passed
- Diff validation passed
- Docker acceptance passed
- Local health passed
- Login smoke passed
- Private deployment passed
- Final browser acceptance passed

---

## Release Identification

**Version:** 3.4.0  
**Tag:** `v3.4.0`

# TorqPro AI Wiki

### Overview
- [Home](Home)
- [Getting Started](Getting-Started)

### Engineering
- [Torque Calculation](Torque-Calculation)
- [Advanced Analysis](Advanced-Analysis)
- [Engineering Semantics & Limitations](Engineering-Semantics-and-Limitations)

### Technical
- [Architecture](Architecture)

### Releases
- [Release Notes](Release-Notes)

---

**Current Release:** v3.4.0