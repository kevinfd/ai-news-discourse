---
id: "4afb434856d4f2cc"
title: "Further theorems beyond the 41 dropped by Alpöge–Anon–Claude"
url: "https://math.mit.edu/~drew/alpoge-anon-claude/further"
link: "https://math.mit.edu/~drew/alpoge-anon-claude/further"
source: "math.mit.edu"
domain: "math.mit.edu"
source_type: "community"
collector: "hackernews"
date: "2026-12-16T19:15:05Z"
published_date: "2026-12-16"
collected_at: "2026-12-17T13:03:29Z"
authors: ["throwway262515"]
language: "en"
summary: "Verification of the Alpöge–Anonymous–Claude Lean proofs\nThe further theorems\nAndrew Sutherland (MIT), checks run with Claude Code. Page last updated 2026-12-16 15:38 UTC. All checks have finished.\nThe source proves theorems that are not among the 41 published statements; the repository’s README lists 62 of them. They were not announced by the authors as results, and in the source their…"
tags: []
orgs: ["Anthropic", "AMD"]
topics: ["jobs & society"]
content_source: "fulltext"
word_count: 3907
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50924467"
score: 170
comments: 121
community: "Hacker News"
---

# Further theorems beyond the 41 dropped by Alpöge–Anon–Claude

math.mit.edu · throwway262515 · 2026-12-16

