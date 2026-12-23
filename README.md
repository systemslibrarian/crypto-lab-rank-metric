# Rank Metric Lab

## What It Is

Rank Metric Lab is an executable lesson about distance in extension-field vectors and one bounded
Gabidulin code. It expands `GF(16)^4` vectors into binary matrices so the same input can have
visibly different Hamming and rank weights. It constructs every word of a `[4,2,3]`
maximum-rank-distance code and decodes by an exhaustive radius-one search. It also runs correct,
refusal, and miscorrection cases so behavior beyond the guaranteed radius is not mistaken for
guaranteed detection. The implementation is code mathematics, not an encryption scheme, KEM,
approved parameter set, or deployable decoder.

**Live Demo:** <https://systemslibrarian.github.io/crypto-lab-rank-metric/>

## Executable model

The field is `GF(2)[α]/(α^4 + α + 1)`, represented by four-bit polynomial coefficients in the
ordered basis `(1, α, α², α³)`. The code evaluates

```text
f(x) = a0*x + a1*x²
```

at `g = (1, α, α², α³)` for every `(a0,a1)` in `GF(16)^2`. The implementation recomputes all 256
codewords, their rank weights, the minimum nonzero rank distance, and the rank-metric Singleton
equality. The learner decoder checks all 256 codewords and returns a result only when exactly one is
at rank distance at most one; it is not Gabidulin's efficient algebraic decoder.

The complete toy-space evidence is:

- 256 messages and 256 distinct words;
- minimum rank distance 3;
- 225 nonzero words of rank 3 and 30 of rank 4;
- all 57,856 combinations of one codeword and one rank-zero/rank-one error decode correctly;
- across all 7,350 rank-two errors from the zero word, 1,050 are refused and 6,300 miscorrect to
  another word; none decode to the transmitted word.

Those last counts describe this finite code and this exhaustive radius-one decoder. They are not a
cryptosystem failure probability.

## Security and family boundary

This repository implements no key generation, encryption, encapsulation, authentication, security
reduction, production parameters, constant-time primitive, or side-channel defense. Gabidulin code
mathematics does not by itself establish the security of GPT, Faure–Loidreau, RQC, or another
construction built from rank codes. The learner page separately identifies published structural
attacks and NIST's 2020 RQC selection record rather than projecting the toy code's MRD property into
a deployment claim.

Classic McEliece and HQC are code-based comparisons, not rank-metric instances of this lesson: their
relevant constructions use Hamming distance. See [THREAT-MODEL.md](THREAT-MODEL.md) and
[LIMITATIONS.md](LIMITATIONS.md) for the precise non-claims.

## Sources

