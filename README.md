# threat modelling

*analysing representations of a system to highlight concerns about security and privacy characteristics* ([Braiterman et al., 2020](https://www.threatmodelingmanifesto.org/))

Threat modelling is a security design analysis technique that identifies potential security issues ([EN IEC 62443-4-1:2018](https://www.evs.ee/en/evs-en-iec-62443-4-1-2018)). It helps engineers, security specialists, and testers to systematically consider potential threats and countermeasures throughout the entire product lifecycle by analysing a product's architecture.

The threat model – that is, the output of one of more threat-modelling activities – should be reviewed on a risk-based interval. For example, timing may be based on the extent of architectural changes, the expected pace of technological development, and the progress in attack methods. At a minimum, the threat model should be reviewed every two years, which includes verifying whether relevant assumptions are still realistic.

Generic threat modelling approaches include free-form brainstorming (e.g. [Linde, 1975](https://dl.acm.org/doi/pdf/10.1145/1499949.1500018#page=2)), traversing attack trees (e.g. [Schneier, 1999](https://www.schneier.com/wp-content/uploads/2015/12/attacktrees.pdf)), and data flows and mnemonics (e.g. [Kohnfelder, 2021](https://learning.oreilly.com/library/view/designing-secure-software/9781098129804/c02.xhtml#h1-123456c01-0003)). Such generic approaches can be recombined. Additionally, there are many variants and extensions available, along with more concrete techniques and process descriptions. For example, bow ties ([Cowley et al., 2018](https://irfoffshoresafety.com/wp-content/uploads/2018/10/PS2-Bow-Ties-in-Risk-Management-Charles-Cowley-Energy-Institute.pdf)), attack graphs ([Phillips & Swiler, 1998](https://dl.acm.org/doi/pdf/10.1145/310889.310919#page=2)), and kill chains ([Hutchins et al., 2010](https://lockheedmartin.com/content/dam/lockheed-martin/rms/documents/cyber/LM-White-Paper-Intel-Driven-Defense.pdf)) are variations on attack trees. As to mnemonics, STRIDE ([Kohnfelder & Garg, 1999](https://web.archive.org/web/20140424003912/http://blogs.msdn.com/cfs-filesystemfile.ashx/__key/communityserver-components-postattachments/00-09-88-74-86/The-threats-to-our-products.docx)) continues to be popular with engineering teams as an elicitation technique, often combined with data-flow diagrams ([Yourdon, 2006](https://web.archive.org/web/20210914215537if_/https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.297.8437&rep=rep1&type=pdf#page=146)).

Both STRIDE and DFDs are commonly part of a broader process, many of which have become increasingly streamlined and democratised over time: e.g. contrast [Swiderski & Snyder (2004)](https://archive.org/details/threatmodeling0000swid) with [Microsoft (2024)](https://web.archive.org/web/20240613160628/https://www.microsoft.com/en-us/securityengineering/sdl/practices/secure-by-design). On the other hand, attack trees tend to be used by security analysts to enumerate threats, whether as part of a detailed analysis of a single product like in TARA ([ISO/SAE 21434:2021](https://www.iso.org/standard/70918.html)) or as a way to capture attack knowledge in a structured manner like in EMB3D ([MITRE, 2024](https://emb3d.mitre.org/assets/EMB3D_Paper_09-23-24.pdf)).

## aspects

[methods](#methods)

[examples](#examples)

[tooling](#tooling)

[standards](#standards)

[journeys](#journeys)

[research](#research)

## methods

[4Q: four questions framework](https://github.com/adamshostack/4QuestionFrame)

[4+1: five concurrent views model](https://arxiv.org/pdf/2006.04975)

[5W: five whys](https://web.archive.org/web/20191019160326if_/https://www.toyota-myanmar.com/about-toyota/toyota-traditions/quality/ask-why-five-times-about-every-matter)

[AADL: architecture analysis and design language](https://www.sei.cmu.edu/documents/2103/2006_004_001_14678.pdf)

[AC: abuse case](https://www.acsac.org/1999/papers/wed-b-1030-john.pdf)

[ACH: analysis of competing hypotheses](https://web.archive.org/web/20201101134101if_/https://www.cia.gov/library/center-for-the-study-of-intelligence/csi-publications/books-and-monographs/psychology-of-intelligence-analysis/art11.html)

[ACTM: architectural component-based threat modelling](https://www.youtube.com/watch?v=5jyL-CHib54)

[ADT: attack-defence tree](https://satoss.uni.lu/members/barbara/papers/adt.pdf)

[ADVISE: adversary view security evaluation](https://web.archive.org/web/20210915113653if_/https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.174.4549&rep=rep1&type=pdf)

[AEGIS: appropriate and effective guidance for information security](https://discovery.ucl.ac.uk/id/eprint/20264/1/20264.pdf)

[AG: attack graph](https://dl.acm.org/doi/pdf/10.1145/310889.310919#page=2)

[AN: attack net](https://www.nspw.org/2009/proceedings/2000/nspw2000-mcdermott.pdf)

[AP: attack pattern](https://capec.mitre.org/documents/Attack_Patterns-Knowing_Your_Enemies_in_Order_to_Defeat_Them-Paper.pdf)

[ARA: architectural risk analysis](https://www.informit.com/articles/article.aspx?p=446451)

[AS: abuser story](https://web.archive.org/web/20210913143921if_/https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.91.4183&rep=rep1&type=pdf)

[ASM: attack surface mapping](https://web.archive.org/web/20201010200357if_/https://owasp.org/www-pdf-archive/IoTTestingMethodology.pdf)

[ASM: attack surface metric](https://www.csd.cs.cmu.edu/sites/default/files/phd-thesis/CMU-CS-08-152.pdf#page=22)

[AT: attack tree](https://www.schneier.com/wp-content/uploads/2015/12/attacktrees.pdf)

[ATAM: architecture trade-off analysis method](https://www.sei.cmu.edu/documents/1186/1998_005_001_16646.pdf)

[ATASM: threat model process armature](https://web.archive.org/web/20210901105549if_/https://published-prd.lanyonevents.com/published/rsaus17/sessionsFiles/4957/LAB3-W04_LAB3-W04_Threat-Modeling-Demystified.pdf#page=50#page=50)

[ATM: adaptive threat modelling](https://www.youtube.com/watch?v=YTtO_TGV2fU)

[ATM: agile threat modelling](https://thoughtworksinc.github.io/sensible-security-conversations/materials/Sensible_Agile_Threat_Modelling_Workshop_Guide.pdf)

[ATMS: Apple threat modelling strategies](https://developer.apple.com/videos/play/wwdc2020/10189/)

[ATM: approachable threat modelling](https://increment.com/security/approachable-threat-modeling/)

[ATT&CK: adversarial tactics techniques and common knowledge](https://www.mitre.org/sites/default/files/2023-08/16-3713-finding-cyber-threats-with-attack-based-analytics.pdf)

[AVOIDIT: Memphis cyber attack taxonomy](https://web.archive.org/web/20210914084921if_/https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.372.4700&rep=rep1&type=pdf)

[AWS: Amazon Web Services threat modelling tips](https://aws.amazon.com/blogs/security/how-to-approach-threat-modeling/)

[A&K: dependency and vulnerability analysis](https://puc.overheid.nl/PUC/Handlers/DownloadDocument.ashx?identifier=PUC_79914_31&versienummer=1)

[BATMTPA: Building autonomous threat modeling through play at Admincontrol](https://cybersecgames.com/blogs/case-studies/case-study-scaling-threat-modelling-through-gamification-at-admincontrol)

[BMC: business model canvas](https://canvanizer.com/downloads/business_model_canvas_poster.pdf)

[BRA: binary risk analysis](https://binary.protect.io/workcard.pdf)

[BSI 200-3: German risk analysis standard](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Grundschutz/International/bsi-standard-2003_en_pdf.pdf?__blob=publicationFile&v=2)

[BTD: bow tie diagram](https://irfoffshoresafety.com/wp-content/uploads/2018/10/PS2-Bow-Ties-in-Risk-Management-Charles-Cowley-Energy-Institute.pdf)

[C4: context, containers, components, and code](https://c4model.com/)

[CAIRIS: computer aided integration of requirements and information security](https://www.shamalfaily.com/wp-content/papercite-data/pdf/fafl103.pdf)

[CAPEC: common attack pattern enumeration and classification](https://capec.mitre.org/data/index.html)

[CAPM: criticality analysis process model](https://nvlpubs.nist.gov/nistpubs/ir/2018/NIST.IR.8179.pdf)

[CARTA: continuous adaptive risk and trust assessment](https://www.gartner.com/en/documents/3723818)

[CBEST: Bank of England cyber threat modelling](https://web.archive.org/web/20171009175133/http://www.bankofengland.co.uk/financialstability/fsc/Documents/anintroductiontocbest.pdf)

[CC: common criteria](https://www.commoncriteriaportal.org/cc/)

[CCE: consequence-driven cyber-informed engineering](https://inl.gov/wp-content/uploads/2021/01/CCE-Phase-1-4-Reference-Document.pdf)

[CCTF: common cyber threat framework](https://www.dni.gov/files/ODNI/documents/features/Application_of_the_Common_Cyber_Threat_Framework_-_Use_Cases._UNCL._20180718.pdf)

[CDA: ceremony design and analysis](https://eprint.iacr.org/2007/399.pdf)

[CDM: cyber defence matrix](https://www.mitre.org/sites/default/files/publications/pr_18-1174-ngci-cyber-threat-modeling.pdf#page=17)

[CIGITAL: Cigital threat model process](https://www.youtube.com/watch?v=We2cy8JwVqc)

[CISCO: Cisco threat modelling process](https://www.ciscolive.com/c/dam/r/ciscolive/apjc/docs/2016/pdf/DEVNET-1628.pdf#page=11)

[CJA: crown jewel analysis](https://www.mitre.org/publications/systems-engineering-guide/enterprise-engineering/systems-engineering-for-mission-assurance/crown-jewels-analysis)

[CKC: cyber kill chain](https://lockheedmartin.com/content/dam/lockheed-martin/rms/documents/cyber/LM-White-Paper-Intel-Driven-Defense.pdf)

[CORAS: model-based method for security risk analysis](https://www.uio.no/studier/emner/matnat/ifi/INF5150/h06/undervisningsmateriale/060930.CORAS-handbook-v1.0.pdf)

[CRAMM: CCTA risk analysis and management method](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.201.9538&rep=rep1&type=pdf)

[CSA: Cloud Security Alliance top threats](https://cloudsecurityalliance.org/download/artifacts/top-threats-to-cloud-computing-egregious-eleven/)

[CSD: Centre for Secure Design top ten](https://ieeecs-media.computer.org/media/technical-activities/CYBSI/docs/Top-10-Flaws.pdf)

[CSRA: cyber-security supply-chain risk assessment](https://www.cybersecurityraad.nl/binaries/cybersecurityraad/documenten/adviezen/2016/01/01/cyber-security-supply-chain-risicoanalyse-2015/Cyber+security+supply+chain+risicoanalyse+2015.pdf)

[CTM: cloud threat modelling](https://cloudsecurityalliance.org/download/artifacts/cloud-threat-modeling/)

[CTM: continuous threat modelling](https://github.com/Autodesk/continuous-threat-modeling/blob/master/Continuous_Threat_Modeling_Handbook.md)

[CTM: cyber threat modelling](https://isomer-user-content.by.gov.sg/36/cc960d15-3bc3-4431-a2ce-5a5feeabbbc7/Guide-to-Cyber-Threat-Modelling.pdf)

[CVSS: common vulnerability scoring system](https://www.first.org/cvss/specification-document)

[CWE: common weakness enumeration](https://cwe.mitre.org/data/index.html)

[CWRAF: common weakness risk analysis framework](https://cwe.mitre.org/cwraf/)

[CWSS: common weakness scoring system](https://cwe.mitre.org/cwss/)

[CYBERPHA: safety-oriented process for ICS risk assessment](https://engineering.purdue.edu/P2SAC/presentations/documents/CyberPHA-P2SAC-Fall-2019-Jacob-Morella.pdf#page=11)

[D3FEND: knowledge graph of cyber-security countermeasures](https://d3fend.mitre.org/resources/D3FEND.pdf)

[DBT: design basis threat](https://www-pub.iaea.org/MTCD/Publications/PDF/P1926_web.pdf#page=32)

[DFD: data-flow diagram](https://web.archive.org/web/20210914215537if_/https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.297.8437&rep=rep1&type=pdf#page=146)

[DFD3: version 3 data-flow diagram](https://github.com/adamshostack/DFD3)

[DOLEV-YAO: Dolev-Yao adversary model](https://www.cs.huji.ac.il/~dolev/pubs/dolev-yao-ieee-01056650.pdf)

[DSTM: data-centric system threat modelling](https://csrc.nist.gov/CSRC/media/Publications/sp/800-154/draft/documents/sp800_154_draft.pdf)

[DREAD: DREAD risk rating](https://docs.microsoft.com/en-gb/archive/blogs/david_leblanc/dreadful)

[DTM: developer-driven threat modelling](https://www.infoq.com/articles/developer-driven-threat-modeling/)

[DTM: DFD-based threat modelling](https://www.cs.auckland.ac.nz/~pgut001/pubs/threat_modelling.pdf#page=9)

[EBIOS: ANSSI risk manager](https://www.ssi.gouv.fr/uploads/2019/11/anssi-guide-ebios_risk_manager-en-v1.0.pdf)

[EOP: elevation of privilege](https://www.usenix.org/system/files/conference/3gse14/3gse14-shostack.pdf)

[EVITA: e-safety vehicle security engineering process](https://zenodo.org/record/1188418/files/EVITAD2.3v1.1.pdf)

[FAIR: factor analysis of information risk](https://web.archive.org/web/20141118061526/http://www.riskmanagementinsight.com/media/docs/FAIR_introduction.pdf)

[FAGAN: Fagan inspection process](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.442.9057&rep=rep1&type=pdf)

[FHM: flaw hypothesis methodology](https://web2.utc.edu/~Li-Yang/cpsc4670/11-penetration-testing.pdf)

[FPVA: first principles vulnerability assessment](https://research.cs.wisc.edu/mist/papers/VAshort.pdf)

[FRAP: facilitated risk analysis process](https://csrc.nist.gov/csrc/media/publications/conference-paper/2000/10/19/proceedings-of-the-23rd-nissc-2000/documents/papers/304slide.pdf#page=35)

[FTA: fault tree analysis](https://ris.utwente.nl/ws/portalfiles/portal/13291952/FTA_overview.pdf)

[FTM: flexible threat modelling](https://web.archive.org/web/20051016182338/https://www.io.com/~mdfranz/papers/unpub-may04-flexible-threat-modeling.pdf)

[GATM: generalised approach to threat modelling](https://www.oreilly.com/library/view/threat-modeling/9781492056546/ch02.html)

[GITHUB: GitHub threat modelling process](https://github.blog/2020-09-02-how-we-threat-model/)

[GITLAB: GitLab threat modelling how-to](https://about.gitlab.com/handbook/security/threat_modeling/howto.html)

[GOVCAR: gov cybersecurity architecture review](https://csrc.nist.gov/CSRC/media/Presentations/govcar-threat-based-approach-to-cybersecurity-arch/images-media/govCAR%20Threat%20Based%20Approach%20to%20Cybersecurity%20Architecture%20Review%20-%20Bokan.pdf)

[GTM: generic threat matrix](https://www.energy.gov/sites/default/files/oeprod/DocumentsandMedia/14-Categorizing_Threat.pdf)

[GTM: guerrilla threat modelling](https://web.archive.org/web/20190129042330/https://blogs.msdn.microsoft.com/ptorr/2005/02/22/guerrilla-threat-modelling-or-threat-modeling-if-youre-american/)

[HAZOP: guidewords applied to use cases](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.145.7072&rep=rep1&type=pdf)

[HEAVENS: automotive threat analysis and risk assessment](https://www.autosec.se/wp-content/uploads/2018/03/HEAVENS_D2_v2.0.pdf)

[HITL: human in the loop](https://www.usenix.org/legacy/event/upsec/tech/full_papers/cranor/cranor.pdf)

[HTA: hierarchical task analysis](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.568.7814&rep=rep1&type=pdf)

[HTM: human-centred threat modelling](https://github.com/Usable-Security-and-Privacy-Lab/IEEESP25-SoK/blob/main/A%20Framework%20and%20Guide%20for%20Human-Centered%20Threat%20Modeling%20in%20Security%20and%20Privacy%20Research.pdf)

[HTMM: hybrid threat modelling method](https://resources.sei.cmu.edu/asset_files/TechnicalNote/2018_004_001_516627.pdf)

[IAM: infosec assessment methodology](https://web.archive.org/web/20070416084255/http://www.iatrp.com:80/modules.cfm)

[ICPIA: integrated cyber physical impact analysis](https://www.osti.gov/servlets/purl/1422157)

[IDART: information design assurance red team](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.474.3314&rep=rep1&type=pdf)

[IDDIL/ATC: Lockheed Martin common threat analysis methodology](https://www.lockheedmartin.com/content/dam/lockheed-martin/rms/documents/cyber/LM-White-Paper-Threat-Driven-Approach.pdf)

[IEC 62443-4-1: IEC SR-2 threat model requirements](https://webstore.iec.ch/publication/33615)

[IID: information inference diagram](https://link.springer.com/content/pdf/10.1007/978-3-032-07574-1_9.pdf)

[IR: intersystem review](https://www.oreilly.com/library/view/threat-modeling-designing/9781118810057/9781118810057c18.xhtml#c018_level1_1)

[IRAM2: ISF information risk assessment methodology](https://web.archive.org/web/20210915084621/https://storage.pardot.com/654553/1602068265iBQNQlIC/ISF_Information_Risk_Assessment_Methodology_2_Executive_Summary.pdf)

[ISO 27005: ISO infosec risk management standard](https://www.iso.org/obp/ui/#iso:std:iso-iec:27005:ed-3:v1:en)

[ISO 31000: ISO risk management standard](https://www.iso.org/obp/ui#iso:std:iso:31000:ed-2:v1:en)

[IT-GRUNDSCHUTZ: German elementary threats](https://www.bsi.bund.de/gs-kompendium)

[ITM: incremental threat modelling](https://2017.appsec.eu/presos/CISO/Incremental%20Threat%20Modelling%20-%20Irene%20Michlin%20-%20OWASP_AppSec-Eu_2017.pdf)

[ITM: integrated threat modelling](https://www.duo.uio.no/bitstream/handle/10852/55699/dae-thesis.pdf)

[ITM: invariant-centric threat modelling](https://github.com/defuse/ictm)

[KAC: key assumptions check](https://www.cia.gov/static/955180a45afe3f5013772c313b16face/Tradecraft-Primer-apr09.pdf#page=11)

[LAVA: Los Alamos vulnerability and risk assessment methodology](https://permalink.lanl.gov/object/tr?what=info:lanl-repo/lareport/LA-UR-86-4113)

[LINDDUN: Leuven privacy threat analysis framework](https://www.esat.kuleuven.be/cosic/publications/article-1412.pdf)

[LINDDUN GO: Leuven lightweight approach to privacy threat modelling](https://sion.info/assets/pdf/publications/WuytsIWPE2020.pdf)

[LINDUN: Leuven privacy threat trees](https://www.cs.kuleuven.be/publicaties/rapporten/cw/CW675.pdf)

[MACRA: maritime cyber-risk assessment](https://pearl.plymouth.ac.uk/bitstream/handle/10026.1/13138/MaCRA%20-%20AM.pdf)

[MAESTRO: multi-agent environment, security, threat, risk, and outcome framework](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro)

[MAGERIT: methodology for risk analysis and management](https://administracionelectronica.gob.es/pae_Home/dam/jcr:80b16a91-75b1-432d-ab23-844a12aab5fc/MAGERIT_v_3_book_1_method_PDF_NIPO_630-14-162-0.pdf)

[MAL: meta attack language](https://www.researchgate.net/profile/Pontus-Johnson/publication/327005933_A_Meta_Language_for_Threat_Modeling_and_Attack_Simulations/links/5bfe8cb445851523d151b167/A-Meta-Language-for-Threat-Modeling-and-Attack-Simulations.pdf)

[MAP: models of applied privacy](https://dl.acm.org/doi/pdf/10.1145/3544548.3581484)

[MC: misuse case](http://www.nik.no/2001/21-sindre.pdf)

[MDTM: medical device threat modelling](https://www.medcrypt.co/whitepaper_resources/WP9_Medical%20Device%20Threat%20Modeling_v4.1.pdf)

[MEHARI: method for harmonised analysis of risk](http://meharipedia.x10host.com/wp/wp-content/uploads/2019/05/MEHARI-Overview-2019.pdf)

[MEII: minimum essential information infrastructure process](https://www.rand.org/content/dam/rand/pubs/monograph_reports/1999/MR993.pdf)

[MIGRA: Selex risk analysis toolkit](https://web.archive.org/web/20210915213902/http://usa.selex-comms.com/internet/localization/IPC/media/docs/MIGRA.pdf)

[MIS: mapping the information system](https://www.ssi.gouv.fr/uploads/2019/04/mapping_the_information_system-anssi-pa-046.pdf)

[MLRF: machine learning risk framework](https://berryvilleiml.com/docs/ara.pdf)

[MTM: meta threat modelling](https://www.youtube.com/watch?v=BOPCLUPTI6A&t=294s)

[NEAT: necessary-explained-actionable-tested security warnings](https://cups.cs.cmu.edu/soups/2011/posters/soups_posters-Reeder.pdf)

[NIST: SP 800-30 risk assessment process](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf)

[NO DIRT: threat modelling for digital healthcare](https://www.omadahealth.com/hubfs/nodirt.pdf)

[OATMEAL: overlays and threat modelling events and limitations](https://www.elastic.co/blog/threat-modeling-oatmeal)

[OCTAVE: operationally critical threat asset and vulnerability evaluation](https://resources.sei.cmu.edu/asset_files/TechnicalReport/1999_005_001_16769.pdf)

[OCTAVE-S: OCTAVE for small organisations](https://resources.sei.cmu.edu/asset_files/Handbook/2005_002_001_14273.pdf)

[OCTAVE ALLEGRO: OCTAVE aimed at information assets](https://resources.sei.cmu.edu/asset_files/TechnicalReport/2007_005_001_14885.pdf)

[OI: oesterreichisches informationssicherheitshandbuch risk analysis](https://www.sicherheitshandbuch.gv.at/downloads/sicherheitshandbuch.pdf)

[OODA: observe-orient-decide-act loop](https://www.coljohnboyd.com/static/documents/1995-06-28__Boyd_John_R__The_Essence_of_Winning_and_Losing__PPT-PDF.pdf)

[OWASP: top ten web application security risks](https://owasp.org/www-project-top-ten/)

[O-DM: Open Group dependency modelling](https://www.researchgate.net/profile/David-Slater/publication/305884742_Open_Group_Standard_Dependency_Modeling_O-DM/links/57a48d4b08ae455e8538b4ff/Open-Group-Standard-Dependency-Modeling-O-DM.pdf)

[PA: ISI vulnerability taxonomy](https://web.archive.org/web/20210703024721/https://seclab.cs.ucdavis.edu/projects/history/CD/bisb78.pdf)

[PAF: privacy adversarial framework](https://github.com/facebookresearch/privacy_adversarial_framework)

[PANOPTIC: pattern and action nomenclature of privacy threats in context](https://ptmworkshop.gitlab.io/static/media/PANOPTIC-MTR-v1-Publicly-Released.8cfab26fce008793a041.pdf)

[PASTA: process for attack simulation and threat analysis](https://files.speakerdeck.com/presentations/9c79c0a1d0b94c569d8011bff5df3c54/AppSecCaliTMTrainingV2.pdf)

[PDPE: pattern-directed protection evaluation](https://apps.dtic.mil/sti/pdfs/ADA012474.pdf)

[PFD: process-flow diagram](https://web.archive.org/web/20210901113550if_/https://threatmodeler.com/wp-content/uploads/2021/03/Process-Flow-Diagram-vs-Data-Flow-Diagram.pdf)

[PLOT4AI: practical library of threats for artificial intelligence](https://plot4.ai/how-does-it-work)

[PM: Purdue model](http://www.pera.net/Pera/PurdueReferenceModel/ReferenceModel.pdf#page=32)

[PNG: persona non grata](https://www.researchgate.net/profile/Nancy-Mead/publication/320027543_Crowd_Sourcing_the_Creation_of_Personae_Non_Gratae_for_Requirements-Phase_Threat_Modeling/links/5a45a019458515f6b0548354/Crowd-Sourcing-the-Creation-of-Personae-Non-Gratae-for-Requirements-Phase-Threat-Modeling.pdf)

[PRAM: privacy risk assessment methodology](https://www.nist.gov/system/files/documents/2019/02/28/nist-pram-feb2019.zip)

[PRISMA: product risk management](http://www.erikvanveenendaal.nl/site/wp-content/uploads/PRISMA-white-paper-v1.5.pdf)

[PTA: practical threat analysis](https://web.archive.org/web/20210915213320/http://www.ptatechnologies.com/Documents/PTAPresentation.pdf)

[PTES: penetration testing execution standard](http://www.pentest-standard.org/index.php/Threat_Modeling)

[PTM: participatory threat modelling](https://ora.ox.ac.uk/objects/uuid:a70787e2-73ab-4a2f-b6f3-3270f11ed3a9/files/r2227mp894)

[PYTM: pythonic framework for threat modelling](https://github.com/OWASP/pytm/blob/master/pytm/threatlib/threats.json)

[QIS: quickscan information security](https://www.earonline.nl/images/earpub/8/86/Quickscan_BIR2017_versie_1.pdf)

[RAINDANCE: attack map process](https://github.com/devsecops/raindance)

[RATM: risk assessment and threat modelling](https://developer.apple.com/library/archive/documentation/Security/Conceptual/Security_Overview/ThreatModeling/ThreatModeling.html)

[RAVIB: risicoanalyse voor informatiebeveiliging](https://www.ravib.nl/documentatie)

[RDSA: risk-based design security analysis](https://sion.info/assets/pdf/publications/SionSEAD2018.pdf)

[RFC 3552: IETF security considerations guidelines](https://www.rfc-editor.org/rfc/pdfrfc/rfc3552.txt.pdf)

[RISK IT: ISACA risk evaluation process](https://web.archive.org/web/20210915224852if_/https://na.theiia.org/certification/Public%20Documents/The%20Risk%20IT%20Framework.pdf#page=65)

[RRA: rapid risk assessment](https://infosec.mozilla.org/guidelines/risk/rapid_risk_assessment.html)

[RRA: risk remediation analysis](https://www.mitre.org/publications/systems-engineering-guide/enterprise-engineering/systems-engineering-for-mission-assurance/cyber-risk-remediation-analysis)

[RRM: risk rating methodology](https://web.archive.org/web/20190601052039/https://www.owasp.org/index.php/OWASP_Risk_Rating_Methodology)

[RTM: rapid threat modelling](https://www.blackhat.com/presentations/bh-usa-05/bh-us-05-aggarwal-update.pdf)

[RTM: relationship-based threat modelling](https://dl.acm.org/doi/pdf/10.1145/3524489.3527303)

[RTMP: rapid threat model prototyping](https://github.com/geoffrey-hill-tutamantic/rapid-threat-model-prototyping-docs)

[SAC: security assurance case](https://resources.sei.cmu.edu/asset_files/WhitePaper/2013_019_001_293637.pdf)

[SAEM: security attribute evaluation method](https://www.cs.cmu.edu/~shawnb/SAEM-ICSE2002.pdf)

[SARA: simple to apply risk analysis](https://web.archive.org/web/20031023133831/http://www.securityforum.org/ReportsLibrary2002/pdfs/930501.pdf)

[SB: scenario building](https://www.etui.org/sites/default/files/2014_Scenario_Building_DEF.pdf)

[SC: security cards](https://securitycards.cs.washington.edu/assets/security-cards-information-sheet.pdf)

[SDL: security development lifecycle](https://www.microsoft.com/en-us/download/details.aspx?id=29884)

[SDR: security design review process](https://nostarch.com/designing-secure-software)

[SERA: security engineering risk analysis](https://resources.sei.cmu.edu/asset_files/TechnicalNote/2014_004_001_427329.pdf)

[SMTS: security modelling in trusted systems](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.33.5287&rep=rep1&type=pdf)

[SNAM: survivable network analysis method](https://resources.sei.cmu.edu/asset_files/TechnicalReport/2000_005_001_13730.pdf)

[SPDD: secure and private by design and default](https://static.rainfocus.com/rsac/us24/sess/1696098063653001DHln/finalwebsite/2024_USA24_DAS-W09_01_Secure-and-Privacy-by-Design-Converge-with-Threat-Modeling_1713996367361001ZSOs.pdf#page=15)

[SPR: security PHA review](https://ics.kaspersky.com/media/ics-conference-2018/Edward-Marszal-Security-PHA-review-for-analyzing-process-plant-vulnerability-to-cyberattack-En.pdf#page=10)

[SQUARE: security quality requirements engineering](https://apps.dtic.mil/sti/pdfs/ADA443493.pdf)

[SRA: structured risk analysis](https://chyp.com/wp-content/uploads/2021/01/Structured-Risk-Analysis.pdf)

[SSEM: secure system engineering methodology](https://www.nspw.org/papers/1998/nspw1998-slater.pdf)

[SSVC: stakeholder-specific vulnerability categorisation](https://resources.sei.cmu.edu/library/asset-view.cfm?assetid=653459)

[STM: self-serve threat modelling](https://segment.com/blog/redefining-threat-modeling/)

[STPA: systems theoretic process analysis](https://doi.org/10.4271/2012-01-2134)

[STRIDE: six security threat categories](https://web.archive.org/web/20140424003912/http://blogs.msdn.com/cfs-filesystemfile.ashx/__key/communityserver-components-postattachments/00-09-88-74-86/The-threats-to-our-products.docx)

[SUPL: security UX pattern library](https://github.com/alavesa/security-UX-pattern-library)

[SVA: security vulnerability analysis](https://csrc.nist.gov/CSRC/media/Publications/conference-paper/1991/10/01/proceedings-14th-national-computer-security-conference-1991/documents/1991-14th-NCSC-proceedings-vol-2.pdf#page=224)

[TAF: threat analysis framework](https://www.energy.gov/sites/default/files/oeprod/DocumentsandMedia/Threat_Analysis_Framework.pdf)

[TAL: threat agent library](https://static1.squarespace.com/static/5a111571d0e628a8679b6b6c/t/5c379b84b8a045a55b983f3a/1547148165167/Intel+-+Threat+Agent+Library+Helps+Identify+Information+Security+Risks.pdf)

[TARA: threat agent risk assessment](https://web.archive.org/web/20111219190845/http://communities.intel.com/servlet/JiveServlet/download/4693-1-3205/Prioritizing_Info_Security_Risks_with_TARA.pdf)

[TARA: threat assessment and remediation analysis](https://www.mitre.org/sites/default/files/pdf/11_4982.pdf)

[THREAGILE: agile threat modelling toolkit](https://christian-schneider.net/slides/DEF-CON-2020-Threagile.pdf)

[THREATSPEC: threat modelling code annotations](https://github.com/threatspec/threatspec)

[TMAM: threat modelling acceptance model](https://studenttheses.uu.nl/server/api/core/bitstreams/b985f514-6eca-4afa-bbab-8ab918019441/content#page=68)

[TMC: threat modelling capabilities](https://www.threatmodelingmanifesto.org/capabilities/)

[TMD: threat modelling for developers](https://archive.fosdem.org/2020/schedule/event/security_threat_modelling_for_developers/attachments/slides/4150/export/events/attachments/security_threat_modelling_for_developers/slides/4150/Threat_modelling_for_developers.pdf)

[TMD: threat modelling for developers](https://martinfowler.com/articles/agile-threat-modelling.html)

[TME: threat modelling express](https://www.infoq.com/articles/threat-modeling-express/)

[TMM: threat modelling manifesto](https://www.threatmodelingmanifesto.org/)

[TMPPT: threat modelling process for product teams](https://docs.microsoft.com/en-us/archive/blogs/ptorr/high-level-threat-modelling-process)

[TMSA: threat model and security analysis](https://community.arm.com/iot/b/internet-of-things/posts/five-steps-to-successful-threat-modelling)

[TRAIL: threat and risk analysis informed lifecycle](https://blog.trailofbits.com/2025/02/28/threat-modeling-the-trail-of-bits-way/)

[TRIKE: Trike threat modelling methodology](https://www.octotrike.org/papers/Trike_v1_Methodology_Document-draft.pdf)

[TSA: threat susceptibility assessment](https://www.mitre.org/publications/systems-engineering-guide/enterprise-engineering/systems-engineering-for-mission-assurance/cyber-threat-susceptibility-assessment)

[TTM: tactical threat modelling](https://safecode.org/wp-content/uploads/2017/05/SAFECode_TM_Whitepaper.pdf)

[TTM: test-focused threat modelling](https://owasp.org/www-pdf-archive/AdvancedThreatModeling.pdf#page=25)

[TVRA: threat vulnerability risk analysis](https://www.etsi.org/deliver/etsi_ts/102100_102199/10216501/05.02.03_60/ts_10216501v050203p.pdf)

[T-MAP: USC attack path analysis](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.106.4865&rep=rep1&type=pdf)

[UKC: unified kill chain](https://www.unifiedkillchain.com/assets/The-Unified-Kill-Chain.pdf)

[UML: unified modelling language](https://www.omg.org/spec/UML/2.5.1/PDF)

[USERSFIRST: taxonomy of user-oriented privacy threats](https://www.usersfirst.io/user-oriented-privacy-threats)

[WBA: why-because analysis](http://www.rvs.uni-bielefeld.de/research/WBA/WBA_Introduction.pdf)

[VTM: value-driven threat modelling](https://s3-eu-west-1.amazonaws.com/pyconil-data-amit/presentations/Value+driven+threat+modeling+-+Developers.pdf)

[XUUL: OWASP lightweight threat modelling process](https://github.com/OWASP/owasp-summit-2017/blob/master/Outcomes/Threat-Model/Lightweight-Threat-Modeling-Process.md)

## examples

[5G infrastructure](https://media.defense.gov/2021/May/10/2002637751/-1/-1/1/POTENTIAL%20THREAT%20VECTORS%20TO%205G%20INFRASTRUCTURE.PDF)

[Argo](https://github.com/argoproj/argoproj/blob/master/docs/argo_threat_model.pdf)

[Argo CD](https://github.com/argoproj/argoproj/blob/master/docs/end_user_threat_model.pdf)

[Argus](https://research.cs.wisc.edu/mist/papers/Argus_Vulnerability_Assessment.pdf)

[Asset tracker](https://developer.arm.com/-/media/Files/pdf/PlatformSecurityArchitecture/Analyze/TMSA_Asset_Tracker_Bundle_BET01.zip?revision=a55da6e1-b318-4b57-a4b1-af9856aefd6d)

[Authelia](https://www.authelia.com/overview/security/threat-model/)

[B2G apps](https://wiki.mozilla.org/B2G_App_Security_Model/Threat_Model)

[Backstage](https://backstage.io/docs/overview/threat-model/)

[BadgeApp](https://github.com/coreinfrastructure/best-practices-badge/blob/main/doc/security.md#threat-model-focusing-on-design)

[Baltavia substation](https://inldigitallibrary.inl.gov/sites/sti/sti/Sort_24722.pdf)

[Briar](https://code.briarproject.org/briar/briar/-/wikis/threat-model)

[BrowserID](https://wiki.mozilla.org/Security/Reviews/Identity/browserid#Threat_Model)

[Chromium](https://seclab.stanford.edu/websec/chromium/chromium-security-architecture.pdf#page=2)

[Cilium](https://ostif.org/wp-content/uploads/2023/02/OSTIF-ADA-Logics-Cilium-Security-Audit.pdf#page=5)

[Client-side scanning](https://www.apple.com/child-safety/pdf/Security_Threat_Model_Review_of_Apple_Child_Safety_Features.pdf)

[CloudEvents](https://ostif.org/wp-content/uploads/2022/11/CloudEvents.pdf#page=14)

[Confidant](https://lyft.github.io/confidant/threat_model.html)

[Confidential computing](https://confidentialcomputing.io/wp-content/uploads/sites/10/2023/03/CCC-A-Technical-Analysis-of-Confidential-Computing-v1.3_unlocked.pdf#page=10)

[Connected lighting system](https://www.pnnl.gov/main/publications/external/technical_reports/PNNL-31958.pdf)

[Consul](https://developer.hashicorp.com/consul/docs/security/security-models/core#threat-model)

[Consul NIA](https://developer.hashicorp.com/consul/docs/security/security-models/nia#threat-model)

[Contact-tracing apps](https://ostif.org/wp-content/uploads/2021/01/COVID_Green_and_Alert_FINAL.pdf#page=7)

[Copi](https://github.com/OWASP/cornucopia/blob/master/ThreatDragonModels/copi.json)

[CoreDNS](https://github.com/trailofbits/publications/blob/master/reviews/CoreDNS.pdf)

[CREAM](https://research.cs.wisc.edu/mist/papers/CREAM_Vulnerability_Assessment.pdf)

[CRI-O](https://ostif.org/wp-content/uploads/2022/06/CRI-O-audit-by-ada-logics-chainguard-ostif.pdf#page=5)

[curl](https://ostif.org/wp-content/uploads/2022/12/cURL-Threat-Model-Report-Fix-Review-2022.pdf)

[Decentralised Credentials](https://www.w3.org/TR/threat-model-decentralized-credentials/)

[DJIGZO](https://www.slideshare.net/NCC_Group/real-world-application-threat-modelling-by-example)

[DNSSEC](https://www.rfc-editor.org/rfc/pdfrfc/rfc3833.txt.pdf)

[dr_libs](https://github.com/anthropics/defending-code-reference-harness/blob/main/targets/drlibs/THREAT_MODEL.md)

[Egeria](https://egeria-project.org/guides/planning/security/overview/)

[End-to-End](https://github.com/google/end-to-end/wiki/Threat-model)

[Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/security/threat_model)

[EPUB publications](https://www.w3.org/TR/epub-34/#epub-threat-model)

[EPUB reading systems](https://www.w3.org/TR/epub-rs-34/#epub-threat-model)

[External Secrets Operator](https://github.com/external-secrets/external-secrets/blob/main/docs/guides/threat-model.md)

[Falco](https://ostif.org/wp-content/uploads/2023/03/Falco-Security-Audit-Quarkslab-2023.pdf#page=10)

[Fictional medical devices](https://www.mitre.org/sites/default/files/2021-11/Playbook-for-Threat-Modeling-Medical-Devices.pdf#page=54)

[Forthic](https://github.com/linkedin/forthic/blob/main/docs/THREAT_MODEL.md)

[GitLab](https://gitlab.com/gitlab-com/gl-security/security-research/gitlab-standalone-instance/-/blob/master/threat-modeling-assessment.md)

[GlobaLeaks](https://docs.globaleaks.org/en/main/security/ThreatModel.html)

[gocryptfs](https://nuetzlich.net/gocryptfs/threat_model/)

[Google Cloud Key Vault](https://research.nccgroup.com/wp-content/uploads/episerver-images/assets/69cdaee0567d47ba8074d50a579977a7/69cdaee0567d47ba8074d50a579977a7.pdf#page=5)

[Google Cloud Storage](https://research.nccgroup.com/2023/01/31/threat-modelling-cloud-platform-services-by-example-google-cloud-storage/)

[Grant management service](https://www.security.gov.uk/policy-and-guidance/secure-by-design/activities/performing-threat-modelling/example-threat-model/)

[Grid middleware](https://research.cs.wisc.edu/mist/papers/VA.pdf#page=8)

[Hash0](https://defuse.ca/audits/hash0.htm)

[Helm](https://github.com/helm/community/blob/main/security-audit/Helm%20Threat%20Model%202020.pdf)

[High-performance computing](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-223.pdf#page=18)

[Istio](https://ostif.org/wp-content/uploads/2023/01/Istio-audit-report-v1.0.pdf#page=12)

[Jackson](https://ostif.org/wp-content/uploads/2022/11/Jackson-Report-Shared.pdf#page=11)

[JShelter](https://jshelter.org/threatmodel/)

[Kamus](https://kamus.soluto.io/docs/threatmodeling/threats_controls/)

[Kata Containers](https://github.com/kata-containers/kata-containers/blob/main/docs/threat-model/threat-model.md)

[Katzenpost](https://katzenpost.network/research/Threat_Model_Doc.pdf)

[kCTF](https://github.com/google/kctf/blob/v1/docs/security-threat-model.md)

[KEDA](https://ostif.org/wp-content/uploads/2023/02/2023-01-keda-securityreview.pdf#page=12)

[Keystone](https://wiki.openstack.org/w/images/c/c9/OpenStack_Keystone_Analysis.pdf)

[Knative](https://github.com/knative/community/blob/main/working-groups/security/threat-model.md)

[KubeArmor](https://github.com/accuknox/k8sthreatmodeling/tree/main/models/kubearmor)

[KubeEdge](https://ostif.org/wp-content/uploads/2022/07/OSTIF-2022-Q3-KubeEdge-audit.pdf#page=9)

[Kubernetes](https://github.com/kubernetes/sig-security/blob/main/sig-security-external-audit/security-audit-2019/findings/Kubernetes%20Threat%20Model.pdf)

[Kubernetes admission control](https://github.com/kubernetes/sig-security/blob/main/sig-security-docs/papers/admission-control/kubernetes-admission-control-threat-model.md)

[Ledger Nano](https://donjon.ledger.com/threat-model/)

[Linkerd](https://github.com/linkerd/linkerd2/blob/main/audits/2022/Linkerd%20-%20Threat%20Model.pdf)

[Linux kernel](https://github.com/torvalds/linux/blob/master/Documentation/process/threat-model.rst)

[Mailpile](https://github.com/mailpile/Mailpile/wiki/Threat-model)

[MCUboot encrypted images](https://docs.mcuboot.com/encrypted_images.html#threat-model)

[Microgrid](https://doi.org/10.2172/1090210#page=37)

[Mozilla F1](https://wiki.mozilla.org/Security/Reviews/F1#Threat_Model)

[Mozilla Marketplace](https://wiki.mozilla.org/Security/Reviews/AppStore#Threat_Model)

[MyProxy](https://research.cs.wisc.edu/mist/papers/myproxy_vuln_assess.html)

[MyProxy OAuth](https://research.cs.wisc.edu/mist/papers/myproxy_oauth_vuln_assess.html)

[Network camera](https://developer.arm.com/-/media/Files/pdf/PlatformSecurityArchitecture/Analyze/TMSA_Network_Camera_Bundle_BET00.zip?revision=e9afcb64-f3a6-47ed-a39f-f22d9f85ee98)

[Node.js](https://github.com/nodejs/node/blob/main/SECURITY.md#the-nodejs-threat-model)

[Nomad](https://developer.hashicorp.com/nomad/docs/concepts/security#threat-model)

[ntpd-rs](https://github.com/pendulum-project/ntpd-rs/blob/main/docs/development/threat-model.md)

[OAuth 2.0](https://www.rfc-editor.org/rfc/pdfrfc/rfc6819.txt.pdf)

[OLPC XO](http://dev.laptop.org/git/security/tree/bitfrost.txt#n515)

[ONTAP MultiStore](https://community.netapp.com/fukiw75442/attachments/fukiw75442/network-storage-protocols-discussions/1442/1/wp-multistore-security-analysis.pdf)

[OpenSSL](https://www.openssl.org/policies/general/security-policy.html#threat-model)

[OpenTitan](https://opentitan.org/book/doc/security/threat_model/index.html)

[O-RAN](https://orandownloadsweb.azurewebsites.net/download?id=490)

[Parsec client](https://parallaxsecond.github.io/parsec-book/parsec_security/rust_client_threat_model/threat_model.html)

[Parsec service](https://parallaxsecond.github.io/parsec-book/parsec_security/parsec_threat_model/threat_model.html)

[Platform components](https://www.psacertified.org/app/uploads/2020/10/PSA_Certified_Threat_Model_and_Security_Goals_RC3.pdf)

[Policy languages for IAM](https://github.com/trailofbits/publications/blob/master/reports/Policy_Language_Security_Comparison_and_TM.pdf)

[Pond](https://web.archive.org/web/20140325232252/https://pond.imperialviolet.org/threat.html)

[reMarkable 2](https://blog.redteam-pentesting.de/2021/remarkable-encryption/)

[RISC-V platforms](https://github.com/riscv-non-isa/riscv-security-model/blob/main/specification/riscv-platform-security-model.pdf)

[ROS 2 robotic systems](https://design.ros2.org/articles/ros2_threat_model.html)

[Routing protocols](https://www.rfc-editor.org/rfc/pdfrfc/rfc4593.txt.pdf)

[SanDisk X600 SED](https://github.com/trailofbits/publications/blob/master/reviews/sandiskx600.pdf)

[SCION](https://scion-architecture.net/pdf/SCION-book.pdf#page=324)

[SecureDrop](https://docs.securedrop.org/en/stable/threat_model/threat_model.html)

[Secure Partition Manager](https://trustedfirmware-a.readthedocs.io/en/latest/threat_model/threat_model_spm.html)

[Sensor device](https://docs.zephyrproject.org/latest/security/sensor-threat.html)

[SEV-SNP](https://docs.amd.com/api/khub/documents/atTablNxGjuR5pX3kM7WdQ/content#page=5)

[Sigstore](https://ostif.org/wp-content/uploads/2022/07/OSTIF-2022-Q1-Sigstore-Report-v3.pdf#page=5)

[SLF4J](https://ostif.org/wp-content/uploads/2022/07/OSTIF-2022-Q2-slf4j-Report-v2.pdf#page=5)

[Smart camera](https://www.psacertified.org/app/uploads/2022/08/JSADEN016-Smart_Camera_SESIP_Profile-v0.4_37.pdf#page=21)

[Smart card systems](https://www.schneier.com/wp-content/uploads/2016/02/paper-smart-card-threats.pdf)

[Smart lock](https://armkeil.blob.core.windows.net/developer/Files/pdf/white-paper/smart-door-lock-application-guide.pdf#page=10)

[Smart speaker](https://www.psacertified.org/app/uploads/2022/06/JSADEN015-Smart_Speaker_Voice_Assistant_SESIP_Profile-Release.pdf#page=19)

[SOPS](https://getsops.io/docs/#threat-model)

[SPIRE](https://github.com/cncf/tag-security/blob/main/assessments/projects/spiffe-spire/self-assessment.md)

[SSL ecosystem](https://www.ssllabs.com/projects/ssl-threat-model/index.html)

[Supply chain threats](https://slsa.dev/spec/v1.0/threats-overview)

[Terraform Cloud](https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/security-model#threat-model)

[Tor](https://www.usenix.org/legacy/publications/library/proceedings/sec04/tech/full_papers/dingledine/dingledine.pdf#page=5)

[Trinity](https://files.iota.org/trinity/Threat+Modelling+Report+V1.2.signed.pdf)

[Trusted Firmware-A](https://trustedfirmware-a.readthedocs.io/en/latest/threat_model/index.html)

[Trusted Firmware-M](https://tf-m-user-guide.trustedfirmware.org/security/threat_models/generic_threat_model.html)

[Vault](https://developer.hashicorp.com/vault/docs/internals/security#threat-model)

[Vitess](https://ostif.org/wp-content/uploads/2023/06/OSTIF-Adalogics-Vitess-Security-Audit-2023.pdf#page=6)

[Voatz](https://github.com/trailofbits/publications/blob/master/reviews/voatz-threatmodel.pdf)

[VOLTTRON](https://volttron.org/sites/default/files/publications/VOLTTRON%20Threat%20Profile%20v3.0-8.pdf)

[VOMS Core](https://research.cs.wisc.edu/mist/papers/VOMS_Core_Vulnerability_Assessment.pdf)

[Water meter](https://developer.arm.com/-/media/Files/pdf/PlatformSecurityArchitecture/Analyze/TMSA_Water_Meter_Bundle_BET00.zip?revision=b3a22663-55dd-4d37-8d33-f2c01cf5c170)

[Web of Things](https://www.w3.org/TR/wot-security/#wot-threat-model)

[WebRTC](https://www.rfc-editor.org/rfc/rfc8826.pdf)

[WebSockets](https://wiki.mozilla.org/Security/Reviews/Firefox6/ReviewNotes/WebSockets#Preliminary_threat_model)

[Whonix](https://www.whonix.org/wiki/Dev/Threat_Model)

[ZAP](https://www.zaproxy.org/faq/what-is-zaps-assurance-case/#basic-threat-model--trust-boundaries)

## tooling

[Copi](https://github.com/secure-delivery/copi)

[Deciduous](https://www.deciduous.app/)

[Dethernety](https://github.com/dether-net/dethernety-oss)

[draw.io](https://www.drawio.com/)

[FlowStrider](https://gitlab.com/dlr-dw/automated-threat-modeling/flowstrider)

[Gram](https://github.com/klarna-incubator/gram)

[GuardLink](https://github.com/Bugb-Technologies/guardlink)

[MAL](https://mal-lang.org/)

[materialise-threats](https://github.com/secmerc/materialize-threats)

[Mermaid](https://mermaid.js.org/)

[Navigator](https://github.com/canada-ca/navigator)

[OTM](https://github.com/iriusrisk/OpenThreatModel)

[PILLAR](https://github.com/stfbk/PILLAR)

[PlantUML](https://plantuml.com/)

[Precogly](https://github.com/precogly/precogly)

[pytm](https://github.com/OWASP/pytm)

[SeaSponge](https://mozilla.github.io/seasponge)

[SecOpsTM](https://github.com/ellipse2v/SecOpsTM/)

[SPARTA](https://sparta.distrinet-research.be/)

[StartLeft](https://github.com/iriusrisk/startleft)

[STRIDE GPT](https://github.com/mrwadams/stride-gpt)

[TaaC-AI](https://github.com/yevh/TaaC-AI)

[Threagile](https://github.com/Threagile/threagile)

[threatbank](https://github.com/ngerstle/threatbank)

[threatcl](https://github.com/threatcl/threatcl)

[threat-composer](https://github.com/awslabs/threat-composer)

[threat-designer](https://github.com/awslabs/threat-designer)

[Threat Dragon](https://github.com/OWASP/threat-dragon)

[Threat Forge](https://github.com/exit-zero-labs/threat-forge)

[Threat Items](https://github.com/hewerlin/threat-items-threat-modeling-template/)

[threatmap](https://github.com/bogdanticu88/threatmap)

[ThreatPad](https://threat-modeling.net/threatpad/)

[ThreatPlaybook](https://we45.gitbook.io/threatplaybook)

[ThreatSea](https://github.com/MaibornWolff/ThreatSea)

[threatspec](https://threatspec.org/)

[ThreatSutra](https://github.com/owaspcornucopia/ThreatSutra)

[Threat Tiger](https://github.com/jozeta/threat-tiger)

[threatware](https://github.com/samadhicsec/threatware)

[TicTaaC](https://github.com/rusakovichma/TicTaaC)

[TMDD](https://github.com/attasec/tmdd)

[TMGoat](https://github.com/virantisofficial/TMGoat)

[TMNT](https://tsp.cs.tufts.edu/tmnt/index.html)

[TMS](https://threatsmanager.com/)

[Verifpal](https://verifpal.com/)

## standards

To do.

## journeys

Below, I've collected an overview of experience reports from in-house threat modellers:

Peter Torr, Microsoft, 3 October 2005. Demystifying the threat-modelling process. IEEE Security & Privacy. [paper](https://www.ida.liu.se/~TDDC90/literature/papers/torr.pdf)

Larry Osterman, Microsoft, 30 August 2007 to 1 October 2007. Some final thoughts on threat modelling. [blog posts](http://web.archive.org/web/20071019225257/http://blogs.msdn.com/larryosterman/archive/2007/10/01/some-final-thoughts-on-threat-modeling.aspx)

Adam Shostack, Microsoft, 26 September 2007 to 5 November 2007, The trouble with threat modelling. [blog posts](https://adam.shostack.org/The%20Trouble%20With%20Threat%20Modeling.docx)

Jeffrey Ingalsbe et al., Ford and SEI, 7 January 2008. Threat modelling: diving into the deep end. IEEE Software. [paper](https://www.researchgate.net/profile/Nancy-Mead/publication/3249444_Threat_Modeling_Diving_into_the_Deep_End/links/0f3175304218e0d88f000000/Threat-Modeling-Diving-into-the-Deep-End.pdf
)

Adam Shostack, Microsoft, 17 or 18 May 2008. SDL threat modelling: past, present, and future. LayerOne. [slides](http://web.archive.org/web/20220831210147/https://www.layerone.org/wp-content/uploads/2011/01/Adam-Shostack-L1-2008-SDL.pdf) and [recording](https://www.youtube.com/watch?v=BXzQdgsk3Hg)

Greg Hughes et al., Microsoft and Ford, 10 or 11 or 12 or 13 June 2008. The importance of threat modelling. TechEd North America. [interview](https://www.youtube.com/watch?v=QuprSy8K_18)

Adam Shostack, Microsoft, 28 September 2008. Experiences threat modelling at Microsoft. MODSEC. [paper](https://adam.shostack.org/modsec08/Shostack-ModSec08-Experiences-Threat-Modeling-At-Microsoft-published.pdf)

Danny Dhillon, EMC, 17 October 2008. Threat modelling at EMC. BlueHat. [recording](https://learn.microsoft.com/en-us/events/bluehat-security-briefings-fall-2008-sessions-and-interviews/v8-10) and [interview](https://learn.microsoft.com/en-us/events/bluehat-security-briefings-fall-2008-sessions-and-interviews/v8-9)

Adam Shostack, Microsoft, 17 October 2008. Threat modelling at Microsoft. BlueHat. [recording](https://learn.microsoft.com/en-us/events/bluehat-security-briefings-fall-2008-sessions-and-interviews/v8-10) and [interview](https://learn.microsoft.com/en-us/events/bluehat-security-briefings-fall-2008-sessions-and-interviews/v8-11)

Danny Dhillon, EMC, 12 May 2011. Developer-driven threat modelling. IEEE Security & Privacy. [paper](https://www.infoq.com/articles/developer-driven-threat-modeling/)

Oleksiy Kovyrin, Swiftype, 30 November 2017. Threat modelling and infrastructure risk assessment at Swiftype. [blog post](https://web.archive.org/web/20171130181612/https://swiftype.engineering/threat-modelling-and-infrastructure-risk-assessment-at-swiftype-6c1b337c7df1?gi=94c936701fa4)

Wouter de Meijer, Worth, 9 October 2018. Security in the design phase. [blog post](https://medium.com/@hello_44104/security-in-the-design-phase-8ddfec597713)

Costas Kourmpoglou, Financial Times, 11 May 2020. Threat modelling at the FT. [blog post](https://medium.com/ft-product-technology/threat-modelling-at-the-ft-4d628ea3c5a4)

Robert Reichel, GitHub, 2 September 2020. How we threat model. [blog post](https://github.blog/2020-09-02-how-we-threat-model/)

Jeevan Saini, Segment, 29 March 2021. Threat modelling redefined: the self-serve threat model. [blog post](https://segment.com/blog/redefining-threat-modeling/)

Mark Loveless, GitLab, 9 July 2021. How we're creating a threat model framework that works for GitLab. [blog post](https://about.gitlab.com/blog/2021/07/09/creating-a-threat-model-that-works-for-gitlab/)

Gloria Chow, Mercari, 28 April 2022. Threat modelling at Mercari. [blog post](https://engineering.mercari.com/en/blog/entry/20220426-threat-modeling-at-mercari/)

Judy Kelly, Red Hat, 18 July 2022. A collaborative approach to threat modelling. [blog post](https://www.redhat.com/en/blog/collaborative-approach-threat-modeling)

Rui Covelo, OutSystems, 3 October 2022. Developer-driven threat modelling at OutSystems. [blog post](https://github.com/ruicovelo/ruicovelo.github.io/blob/main/_posts/2022-10-03-developer-driven-threat-modelling-outsystems.markdown)

Steve Lipner & Michael Howard, SAFECode and Microsoft, 10 April 2023. Inside the Windows security push: a twenty-year retrospective. [paper](https://www.stevelipner.org/links/resources/Lipner%20Howard%20-%20Windows%20Security%20Push%20Retrospective%20-%20April%202023.pdf)

Arjen, Tweede golf, 31 May 2023. Threat modelling. [blog post](https://tweedegolf.nl/en/blog/93/tg-security-sessions-2022-threat-modelling)

Arne Padmos & Vanina Yordanova, Adyen, 11 August 2023. Threat modelling at Adyen. [blog post](https://www.adyen.com/knowledge-hub/threat-modelling-at-adyen)

Andrew Hoffman, Ripple, 9 April 2024. Threat modelling at Ripple. [blog post](https://engineering.ripple.com/threat-modeling/)

Jamie Dicken, New Relic, 7 May 2024. Teaching software engineers to threat model: we did it, and so can you. RSAC. [slides](https://static.rainfocus.com/rsac/us24/sess/1697216482260001ap2s/finalwebsite/2024_USA24_DAS-T01_01_Teaching-Software-Engineers-to-Threat-Model_1715093934631001QoRJ.pdf) and [recording](https://www.youtube.com/watch?v=PgiwZmz2IIQ)

Casey Silver, Palantir, 10 December 2024. How Palantir integrates threat modelling into product development. [blog post](https://blog.palantir.com/how-palantir-integrates-threat-modeling-into-product-development-software-supply-chain-series-2-5193fb3be1b1)

Meador Inge et al., Google Cloud, 17 March 2025. Threat modelling at Google: from basics to AI-powered magic. [interview](https://cloud.withgoogle.com/cloudsecurity/podcast/ep215-threat-modeling-at-google-from-basics-to-ai-powered-magic/)

Anish Menon, Netflix, 24 March 2026. Accelerating threat modelling with GenAI: Netflix's journey. RSAC. [slides](https://web.archive.org/web/20260724204908if_/https://static.rainfocus.com/rsac/us26/sess/1755277138468001zVyV/finalwebsite/2026_USA26_ANI-T02_01_Accelerating-Threat-Modeling-with-GenAI-Netflixs-Journey_1773647089214001ip3p.pdf)

## research

Ameerah-Muhsinah Jamil et al., Iowa State and Security Compass, 12 November 2021. Threat modelling of cyber-physical systems in practice. CRiSIS. [paper](https://web.archive.org/web/20211202175848/http://www.crisis-2021.com/wp-content/uploads/2021/10/Threat-Modeling-of-Cybey-Physical-Systems-in-Practice.pdf)

Carson Powers et al., Tufts, 7 August 2022. Where's Eve? Evaluating student threat modelling performance and perceptions. WSIW. [paper](https://devusec.de/2023-conference-wsiw/2022/downloads/WIP-Wheres%20Eve.pdf)

Bernd Gruner et al., DLR, 12 March 2024. Finding a needle in a haystack: threat analysis in open-source projects. MSR4P&S. [paper](https://elib.dlr.de/202349/1/paper_arxiv_elib.pdf) and [artefacts](https://gitlab.com/dlr-dw/automated-threat-modeling/data-acquisition)

Stef Verreydt et al., KU Leuven, 13 August 2024. Threat modelling state of practice in Dutch organisations. SOUPS. [paper](https://www.usenix.org/system/files/soups2024-verreydt.pdf), [slides](https://www.usenix.org/system/files/soups2024_slides-verreydt.pdf), and [recording](https://www.youtube.com/watch?v=vxEPIXjgCKc)

Ronald Thompson et al., Tufts, 16 August 2024. 'There are rabbit holes I want to go down that I'm not allowed to go down': an investigation of security expert threat modelling practices for medical devices. USENIX Sec. [paper](https://www.usenix.org/system/files/usenixsecurity24-thompson.pdf), [slides](https://www.usenix.org/system/files/usenixsecurity24_slides-thompson.pdf), and [artefacts](https://doi.org/10.17605/osf.io/p9xky)

Harjot Kaur et al., CISPA and Tufts, 14 August 2025. 'Threat modelling is very formal, it's very technical, and also very hard to do correctly': investigating threat modelling practices in open-source software projects. USENIX Sec. [paper](https://www.usenix.org/system/files/usenixsecurity25-kaur.pdf) and [artefacts](https://osf.io/kn5pb)

## copyright

This document is licensed under a CC BY 4.0 licence. The desired citation is as follows:
`Padmos, A. (2022). Threat modelling. https://github.com/arnepadmos/threats`

Note that all documents stored under [the archive directory](https://github.com/arnepadmos/threats/tree/master/archive) have been copied with the purpose of preventing bit rot. If you would like to have a specific document removed, please [file a bug report](https://github.com/arnepadmos/threats/issues). If you are the owner of a document that has not been made freely and publicly available, please consider doing so as this will increase both its visibility and its longevity.
