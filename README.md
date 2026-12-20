# GroupBG_EN2026PW

Practical work for *Ecologia Numérica* (FCUL, 2026), Group BG: Maria Meger, Tony Coelho and Tya Coantin-Peronnet.

**Question:** how does leaf litter decomposition differ among tree species (plane, eucalyptus, oak and poplar), and is it related to substrate moisture and temperature?

## Files

| File | Content |
|---|---|
| `PracticalWork_GroupBG_EN2026.qmd` | Report (Quarto): data reading, exploratory analysis, statistical tests, figures and text |
| `PracticalWork_GroupBG_EN2026.pdf` | The report compiled as PDF |
| `data/Data_EN2026.xlsx` | Data: sheets `bags`, `containers`, `temperatures` and `legend` |
| `data/Metadata_EN2026.txt` | Description of the variables |
| `ENrefs.bib`, `mee.csl` | References and citation style |
| `photos/` | Photographs of the data collection |

## How to render the report

Open `PracticalWork_GroupBG_EN2026.qmd` in RStudio and click **Render**, keeping the folder structure above. The R packages needed are `readxl` and `dunn.test`. Rendering to PDF also needs a LaTeX installation (for example `quarto install tinytex`).
