# ToxMCP

**ToxMCP connects AI assistants to scientific tools for computational toxicology and next-generation risk assessment (NGRA).**

Use nine open-source Model Context Protocol (MCP) servers to estimate exposure, run physiologically based pharmacokinetic (PBPK) models, examine bioactivity data and review evidence for read-across.

[Ivo Djidrovski, PhD](https://www.in4r.ai/founder), founder of [in4R](https://www.in4r.ai), develops ToxMCP.

[Worked examples](#worked-examples) · [Choose a tool](#public-suite-today) · [Getting started](#getting-started) · [Preprint](https://doi.org/10.64898/2026.02.06.703989) · [Work with in4R](#work-with-in4r)

![An AI assistant uses the Model Context Protocol to call selected ToxMCP tools for exposure and fate, kinetics and ADMET, chemical evidence or biological evidence. A safety assessor checks sources, assumptions and uncertainty.](./assets/toxmcp-architecture.svg)

## Worked examples

### Can kidney exposure double while plasma exposure barely changes?

In a [synthetic PBPK example](https://github.com/ToxMCP/pbpk-mcp#readme), two simulations used the same one-hour infusion. Only the kidney-to-plasma partition coefficient changed, from 2.4 to 4.8.

The 24-hour area under the concentration–time curve **nearly doubled in kidney tissue**, rising from 55.3 to 110.5 µM·h. In plasma it changed by **less than 0.02%**.

The [plasma curves](https://github.com/ToxMCP/pbpk-mcp/blob/main/assets/pbpk-tissue-exposure.svg) alone would hide the difference. If the kidney is the tissue of interest, what evidence supports that coefficient? The [model](https://github.com/ToxMCP/pbpk-mcp/blob/94703454b7fe2eb721731db88681dfe05fa1ea94/reference_models/reference_compound_population_rxode2_model.R) illustrates sensitivity to an assumption. It cannot establish kidney injury.

### Can we reuse a skin absorption study after reformulating a sunscreen?

Using a research build of ToxMCP, in4R reproduced the [margin of safety of 8,986](https://health.ec.europa.eu/document/download/3784d1dc-0a4b-4177-ac2c-0a426f68de7d_en?filename=sccs_o_283.pdf#page=59) that the EU’s Scientific Committee on Consumer Safety (SCCS) reported for a lotion with 5% benzophenone-4.

The average recovery of the applied dose was 96.9%, within the committee’s 85–115% range. Yet **four of the 12 skin samples fell outside that range**, including the one with the highest absorption. The SCCS accounted for the variability when it chose [0.46% dermal absorption](https://health.ec.europa.eu/document/download/3784d1dc-0a4b-4177-ac2c-0a426f68de7d_en?filename=sccs_o_283.pdf#page=21).

The [study tested one formulation](https://health.ec.europa.eu/document/download/3784d1dc-0a4b-4177-ac2c-0a426f68de7d_en?filename=sccs_o_283.pdf#page=18). For a new lotion, the question is whether changing the other ingredients could alter how much of the UV filter penetrates the skin.

## Public suite today

You can use the modules individually or together. Select a module for examples or follow its setup guide.

| Module | What can I check? | Setup |
| --- | --- | --- |
| [Direct-Use Exposure](https://github.com/ToxMCP/direct-use-exposure-mcp#readme) | Could a new spray nozzle use less cleaner but release more of an ingredient into the air? | [Guide](https://github.com/ToxMCP/direct-use-exposure-mcp#quick-start) |
| [Dietary Exposure](https://github.com/ToxMCP/dietary-exposure-mcp#readme) | Why might milk contribute more than apples to a child’s intake of a contaminant? | [Guide](https://github.com/ToxMCP/dietary-exposure-mcp#quick-start) |
| [Environmental Fate](https://github.com/ToxMCP/environmental-fate-mcp#readme) | Could a water sample taken at month-end miss the peak concentration? | [Guide](https://github.com/ToxMCP/environmental-fate-mcp#quick-start) |
| [PBPK](https://github.com/ToxMCP/pbpk-mcp#readme) | Which assumptions change a prediction of tissue exposure? | [Guide](https://github.com/ToxMCP/pbpk-mcp#quick-start) |
| [ADMETlab](https://github.com/ToxMCP/admetlab-mcp#readme) | Which predicted permeability values need experimental follow-up? | [Guide](https://github.com/ToxMCP/admetlab-mcp#quick-start) |
| [EPA CompTox](https://github.com/ToxMCP/comptox-mcp#readme) | Did two assays with apparently conflicting results test the same biological activity? | [Guide](https://github.com/ToxMCP/comptox-mcp#quick-start) |
| [OECD QSAR Toolbox (O-QT)](https://github.com/ToxMCP/oqt-mcp#readme) | Which analogues support read-across for this endpoint, and why? | [Guide](https://github.com/ToxMCP/oqt-mcp#quick-start) |
| [AOP](https://github.com/ToxMCP/aop-mcp#readme) | Which links in an adverse outcome pathway have supporting assay data? | [Guide](https://github.com/ToxMCP/aop-mcp#quick-start) |
| [Epigenomics](https://github.com/ToxMCP/epigenomics-mcp#readme) | Does the study design support a dose–response analysis of chromatin accessibility? | [Guide](https://github.com/ToxMCP/epigenomics-mcp#quickstart-tldr) |

## Work with in4R

How much time could an AI assistant save on a review your team already knows well? In a [pilot with in4R](https://www.in4r.ai/pilot), compare the assistant’s work with a completed assessment. Check which sources it found, what it missed and how much time your experts spent verifying the result.

Ivo helps teams [connect ToxMCP to their AI assistants](https://www.in4r.ai/services/toxicology-ai-agents), [design next-generation risk assessments](https://www.in4r.ai/services/next-generation-risk-assessment) and [train assessors to evaluate AI outputs](https://www.in4r.ai/training).

## Getting started

1. **Pick one question.** Choose a [module](#public-suite-today) and read its example. You can do this without installing software.
2. **Install one module.** Each has its own releases. Follow the setup instructions for the version you choose.
3. **Verify the result.** Run the module’s verification steps with public or synthetic inputs. Compare the output with its source before connecting the module to an assistant.

<details>
<summary>Access, software and release notes</summary>

- **EPA CompTox** needs an [EPA API key](https://www.epa.gov/comptox-tools/computational-toxicology-and-exposure-apis-about) for live data. **AOP** uses AOP-Wiki and AOP-DB. **ADMETlab** relies on the ADMETlab 3.0 service, which may limit requests.
- **O-QT** connects to a running OECD QSAR Toolbox WebAPI instance that you provide. **PBPK** needs a local runtime for the model you choose, such as PK-Sim, MoBi or `rxode2`.
- For release files and verification instructions, see [Direct-Use Exposure](https://github.com/ToxMCP/direct-use-exposure-mcp/releases/latest), [Dietary Exposure](https://github.com/ToxMCP/dietary-exposure-mcp/releases/latest), [Environmental Fate](https://github.com/ToxMCP/environmental-fate-mcp/releases/latest) and [Epigenomics](https://github.com/ToxMCP/epigenomics-mcp/releases/latest).

</details>

<details>
<summary>Desktop assistants, coding agents and local HTTP services</summary>

For clients that support local standard input and output (stdio), see the [CompTox setup notes](https://github.com/ToxMCP/comptox-mcp/blob/main/docs/mcp_sdk2.md) and [AOP setup notes](https://github.com/ToxMCP/aop-mcp/blob/main/docs/mcp-sdk2-migration.md#optional-stdio). Check that your installed release supports the transport your client uses.

When running local HTTP services, common ports are `8000` for CompTox, `8001` for O-QT, `8002` for PBPK, `8003` for AOP and `8200` for ADMETlab. Check the module configuration for your installation.

</details>

## Architecture

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) gives an AI assistant a standard way to call a tool and receive its results. Each ToxMCP server connects to the data or model it needs. This repository is a guide to the suite. Install only the modules you plan to use.

A product-use estimate, for example, describes an external dose. Before using it in a PBPK model, check the route, units and timing. The resulting blood or tissue concentrations are model predictions.

## Frequently asked questions

**Can I use ToxMCP without an AI assistant?**

Yes. Start with a published example or run a module’s own verification steps. Several modules also include scripts you can run directly.

**What does a result tell me about safety?**

ToxMCP supports research and screening. An exposure estimate, a predicted property and a measured assay result answer different questions. Review the underlying evidence and uncertainty before drawing a conclusion. A successful tool call alone cannot establish safety or regulatory acceptability.

**Can I use raw sequencing data with Epigenomics?**

Epigenomics reviews processed features such as DNA methylation and chromatin accessibility. It does not process raw sequencing data or establish causality.

**Can ToxMCP help with a regulatory submission?**

It can help you collect evidence and document an analysis. Your team still needs to justify the choice of method, its applicability to the substance and the interpretation of the results.

## Research and acknowledgements

ToxMCP was developed in part through the [VHP4Safety project](https://github.com/VHP4Safety) and related computational toxicology research. Funding included the Dutch Research Council (NWO), grant `NWA.1292.19.272` (NWA programme).

## License

[Apache License 2.0](./LICENSE). Third-party data, models and services remain subject to their providers’ access, licensing, attribution and rate limits.

## Citation

Djidrovski, I. *[ToxMCP: Guardrailed, Auditable Agentic Workflows for Computational Toxicology via the Model Context Protocol](https://doi.org/10.64898/2026.02.06.703989).* bioRxiv preprint (2026).

[Citation metadata](./CITATION.cff)

<details>
<summary>BibTeX</summary>

```bibtex
@article{djidrovski2026toxmcp,
  title   = {ToxMCP: Guardrailed, Auditable Agentic Workflows for Computational Toxicology via the Model Context Protocol},
  author  = {Djidrovski, Ivo},
  journal = {bioRxiv},
  year    = {2026},
  doi     = {10.64898/2026.02.06.703989},
  url     = {https://doi.org/10.64898/2026.02.06.703989}
}
```

</details>

## Contributing

See the [contributing guide](./CONTRIBUTING.md). If you’re unsure where to report an issue, start with [ToxMCP suite issues](https://github.com/ToxMCP/toxmcp/issues).

## Support

See the [documentation](./docs/README.md) and [support guide](./SUPPORT.md). Use public or fictional examples in issues. Keep credentials, client data and unpublished results private.
