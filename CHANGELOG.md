# **≡ CHANGELOG**

---

## [ v0.0.9 ]

**⬩ whats new**

- like-term combining, fraction simplification, ratio-proportion, cut diagrams, geometric equations

---

## [ v0.0.8d ]

**⬩ bug fixes**

- segment-based shear zero-crossing, global fmtnum formatting, fbd load arrows, lever-arm simplification
- rewrite zero-crossing detection: binary search only within dist-load segments
- add fmtnum() to types.ts: strips .00 for whole numbers globally
- fix fbdcanvas: replace gray shades with actual colored load arrows
- fix partialforce branch: use w1 (not undefined watostart)
- simplify reaction-derivation lever arms: show (5) not (5 - 0)
- guard zero-length dist load and centroid division by zero
- include zero-shear points in extremum check
- remove redundant latex parentheses around single-fraction terms
- fix type errors: r.position -> sup.position via supportid lookup

---

## [ v0.0.7 ]

**⬩ bug fixes**

- zero-crossing sign-check (handle exact-zero pts), remove all \times, separate factors in derivations

---

## [ v0.0.6 ]

**⬩ bug fixes**

- replace segment-based zero-crossing with diagram-point interpolation (catches all cases incl. point loads)

---

## [ v0.0.5 ]

**⬩ bug fixes**

- zero-crossing analytic vstart, symbolic fractions in derivations, dist load labels, fbd layout

---

## [ v0.0.4 ]

**⬩ bug fixes**

- distloadinfo boundary magnitudes, zero-crossing quadratic coeffs, zero annotation absolute pos

---

## [ v0.0.3d ]

**⬩ bug fixes**

- ts6133 unused variables

---

## [ v0.0.3 ]

**⬩ bug fixes**

- dedup value labels by 1dp, clean up unused code

---

## [ v0.0.2a ]

---

## [ v0.0.2 ]

---

## [ v0.0.1g ]

---

## [ v0.0.1f ]

**⬩ bug fixes**

- ts errors: unused vars, jsx namespace import

---

## [ v0.0.1a ]
