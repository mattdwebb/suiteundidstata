# Prepared UN-DID comparisons and deletion batches

The backend prepares the local outcome models and cell primitives once for an
analysis sample. Alternative assignments rebuild the supported treatment/control
comparisons and aggregation weights. It returns a complete batch of deleted-state
estimates with exact ATT-term keys and support-change flags.

Removing a cohort does not automatically invalidate a deletion. The surviving
supported ATT is calculated with updated weights whenever it is estimable. Every
original cluster remains in the deletion batch, including failed deletions.
A failed required deletion is never dropped to obtain a standard error. The
suite reuses these prepared comparisons in scalar inference and retains a
transparent reference path for checks and unsupported shortcut conditions.

Validation compares the prepared and transparent calculations under the same
assignments and physical cluster deletions, including weighted/covariate cases,
support changes, and numerical edge cases. No assignment-dependent nuisance
model, control set, or aggregation denominator is assumed to remain fixed merely
because the underlying observations have not changed.

Timings depend on sample size, event windows, and the requested inference. These
shortcuts do not imply a speed gain for every supported specification.
