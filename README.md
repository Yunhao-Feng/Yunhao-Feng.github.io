# Yunhao Feng · Academic Homepage

A responsive, bilingual academic homepage for [yunhao-feng.github.io](https://yunhao-feng.github.io/), with a layout inspired by [Ziyang Chen’s homepage](https://czy1999.github.io/). The design uses a compact profile sidebar, readable body text, and conventional publication entries with bracketed resource links.

## Preview

Open `index.html` directly in a browser. The page, publications, and language switch work without a build step or network API.

For an HTTP preview, run:

```sh
python -m http.server 8765 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8765/`.

## Edit

- `index.html`: biography, news, experience, education, service, and awards.
- `styles.css`: desktop, mobile, and print styles. System fonts avoid external font requests.
- `script.js`: Chinese translations and the language preference.
- `data/publications.json`: publication metadata and verified resource links.
- `resume/Photo.png`: profile portrait.

Only publications with a `selected_order` appear on the homepage. The selected order is SkillTrojan, AgentHazard, BackdoorAgent, HazardAuditor, and BraveGuard. Other entries, including JAIL and PaperAsk, remain in the data file.

After editing publication data, CSS, or JavaScript, regenerate the static HTML:

```sh
python scripts/render_publications.py
python scripts/render_publications.py --check
node --check script.js
```

Generated articles are between the `PUBLICATIONS:START` / `PUBLICATIONS:END` comments. Edit their JSON source instead of the generated HTML. All primary content is available without JavaScript. The renderer also adds content-based version parameters to CSS and JavaScript URLs to prevent stale browser assets after a deployment.

The existing scheduled Scholar workflow refreshes citation metadata and renders the curated selection. It preserves manually curated venues, years, links, and order; newly discovered papers are not automatically selected.

## Content notes (2026-12-18)

- The 2027 News entry announces two ICLR 2027 acceptances, including HazardAuditor.
- The 2026 News entries cover Findings of ACL 2026 × 1, ICML 2026 × 2, ACM Multimedia 2026 × 1, NeurIPS 2026 × 1, WWW 2026 × 1, Findings of EACL 2027 × 1, and AAAI 2027 (AISI Track) × 1.
- ScamWeb is accepted to the AAAI 2027 Artificial Intelligence for Social Impact (AISI) Track. Its metadata uses the owner-provided OpenReview author list and the public project resources. It is retained in the publication data without changing the curated five-paper selection.
- BraveGuard is accepted to Findings of EACL 2027 and replaces PaperAsk in the selected publications, as requested by the owner. Its full author list and resource links follow the paper and official repository.
- The NeurIPS paper is [ShadowFPT](https://arxiv.org/abs/2610.22871). The two ICML papers are SkillTrojan and [FakeWorld 1.0](https://proceedings.mlr.press/v306/gao26g.html). News intentionally omits paper titles.
- Research experience follows the supplied résumé: Fudan visiting student first, followed by Ant Group, Alibaba Future Living Lab, and JD Explore Academy. The biography names Prof. Xingjun Ma as the Fudan visiting advisor, as confirmed by the owner.
- Service and the five highlighted awards follow the owner's supplied list, including ACL ARR, TCSVT, IJMIR, the 2024 NUDT National Defense Science and Technology Scholarship, and the Zhou Mingxi (周明鸂) Scholarship. Qingyun, KStar, and Zhou Mingxi Scholarship dates were not supplied and are not inferred.
- JAIL is labelled “Accepted 2026” to reflect the résumé; its publisher assigns the article to volume 333 (January 2027).
- Per the owner's preference, neither JAIL nor PaperAsk has a Code link. Data links are shown only for verified public releases.

## Publication sources

- SkillTrojan: [paper](https://arxiv.org/abs/2604.06811), [official repository](https://github.com/Yunhao-Feng/SkillTrojan).
- AgentHazard: [paper](https://arxiv.org/abs/2604.02947), [official repository](https://github.com/Yunhao-Feng/AgentHazard), [dataset](https://huggingface.co/datasets/Yunhao-Feng/AgentHazard).
- BackdoorAgent: [ACL Anthology](https://aclanthology.org/2026.findings-acl.791/), [official repository](https://github.com/Yunhao-Feng/BackdoorAgent).
- HazardAuditor: [paper](https://arxiv.org/abs/2609.15134), [official repository](https://github.com/Yunhao-Feng/HazardAuditor), [model weights](https://huggingface.co/Yunhao-Feng/HazardAuditor), [project](https://yunhao-feng.github.io/HazardAuditor/).
- JAIL: [publisher DOI](https://doi.org/10.1016/j.eswa.2026.133684).
- BraveGuard: [paper](https://arxiv.org/abs/2606.01166), [official repository](https://github.com/Yunhao-Feng/BraveGuard).
- ScamWeb: [OpenReview](https://openreview.net/forum?id=EfMCBjBmje), [public paper](https://kirito14it.github.io/papers/scamweb.pdf), [project](https://kirito14it.github.io/ScamWeb/), [code](https://github.com/Kirito14IT/ScamWeb), [dataset](https://huggingface.co/datasets/kirco567/ScamWeb-Dataset).
- PaperAsk: [paper](https://arxiv.org/abs/2510.22242), [benchmark data](https://github.com/wuyoscar/PaperAsk/tree/main/test_cases). Its repository distinguishes released data from evaluation code that is not yet released.

## Deployment

This remains a buildless GitHub Pages site. Publish the updated source to the existing homepage repository; no Sites hosting registration or new platform is required.

