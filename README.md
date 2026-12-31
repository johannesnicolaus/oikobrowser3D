# oikobrowser3D
3D browser for oikopleura

- **Development, egg to adult: https://jnicolaus.com/oikobrowser3D/** (`index.html`): family tree of the cells, tissues, organs, animal and vegetal poles, symmetry and a view cube
- **Epithelium that makes the house: https://jnicolaus.com/oikobrowser3D/epithelium/** (`epithelium/index.html`): named regions, with side, belly, back and flattened views
- **Water flow through the house: https://jnicolaus.com/oikobrowser3D/house/** (`house/index.html`): beating tail, water, algae and filter; the water can be coloured by speed or pressure from a flow simulation (OpenFOAM)
- **Results of the flow simulation: https://jnicolaus.com/oikobrowser3D/house/flow/** (`house/flow/`): numbers, sections, film of the tail pump, and what is uncertain

The first two show up to three genes at once, chosen in search boxes: 351 genes from published in situ stainings, with the paper and figure under each gene. Where genes overlap, the colours mix. Grey means not reported, not that a gene is off. The development viewer also shows two small flat drawings (from the left and from above) of the same gene data; they are not traced from the photos in the papers.

All pages are static files and need no server. A browser with WebGL 2 is needed.

This is a test version. Only the adult body is a scan (micro-CT); the house, egg, embryo and larva are rebuilt from published data and pictures. Organ names of the adult are a draft. See "What is real here?" and "Sources" in the page.

A view can be set in the link, for example [`#stage=c32&view=90,0`](https://jnicolaus.com/oikobrowser3D/#stage=c32&view=90,0) (32 cells, seen from the left). Genes too: [`#stage=c32&genes=brachyury,SoxBa`](https://jnicolaus.com/oikobrowser3D/#stage=c32&genes=brachyury,SoxBa).

The house is rebuilt from the drawings and descriptions of Razghandi et al. 2021, *Journal of Morphology*, and Hiebert et al. 2023, *Journal of the Royal Society Interface*. The flow is a model result, not a measurement: several sizes inside the house were never measured, and the page lists them.

The epithelium map is drawn from figures of Hosp et al. 2012, *PLoS ONE* 7:e40172 (CC BY): nuclei traced from one photo of a flattened skin; cell borders and the place on the body are calculated. Cell divisions and positions are adapted from Stach & Anselmi 2015, *BMC Biology* 13:113 (CC BY 4.0). 3D drawing: three.js (MIT licence).