- E. M. Gabidulin,
  [“Theory of Codes with Maximum Rank Distance”](https://www.mathnet.ru/eng/ppi967), _Problems of
  Information Transmission_ 21(1), 1985, pp. 1–12. The publisher record describes the rank norm, MRD
  construction, spectrum, and encoding/decoding algorithms.
- P. Gaborit, A. Otmani, and H. Talé Kalachi,
  [“Polynomial-Time Key Recovery Attack on the Faure–Loidreau Scheme based on Gabidulin Codes”](https://arxiv.org/abs/1606.07760),
  arXiv:1606.07760, §§2–3 and 6. Definition 2 and Definition 3/equations (4)–(5) ground the rank
  weight and evaluation/generator forms; the later analysis is construction-specific.
- NIST,
  [NIST IR 8309, _Status Report on the Second Round of the NIST Post-Quantum Cryptography Standardization Process_](https://doi.org/10.6028/NIST.IR.8309),
  2020, §3.16. It records the cryptanalytic and selection status of RQC's Round-2 submission.
- Ernst M. Gabidulin,
  [“Schemes Based on Rank Codes”](https://doi.org/10.1007/978-3-030-71522-9_388), in _Encyclopedia
  of Cryptography, Security and Privacy_, 3rd ed., 2025. This is secondary orientation; the
  construction and security claims above are tied to the primary/authoritative sources.

## Development and verification

Use a Node version accepted by `.nvmrc`/`package.json`, then install the exact lockfile:

```sh
npm ci
npm run ci
npx playwright install chromium
npm run test:e2e
npm run test:mutations
```

`npm run ci` checks formatting, TypeScript, lint, unit tests with coverage thresholds, and the
production build. Playwright claim tests independently implement field multiplication, rank by span
cardinality, encoding, and bounded decoding; accessibility tests cover axe WCAG A/AA, keyboard flow,
result states, 320/380/1280-pixel reflow, forced colors, and reduced motion. The mutation runner
first requires a clean unmodified baseline, applies one named defect at a time, and verifies exact
source restoration plus a clean restored baseline. See [EVIDENCE.md](EVIDENCE.md) for the evidence
map.

## Further reading

<!-- prettier-ignore-start -->
<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Gabidulin code construction.** E. M. Gabidulin. Theory of Codes with Maximum Rank Distance. Problems of Information Transmission 21(1), 1985, pp. 1–12 (English translation). [Official journal record](https://www.mathnet.ru/eng/ppi967). The English translation is pp. 1–12; the original Russian article is pp. 3–16. The bounded browser lesson is separately documented.
- **Rank-metric coding foundations.** Ph. Delsarte. Bilinear forms over a finite field, with applications to coding theory. Journal of Combinatorial Theory, Series A 25(3), 1978, pp. 226–241. [doi:10.1016/0097-3165(78)90015-8](https://doi.org/10.1016/0097-3165(78)90015-8). Original coding-theory reference for the rank-metric setting.
- **GPT public-key cryptosystem.** E. M. Gabidulin, A. V. Paramonov, O. V. Tretjakov. Ideals over a Non-Commutative Ring and their Application in Cryptology. Advances in Cryptology – EUROCRYPT '91, 1991, pp. 482–489. [doi:10.1007/3-540-46416-6_41](https://doi.org/10.1007/3-540-46416-6_41). The EUROCRYPT '91 paper whose three authors give their initials to GPT, the rank-code public-key cryptosystem the boundary table names.
- **Structural attacks on Gabidulin-code cryptosystems.** R. Overbeck. Structural Attacks for Public Key Cryptosystems based on Gabidulin Codes. Journal of Cryptology 21(2), 2008, pp. 280–301. [doi:10.1007/s00145-007-9003-9](https://doi.org/10.1007/s00145-007-9003-9). Structural attacks on public-key cryptosystems built on Gabidulin codes, the kind of published attack the boundary table says must be assessed per construction.
- **Key recovery on the Faure–Loidreau scheme.** P. Gaborit, A. Otmani, H. Talé Kalachi. Polynomial-time key recovery attack on the Faure–Loidreau scheme based on Gabidulin codes. Designs, Codes and Cryptography 86(7), 2018, pp. 1391–1403. [doi:10.1007/s10623-017-0402-0](https://doi.org/10.1007/s10623-017-0402-0). A polynomial-time key-recovery attack on the Faure–Loidreau scheme; it is the journal version of arXiv:1606.07760, which the lab cites for the rank weight and the Gabidulin generator form.
- **Algebraic attack on rank-metric cryptosystems.** M. Bardet, P. Briaud, M. Bros, P. Gaborit, V. Neiger, O. Ruatta, J.-P. Tillich. An Algebraic Attack on Rank Metric Code-Based Cryptosystems. Advances in Cryptology – EUROCRYPT 2020, LNCS 12107, 2020, pp. 64–93. [doi:10.1007/978-3-030-45727-3_3](https://doi.org/10.1007/978-3-030-45727-3_3). An algebraic attack on rank-metric code-based cryptosystems; read it beside NIST IR 8309, which records an algebraic break of RQC's Round-2 parameter sets.
- **RQC status in the NIST process.** G. Alagic, J. Alperin-Sheriff, D. Apon, et al. Status Report on the Second Round of the NIST Post-Quantum Cryptography Standardization Process. NIST IR 8309, 2020. [doi:10.6028/NIST.IR.8309](https://doi.org/10.6028/NIST.IR.8309). Section 3.16 records the cryptanalysis of RQC's Round-2 parameter sets and that RQC did not advance, the status the boundary table reports.
- **Survey of rank-metric codes.** H. Bartz, L. Holzbaur, H. Liu, S. Puchinger, J. Renner, A. Wachter-Zeh. Rank-Metric Codes and Their Applications. Foundations and Trends in Communications and Information Theory 19(3), 2022, pp. 391–546. [doi:10.1561/0100000119](https://doi.org/10.1561/0100000119). A survey that introduces rank-metric codes and their main applications, including code-based cryptography, where the hardness of generic rank decoding can give smaller public keys.

<!-- END GENERATED FURTHER READING -->
<!-- prettier-ignore-end -->

## Related demos

<!-- prettier-ignore-start -->
<!-- BEGIN GENERATED RELATED DEMOS -->

- [McEliece Gate](https://systemslibrarian.github.io/crypto-lab-mceliece-gate/)
- [HQC Vault](https://systemslibrarian.github.io/crypto-lab-hqc-vault/)
- [BIKE Vault](https://systemslibrarian.github.io/crypto-lab-bike-vault/)
- [Syndrome Drain](https://systemslibrarian.github.io/crypto-lab-syndrome-drain/)
- [PQ Families](https://systemslibrarian.github.io/crypto-lab-pq-families/)

<!-- END GENERATED RELATED DEMOS -->
<!-- prettier-ignore-end -->

The page and these two lists share `src/reading.json` and `src/related.json`. Run
`npm run reading:write` in the application directory after editing either; the build runs
`npm run reading:check`. [The verification record](docs/doi-verification.json) records bibliographic
metadata and editions. Existing cryptographic code and dated research claims are unchanged.
