# Hapkey — Project Context

## 1. Purpose and document boundaries

Hapkey is a mobile sensory-substitution product for Deaf and hard-of-hearing (DHH) individuals. It translates relevant environmental sounds into customizable visual and haptic experiences, supporting independent awareness and exploration of the surrounding environment. It is not intended to restore hearing, translate speech, or replace a hearing aid or certified safety system.

This document provides the product, research, domain and technical background needed to understand Hapkey. It complements [PRD.md](PRD.md), the governing product specification, and does not define implementation steps, a final technology stack, screen layouts, or a development plan.

**Source relationship:** The earlier [AI+ Group 3 / Sounds to Life prototype](https://github.com/TommyH6211/ai-plus-group3/tree/d5304676c26a936716fbb9bde8c39845b0374024) is a technical reference, not a prescribed foundation or a complete implementation of Hapkey. Existing algorithms, interfaces, data and demonstration features are historical evidence; they are not automatically approved product decisions. The Hapkey PRD takes precedence where the two diverge.

## 2. Problem, users and product philosophy

Environmental sounds communicate information about safety, social activity and everyday surroundings. DHH individuals may miss this information, particularly when alone or without a hearing companion. A system that requires sustained visual attention introduces its own accessibility burden; unreliable alerts may undermine trust, and the absence of directional information can make a detected sound difficult to locate.

Hapkey's value is therefore not simply detecting as many sounds as possible. It is conveying **meaningful, interpretable information with minimal interruption**, under the user's control.

- **Personal relevance:** Sound awareness needs vary by individual, environment and hearing experience. A sound may be important to one user and unnecessary to another.
- **Sensory substitution:** Visual and tactile cues communicate the presence and significance of a sound without requiring the user to hear it.
- **Attention management:** Repeated and simultaneous detections create competing demands on attention. Alerting is distinct from recognizing a sound.
- **Trustworthiness:** Uncertainty, unavailable direction and missed detections are meaningful states. An interface should not imply accuracy or capabilities that the system has not demonstrated.
- **Autonomy and privacy:** Users control which sounds matter and how feedback is delivered. Continuous environmental monitoring raises privacy concerns for users and people nearby.

## 3. Research and product boundaries

The research summarized in the PRD connects the product's design priorities to four areas of prior work:

| Research | Relevance to Hapkey |
| --- | --- |
| [Bragg et al. (2016)](https://doi.org/10.1145/2982142.2982171) | Personalized sound selection, setup burden, and the cost of false alerts relative to missed sounds. |
| [Surovkova et al. (2026)](https://doi.org/10.1145/3772318.3790880) | Sound identity, urgency, directional information, overlapping events and context-aware visual representation. |
| [Huang et al. (2023)](https://doi.org/10.1145/3597638.3608431) | Real-world recognition reliability, everyday acoustic environments and microphone placement. |
| [Cavdir (2022)](https://nime.pubpub.org/pub/uyoq7iv0/release/1?readingCollection=50ef1fd6) | Sensory substitution, participatory design, customization and learning vibrotactile feedback. |

These findings, as summarized by the PRD, motivate the product's requirements; they are not evidence of Hapkey's own measured performance.

### Product scope

The initial product is a mobile prototype centered on recognizing 5–8 predefined environmental sound classes, individual sound selection and priorities, visual and tactile feedback, haptic preview/practice, and management of repeated or concurrent sound events. Directional awareness and background/locked-screen monitoring are important feasibility questions within the MVP, not guaranteed capabilities. The final sound classes and feedback vocabulary remain unapproved.

AR and on-skin haptic devices are parallel feasibility explorations that may complement the mobile product. Distance estimation, advanced loudness/duration cues, custom sound training, waveform previews, classification correction and smartwatch integration are exploratory rather than required MVP functionality. Inventing new core recognition or localization algorithms is not a product goal.

## 4. Domain concepts and relationships

| Concept | Meaning in Hapkey |
| --- | --- |
| Sound class | A stable category of environmental sound, distinct from one particular occurrence. |
| Recognition result | Model-derived evidence about a sound's identity, potentially including confidence. A model score is not a measured probability that an alert is correct. |
| Sound event | A recognized occurrence associated with a sound class, timestamp and optional reliable direction. |
| Direction estimate | Spatial information about a sound relative to the available microphone configuration; optional and independent of recognition confidence. |
| User preference | The enabled state, selected priority and associated feedback preferences for a sound class. |
| Alert | A selected event communicated through visual and/or tactile output, subject to user preferences and attention-management policy. |
| Haptic pattern | A distinguishable tactile experience whose meaning depends on an agreed and learned feedback mapping. |

The conceptual separation is:

```text
Environmental sound -> Audio capture -> Sound recognition
                             |                 |
                             +-> Optional      |
                                 localization  |
                                       |       |
                                       v       v
                                        Sound event
                                             |
                              Preferences + alert handling
                                             |
                                Visual / haptic feedback
                                             |
                              Optional future output devices
```

A recognized event does not necessarily result in an alert. Disabling a sound class suppresses routine alerts for that class; priority affects how selected events are communicated. A usable recognition result may lack direction. Multiple events can compete for the user's attention, and the policy governing them remains open. Raw audio, model metadata, events, user settings and alerts represent different kinds of data with different privacy and retention implications.

## 5. Prior prototype: technical reference

The AI+ Group 3 repository contains a Python sound-processing pipeline, controlled audio fixtures, exploratory notebooks, and separate interface demonstrations. Its README also describes an Xcode mobile client connecting to a locally hosted API, although native iOS source files are not present in the inspected main-branch snapshot.

| Area | Existing prototype and relevant source |
| --- | --- |
| Audio capture and transport | [src/api.py](https://github.com/TommyH6211/ai-plus-group3/blob/d5304676c26a936716fbb9bde8c39845b0374024/src/api.py) exposes a FastAPI endpoint accepting uploaded WAV files and passes them to a processing pipeline. Temporary input files are removed in a finally block after processing. This is a host-based prototype, not proof of private on-device monitoring. |
| Recognition | [src/classification/yamnet.py](https://github.com/TommyH6211/ai-plus-group3/blob/d5304676c26a936716fbb9bde8c39845b0374024/src/classification/yamnet.py) uses pretrained YAMNet via TensorFlow Hub. YAMNet produces scores for audio frames; the wrapper expects 16 kHz audio, converts it to mono, averages scores across the clip and returns ten candidates. This provides a reference for broad sound recognition without training a new model from scratch. |
| Sound taxonomy | [src/classification/sound_mapping.py](https://github.com/TommyH6211/ai-plus-group3/blob/d5304676c26a936716fbb9bde8c39845b0374024/src/classification/sound_mapping.py) maps model labels to a smaller set of user-facing categories and selects the strongest mapped candidate. The eight historical categories are siren, speech, traffic noise, car horn, smoke alarm, dog barking, urban noise and water boiling. They are not Hapkey's approved class list. |
| Localization | [src/localization/gcc_phat.py](https://github.com/TommyH6211/ai-plus-group3/blob/d5304676c26a936716fbb9bde8c39845b0374024/src/localization/gcc_phat.py) uses GCC-PHAT (Generalized Cross-Correlation with Phase Transform) to estimate the relative arrival delay between two audio channels. A sample-delay tolerance maps the result to left, center or right. The method relies on meaningful differences between channel signals and does not establish distance, precise azimuth or full 360-degree localization. |
| Decision and feedback | [src/pipeline.py](https://github.com/TommyH6211/ai-plus-group3/blob/d5304676c26a936716fbb9bde8c39845b0374024/src/pipeline.py) connects recognition, confidence filtering, direction, user priority and haptic-pattern lookup. [priority.py](https://github.com/TommyH6211/ai-plus-group3/blob/d5304676c26a936716fbb9bde8c39845b0374024/src/logic_decision/priority.py) supplies per-class defaults and optional overrides; the JSON mapping in `src/logic_decision/` associates priority with Apple Haptic Audio Pattern (AHAP) filenames. Filename selection alone does not demonstrate vibration delivery or comprehensibility. |
| Interface exploration | [sounds-to-life.jsx](https://github.com/TommyH6211/ai-plus-group3/blob/d5304676c26a936716fbb9bde8c39845b0374024/sounds-to-life.jsx) is a React interaction demonstration with seeded and randomized detections. [resources/app/](https://github.com/TommyH6211/ai-plus-group3/tree/d5304676c26a936716fbb9bde8c39845b0374024/resources/app) packages a browser-based demonstration through Electron, including synthetic testing. Neither establishes live mobile functionality; simulated angles, distances, confidence and device connections are not measured outcomes. |
| Experiments | `experiments/` contains YAMNet and GCC-PHAT notebooks; `tests/` contains scripts for recognition, priority customization and pipeline/direction inspection. `data/raw/` contains example recordings, with processed stereo fixtures generated for controlled left/right/center cases. These are useful reference material, not a representative real-world validation dataset. |

### Historical limitations and implications

- The pipeline selects one mapped prediction per clip and applies a fixed 0.75 score cutoff. This is an unvalidated filtering heuristic, not a demonstrated accuracy rate or multi-event recognition policy.
- Above the cutoff, the current pipeline requires stereo input for localization and raises an error for mono input. This couples localization to recognition, whereas Hapkey's PRD explicitly allows recognition and alerts without direction.
- The controlled stereo fixtures are created by delaying channels of the same audio signal. They are useful for checking relative-delay behavior but cannot establish performance with real microphones, device orientation, pocketing, reflections or competing sound sources.
- The earlier backend uses a single initialized pipeline and exposes no per-user settings interface in the inspected API. Default priorities, AHAP names and the prototype UI do not constitute a validated, customizable feedback system.
- The prior UI uses sample or simulated data, including features outside the current MVP. The Python pipeline and UI demonstrations are not evidence of an integrated, live mobile application.
- Real-time capture, sustained monitoring, battery and latency behavior, background permissions, concurrent alert handling, on-device processing, hardware connectivity and DHH-user validation are not established by the inspected code.

## 6. Quality context and unresolved decisions

The PRD defines preliminary targets of at least 90% recognition accuracy across the selected classes and visual and tactile response within two seconds of sound occurrence. Neither target is demonstrated. Aggregate accuracy alone obscures false alerts and missed safety-related events; direction reliability, feedback interpretation, and real-world usability are distinct quality dimensions. Tests in quiet, noisy, overlapping-sound, pocketed and exposed-microphone conditions provide different kinds of evidence.

Privacy expectations include local processing where feasible, no raw-audio storage by default and explicit consent before optional recording or sharing. Hapkey supplements awareness and does not provide certified detection or an emergency guarantee.

The following product decisions remain unresolved and are not implicit in the previous implementation:

- Target sound classes, priority levels, haptic vocabulary and feedback customization controls.
- Native mobile platform, model/runtime, audio capture and processing architecture, and localization hardware/reliability criteria.
- Treatment of repeated, overlapping, conflicting and low-confidence events.
- Background/lock-screen feasibility, permission behavior and necessary persistence of settings or metadata.
- Interface layout, accessible representation of uncertainty and independent configuration/practice experience.
- AR and on-skin haptic form factors, connectivity, feedback mappings and feasibility.

The PRD is marked as a draft for team approval. Its research basis and preliminary quality targets are context for design decisions, not evidence of approved final specifications or completed validation.

## 7. Source provenance

- Hapkey: [PRD.md](https://github.com/owenc-11/Hapkey/blob/8c86454a4daa4a9cdc679bf5bb97b936e39d552a/PRD.md), sourced from Project Brief v5 (2026-12-30).
- AI+ Group 3: [main-branch snapshot d530467](https://github.com/TommyH6211/ai-plus-group3/tree/d5304676c26a936716fbb9bde8c39845b0374024), including its README, source code, interface demos and controlled test artifacts.
- The duplicate PRD in the prior repository matched the Hapkey PRD at the time of inspection. Hapkey's own PRD remains authoritative.
- This context describes the inspected sources as of 2026-12-30; no runtime performance tests were conducted for this document.
