# Hapkey — Product Requirements Document (PRD)

**Status:** Draft for team approval  
**Source of truth:** Hapkey Project Brief v5, 2026-12-30  
**Purpose:** Product-level specification for an AI coding agent and the Hapkey development team.

## 1. Product vision

Hapkey aims to alleviate isolation by translating environmental sound into customizable visual and haptic experiences, enabling Deaf and hard-of-hearing (DHH) individuals to explore their surroundings through sensory substitution.

The product provides non-auditory ways to experience sound rather than attempting to restore hearing. Users should be able to decide which sounds matter to them and how those sounds are communicated.

### Target user

DHH individuals seeking more independent awareness of environmental sounds, especially when alone or without a hearing companion. Sound awareness needs, hearing experiences, and feedback preferences differ across individuals; the product must not assume a single set of preferences.

### Problem

Environmental sounds can convey safety, social and everyday information that is otherwise difficult to access. Existing approaches may require continuous screen attention, fail to communicate sound direction, or perform inconsistently in real-world noise.

## 2. Scope and priorities

| Area | Scope |
|---|---|
| Mobile prototype | Core MVP |
| Environmental sound recognition | Core MVP: 5–8 predefined sound classes |
| Visual and haptic feedback | Core MVP |
| Sound selection, priorities and haptic practice | Core MVP |
| Direction estimation | Core MVP investigation; display only when reliably available |
| Concurrent and repeated alert handling | Core MVP |
| AR hardware and on-skin haptic devices | Parallel design and feasibility exploration; potential complementary products |
| Distance, advanced loudness and duration cues, custom sound training, waveform previews, classification corrections and smartwatch integration | Exploratory; not required for initial MVP |

**Non-goals:** Speech-to-text translation, inventing new core sound detection or localization algorithms, replacing hearing aids, or replacing certified safety systems.

## 3. Core user experience

1. The user selects the environmental sounds they want Hapkey to detect.
2. The user assigns priorities and explores the available haptic patterns through guided practice.
3. The user enables sound monitoring.
4. Hapkey recognizes a supported sound and checks the user's alert preferences.
5. If the sound warrants an alert, Hapkey communicates its identity and priority with visual and haptic feedback. Direction is included only if a reliable estimate exists.
6. Multiple or repeated sound events are managed to reduce distraction and unnecessary notifications.
7. The user can change sound preferences and feedback settings as their needs change.

This is a functional flow, not a prescribed screen layout.

## 4. Functional requirements

All requirements marked **MVP** are in scope for the initial mobile prototype. Acceptance criteria describe observable behavior, not a mandated implementation.

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-01 | Sound recognition (MVP) | Recognize 5–8 predefined environmental sound classes. Include both safety-related and everyday informational sounds. The final class list requires team and user-research approval. |
| FR-02 | Sound selection (MVP) | Users can enable or disable individual sound classes. Disabled classes do not generate routine alerts. |
| FR-03 | User-defined priority (MVP) | Users can set the priority of enabled sound classes; emitted alerts reflect the configured priority. |
| FR-04 | Visual sound cues (MVP) | When an enabled sound is detected and an alert is emitted, the visual interface communicates its identity and priority. |
| FR-05 | Haptic sound cues (MVP) | Emit distinguishable haptic patterns that communicate attention and priority. The mapping must be validated with DHH users before being treated as final. |
| FR-06 | Haptic practice and customization (MVP) | Users can preview and practice available patterns, and customize their feedback using supported settings without technical assistance. |
| FR-07 | Directional awareness (MVP investigation) | When a reliable directional estimate is available, communicate the sound's direction. Do not present a guessed direction as established information; an unavailable estimate must not prevent an otherwise valid alert. |
| FR-08 | Repeated and concurrent sounds (MVP) | Handle overlapping events and consolidate repeated alerts to reduce fatigue while retaining awareness of important sounds. The exact arbitration and consolidation policy remains open. |
| FR-09 | Background operation (MVP feasibility) | Investigate and test sound monitoring and alert delivery with the app in the background or the phone locked. Document any operating system limitations; do not claim unsupported behavior. |
| FR-10 | Monitoring privacy (MVP) | Process audio locally where feasible, do not store raw audio by default, and obtain explicit consent before optional recording or sharing. |
| FR-11 | AR and on-skin haptic exploration | Investigate how AR hardware and body-contact haptics could provide complementary sound awareness. Evaluate usability, comfort, feedback mappings and technical feasibility with DHH participants before committing to hardware deliverables. |

## 5. Conceptual system specification

The following is a proposed logical architecture, not a commitment to particular models, frameworks, devices or vendors.

```text
Environmental sound
        |
   Audio capture
        |
   Sound recognition ---- Direction estimation (if available)
        |                         |
        +------ Sound event ------+
                    |
          User preferences / priority
                    |
               Alert handling
                    |
          Visual + haptic feedback
                    |
          Optional future hardware outputs
            (AR / on-skin haptics)
```

### Proposed logical data contracts

The coding agent may use these abstractions to separate recognition from presentation. They do not prescribe storage schemas or APIs.

- **Sound class:** a stable identifier and user-facing label for a supported sound.
- **Sound event:** recognized sound class, event timestamp, and optional reliable direction estimate. Recognition confidence may be retained internally when provided by the detection component.
- **User preference:** sound class, enabled state, user-selected priority and applicable feedback settings.
- **Alert:** selected sound event, resolved priority and corresponding visual/haptic instruction.

