# Scientific references & model notes — LAB 19

- Terzaghi, K. (1943). *Theoretical Soil Mechanics*. Wiley — consolidation
  theory, bearing-capacity framework, effective stress.
- Meyerhof, G. G. (1963). Some recent research on the bearing capacity of
  foundations. *Canadian Geotechnical Journal* 1(1) — shape/depth factors,
  Nγ=(Nq−1)·tan(1.4φ) (empirical, labelled in the UI).
- Prandtl (1921) / Reissner (1924) — Nq=e^(π·tanφ)·tan²(45°+φ/2),
  Nc=(Nq−1)·cotφ.
- Rankine, W. J. M. (1857) — Ka/Kp earth-pressure coefficients.
- Jaky, J. (1944) — K0≈1−sinφ (empirical, labelled).
- Casagrande, A. — plasticity chart, A-line PI=0.73(LL−20), U-line.
- Das, B. M. *Principles of Geotechnical Engineering*. Cengage — standard
  forms used for phase relations, compaction, seepage, consolidation,
  shear, bearing, earth pressure and infinite-slope stability.
- Craig, R. F. *Craig's Soil Mechanics*. CRC Press.
- ASTM D2487 (USCS classification), D698/D1557 (Proctor compaction),
  D2435 (consolidation), D3080 (direct shear) — simplified for teaching
  here, not replaced.

## Labelled simplifications

Fine-grained USCS only from LL/PI (no gradation); single-layer effective
stress; primary 1-D consolidation only (no immediate/secondary, constant
cv, Terzaghi-series U(Tv) (sqrt form for Tv<0.05)); homogeneous soil, vertical centric
load for bearing capacity with empirical Meyerhof factors; smooth vertical
wall and horizontal backfill for Rankine (Pa integrates only the
positive part of σa(z), tension-crack depth includes surcharge); infinite slope with constant
ru; triaxial φ under c=0. Synthetic CSV samples are generated from
τ=18+σ·tan29° (shear) and ρd=1.94−0.006(w−12.5)² (Proctor) with a
deterministic wobble and are labelled synthetic in the UI and exports.
Teaching only — not foundation design. No computed result is a real
measurement; the only measurement is a CSV the user imports.
