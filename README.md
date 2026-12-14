# SnagSpeak

Turn a narrated flat handover video into a dated, builder-ready snag list in Hindi or English.

**Team** cookiesandcode  
**iQOO Builders Cup · Open Innovation · Round 1**  
**Status** Idea submission

## 2. The problem

At flat handover, Indian home buyers need to record defects such as a leaking tap, chipped paint, or a door that won't close. They may jot them down on paper, send photos and messages over WhatsApp, or rely on memory. When photos and notes end up in different places, it can be hard to match a defect to its room or settle a disagreement about what was reported and when.

## 3. Our solution

1. Select the room, start filming, and describe each defect aloud in Hindi or English.
2. SnagSpeak drafts a separate entry for each spoken note. It includes a photo frame from the video, the video timestamp, the room, the buyer's transcribed words, the suggested trade (plumber, electrician, painter, or carpenter), and a suggested fix.
3. If the AI is unsure, the draft shows **needs your confirmation** and stays out of the PDF until the buyer edits or approves it. The buyer can also correct other entries or add a missed item.
4. Export a dated, builder-ready PDF organized by room and share it with the builder.

```mermaid
flowchart TD
    A["Select room and film while speaking"] --> B["Draft one snag entry per spoken note"]
    B --> C{"Is the AI unsure?"}
    C -->|Yes| D["Needs your confirmation"]
    D --> E["Buyer edits or approves the entry"]
    C -->|No| F["Review the snag list"]
    E --> F
    F --> G["Export a dated PDF for the builder"]
```

## 4. What the phone does

- **Camera and microphone.** In the first prototype, the phone captures video and records the buyer's voice. An existing speech-to-text service transcribes the notes.
- **Location and timestamps.** The buyer selects the indoor location by room. The phone records the walkthrough date and time and the video offset for each note.
- **On-device AI.** On-device defect flagging is planned for later. It would suggest visible issues the buyer may have missed.

## 5. Mobile relevance

The walkthrough happens inside the flat, and the phone is the only device the buyer needs to have with them. They can point the camera at a defect and describe it while standing in front of it. The phone keeps the image, narration, room, and time together as the buyer moves through the flat.

## 6. Innovation

Punchwalk serves construction inspectors and already sends uncertain items for human review. SnagSpeak gives that decision to the home buyer. It pairs Hindi and English narration with a dated handover PDF so the buyer and builder can refer to the same record if they disagree about what was reported. [Punchwalk project](https://events.cerebralvalley.ai/e/meta-ai-developer-hackathon/hackathon/gallery/4672)

Punchwalk inspired the video-linked snag list, and BasementReady inspired the phone-first walkthrough. All SnagSpeak code will be written by our team. [BasementReady project](https://github.com/Dbar2/basement-ready)

## 7. Feasibility

Three people will work on one room over five days (Dec 16–20). We plan one Android demo with voice note capture, Hindi and English transcription through an existing service, and PDF export. A tap marks the start of each note so the prototype can link a frame and timestamp without having to infer exactly when the defect was shown. During review, the buyer can fill in the trade and fix if the prototype has no reliable suggestion.

- **Dec 16–17.** Split the work across mobile capture, transcription and review, and PDF layout.
- **Dec 18–19.** Connect the pieces and run the one-room flow with sample notes in both languages.
- **Dec 20.** Fix demo issues and prepare the walkthrough.

**Out of scope for the prototype**  
Multi-room walkthroughs, automatic room detection, on-device defect flagging, offline transcription, and a builder dashboard.

## 8. Real-world impact

Buyers could leave handover with one dated record for follow-up. Builders could use the room, photo, and suggested trade to find each issue and route it to the right person. During a pilot, we would track how many reported items need clarification before the builder can assign them.

**Revenue proposal** Offer one basic handover report free and charge a one-time fee for reports covering follow-up visits.

## 9. Risks and limits

AI can miss defects, mishear a note, or suggest the wrong trade or fix. The buyer reviews the list, confirms uncertain items, and can add missing ones. SnagSpeak documents what the buyer observes. Legal advice and structural inspections are outside its scope.

## 10. Roadmap beyond the hackathon

1. Add multi-room walkthroughs and make it easy to revisit the relevant video moment from each entry.
2. Pilot the flow with buyers and builders and use their feedback to improve transcription and report clarity.
3. Explore on-device defect flagging, then add follow-up visits with side-by-side photos of reported fixes.
