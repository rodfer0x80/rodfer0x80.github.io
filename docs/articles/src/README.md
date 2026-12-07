# Article sources

LaTeX sources for the PDFs in `docs/articles/docs/`. Everything under `docs/`
is normally published by GitHub Pages, so `docs/_config.yml` excludes this
folder: only the PDFs are served, never the `.tex` files.

| Source | Published PDF |
|---|---|
| `l3vpn/l3vpn.tex` | `docs/articles/docs/l3vpn.pdf` |
| `secure_energy_efficient_block_sizes/secure_energy_efficient_block_sizes.tex` | `docs/articles/docs/secure_energy_efficient_block_sizes.pdf` |
| `eu_ases_network_resilience/eu_ases_network_resilience.tex` | `docs/articles/docs/eu_ases_network_resilience.pdf` |

The first two were reconstructed from their published PDFs (originally written
on Overleaf). Rebuilding any of the three gives the same page breaks as its
published PDF.

## Building

Plain pdflatex, no extra tools. From inside the article's folder, run it twice:
the second run fills in the contents, cross-references and citation numbers.

```sh
cd l3vpn
pdflatex l3vpn.tex && pdflatex l3vpn.tex
cp l3vpn.pdf ../../docs/
```

The two IEEE papers need `IEEEtran.cls`. Overleaf has it; locally it comes
with TeX Live (`texlive-publishers` on Debian/Ubuntu).
