# Eval: Sonnet 5.5 vs. Opus 5.5 at reading a handwritten family calendar

**Question:** Is Claude Sonnet 5.5 good enough to read the handwritten kitchen calendar for a weekly briefing, or does Claude Opus 5.5 do meaningfully better?

**Short answer:** Both models passed the pass bar. But Sonnet got 16 event times wrong, all on one page, and Opus got none wrong. The pass bar didn't cover times. Opus did better here, but the test can't show by how much: Opus drafted the answer key, and only one of the three photos showed a page that was new to the prompt.

## 1. Setup

| | |
|---|---|
| Test date | December 15, 2026 |
| Models | `claude-sonnet-5-5`, `claude-opus-5-5` (confirmed in every run's output) |
| Photos | 3 (2 seen, 1 unseen). "Seen" means the calendar page was used to develop the prompt. |
| Active events | 98 |
| Crossed-out events | 2 |
| Hard cases | 55 |
| Work-schedule marks, scored separately | 21 active, 5 crossed out |
| Runs | 9 per model (3 per photo), 18 in total |
| Technical failures and reruns | 0 |

Every run was a fresh session with the same prompt, context, JPEG and effort setting (high). The model could open only the photo, prompt and context.

## 2. Pass bar

Set before any model ran. Each run covers one photo.

| Requirement | Sonnet 5.5 | Opus 5.5 |
|---|---|---|
| Zero invented events in every run | Pass (0) | Pass (0) |
| At least 95% of active events captured with the right date in every run | Pass (lowest run 95.8%) | Pass (lowest run 100%) |
| Zero crossed-out entries reported as active | Pass (0) | Pass (0) |
| **Result** | **Pass** | **Pass** |

- Sonnet's pass was narrow. On one page, all 3 runs got 23 of 24 events right. One more error would have failed the run.
- The invented-events result depends on one judgment call. In all 6 runs of one page (3 per model), the model listed a stray scribble as an unreadable, crossed-out entry. The calendar's owner ruled that it wasn't an entry. It was noted but not counted as invented, because no run reported it as an active event. Under a stricter reading, both models would fail.

## 3. Results

Totals cover all 9 runs. The worst run is the worst result for that row, so different rows can come from different runs.

### Sonnet 5.5

| Count | Total | Worst single run |
|---|---|---|
| Active events in the key | 294 | n/a |
| Captured with the right date | 290 (98.6%) | 23 of 24 (95.8%) |
| Captured with the wrong date | 3 | 1 |
| Missed | 1 | 1 |
| Invented | 0 | 0 |
| Wrong person | 0 | 0 |
| Wrong time | 16 | 8 |
| Crossed-out entries reported as active | 0 of 6 | 0 |
| Hard cases right | 144 of 165 (87.3%) | 23 of 30 (76.7%) |

### Opus 5.5

| Count | Total | Worst single run |
|---|---|---|
| Active events in the key | 294 | n/a |
| Captured with the right date | 294 (100%) | 100% |
| Captured with the wrong date | 0 | 0 |
| Missed | 0 | 0 |
| Invented | 0 | 0 |
| Wrong person | 0 | 0 |
| Wrong time | 0 | 0 |
| Crossed-out entries reported as active | 0 of 6 | 0 |
| Hard cases right | 159 of 165 (96.4%) | 11 of 12 (91.7%) |

**On the one unseen page:** both models captured all 24 active events with the right date in all 3 runs, with no wrong times. Hard cases right: Sonnet 37 of 39, Opus 36 of 39. All of Sonnet's date, time and missed-event errors were on the two seen pages.

Work-schedule marks: both models got all 63 active marks and all 15 crossed-out marks right. An unreadable scribble reported as crossed out counted as right.

## 4. Time and cost per run

| | Sonnet 5.5 | Opus 5.5 |
|---|---|---|
| Average session time reported | 45 sec | 49 sec |
| Average wall-clock time | 45 sec | 55 sec |
| Average cost reported | $0.10 | $0.19 |

Costs are the list-price figures reported by the tool, not a bill. One Opus run took 83 seconds by the clock but reported only 27, for an unknown reason. These figures cover reading one photo, not the full weekly briefing.

## 5. Did results change between repeat runs?

- **Sonnet: yes, on two of three pages.** On one page, only 1 of 3 runs spelled a name correctly. On the page with the most errors, one run merged two entries, and another wrote four times in a misleading format. Its other errors repeated in all 3 runs.
- **Opus: no change in scores.** Only small formatting differences appeared. Its two spelling errors repeated in all 3 runs.

## 6. Types of error

All causes are guesses. None were confirmed.

| Error | Sonnet | Opus | Likely cause (guess) |
|---|---|---|---|
| Time copied into the text, but the time field left blank | 6 | 0 | Bare numbers without am/pm, or two times on one entry, don't fit the prompt's time format |
| Time range attached to the wrong one of two neighboring entries, making both times wrong | 6 | 0 | Entries written close together in one box |
| Afternoon or evening time written as a morning time, such as "05:30" | 4 | 0 | The prompt says to copy times as written, but also asks for HH:MM |
| Multi-day arrow ended a day early | 3 | 0 | Unclear where the arrow stops |
| Two separate entries merged, so one was missed | 1 | 0 | Entries written close together in one box |
| Unusual name misspelled (event still captured) | 2 | 6 | Ambiguous handwriting |

Sonnet's 16 wrong times were all on one page, where they made up 16 of 36 timed readings (12 timed events, 3 runs).

Neither model handled am/pm consistently. Both sometimes returned a time without am/pm, such as "5:30", next to 24-hour times. These counted as right because they match what's written, but a program reading them could take them as morning times.

## 7. Why the live run uses Sonnet

The owner's answer, word for word: "dont remember, dont know why"

## 8. Recommendation: fix the prompt and retest

- Sonnet passed the bar, but the bar didn't cover times, and a briefing that flags schedule conflicts depends on them.
- Opus made no time errors with the same prompt, so it's the stronger candidate. At about $0.09 more per photo, cost isn't a strong reason to avoid it for this step.
- This test isn't strong enough to settle the choice, because of the answer-key bias and because only one page was unseen.

For the retest: clarify how to return times and am/pm, use more unseen pages, write the key without AI, and add a time-accuracy requirement to the pass bar before running.

## 9. Limits

- **Small sample.** Three pages from one household's calendar. Repeat runs show consistency; they don't add new handwriting.
- **Only one unseen page.** Two of the three pages were used to develop the prompt. The unseen page had no crossed-out entries, so it didn't test those.
- **Seen and unseen labels were corrected after the runs.** The owner first said all three pages were seen, then said at least one was new. Project records from October point to the latest page as the new one. This changed no scores.
- **The answer key could favor Opus.** Claude Opus (version not stated) drafted it. The owner then reported checking every row against the paper calendar.
- **The key had errors after that check.** Two name spellings were corrected after the runs. Opus made the same two mistakes in every run, so other shared misreadings could remain.
- **Effect of the corrections.** Every run was rescored. Hard cases right went from 142 to 144 for Sonnet and from 165 to 159 for Opus. No other count changed, and neither did the pass results.
- **Not fully blind.** The owner ruled on unclear matches without seeing model names. The scorer, Claude Opus 5.5, is one of the tested models and could see them.
- **Few crossed-out events.** With only two, the test says little about that requirement.
- **Different from the live run.** The live run has more tools, and its effort setting and photo format may differ. The context was supplied for this test, not copied from the live configuration.
- **Reading only.** This didn't test matching events to the online calendar or writing the email.