Verification of the Alpöge–Anonymous–Claude Lean proofs
The further theorems
Andrew Sutherland (MIT), checks run with Claude Code. Page last updated 2026-12-16 15:38 UTC. All checks have finished.
The source proves theorems that are not among the 41 published statements; the repository’s README lists 62 of them. They were not announced by the authors as results, and in the source their statements rest on definitions internal to it. For 60 of them the repository’s further/ directory has what each published statement has:
- a statement over Mathlib alone, written for this edition by copying the definitions that the source’s theorem needs, with their bodies unchanged apart from namespace qualifiers, and defining Statement as the proposition that the source’s theorem proves (19 to 210 lines each);
- a challenge: the theorem XProof.theoremProved : X.Statement, left unproved;
- a bridge: a file that imports the statement and the source’s module, proves that each copied definition equals the source’s, and obtains the challenge’s theorem from the source’s theorem. It contains no mathematics.
What to state, and under what name, was chosen for this edition, not by the authors. The other 2 of the 62 are the conditional forms of the two theorems on Artin L-functions, whose hypotheses need about 1,500 lines of definitions; their unconditional forms are here.
The link “explore” next to a theorem of the source opens it in the explorer, inside the proof of one of the 41 statements whose proof file imports it. AbcConjecture has none, because no proof file imports the file it is in.
What was checked. For all 60: the statement compiles against Mathlib alone, the bridge compiles against the built project, and #print axioms shows only Lean’s three standard axioms (“compile test” in the table). For all of them, as well, the eight checks that every published statement went through were then run on a build of the project from the repository’s files, in the same sandbox and with the same tools, on exports of the challenge and of the solution (the project with the statement and the bridge added):
- con-leche --compare: the solution proves the challenge’s statements, from the standard axioms only
- con-ron --compare, likewise
- Lean default kernel (v4.36.0 leanchecker --from-export) on the solution export
- Lean paranoid kernel (leanchecker-paranoid)
- nanoda (bundled with Lean v4.36.0)
- con-leche (bundled)
- con-ron (bundled)
- lake comparator (Lean v4.36.0) with Lean paranoid, nanoda, con-leche and con-ron as external kernels, then Lean’s default kernel
The first two compare the solution with the challenge: the solution proves exactly the challenge’s statements, from the standard axioms only. The other six recheck the whole solution export; lake comparator also checks that the solution’s theorems have the challenge’s statements and use only the standard axioms.
All 480 of these checks pass. For DynamicalHeightGap, UniformPreperiodicPoints and UniformSmallPoints, lake comparator was run twice. In the first run, the nanoda that it starts itself, with the 4 threads that lake comparator gives it, stopped with a stack overflow in a worker thread, while Lean paranoid, con-leche, con-ron and Lean’s default kernel accepted the solution, and lake comparator exited 1. The second run used the same lake comparator and the same nanoda (bundled with Lean v4.36.0), started through a wrapper that changes only the thread count, from 4 to 1, in the configuration that lake comparator passes to it, so that nanoda checks on its main thread; all five kernels accepted the solution, and lake comparator passed for each of them (exit 0). The checks below report the second runs and link the log of the first. For the 13 further theorems of project 01, the nanoda check was run on one thread: with several threads nanoda stops with a stack overflow in a worker thread on three of these exports (its worker threads have a fixed stack, while a single thread runs on the main stack, which is unlimited in these runs). Every other nanoda check used 32 threads. The whole-closure replays were not repeated: all but one of these further theorems lie in modules that the proof files of their project import, which that project’s replays cover. The exception is AbcConjecture: the source proves it in Main.lean of project 15, a root file that no proof file imports, which is compiled by the build of every file of that project; its eight checks recheck everything it depends on.
01-torsion-lang-silverman-shafarevich
03-effective-mordell-skolem-ridout
05-szpiro-fueter-polya-faltings-cosets
07-polynomial-values
08-uniform-mordell-count
11-abc-roth-subspace-class-groups
12-four-term-equation
14-l-function-zeros
15-zilber-pink
The checks, theorem by theorem
AbelianVarietyEndomorphismRings
Statement (93 lines), challenge, bridge; the source’s theorem is TorsionPoints.uniformEndRings (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := UniformEndRings
AbelianVarietyPeriodData
Statement (100 lines), challenge, bridge; the source’s theorem is TorsionPoints.uniformPeriodData (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := UniformPeriodData
DynamicalHeightGap
Statement (40 lines), challenge, bridge; the source’s theorem is SmallPointsDescent.heightGap (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := HeightGap
EllipticTorsionPolynomialBound
Statement (22 lines), challenge, bridge; the source’s theorem is ProjectiveLineBounds.ellipticTorsionPolyBound (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := EllipticTorsionPolyBound
HeightGapFromSmallPoints
Statement (44 lines), challenge, bridge; the source’s theorem is SmallPointsDescent.Z.heightGap (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := Small → HeightGap
HeightGapProjectiveLine
Statement (83 lines), challenge, bridge; the source’s theorem is ProjectiveLineBounds.heightGapPolyBound (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := HeightGapPolyBound
PreperiodicFromSmallPoints
Statement (44 lines), challenge, bridge; the source’s theorem is SmallPointsDescent.Z.uniform (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := Small → Uniform
PreperiodicPointsProjectiveLine
Statement (50 lines), challenge, bridge; the source’s theorem is ProjectiveLineBounds.preperiodicPolyBound (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := PreperiodicPolyBound
RamanujanSystemTranscendence
Statement (37 lines), challenge, bridge; the source’s theorem is UnlikelyIntersections.ArithmeticCondition_6.ramanujanTrdegSum (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RamanujanTrdegSum
ResolutionOfSingularities
Statement (180 lines), challenge, bridge; the source’s theorem is FunctorialResolution.strongResolutionOfSingularitiesCharZero (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := StrongResolutionOfSingularitiesCharZero.{u}
SmallPointsProjectiveLine
Statement (80 lines), challenge, bridge; the source’s theorem is ProjectiveLineBounds.smallPointsPolyBound (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := SmallPointsPolyBound
UniformPreperiodicPoints
Statement (37 lines), challenge, bridge; the source’s theorem is SmallPointsDescent.uniform (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := Uniform
UniformSmallPoints
Statement (39 lines), challenge, bridge; the source’s theorem is SmallPointsDescent.small (explore). Checked on a build of 01-torsion-lang-silverman-shafarevich (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := Small
IntegralPointsNumberFields
Statement (50 lines), challenge, bridge; the source’s theorem is Arithmetic.CurveAndDistanceBounds.nfIntegralPoints_card_le (explore). Checked on a build of 03-effective-mordell-skolem-ridout (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := NumberFieldIntegralPointsBound fun g => ack 7 (g + 5)
RationalDistanceSetsGeneralPosition
Statement (37 lines), challenge, bridge; the source’s theorem is Arithmetic.CurveAndDistanceBounds.rationalDistance_generalPosition (explore). Checked on a build of 03-effective-mordell-skolem-ridout (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RationalDistanceGeneralPosition (ack 12 5)
RationalDistanceSetsLineOrCircle
Statement (33 lines), challenge, bridge; the source’s theorem is Arithmetic.CurveAndDistanceBounds.rationalDistance_lineOrCircle (explore). Checked on a build of 03-effective-mordell-skolem-ridout (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RationalDistanceLineOrCircle (ack 12 5)
RationalDistanceSetsNearLineOrCircle
Statement (36 lines), challenge, bridge; the source’s theorem is Arithmetic.CurveAndDistanceBounds.rationalDistance_nearLineOrCircle (explore). Checked on a build of 03-effective-mordell-skolem-ridout (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RationalDistanceNearLineOrCircle (ack 12 5)
AnchoredRationalDistance
Statement (188 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.anchoredRationalDistance (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  AnchoredLineCircleOrHeight (rangeInProof_9 arithmeticInProof_331) ∧
    AnchoredLineCircleOrCard (rangeInProof_9 arithmeticInProof_331) ∧
      AnchoredOnAlgebraicCurve (rangeInProof_9 arithmeticInProof_331) ∧
        AnchoredPorous (rangeInProof_9 arithmeticInProof_331)
AnchoredRationalDistanceHeight
Statement (170 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.anchoredLineCircleExceptionHeight (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := AnchoredLineCircleExceptionHeight (rangeInProof_9 arithmeticInProof_331)
AsymptoticFermat
Statement (51 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.NatCastFloorEqFloorLeFloorTheory.asymptoticFermat (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  AsymptoticFermatBound (fermatExponentBound lamIdentity_11 arithmeticExplicitInequalities_9
    (rangeInProof_21 corollariesInProof_41))
AsymptoticFermatCoefficients
Statement (63 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.NatCastFloorEqFloorLeFloorTheory.asymptoticFermat_coeff (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  AsymptoticFermatCoeffBound (fermatExponentBound lamIdentity_11 arithmeticExplicitInequalities_9
    (rangeInProof_21 corollariesInProof_41))
BuchiMultiplicationDefinable
Statement (106 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.NatCastFloorEqFloorLeFloorTheory.mul_buchiDefinable (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := BuchiDefinesProduct (max (valueRunBound polyValueAbcConstant 2) 2)
BuchiProblem
Statement (103 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.buchi_integerSquares (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := BuchiBound (valueRunBound polyValueAbcConstant 2)
BuchiSquaringDefinable
Statement (105 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.NatCastFloorEqFloorLeFloorTheory.squaring_buchiDefinable (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := BuchiDefinesSquaring (max (valueRunBound polyValueAbcConstant 2) 2)
CubicSquareProgressions
Statement (102 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.separableCubic_noSquareProgression (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := CubicSquareProgressionBound (valueRunBound polyValueAbcConstant 3)
EllipticPrimitiveDivisors
Statement (107 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.NatCastFloorEqFloorLeFloorTheory.exists_ellipticPrimitiveDivisor (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  EllipticPrimitiveDivisorBound (primitiveDivisorThreshold (integerConstant 49) (explicitInequalities_11 3 15))
ExplicitAbcConsequences
Statement (164 lines), challenge, bridge; the source’s theorem is Arithmetic.IntegerAbcCorollaries.ExplicitInequalitiesImpl.explicitAbcConsequences (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  SquarefreeGapMomentRate (factorialInProof_60 abcStatementTower_4) ∧ IocCondition (factorialInProof_71 abcStatementTower_4) ∧
    PrimeConditionNcardCondition (arithmeticExplicitInequalities_14 abcStatementTower_8) ∧ ArithmeticExplicitInequalities (arithmeticExplicitInequalities_21 abcStatementTower_8) ∧
    PrimeConditionCondition_13 (arithmeticExplicitInequalities_29 abcStatementTower_8) ∧
    NatAbsLogCondition (arithmeticExplicitInequalities_8 (abcStatementTower_8 0)) ∧
    NatAbsCondition_3 (arithmeticExplicitInequalities_10 (abcStatementTower_8 0)) ∧ CastRingHomSeparableCondition_15 (arithmeticExplicitInequalities_13 abcStatementTower_4) ∧
    CardCondition_25 (rangeInProof_20 abcStatementTower_8) ∧
    NonWallSunSunBound 10 (nonWallSunSunThreshold (abcStatementTower_8 63))
GoormaghtighEquation
Statement (63 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.OfNatLeAbsPosTheory.goormaghtigh_bounded (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  GoormaghtighBound (goormaghtighMax integerConstant (factorialRange_6 arithmeticInProof_131))
IntegralMultiples
Statement (117 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.NatCastFloorEqFloorLeFloorTheory.integralMultiples_natAbs_le (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  IntegralMultipleBound (integralMultipleIndexBound (integerConstant 49) (rangeInProof_25 lamIdentity_11))
MonicPowerValues
Statement (102 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.eq_X_add_C_pow_of_rthPowerValues (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := MonicPowerValuesBound (valueRunBound polyValueAbcConstant)
PerfectPowerProgressions
Statement (57 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.OfNatLeAbsPosTheory.perfectPowerProgression_bounded (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  ∀ n d k y l : ℕ, IsPerfectPowerProgression n d k y l → (5 ≤ k ∨ (k = 4 ∧ 3 ≤ l)) →
    n ≤ powerProgressionBound arithmeticInProof_271 ∧ d ≤ powerProgressionBound arithmeticInProof_271 ∧
      k ≤ powerProgressionBound arithmeticInProof_271 ∧ y ≤ powerProgressionBound arithmeticInProof_271 ∧
        l ≤ powerProgressionBound arithmeticInProof_271
PowerFreeValuesBoxes
Statement (210 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.PowerFreeBoxes.powerFreeValues_boxDensity (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  PowerFreeBoxBound
    (powerFreeBoxThreshold (corollariesInProof_76 corollariesInProof_24 corollariesInProof_27 sharpConstant))
PowerFreeValuesDyadic
Statement (74 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.OfNatLeAbsPosTheory.exists_powerFreeValue_Ioc_two_mul (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := PowerFreeValueInDyadicBound (powerFreeDyadicThreshold arithmeticInProof_131)
PowerFreeValuesPowerSaving
Statement (73 lines), challenge, bridge; the source’s theorem is Arithmetic.PolynomialAbcCorollaries.ExplicitInequalitiesImpl.powerFreeValues_powerSaving (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  PowerFreeCountPowerSaving (minDiscr_4 abcStatementTower_4) (arithmeticExplicitInequalities_12 abcStatementTower_4)
PowerFreeValuesShortIntervals
Statement (81 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.OfNatLeAbsPosTheory.powerFreeValues_shortIntervals (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := PowerFreeShortIntervalBound (powerFreeShortIntervalThreshold arithmeticInProof_131)
PowerfulValues
Statement (104 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.monicSeparable_not_allPowerfulValues (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := MonicPowerfulValuesBound (valueRunBound polyValueAbcConstant)
SIntegralMultiples
Statement (124 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.NatCastFloorEqFloorLeFloorTheory.sIntegralMultiples_sq_le (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  SIntegralMultipleBound (sIntegralMultipleConstant (integerConstant 49) (rangeInProof_44 lamIdentity_11 1 3))
SeparableSquareValues
Statement (102 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.separable_not_allSquareValues (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := SeparableSquareValuesBound (valueRunBound polyValueAbcConstant)
SquareValues
Statement (102 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.SquareValuesAndRationalDistances.isSquare_of_squareValues (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := SquareValuesBound fun r => (r + 1) * (valueRunBound polyValueAbcConstant r + 1)
SquarefreeInShortIntervals
Statement (67 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.OfNatLeAbsPosTheory.exists_squarefree_shortInterval (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  SquarefreeInShortIntervalBound fun a => squarefreeShortIntervalThreshold arithmeticInProof_131 a 1
SquarefreeShortIntervals
Statement (69 lines), challenge, bridge; the source’s theorem is Arithmetic.AckermannBounds.OfNatLeAbsPosTheory.squarefree_shortIntervals (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := SquarefreeShortIntervalBound (squarefreeShortIntervalThreshold arithmeticInProof_131)
SquarefreeValuesAtPrimes
Statement (25 lines), challenge, bridge; the source’s theorem is Arithmetic.PolynomialAbcCorollaries.ExplicitInequalitiesImpl.infinite_prime_squarefree_eval (explore). Checked on a build of 05-szpiro-fueter-polya-faltings-cosets (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  ∀ f : ℤ[X], (f.map (Int.castRingHom ℚ)).Separable → 1 ≤ f.natDegree → LocallySquarefreeOnUnits f →
    {p : ℕ | p.Prime ∧ Squarefree (f.eval (p : ℤ))}.Infinite
FreyMazurNumberFields
Statement (35 lines), challenge, bridge; the source’s theorem is freyMazurOverNumberFields (explore). Checked on a build of 07-polynomial-values (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := FreyMazurOverNumberFields
FreyMazurRationals
Statement (30 lines), challenge, bridge; the source’s theorem is freyMazurRatAbove (explore). Checked on a build of 07-polynomial-values (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := FreyMazurRatAbove (2 ^ 2 ^ 161)
IntegralPointsCount
Statement (21 lines), challenge, bridge; the source’s theorem is Arithmetic.ComputableAckLeAckTheory.integralPoints_card_le (explore). Checked on a build of 07-polynomial-values (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := IntegralPointsBound (ackBound14 0)
SIntegralPointsCount
Statement (29 lines), challenge, bridge; the source’s theorem is Arithmetic.ComputableAckLeAckTheory.sIntegralPoints_card_le (explore). Checked on a build of 07-polynomial-values (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := SIntegralPointsBound (ackBound14 0)
SerreUniformityAndFreyMazur
Statement (51 lines), challenge, bridge; the source’s theorem is Arithmetic.SubTranscendentalCondition.ToBlocksCondition.serreAndFreyMazurRatAbove (explore). Checked on a build of 07-polynomial-values (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  ∀ {k l : ℕ}, 12 * 5 + 90 = k → k + 11 = l →
    SerreUniformityRatAbove (2 ^ 2 ^ l) ∧ FreyMazurRatAbove (2 ^ 2 ^ l)
RationalDistanceSetsGeneralPositionVariant
Statement (52 lines), challenge, bridge; the source’s theorem is Arithmetic.CurveBounds.rationalDistance_generalPosition (explore). Checked on a build of 08-uniform-mordell-count (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RationalDistanceGeneralPosition (degreeBound 0)
RationalDistanceSetsLineOrCircleVariant
Statement (48 lines), challenge, bridge; the source’s theorem is Arithmetic.CurveBounds.rationalDistance_lineOrCircle (explore). Checked on a build of 08-uniform-mordell-count (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RationalDistanceLineOrCircle (degreeBound 0)
RationalDistanceSetsNearLineOrCircleVariant
Statement (51 lines), challenge, bridge; the source’s theorem is Arithmetic.CurveBounds.rationalDistance_nearLineOrCircle (explore). Checked on a build of 08-uniform-mordell-count (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RationalDistanceNearLineOrCircle (degreeBound 0)
ManyTermAbc
Statement (52 lines), challenge, bridge; the source’s theorem is ExplicitBounds.SubspaceTheorem.manyTermAbc_computable (explore). Checked on a build of 11-abc-roth-subspace-class-groups (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := ManyTermAbcComputable
FourTermMixedExponents
Statement (29 lines), challenge, bridge; the source’s theorem is Arithmetic.SubIffFamCondition.fourTermMixedExponents_natAbs_le (explore). Checked on a build of 12-four-term-equation (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop :=
  ∀ (c x : Fin 4 → ℤ) (k : Fin 4 → ℕ), (∀ i, 7 ≤ k i) → IsNondegenerateZeroSum (fun i => c i * x i ^ k i) →
    Finset.univ.gcd x = 1 → ∀ i : Fin 4, (c i * x i ^ k i).natAbs ≤ (3 * (∏ j, c j).natAbs) ^ ack 13 29
LowGenusFermatCurves
Statement (78 lines), challenge, bridge; the source’s theorem is Arithmetic.PlaneOctic.lowGenusFermatCurves_classification (explore). Checked on a build of 12-four-term-equation (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := LowGenusFermatClassification ∧ FermatCurveCounts
OcticEqualSums
Statement (27 lines), challenge, bridge; the source’s theorem is Arithmetic.PlaneOctic.octicEqualSums_finite (explore). Checked on a build of 12-four-term-equation (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := OcticEqualSumsFinite
PlaneOcticGeometry
Statement (51 lines), challenge, bridge; the source’s theorem is Arithmetic.PlaneOctic.planeOctic_geometry (explore). Checked on a build of 12-four-term-equation (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := PlaneOcticParametrization ∧ OcticParamBirational ∧ PlaneOcticIrreducible
SevenFullHeights
Statement (62 lines), challenge, bridge; the source’s theorem is Arithmetic.PlaneOctic.sevenFull_isOnOctic_or_logHeight_le (explore). Checked on a build of 12-four-term-equation (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := SevenFullHeightBound
SevenFullSums
Statement (46 lines), challenge, bridge; the source’s theorem is Arithmetic.PlaneOctic.sevenFullSums_infinite_iff (explore). Checked on a build of 12-four-term-equation (AMD EPYC 9R14): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := SevenFullSumsInfiniteIff
ArtinGeneralizedRiemannHypothesis
Statement (58 lines), challenge, bridge; the source’s theorem is ArtinLSeries.Unconditional.regularizedArtinGRH (explore). Checked on a build of 14-l-function-zeros (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RegularizedArtinGRH
ArtinRegularizedHolomorphy
Statement (53 lines), challenge, bridge; the source’s theorem is ArtinLSeries.Unconditional.regularizedArtinHolomorphy (explore). Checked on a build of 14-l-function-zeros (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file; compile test.
def Statement : Prop := RegularizedArtinHolomorphy
AbcConjecture
Statement (19 lines), challenge, bridge; the source’s theorem is coprimeLeRadical. Checked on a build of 15-zilber-pink (AMD EPYC 9R45): timeline; machine and versions; hashes of the scripts, tools and challenge files; sha256 of every source file.
def Statement : Prop :=
    ∀ ε : ℝ, 0 < ε → ∃ K : ℝ, ∀ a b c : ℕ, 0 < a → 0 < b → a + b = c → Nat.Coprime a b →
      (c : ℝ) ≤ K * (radical (a * b * c) : ℕ) ^ (1 + ε)
