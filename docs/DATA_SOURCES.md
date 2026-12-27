# Data sources

Every health fact Cosmo shows links to its source. NASA and space agency sources come first, as the challenge asked.

## NASA and space agency sources

| Source | How Cosmo uses it |
|---|---|
| [NASA HRP: Five hazards of human spaceflight](https://www.nasa.gov/hrp/hazards/) | Mission context on every screen: radiation, isolation, distance from Earth, gravity, closed environments |
| [NASA HRP: Human health risks](https://www.nasa.gov/hrp/risks/) and each of the 17 risk pages | Body-map regions, risk briefs, and the countermeasures that become Cosmo's approved steps. Every rule links to one of these pages. |
| [NASA HRP: Ongoing research](https://www.nasa.gov/hrp/ongoing-hrp-research/) | Precedent: ARCHeR (wrist actigraphy), Standard Measures (personal baseline), Tempus Pro (integrated health device), CIPHER (ultrasound) |
| [NASA-STD-3001 Vol. 1, section 3.0: Health and medical care](https://www.nasa.gov/reference/3-0-health-and-medical-care/) | The requirement Cosmo answers: vital signs assessed, recorded and trended, and a means of autonomous medical care |
| [NASA OCHMO: Medical operations and clinical care](https://www.nasa.gov/reference/medical-operations-and-clinical-care/) | Medical tasks can be shared among crew, devices and AI systems, which supports the crewmate role |
| [NASA OSDR: OSD-575](https://osdr.nasa.gov/bio/repo/data/studies/OSD-575) | SpaceX Inspiration4 crew comprehensive metabolic panel, before and after flight. Shown in the Labs view for trend only. |
| [Canadian Space Agency: Monitoring radiation and astronaut health](https://www.asc-csa.gc.ca/eng/news/articles/2026/2026-02-26-monitoring-radiation-astronaut-health.asp) | Radiation view: neutron monitoring on the ISS |
| [Canadian Space Agency: Why we do science in space](https://www.asc-csa.gc.ca/eng/iss/science/why-do-we-conduct-science-experiments-in-space.asp) | Why astronaut health research also helps people on Earth |

The full knowledge base, paraphrased with a link on every entry, is in [`src/data/nasa.ts`](../src/data/nasa.ts).

## Research recordings

| Dataset | What Cosmo replays | Clip |
|---|---|---|
| [MMASH](https://physionet.org/content/mmash/1.0.0/) (PhysioNet) | Heart rate, HRV, activity, last night's sleep and daily questionnaires from subject 22 | [`mmash-user22.json`](../src/data/clips/mmash-user22.json) |
| [BIDMC PPG and Respiration](https://physionet.org/content/bidmc/1.0.0/) (PhysioNet) | Blood oxygen and breathing rate, normal and low, from records 01–05 | [`bidmc.json`](../src/data/clips/bidmc.json) |
| [OSD-575](https://osdr.nasa.gov/bio/repo/data/studies/OSD-575) (NASA OSDR) | Inspiration4 metabolic panel | [`osd575.json`](../src/data/clips/osd575.json) |

The raw downloads are not in the repo. [`scripts/cut-clips.mjs`](../scripts/cut-clips.mjs) turns them into these small clips; see [DEVELOPMENT.md](DEVELOPMENT.md#rebuilding-the-data-clips).

## Precedent and further reading

- **Butterfly iQ+** handheld ultrasound, tested on the ISS without ground support and carried in the Crew Dragon medical kit. Named as the device in the kidney-scan scenario.
- **NASA AMOS (Autonomous Medical Officer Support):** in-flight, just-in-time procedure guidance, including kidney and bladder ultrasound.
- **Astroskin / Bio-Monitor:** a smart shirt for continuous physiological monitoring, tested by NASA and the Canadian Space Agency.
- **WESAD:** wrist and chest sensor data labeled for stress. It informed the stress design, but its data is not used.

## Reviewed and not used

During the hackathon the team reviewed a longer list and dropped sources that don't give an indicator an astronaut can read: rodent studies (OSD-918, 919, 923, 952, 1018), gene-expression-only human studies (OSD-53, 195), activity-recognition sets (PPG-DaLiA, MHEALTH), and conversation datasets with quality or licensing concerns (MedDialog, MediTOD, SLURP).

## Licenses

The code is MIT licensed, but these files keep their own terms:

| File | License | Credit |
|---|---|---|
| `src/data/clips/mmash-user22.json` | [Open Data Commons Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/) | Rossi, A. et al. (2020). *Multilevel Monitoring of Activity and Sleep in Healthy People* (version 1.0.0). PhysioNet. [doi:10.13026/cerq-fc86](https://doi.org/10.13026/cerq-fc86). Original paper: Rossi, A. et al. (2020). A public dataset of 24-h multi-levels psycho-physiological responses in young healthy adults. *Data*, 5(4), 91. [doi:10.3390/data5040091](https://doi.org/10.3390/data5040091) |
| `src/data/clips/bidmc.json` | [Open Data Commons Attribution License (ODC-By) v1.0](https://opendatacommons.org/licenses/by/1-0/) | Pimentel, M.A.F. et al. (2016). Towards a robust estimation of respiratory rate from pulse oximeters. *IEEE Transactions on Biomedical Engineering*, 64(8), 1914–1923. [doi:10.1109/TBME.2016.2613124](https://doi.org/10.1109/TBME.2016.2613124). Dataset: [doi:10.13026/C2208R](https://doi.org/10.13026/C2208R) |
| `src/data/clips/osd575.json` | Public NASA data, [NASA OSDR](https://osdr.nasa.gov/bio/repo/data/studies/OSD-575) | NASA Open Science Data Repository, OSD-575 (SpaceX Inspiration4) |
| `public/models/body.bin`, `body.json` | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | MakeHuman base mesh |

The astronaut and robot illustrations in `public/models/` were made by the team in Figma.
