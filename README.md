# DefectLoop

AetherMind 2026 Round 1 · Team 32cracked · Industry and Enterprise Automation · UN SDG Target 12.5

DefectLoop proposes a way for knitwear factory inspectors and supervisors to track recurring sewing defects from inspection to corrective action and recheck.

## Try the prototype

Open [index.html](index.html) in a browser or use the [deployed mockup](https://defectloop-aethermind.balmysun2048.chatgpt.site/). The mockup uses HTML and CSS and needs no installation or account.

1. **Inspection.** Compare two samples of 80 units on Line 04. The fictional counts rise from five to six skipped-stitch events.
2. **Review alert.** Expand the alert to see the example action recorded at 09:55.
3. **Recheck.** The 10:20 sample shows one event in 80 units and awaits supervisor review.

The example demonstrates the handoff. It does not measure the effect of the repair. Counts describe defect events, and one garment can have more than one event.

## Round 1 materials

- [Seven-slide submission deck](https://drive.google.com/file/d/1P6DcjSIFtKFpMg0GgNF09KG1QM2uTUjZ/view)
- [2:59 narrated pitch](https://www.youtube.com/watch?v=VXNAGskHTtY)

## Proposed implementation and validation

During the official build window, start with a rule that flags repeat defects across comparable samples. If enough labelled samples become available, test a model on later shifts and compare it with the rule at similar alert volumes.

Start the proposed pilot with two sewing lines. Compare matched styles and operations using kilograms of sewing-related fabric discard per 1,000 inspected units, repeat defect events, and time from alert to action. Interview inspectors and quality managers about their current workflow and willingness to pay. Factory demand, pricing, and pilot results are still unvalidated.

## AI and tool disclosure

Codex assisted with the static mockup, slides, script and fictional example data. Beatra generated the final pitch narration and timed captions. FFmpeg assembled the published video. The static mockup has no backend, database, external API calls or AI implementation.

## Sources and license

- [Moin, Hossain and Baral (2023), sewing defects in a Bangladesh knitwear factory](https://doi.org/10.31881/TLR.2023.071)
- [United Nations SDG Target 12.5](https://sdgs.un.org/goals/goal12)
- [AetherMind 2026 official rulebook](https://media.aethermind.bracucc.org/Aethermind%202026%20Official%20Rulebook.pdf)
- [Apache License 2.0](LICENSE)
