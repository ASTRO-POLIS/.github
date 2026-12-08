# POLIS — Public Observatory Location and Information Service

## What is POLIS?

POLIS is being developed as an open standard for describing and discovering astronomical observing facilities on Earth and elsewhere in the Solar System. It arises from the need for a common way of obtaining information about observatories, their instruments, capabilities and access arrangements.

A facility can begin with a small package of static JSON files, published on a web server without a connection to observatory-control software or a query service. Facility operators can maintain these descriptions and revise the files as details change.

POLIS is intended for professional and amateur observatories, ground-based and space-based instruments, and mobile or temporary observing installations. Its model serves professional and amateur astronomy through information on observing resources and access arrangements. It also provides for visitor information and descriptions of objects of educational interest, helping educators, students and the public find facilities and arrange educational activities or visits. Names and descriptions can be recorded in multiple languages and scripts.

If you would like to try describing your facility, have a look at the [Byurakan example](#first-light-the-byurakan-example) or write to us at [polis@tuparev.com](mailto:polis@tuparev.com).

## First light: the Byurakan example

On 17 September 2026, we presented *POLIS: Public Observatory Location and Information Service – first light* at [Our Unstable Universe](https://www.bao.am/meetings/meetings/BAO80/programme.php), the symposium marking the 80th anniversary of the Byurakan Astrophysical Observatory in Armenia.

The Level 1 demonstration uses POLIS version `0.1.0-alpha.1`. Its linked JSON records describe the observing site, its geographic location and the V. A. Ambartsumian Museum, showing how these descriptions can be organised as a static data package.

You can [download the conference example](https://github.com/ASTRO-POLIS/polis-providers/blob/dev/sites/polis-bao_conference.zip) and inspect the records in its `polis/` directory using a text editor. The archive contains placeholder values and some inconsistencies that require review before adapting it; we welcome corrections and experience from observatories trying the example.

Further work includes completing observatory and device descriptions and the tools for maintaining and reading POLIS data.

## The three service levels of POLIS

POLIS distinguishes three service levels, allowing facilities to participate according to their needs and the extent to which their infrastructure is automated.

<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/ASTRO-POLIS/.github/main/profile/Figures/POLISServiceLevelsDark.png">
  <img
    src="https://raw.githubusercontent.com/ASTRO-POLIS/.github/main/profile/Figures/POLISServiceLevelsLight.png"
    alt="The three POLIS service levels: static facility descriptions at Level 1, proposed operational information at Level 2, and proposed real-time state at Level 3. Integration effort increases towards Level 3."
    width="900">
</picture>

*The three POLIS service levels and their integration requirements. The widening band indicates increasing integration effort from Level 1 to Level 3. Level 1 is demonstrated by the Byurakan example; Levels 2 and 3 remain under development.*

A facility can participate at Level 1 alone. Level 2 would add operational changes and planning information, which could also be published through file updates. Level 3 would report real-time observatory and instrument state through a dynamic service. These higher levels are intended to provide information for coordinating observations, for example when observing a target simultaneously with different instruments or maintaining continuous coverage from sites at different longitudes. Detailed definitions and integrations for the higher levels remain under development.


## POLIS Providers

POLIS Providers publish and maintain these descriptions for astronomers, observatory networks and software applications. A provider can describe one or more observing sites and can be operated by a facility itself or by another organisation.

In the Level 1 package, the provider’s own record identifies the publisher, while its provider directory lists other known providers and where they can be reached. This forms part of the distributed directory design, conceptually similar to the Domain Name System (DNS).

Provider roles include:

- **Public:** Making facility descriptions available to the wider astronomical community.
- **Private:** Supporting the internal information needs of individual organisations.
- **Mirror:** Acting as backups to other providers.
- **Experimental:** Developing and testing new functionality or future versions of the standard.

The detailed provider classifications and requirements are still being refined. Further information is available in the [POLIS repository](https://github.com/ASTRO-POLIS/polis).

## Project repositories

### [polis](https://github.com/ASTRO-POLIS/polis)

The project overview, draft standard documentation and design discussions. The [`dev` branch](https://github.com/ASTRO-POLIS/polis/tree/dev) contains additional draft documentation and earlier proposals.

### [swift-polis](https://github.com/ASTRO-POLIS/swift-polis/tree/dev)

Development source for the `SwiftPolis` library and a basic `polis` command-line tool for working with provider data. Development work is on `dev`; `main` contains an older implementation. The tools remain under development, so check the selected revision before relying on a particular operation.

### [polis-providers](https://github.com/ASTRO-POLIS/polis-providers/tree/dev)

Provider and example data, including the Byurakan conference package on `dev`. Start here to inspect the records or prepare a description of your own facility.

## How to contribute

We welcome observatories interested in describing their facilities through POLIS. If you help run an observing facility, we would be glad to hear what you need to publish. A link to your facility and a few lines about your needs would help us start the discussion.

If you try preparing a description, please tell us which information is difficult to represent, which details are missing and where the documentation needs clarification. Contributions can also include checking and extending information already collected.

Our experience is mainly in optical astronomy. We particularly welcome input from radio astronomers and from designers and operators of satellites and rovers on the information needed to describe their instruments and operations.

If you are an astronomer, teacher, student or amateur astronomer, please tell us what you would need to know when selecting an instrument, planning observations or arranging an educational activity or public visit. Developers are welcome to try reading the example and report difficulties with the format or supporting tools. This experience will help us refine the standard.

For facility descriptions, corrections, questions or suggestions, please contact us at [**polis@tuparev.com**](mailto:polis@tuparev.com).

## About the project

Earlier discussions at the Heterogeneous Telescope Networks (HTN) conferences in Tucson and Göttingen considered how observatories could exchange information and negotiate observing time.

The immediate motivation for POLIS arose in discussions between Georg Tuparev and Frederic Hessman in 2020 about making information on telescope availability easier to share. Both had worked on Remote Telescope Markup Language (RTML) and its application to the MONET telescope network. ASTRO-POLIS was established on GitHub in November 2020.

The [polis repository](https://github.com/ASTRO-POLIS/polis/blob/main/LICENSE) uses the MIT License. Please consult the individual repositories for the licence terms applicable to their contents.