A recognition event is not necessarily an alert: alert selection must respect user preferences and the eventual repeated/concurrent event policy.

Do not require direction data for the core recognition flow. Keep capture, recognition, alert selection and output logically separable so alternative output devices can be explored without dictating the mobile implementation.

## 6. Quality and validation requirements

| ID | Target or validation | Verification |
|---|---|---|
| QR-01 | Preliminary recognition accuracy of at least 90% | Controlled tests over the selected 5–8 classes. Define the test protocol and class distribution before interpreting the result. |
| QR-02 | Reduce missed safety-related sounds while monitoring false alerts | Report missed detections and false alerts separately in quiet, noisy and overlapping-sound conditions. Do not treat accuracy alone as sufficient. |
| QR-03 | Preliminary visual and haptic response within 2 seconds of a sound event | Measure end-to-end latency from sound occurrence to each output. |
| QR-04 | Reliable direction information | Measure directional estimation error separately from recognition accuracy. Define reliability and acceptable error thresholds through testing. |
| QR-05 | Independent configuration and interpretation | DHH participants can select and prioritize sounds, practice patterns, and interpret feedback without technical assistance. Record pattern confusion and comprehension. |
| QR-06 | Realistic mobile conditions | Test locked screen, background operation, exposed and pocketed microphones. Record limitations and failures explicitly. |
| QR-07 | Privacy and safety | Verify no raw-audio storage by default. Communicate that Hapkey supplements awareness and is not a safety system. |
| QR-08 | Hardware feasibility | Assess AR and on-skin haptic concepts through co-design, technical testing and user feedback before selecting hardware deliverables. |

The 90% and 2-second targets are preliminary, not demonstrated performance or guarantees. Numerical direction, haptic comprehension, false-alert and missed-detection thresholds are not yet agreed.

## 7. Research basis

- **Bragg et al. (2016):** personalized sound selection, lower setup burden, and the trade-off between false alerts and missed sounds. [Paper](https://doi.org/10.1145/2982142.2982171)
- **Surovkova et al. (2026):** sound identity, urgency, direction, overlapping sounds and context-aware visual representations. [Paper](https://doi.org/10.1145/3772318.3790880)
- **Huang et al. (2023):** practical recognition reliability, microphone placement and everyday acoustic environments. [Paper](https://doi.org/10.1145/3597638.3608431)
- **Cavdir (2022):** sensory substitution, user exploration, customization, participatory design and learning vibrotactile feedback. [Paper](https://nime.pubpub.org/pub/uyoq7iv0/release/1?readingCollection=50ef1fd6)

Research findings motivate requirements; they do not establish that Hapkey already meets them.

## 8. Open decisions — do not assume

| Decision | Required next step |
|---|---|
| Initial sound classes | Select 5–8 with DHH user input and feasible detection coverage. |
| Development platform, models, algorithms and libraries | Evaluate options against prototype requirements and device constraints; obtain team approval. |
| Priority levels and haptic vocabulary | Co-design and test distinguishability, comfort and user preference. |
| Feedback customization controls and screen layout | Define through user flows and research rather than inventing a fixed interface. |
| Direction availability and localization threshold | Test microphone configurations and establish reliability criteria. |
| Repeated / overlapping alert policy | Define priority arbitration, grouping and timing through tests and co-design. |
| Background monitoring and permissions | Validate capabilities and constraints of the selected mobile platform. |
| Data persistence and optional recording | Determine what settings or metadata need storage; preserve the raw-audio privacy requirements. |
| AR hardware and on-skin wearable architecture | Explore form factor, output mapping, connectivity and fabrication feasibility before choosing a design. |

## 9. Development sequence and ownership

1. Co-design and confirm requirements, sound classes, priorities and haptic vocabulary.
2. Implement and test the core mobile recognition-to-feedback flow in controlled environments.
3. Validate configurable feedback, direction feasibility, concurrent events and realistic mobile conditions.
4. Conduct DHH user testing; the brief identifies the Bob Rumball Canadian Centre of Excellence for the Deaf as a prospective site, not a confirmed booking.
5. Refine the mobile MVP and document AR/on-skin haptic feasibility alongside it.
6. Prepare test results, repository documentation and the showcase demonstration.

**Team responsibilities:** Andrew — coordination and priorities; Owen and Austen — building; Tommy — documentation and demo; everyone — research, co-design and QA. The v5 brief lists sign-off as pending; schedule dates should be reconfirmed before use.

## 10. Instructions for AI implementation

- Treat the MVP requirements and non-goals as the scope boundary.
- Do not silently select an unresolved model, technology stack, algorithm, hardware specification, sound class list or UI design. Propose choices and obtain approval before committing to them.
- Prefer small, testable increments. Where recognition hardware or model choices are unresolved, use explicitly labeled mocks or fixtures to test the alert flow without claiming real recognition.
- Keep requirements traceable to tests by ID. Report actual results and known limitations; do not label simulated or untested functionality as complete.
- Do not broaden scope to exploratory features unless the team approves. AR and on-skin haptics are active feasibility directions, not rejected ideas.
- Surface conflicts between this PRD and later user-research decisions for resolution. Record approved changes before implementing them.
